# 实验数据样本（配合《实验方法与代码_给GPT分析.md》使用）

> 这份文件把「文本描述」变成「可核对的原始行」。GPT 要判断统计方法对错，
> 必须看到真实数据长什么样，不能只看汇总数字。

---

## 1. 三张共享 CSV 的表头 + 真实样本行

### 1.1 `csv/frame_metadata.csv`（每帧一行）

表头（41 列）：
```
frame_id,stage,group_id,parameter_set_id,wb_id,exposure_id,gamma,contrast,
saturation,blacklevel,brightness,color_matrix_enable,timestamp,exposure_actual,
gain_actual,red_actual,green_actual,blue_actual,temperature,readback_ok,
node_status,saturation_r_ratio,saturation_g_ratio,saturation_b_ratio,
near_sat_ratio,dark_ratio,gray_L,gray_a,gray_b,gray_L_expected,gray_res_L,
gray_res_ab,photo,wb_code,wb_R,wb_G,wb_B,exposure_tag,exposure_target,
exposure_factor,group_status
```

本次（23 时）真实行：
```
F0001,01_WB_Exposure,S1_B_E2,S1_B_E2,B,E2,0.6,,50,40,50,True,2026-12-21 23:00:02,600.0,1.0,1.9,1.0,1.3,61.4,True,ok,0,0,0,0,0,26.44,-0.43,4.98,,,,...,B,1.9,1.0,1.3,E2,600.0,0.5,ok
F0425,01_WB_Exposure,S1_D_E5,S1_D_E5,D,E5,0.6,,50,40,50,True,2026-12-21 23:06:13,4800.0,1.0,1.7,1.0,1.17,59.6,True,ok,0,0,0,0,0,99.78,-1.55,4.30,,,,...,D,1.7,1.0,1.17,E5,4800.0,4.0,ok
```

### 1.2 `csv/frame_measurements.csv`（每帧每豆一行）

真实样本（来自阶段 4 验证帧，示意字段）：
```
frame_id,bean_id,stage,group_id,R,G,B,L,a,b,L_mean,a_mean,b_mean,p999,
sat255,near250,dark02,sat255_b,sat255_g,sat255_r,roi_pixels
F0xxx,2,04_Final_Verification,S4_VERIFY,103,71,48,57.46,35.54,44.72,...
F0xxx,3,04_Final_Verification,S4_VERIFY,100,70,50,52.73,22.11,35.56,...
```

### 1.3 `csv/pairwise_deltaE.csv`（每帧每豆对一行）

```
frame_id,stage,group_id,pair_id,deltaE00,deltaL,deltaab
F0xxx,04_Final_Verification,S4_VERIFY,2-3,1.3507,...
```

---

## 2. 阶段 4 的 10 帧验证数据（完整 ΔE00 序列）

来源 `04_Final_Verification/stage4_detail.json`，豆对 2-3：

```
1.3507, 1.3245, 1.3277, 1.3755, 1.3812,
1.3422, 1.3532, 1.3276, 1.3602, 1.3446
```

中位数 = 1.3477，MAD = 0.0241/1.4826，Q = 1.3477/(0.0241+1e-6) = 55.887。
Bootstrap 2000 次 95% CI = [38.03, 369.33]（上限极宽，因为 MAD 很小、
resample 时偶尔出现 MAD≈0 导致 Q 爆炸）。

三对豆的完整统计（阶段 4 验证 10 帧）：
```
2-3: median ΔE=1.3477  sigma=0.0241  Q=55.887
3-4: median ΔE=12.8276 sigma=0.0146  Q=878.445
2-4: median ΔE≈?（见 stage4_detail.json）
```

---

## 3. 阶段 1 排名前 12（完整行，来自 parameter_ranking_s1_detail.csv）

