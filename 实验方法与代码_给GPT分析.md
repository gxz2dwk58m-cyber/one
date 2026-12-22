# 咖啡豆相机参数优化实验 —— 方法 / 步骤 / 关键代码（供外部分析）

> 整理时间：2026-12-22
> 目的：把这次实验的方法、流程、关键代码和结果打包成一份自包含文档，
> 交给 GPT 分析「方法是否正确、结论是否可信、下一步怎么改」。
> 所有路径都是 Windows 绝对路径，可直接查看原始文件。

---

## 0. 一句话背景

大华 A3504CG100 工业相机（GigE，2592×1944），拍摄传送带上 4 颗咖啡豆。
目标：在**固定 4 颗豆、固定白色皮带背景、固定相机/镜头/光源/位置**的前提下，
找一组相机参数，使**三颗相近颜色的豆（B02/B03/B04）之间色差最大、帧间波动最小**，
从而提升后续按颜色判档的稳定性。**结论只对这 4 颗豆有效，不外推其它批次。**

---

## 1. 硬件与现场条件

| 项目 | 值 |
|---|---|
| 相机 | 大华 A3504CG100，GigE，SDK = 华睿 MV Viewer（MVSDKmd.dll） |
| 画面 | 2592×1944（本次实验用全幅；主程序生产时用相机内部裁幅 884×772） |
| 背景 | **白色皮带**（本次新换，不再是灰板；工具把皮带当「灰板/中性参考」，即画面减去豆子矩形后的区域） |
| 样本 | 4 颗豆，B01 颜色差异大（离群），B02/B03/B04 三颗颜色接近（重点） |
| 灯光 | 2026-12-21 用户更换后的新灯光 |
| Python | `C:\Program Files\Python312\python.exe` |
| 依赖 | numpy / opencv-python / scikit-image / matplotlib |

**相机独占**：同一时刻只能一个程序开流。跑实验前必须关掉主程序 GUI
（`uvc_gui_pyzed.py`）里的相机流，否则报「-116 / 打不开相机」。

---

## 2. 实验流程（README 规定的 9 步）

工具目录：`I:\相机参数测试工具\`
数据目录：`I:\咖啡豆相机参数优化_20261221\`

```powershell
$py = "C:\Program Files\Python312\python.exe"
& $py "I:\相机参数测试工具\cam_exp_check.py"       # 1) 体检：相机/背景/4颗豆
& $py "I:\相机参数测试工具\cam_exp_pre.py"         # 2) 预实验：节点/掩膜/曝光档/Gamma方向/独立性/稳定时间
& $py "I:\相机参数测试工具\cam_exp_rebase.py"      # 2.5) 曝光过曝时降基准（本次需要）
& $py "I:\相机参数测试工具\cam_exp_stage1.py"      # 3) 阶段1：5 WB × 5 曝光 × 5 帧 = 125
& $py "I:\相机参数测试工具\cam_exp_analyze_s1.py"  # 4) 阶段1 分析 + 提名
& $py "I:\相机参数测试工具\cam_exp_stage2.py"      # 5) 阶段2：ISP 单变量
& $py "I:\相机参数测试工具\cam_exp_stage3.py"      # 6) 阶段3：Gamma × Saturation 2×2
& $py "I:\相机参数测试工具\cam_exp_stage4.py"      # 7) 阶段4：20帧复拍 + Bootstrap + 锁定10帧
& $py "I:\相机参数测试工具\cam_exp_extra_csv.py"   # 8) 补齐规范表
& $py "I:\相机参数测试工具\cam_exp_report.py"      # 9) 报告 + 图
```

本次实际执行顺序与上面一致，另在阶段 1 分析前做了一次**数据清理**（见 §7.2）。

---

## 3. 关键算法（这是评估方法对错的重点）

### 3.1 颜色空间与色差（硬约束）

- LAB 一律用 `skimage.color.rgb2lab`（sRGB/D65），**不得与 OpenCV LAB 混用**。
- 色差用 `skimage.color.deltaE_ciede2000`（ΔE00）。
- 每颗豆取**核心掩膜** `core_XX.png` 内像素的 LAB **中位数**（核心掩膜 = 完整豆体掩膜向内腐蚀 ≈ 等效直径 10%）。
- 背景（皮带）LAB 取「画面减去所有豆子矩形（pad=40）」区域的像素中位数。

关键代码 `cam_exp_lib.py`：

```python
def bgr_to_lab(bgr_pixels):
    a = np.asarray(bgr_pixels, dtype=np.float32) / 255.0
    if a.ndim == 1: a = a.reshape(1, 3)
    rgb = a[:, ::-1] if a.ndim == 2 else a[:, :, ::-1]
    return rgb2lab(rgb)