```
group_id,wb,exp,Q_min,min_pair_id,min_deltaE00,repeat_sigma,gray_L,res_L,res_ab,rank
S1_C_E5,C,E5,346.872,2-3,1.470,0.003,...,0.35,0.69,1
S1_D_E5,D,E5,209.733,2-3,1.470,0.007,...,1.66,4.58,2
S1_E_E4,E,E4,203.182,2-3,0.907,0.004,...,0.06,4.44,3
S1_A_E4,A,E4,100.26,2-3,0.911,0.002,...,0.00,2.75,4
S1_D_E3,D,E3,100.01,2-3,0.624,0.004,...,0.00,5.83,5
S1_C_E4,C,E4,95.45,2-3,0.939,0.010,...,0.04,1.67,6
S1_B_E5,B,E5,85.64,2-3,1.484,0.013,...,1.30,2.67,7
S1_E_E2,E,E2,75.81,2-3,0.503,0.007,...,0.02,1.99,8
S1_E_E5,E,E5,74.71,2-3,1.458,0.017,...,0.23,1.88,9
S1_A_E5,A,E5,73.93,2-3,1.467,0.004,...,0.00,1.15,10
S1_E_E1,E,E1,70.24,2-3,0.505,0.007,...,0.01,1.96,11
S1_D_E4,D,E4,63.02,2-3,0.864,0.008,...,0.01,10.40,12
```

注意：第 1 名 Q=346 但 sigma=0.003（MAD 极小），第 2/3 名 res_ab=4.58/4.44
（超过漂移阈值 1.5，只告警没淘汰）。GPT 请判断：这种头部组合是否可信。

---

## 4. 阶段 2 排名（全部 9 组）

```
S2_CM_on             Q=354.03  (+193.9%)
S2_Saturation_high   Q=199.10  (+65.3%)
S2_CM_off            Q=126.02  (+4.6%)
S2_BASE              Q=120.45  (基准)
S2_Saturation_low    Q=93.70   (-22.2%)
S2_Brightness_high   Q=92.69   (-23.0%)
S2_Gamma_high(1.2)   Q=62.16   (-48.4%)
S2_Brightness_low    Q=58.54   (-51.4%)
S2_Gamma_low(0.8)    Q=48.57   (-59.7%)   ← 与阶段4 结论相反！
not_supported: Contrast（节点不存在）、BlackLevel（只读，值40）
```

**关键矛盾**：阶段 2 里 Gamma 0.8 让 Q 从 120 掉到 48.57（−59.7%），
但阶段 4 最终选的就是 Gamma 0.8。请 GPT 重点分析：是阶段 2 的 5 帧
MAD 不可靠，还是阶段 4 的候选设计有问题（C1 和 C2 都没到阶段 2 的
饱和参数 Sat_high=55）。

---

## 5. 阶段 3 排名（全部 4 组）

```
S3_01 (Gamma0.6+Sat45) Q=121.47
S3_11 (Gamma0.8+Sat45) Q=84.97
S3_10 (Gamma0.8+Sat50) Q=84.27
S3_00 (Gamma0.6+Sat50) Q=49.77
```

---

## 6. 阶段 4 候选（各 20 帧 + Bootstrap）

```
C1 (Gamma0.8+Sat50) Q=81.77  CI=[52.28,170.42]  minDE=1.3314 sigma=0.0163
C2 (Gamma0.6+Sat45) Q=76.92  CI=[43.98,152.42]  minDE=1.4711 sigma=0.0112
C0 (Gamma0.6+Sat50) Q=30.76  CI=[13.52,82.64]   minDE=1.4751 sigma=0.0297
S4_VERIFY (锁定10帧) Q=55.89 CI=[38.03,369.33]  minDE=1.3477 sigma=0.0241
```

---

## 7. 原始配置 vs 最佳（来自 original_settings.json / best_settings.json）

```
                        原始              最佳
ExposureTime            2800.0            4800.0
ExposureTimeRaw         28000             48000
BalanceRatioRed         1.7480069398880005 1.85
BalanceRatioGreen       1.0               1.0
BalanceRatioBlue        1.4455986022949219 1.45
Gamma                   0.6000000238418579 0.8
Saturation              50                50
Brightness              50                50
ColorTransformationEnable True            True
BalanceWhiteAuto/ExposureAuto/GainAuto  Off/Off/Off（不变）
Width/Height            2592/1944         2592/1944（不变，全幅）
OffsetX/OffsetY         0/0               0/0
PixelFormat             BayerRG8          BayerRG8
TriggerMode/Source      Off/Software      Off/Software
```

---

## 8. 主程序生产时的画幅（与实验不同）

程序保存的设置 `gige_settings/曝光长58000_20261221_211927.json`：
```
Width=884, Height=772, OffsetX=816, OffsetY=602, ExposureTimeRaw=58000
```
即相机内部裁幅只拍中间一块，像素密度和实验的全幅完全不同。
GPT 请评估：实验用全幅优化出的 Gamma/WB，迁移到裁幅后是否仍有效
（裁幅不改变像素密度 PPM，但豆子在画面里的像素尺寸/位置变了）。