def dE(lab1, lab2):
    return float(deltaE_ciede2000(np.asarray(lab1, float),
                                  np.asarray(lab2, float)))

def robust_sigma(x):
    x = np.asarray(x, dtype=float)
    med = np.median(x)
    mad = np.median(np.abs(x - med))
    return float(1.4826 * mad)     # MAD → 正态分布 sigma 的无偏估计
```

### 3.2 主指标 Q_min（`cam_exp_core.py`）

对同一参数组的多次重复帧：

```
每一对豆 (i,j)：
    ΔE00 序列 = [每帧该对的色差]
    median = 中位数
    sigma  = 1.4826 × MAD(ΔE00 序列)
    Q_ij   = median / (sigma + 1e-6)

Q_min = min(Q_23, Q_24, Q_34)     # 三颗相近豆的三对；排名只看 Q_min
min_pair_id  = Q 最小的那对（最难分的豆对）
```

含义：**豆间色差 ÷ 帧间波动**。越大表示「颜色差得开、同时每帧测得很稳」。
它不是分类准确率的概率估计。

```python
def group_stats(meas_frames, close=None, pairs=None):
    close = close or [2, 3, 4]
    pairs = pairs or [(2,3), (3,4), (2,4)]
    per_pair = {}
    for (i, j) in pairs:
        ds = []
        for mf in meas_frames:
            a, b = mf.get(i), mf.get(j)
            if a and b:
                ds.append(dE([a["L"], a["a"], a["b"]],
                             [b["L"], b["a"], b["b"]]))
        arr = np.asarray(ds, float)
        med = float(np.median(arr))
        sig = robust_sigma(arr)
        q = med / (sig + 1e-6)
        per_pair["%d-%d" % (i, j)] = dict(median_deltaE00=med,
                                          sigma_deltaE00=sig, Q=q)
    qs = {k: v["Q"] for k, v in per_pair.items() if v}
    min_pair = min(qs, key=lambda k: qs[k])
    return dict(Q_min=qs[min_pair], min_pair_id=min_pair, pairs=per_pair, ...)
```

### 3.3 灰板（皮带）残差漂移模型（阶段 1 分析）

换灯光/曝光时不能用原始背景 ΔL 判漂移（那是预期变化）。做法：

1. `L_expected(WB, exposure) = L_E3(WB) × ratio(exposure)`
   `ratio` 来自 A 组各曝光档实测 L 相对 E3 的比值（曝光响应与 WB 无关）。
2. 同一 WB 下 a、b 随 L 的变化用二次拟合；`a_expected = polyval(coef, L_obs)`。
3. `res_L = |L_obs − L_expected|`，`res_ab = hypot(a_obs−a_exp, b_obs−b_exp)`。
4. 阈值：`res_L > 1.0` 或 `res_ab > 1.5` 才标记漂移（告警/淘汰依据）。
5. 饱和组（sat255 > 1%）或暗部组（dark02 > 5%）直接淘汰。

### 3.4 安全写入（相机参数）

`cam_exp_lib.Cam.set_value()`：
- 白名单（WL_DOUBLE / WL_INT / WL_ENUM / WL_BOOL）之外的节点不写；
- 写前查能力（存在/可读/可写/范围）；节点不存在或只读 → `status="not_supported"`，
  记账后跳过，不中断整批；
- 写后回读校验：相对误差 ≤0.5% 或 ≤1 个步长，不一致重试 3 次；
- 开流时强制关 `ExposureAuto / GainAuto / BalanceWhiteAuto`。

### 3.5 掩膜固定

5 组 WB 用**同一套** `masks/core_*.png`：只在预实验里检测一次豆、冻结掩膜，
后续所有阶段按掩膜取色，不因某组 WB 改变了分割就换 ROI。

---

## 4. 各阶段设计与实际执行

### 4.1 预实验（`cam_exp_pre.py`）

- 节点清单 → `camera_nodes.csv` / `parameter_ranges.csv` / `original_settings.json`
- 基准帧 + 4 颗豆完整/核心掩膜 + 背景掩膜 + overlay
- 曝光档 E1~E5 = 当前曝光 × 0.25/0.5/1/2/4
- Gamma 方向验证（0.8/1.0/1.2，各 5 帧背景）
- Saturation × ColorMatrix 独立性检查
- 稳定等待时间（背景 L 连续 3 次变化 <0.2）

### 4.2 曝光重定（`cam_exp_rebase.py`）

预实验发现 E4(5600)/E5(11200) 背景 L=100 饱和 → 按 README §4 降基准到 1200：
E1~E5 = 300/600/1200/2400/4800。重定后各档豆子 sat255 全为 0。

### 4.3 阶段 1（`cam_exp_stage1.py`）

5 WB（A~E）× 5 曝光（E1~E5）× 5 帧 = 125 张 PNG，随机顺序（seed=20261220），
每组切换后等 3.0 s、丢弃 1 张预热帧。WB 五组：

| 组 | R | B |
|---|---|---|
| A | 1.843 | 1.4045 |
| B | 1.900 | 1.300 |
| C | 1.850 | 1.450 |
| D | 1.700 | 1.170 |
| E | 1.800 | 1.350 |

结果：第 1 名 S1_C_E5（Q_min=346.87），第 2 名 S1_D_E5（209.73），
差距 39.5% > 10% → 阶段 2 只取第 1 名基础配置（R=1.85/B=1.45/曝光 4800）。

### 4.4 阶段 2（`cam_exp_stage2.py`）

基础 = 阶段 1 第 1 名。ISP 单变量扫描：

| 参数 | 低 | 高 |
|---|---|---|
| Gamma | 0.8 | 1.2 |
| Contrast | （节点不存在） | |
| Saturation | 45 | 55 |
| BlackLevel | 39 | 41（只读） |
| Brightness | 49 | 51 |
| ColorMatrix | True | False |

9 组有效 × 5 帧 = 45 张；Contrast/BlackLevel 共 4 组 not_supported。
有效项：CM_on Q=354.03（+193.9%）、Sat_high Q=199.10（+65.3%）、
Gamma_low Q=48.57（**变差** −59.7%）。

### 4.5 阶段 3（`cam_exp_stage3.py`）

Gamma × Saturation 2×2，每组 10 帧 = 40 张（独立拍摄，不复用阶段 2 帧）：

| 组 | Gamma | Sat | Q_min |
|---|---|---|---|
| S3_01 | 0.6 | 45 | 121.47（最好） |
| S3_11 | 0.8 | 45 | 84.97 |
| S3_10 | 0.8 | 50 | 84.27 |
| S3_00 | 0.6 | 50 | 49.77 |

组合（0.8+45）不如单参数，按规则选更简单的单参数方案。

### 4.6 阶段 4（`cam_exp_stage4.py`）

3 个候选各 20 帧 + 锁定配置 10 帧验证，帧级 Bootstrap 2000 次求 95% CI：

| 候选 | 配置 | Q_min | 95% CI |
|---|---|---|---|
| C1 | Gamma 0.8 + Sat 50 | 81.77 | [52.28, 170.42] |
| C2 | Gamma 0.6 + Sat 45 | 76.92 | [43.98, 152.42] |
| C0 | 原始（Gamma0.6+Sat50） | 30.76 | [13.52, 82.64] |
| S4_VERIFY | 锁定配置 10 帧 | 55.89 | [38.03, 369.33] |

选 C1。锁定 10 帧的 ΔE00 序列（2-3 豆对）：
`[1.3507, 1.3245, 1.3277, 1.3755, 1.3812, 1.3422, 1.3532, 1.3276, 1.3602, 1.3446]`

### 4.7 报告与补表

- `cam_exp_extra_csv.py`：`bean_statistics.csv`（168 行）/ `repeatability.csv`（42）/
  `clipping.csv`（42）/ `drift_log.csv`（42）
- `cam_exp_report.py`：`final_report.md` + 4 张图（LAB_distribution /
  DeltaE_comparison / Q_ranking / Q_CI）

---

## 5. 数据落地

### 5.1 帧图（全部 PNG 无损，不存 JPEG）

```
01_WB_Exposure/frames/          125 张
02_ISP_Parameters/frames/        45 张
03_Combination/frames/           40 张
04_Final_Verification/candidates/C1/  20 张
04_Final_Verification/verify_10frames/ 10 张
```

### 5.2 共享 CSV（追加模式，各阶段共用）

`csv/frame_metadata.csv`（每帧回读参数 + 背景 LAB + 裁切比例）、
`frame_measurements.csv`（每帧每豆 L/a/b、RGB、P99.9、饱和/暗部比例）、
`pairwise_deltaE.csv`（每帧每对 ΔE00/ΔL/Δab）。

**注意**：`cam_exp_store.Store` 是追加模式（`_load_existing()` 读旧 CSV 续帧号），
重跑实验前必须清理这三张表，否则新旧数据混在一起（本次踩过坑，见 §7.2）。

### 5.3 关键结果文件

- `I:\咖啡豆相机参数优化_20261221\report\final_report.md`
- `I:\咖啡豆相机参数优化_20261221\report\best_settings.json`（已对齐主程序格式）
- `I:\咖啡豆相机参数优化_20261221\04_Final_Verification\stage4_detail.json`
- `I:\咖啡豆相机参数优化_20261221\01_WB_Exposure\nominated.json`

---

## 6. 最终结论与参数

**锁定配置**：R=1.85 / G=1.0 / B=1.45、Exposure=4800（Raw 48000）、
Gamma=0.8、Saturation=50、Brightness=50、ColorMatrix 开、AWB/AE/AG 全 Off。

**效果**：Q_min=55.89（95% CI [38.03, 369.33]），最小豆对 2-3，
median ΔE00=1.348，相对原始配置 C0（Q=30.76）改善 +81.7%。

**改善来源**：Gamma 0.6→0.8（提亮暗部、压缩高光，拉开三颗相近豆的色度差）。
注意这与 README 记录的「上次旧背景 Gamma↓ 最好」相反 —— 换白色皮带后结论反转。

**输出格式对齐**：`best_settings.json` 现在是主程序 `gige_cfg` 的
`gige-settings` 格式（`format/saved/camera/note/name/params`），
主程序 1.2 页【1.2-J4 导入上面这个文件】可直接导入；同时保留 `settings/Q_min/
candidates` 等键供工具脚本读。

---

## 7. 踩过的坑与处置（供分析时判断数据可信度）

### 7.1 豆子检测：2 颗 vs 4 颗

第一次体检只检测到 2 颗豆（下方两颗挨太近被合并成 `not_bean` 大块，d≈551px）。
用户把豆子分开后重跑，4 颗正常。图：`00_camera_info/check_now.png`。

### 7.2 数据污染：CSV 追加导致 Q_min 全塌到 ≈1

第一次阶段 1 分析显示 **250 帧**（应为 125）、Q_min 全部≈1.0。
根因：CSV 是追加模式，混进了当天 09 时的旧实验数据（旧灯光/旧背景），
与本次 23 时数据同 group_id 叠加，方差被撑大。
处置：备份 `csv_backup_before_rerun/`，按 timestamp 过滤只保留本次 125 帧后重跑分析，
结果恢复正常（第 1 名 Q=346.87）。

### 7.3 曝光过曝

预实验 E4/E5 背景 L=100 饱和 → 跑 `cam_exp_rebase.py` 降基准到 1200。

### 7.4 报告中原始曝光值

`final_report.md` 模板里写「原始配置 Exposure=3400」是旧模板沿用，
本次实测原始是 **2800**（见 `original_settings.json`）。这不影响锁定参数本身。

### 7.5 `compare_default.md` 是旧背景实验的产物（重要，别混用）

`report/compare_default.md` 时间戳 **2026-12-21 11:36**，
`final_report.md` 时间戳 **2026-12-22 09:55**（本次白色皮带重跑报告）。
两者的数据集、豆子摆位、背景都不同，结论数值**直接冲突**：
- `compare_default.md`：默认 Q=57.52 → 最佳 Q=117.92（+105%），最小豆对 3-4
- `final_report.md`（阶段4）：C0 Q=30.76 → C1 Q=81.77（+166%），最小豆对 2-3

`compare_default.md` 里的「默认曝光 3400」也和本次原始 2800 对不上。
**本次结论以 `final_report.md` / `stage4_detail.json` / `final_verification.csv` 为准，
`compare_default.md` 和 `compare_default_vs_best.png` 是过期文件，不能拿来佐证。**
（工具 `cam_exp_compare_default.py` 里 DEFAULT 仍写死 3400，本次没重跑它。）

---

## 8b. 数据可信度的额外风险点（补充给 GPT 重点看）

### 8b.1 豆子身份编号可能在两次实验间漂移

`cam_exp_core.CLOSE = [2, 3, 4]`、`OUTLIER = 1` 是**硬编码**的。
豆号来自 `detect_beans()` 里的 `beans.sort(key=lambda b: (b["cy"] // 120, b["cx"]))`，
即**按画面位置排序，不是按豆子身份**。本次用户把豆子重新摆过（从 2 颗粘连
改成 4 颗分开），`B02/B03/B04` 是否还是上次那三颗相近豆，没有身份校验。
`compare_default.md` 说最小豆对 3-4、`final_report.md` 说 2-3 —— 这可能不是
统计差异，而是**编号换了**。GPT 请重点评估这一点。

### 8b.2 主程序判档用的 LAB 口径和实验工具不同

实验工具：`skimage.color.rgb2lab`（sRGB/D65，见 `cam_exp_lib.bgr_to_lab`）。
主程序 `grade_model.py:56,77` 用 `cv2.COLOR_BGR2LAB`（OpenCV 口径）。
`grade_model.py` 的注释明确记录：两者在亮部能差 **4~12 个 L\***（sRGB gamma 解码差异）。
所以本实验基于 skimage 优化的结论，**迁移到主程序判档时不一定等价**。
这是本次文档最需要 GPT 注意的方法学断层。

### 8b.3 豆体检测阈值依赖主程序，且本次触发过一次失败

`detect_beans()` 直接调主程序 `roi_grade.detect()`（work_scale=0.5），
其中 `MIN_D_MM=4.5`、`MAX_D_MM=16.0`、`COLOR_THR_LO=4.5`，
豆子被判 `not_bean` 就会被排除。本次第一次体检就因两颗豆粘连被判 not_bean
（d≈551px，超过上限）。说明**掩膜质量对摆位敏感**，不是完全自动稳健。

### 8b.4 `cam_exp_rebase.py` 里硬编码的旧灯光参数

`BASE_EXP=1200`、WB=(1.843,1.4045)、`sat_scan={"4800":0.0002,...}` 全是旧灯光
场景写死的。本次重定虽然跑通了，但**它把 WB 设成了旧的 1.843/1.4045**，
与本次初始 1.748/1.446 不同。不过后续阶段 1 会按 5 组 WB 重新设置，
阶段 4 基础配置也取自阶段 1 提名，所以对最终锁定参数影响有限。

### 8b.5 曝光响应比 / a-b 二次拟合的样本量与外推

- 曝光响应比只用 A 组 5 个曝光点（E1~E5），且 E5=4800 时背景 L=100（饱和），
  该点参与拟合会压低比值上限。
- 每个 WB 的 a/b 二次拟合只有 5 个点（5 个曝光档），2 阶多项式 3 个自由度，
  残差自由度为 2，容易过拟合。
- 灰板残差阈值 `res_L>1.0 / res_ab>1.5` 是经验值，无统计依据。

### 8b.6 阶段 1/2 头部 Q 与阶段 4 冠军 Q 的巨大落差

S1_C_E5 Q=346.87（5 帧） vs C1 Q=81.77（20 帧）。README 自己说
「Q_min 在 5 帧时忽大忽小（同一配置 411 vs 58.8）」。
5 帧 MAD 的稳健性极差（可能 MAD=0 导致 Q 爆炸），所以**阶段 1/2 的排名
只用于提名，不能当结论**；这一点文档已在正文说明，但 GPT 仍需判断
提名阶段用 Q_min 是否引入了选择偏差（winner's curse）。

### 8b.7 缺少的东西（如果 GPT 要判断结论是否严谨，这些没有）

1. **每帧原始 CSV 的逐行数据** —— 文档只给了汇总数值，没有给
   `frame_measurements.csv` / `pairwise_deltaE.csv` 的样本行。
2. **掩膜 PNG** —— `masks/core_01..04.png` / `overlay.png` 未附，
   GPT 无法判断掩膜是否覆盖了豆子主体、有没有切到阴影。
3. **原始帧图** —— `check_now.png` 等 PNG 未附（只有文字描述）。
4. **跨天/跨次重复** —— 所有 125+45+40+80 帧都是同一天连续拍的，
   没有跨天重复，无法评估光照漂移、相机温漂。
5. **下游判档验证** —— 没有用锁定参数跑一次真实判档准确率对比
   （Q_min 是代理指标，不是最终业务指标）。
6. **主程序的画幅差异** —— 实验用全幅 2592×1944，主程序生产用内部裁幅
   884×772；PPM（像素/毫米）和豆子在画面里的像素尺寸完全不同，
   实验结论迁移到生产环境的有效性未验证。

---

## 8. 关键代码索引（文件路径 + 行号）

| 文件 | 内容 |
|---|---|
| `I:\相机参数测试工具\cam_exp_lib.py` | `Cam`（开流/参数读写/回读校验）、`bgr_to_lab`/`dE`/`robust_sigma`、`find_board_roi`、`detect_beans`、`measure_frame`、`imwrite_u`（PNG 安全写） |
| `I:\相机参数测试工具\cam_exp_core.py:39` | `group_stats()` —— Q_min / sigma / min_pair 定义 |
| `I:\相机参数测试工具\cam_exp_core.py:128` | `load_pre()` / `exposure_expected_L()` |
| `I:\相机参数测试工具\cam_exp_store.py:35` | `Store` —— 三张 CSV 追加写入、帧号续号 |
| `I:\相机参数测试工具\cam_exp_analyze_s1.py:44` | 灰板残差模型、曝光响应比、二次拟合、淘汰规则 |
| `I:\相机参数测试工具\cam_exp_analyze_s1.py:191` | 提名规则（前 3，前 2 差 <10% 则取前 2） |
| `I:\相机参数测试工具\cam_exp_stage1.py:23` | 5 组 WB、随机顺序、每帧落盘 |
| `I:\相机参数测试工具\cam_exp_stage2.py:44` | ISP 单变量扫描表 |
| `I:\相机参数测试工具\cam_exp_stage3.py:27` | Gamma × Saturation 2×2 |
| `I:\相机参数测试工具\cam_exp_stage4.py:39` | Bootstrap CI；`:200` 起 best_settings 生成（已对齐主程序格式） |
| `I:\相机参数测试工具\cam_exp_apply.py` | 把 best_settings 写相机（支持 params/settings/平铺三种） |
| `I:\相机参数测试工具\cam_exp_restore.py` | 恢复原始配置 |
| `C:\Users\55\Documents\Codex\2026-11-29\du\拍照录入最大倍数畸变1125\gige_cfg.py:411` | 主程序 `read_all_settings()` |
| `…\gige_cfg.py:488` | 主程序 `save_settings_file()` —— 目标 JSON 格式 |
| `…\gige_cfg.py:594` | 主程序 `load_settings_file()` —— 兼容三种写法 |
| `…\gige_cfg.py:631` | 主程序 `apply_settings()` —— 写回相机的顺序与跳过逻辑 |

---

## 9. 希望 GPT 分析的问题

1. **方法学**：Q_min = median/(1.4826×MAD) 这个指标在 5 帧（阶段 1/2）和 20 帧
   （阶段 4）下是否可靠？阶段 1 头部 Q=346 vs 阶段 4 冠军 Q=81 的巨大落差
   除了数据污染清理外，是否还有统计上的原因？
2. **结论可信度**：锁定配置 10 帧 CI 上限 369（很宽），C1 与 C2 的 CI 大幅重叠
   （[52,170] vs [44,152]），能否说 C1 显著优于 C2？如果不能，应该增加多少帧？
3. **设计缺陷**：背景（白色皮带）当「灰板」用，且 mask = 画面减豆子矩形，
   有没有系统性偏差（比如皮带纹理/阴影/光照梯度）？
4. **参数选择**：Gamma 0.8 的改善是否可能来自「背景变亮后 a/b 通道压缩」而非
   真正拉开豆间色差？阶段 2 里 Gamma_low 反而变差、阶段 3 组合也不如单参数，
   这个矛盾怎么解释？
5. **下一步**：在不能换豆/换灯光的前提下，怎样用最少额外实验提高结论置信度
   （增加复拍帧数？换更稳健的指标？引入跨天重复？）
6. **LAB 口径断层**：实验用 skimage rgb2lab、主程序判档用 cv2.COLOR_BGR2LAB
   （亮部差 4~12 L*），这个优化结论迁移到主程序后还成立吗？要不要用 OpenCV
   口径重跑一遍分析？
7. **豆号漂移**：`CLOSE=[2,3,4]` 按画面位置排序而非豆子身份，换摆位后编号可能
   变了。阶段 4 的「最小豆对 2-3」和旧报告的「3-4」哪个才是真正难分的那两颗？
8. **选择偏差**：阶段 1/2 用 5 帧 Q_min 提名（头部 Q=346），阶段 4 用 20 帧
   验证（Q=81），提名阶段是否存在 winner's curse？贝叶斯/交叉验证角度怎么改？

---

## 9b. 配套数据样本文件

同目录的 `实验数据样本_给GPT分析.md` 提供了：
- 三张共享 CSV 的表头 + 真实样本行
- 阶段 4 的 10 帧完整 ΔE00 序列
- 阶段 1~4 各阶段完整排名表
- 原始 vs 最佳的逐参数对照
- 主程序裁幅参数

**判断统计方法对错请一定要看那份文件**——本文只有汇总数字，样本文件才有
可核对的原始行。若需要更细的逐帧数据，可直接读：
`I:\咖啡豆相机参数优化_20261221\csv\frame_measurements.csv` /
`pairwise_deltaE.csv` / `04_Final_Verification\stage4_detail.json`。

---

## 10. 附：原始数据文件速查

- 体检图：`00_camera_info/check_now.png`
- 预实验：`00_camera_info/pre_experiment/pre_experiment.json`
- 原始配置：`00_camera_info/original_settings.json`（实验前 27 项）
- 阶段 1 提名：`01_WB_Exposure/nominated.json`
- 阶段 4 明细：`04_Final_Verification/stage4_detail.json`（含 10 帧 ΔE00 序列）
- 最终报告：`report/final_report.md`
- 最佳配置：`report/best_settings.json`
- 工具 README：`I:\相机参数测试工具\README.md`
