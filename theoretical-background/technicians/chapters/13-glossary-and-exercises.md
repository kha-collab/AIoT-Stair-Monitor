# 13. Glossary, equations and exercises
# 13. 術語、公式及練習

[Contents / 目錄](../) · [Previous / 上一章](12-validation-and-ethics.md) · [References / 文獻](references.md)

## 13.1 Bilingual glossary / 雙語詞彙表

| Term / 術語 | Meaning in this project / 專案意義 |
|---|---|
| AIoT 人工智慧物聯網 | Physical sensing, connectivity and local inference / 實體感測、通訊及本機推論 |
| Edge computing 邊緣運算 | Processing near the source rather than a remote server / 近資料源運算 |
| Measurand 待測量 | Physical quantity intended to be measured / 欲量測物理量 |
| Transducer 換能器 | Converts physical input to a measurable electrical signal / 物理量轉可量電訊號 |
| Calibration 校準 | Relate observation to reference under known conditions / 已知條件比對參考 |
| Accuracy 準確度 | Closeness to appropriate reference / 接近參考 |
| Precision 精密度 | Repeat measurement spread / 重複量測分散 |
| Resolution 解析度 | Instrument or numeric smallest increment / 最小可表示間隔 |
| Bias 偏差 | Mean signed error / 平均帶號誤差 |
| Repeatability 重複性 | Same-condition consistency / 相同條件一致 |
| Reproducibility 再現性 | Consistency across changed conditions / 改變條件之再現 |
| COM 質心 | Mass-weighted center of body / 人體質量加權中心 |
| CoP 壓力中心 | Location of resultant contact pressure / 合接觸壓力位置 |
| Torque 力矩 | Rotational effect of force / 力之旋轉作用 |
| Stance 支撐期 | Weight-bearing contact phase / 承重接觸期 |
| Swing 擺盪期 | Foot movement toward next contact / 移足至下接觸 |
| Eccentric 離心 | Active muscle lengthening under load / 肌肉主動受力延長 |
| IMU 慣性量測單元 | Acceleration and angular-rate sensors / 加速度及角速率感測器 |
| MEMS 微機電系統 | Miniaturized mechanical/electrical structures / 微型機械電子結構 |
| Norm 向量大小 | Euclidean length independent of axis rotation / 正交軸旋轉不改長度 |
| SD 標準差 | Dispersion of magnitudes / 向量大小離散 |
| P95 第95百分位 | Upper-tail quantile / 上尾分位 |
| LDR 光敏電阻 | Light-dependent resistance / 隨光線變動電阻 |
| ADC 類比數位轉換器 | Quantizes input voltage / 量化輸入電壓 |
| Lux 照度 | Luminous flux incident per area / 單位面積入射光通量 |
| Luminance 輝度 | Directional light per projected area / 指定方向光度 |
| PPG 光體積描記 | Optical pulsation related to local blood volume / 血容量相關光脈波 |
| ECG 心電圖 | Cardiac electrical activity / 心臟電活動 |
| SpO₂ 脈搏血氧飽和度 | Calibrated optical saturation estimate; absent here / 校準光學血氧估計，本專案無 |
| Perfusion 灌流 | Blood flow to tissue / 組織血流 |
| AC/DC 搏動及基線 | Time-varying and slowly varying optical components / 變動及較慢光成分 |
| SNR 訊雜比 | Signal relative to noise power/amplitude (define convention) / 訊號相對雜訊 |
| Sampling 取樣 | Measurements at discrete times / 離散時間量測 |
| Aliasing 混疊 | Different continuous frequencies map to same sampled frequency / 不同連續頻映到同一離散頻 |
| Hann window 漢寧窗 | Taper reducing spectral sidelobes / 減低頻譜旁瓣的加權 |
| Goertzel | Recurrence for targeted spectral power / 特定頻率功率遞迴 |
| FIFO 先進先出 | Retrieve oldest buffered item first / 先取最舊緩衝項 |
| Ring buffer 環形緩衝 | Fixed-size storage overwriting oldest / 固定長度覆蓋最舊 |
| UART 非同步序列介面 | Character transfers with baud/framing / 鮑率及字元框架 |
| I²C 兩線匯流排 | Addressed serial peripheral communication / 尋址序列週邊通訊 |
| USB CDC | USB communication device class / USB 通訊裝置類別 |
| GATT 通用屬性配置 | BLE services and characteristics / BLE 服務及特徵 |
| Latency 延遲 | Time from event to observation/action / 事件至觀測或動作時間 |
| Jitter 抖動 | Timing variation / 時序變異 |
| Backpressure 背壓 | Producer exceeds consumption capacity / 生產超過消費能力 |
| SQLite | Embedded relational database / 嵌入式關聯資料庫 |
| Schema 資料模式 | Field definitions, types, relations / 欄位、型態、關係 |
| Ground truth 參考標記 | Independently established target / 獨立確認目標 |
| Label leakage 標籤洩漏 | Outcome information enters predictors or test informs fitting / 結果或測試資訊流入訓練 |
| Logit 對數勝算 | log(p/(1−p)) |
| HGB 直方圖梯度提升 | Sequential tree model with binned split search / 分箱候選分割的序列樹 |
| AUROC ROC 曲線下面積 | Ranking discrimination, not accuracy / 排序辨識，非準確率 |
| Calibration (model) 機率校準 | Agreement of predicted and observed fractions / 預測及觀察比例一致 |
| PPV 陽性預測值 | Fraction of flagged cases actually label-positive / 被標記中陽性比例 |
| NPV 陰性預測值 | Fraction of non-flagged cases label-negative / 未標記中陰性比例 |
| ECE 預期校準誤差 | Weighted bin-level calibration difference / 分箱加權校準差 |
| Bootstrap 自助重抽樣 | Resampling data units to estimate distribution / 重抽樣估統計量分布 |
| Abstention 拒絕估計 | Withholding output when conditions fail / 品質不符時暫停輸出 |
| External validation 外部確效 | Evaluation in independent target data / 獨立目標資料評估 |
| Prospective 前瞻性 | Predictors precede followed outcomes / 先預測變數後追結果 |
| Retrospective 回顧性 | Analysis of already observed history / 分析已發生歷史 |
| Clinical utility 臨床效益 | Better meaningful outcomes relative to practice / 相較現行做法改善有意義結果 |

## 13.2 Equation sheet / 公式表

| Domain / 領域 | Equation / 公式 | Units and caution / 單位與注意 |
|---|---|---|
| Mechanics | ΔU = mgΔh | J; external gravitational term only |
| Rotational power | P = τ·ω | W; cannot derive joint moment from tablet alone |
| IMU norm | m = √(x²+y²+z²) | m/s² or rad/s, never mix |
| Dispersion | σ = √(Σ(m−μ)²/n) | Same as input; population SD |
| ADC step | q = V_ref/2^N | V; not voltage accuracy |
| Divider | Vout = Vin·R_bottom/(R_top+R_bottom) | V; assumed topology |
| Illuminance ideal | E = I cosθ/r² | lx; point source assumption |
| Absorption ideal | I=I₀ exp(−μL) | µ reciprocal length, L length |
| Pulse frequency | BPM = 60f | f in Hz |
| Sampling | f_s = (N−1)/(t_last−t_first) | Time in seconds; endpoint convention |
| RMS | √(Σy²/N) | Counts after optical filter |
| HGB score | p = sigmoid(base+Σleaf) | Dimensionless history score |
| MAE | Σ|ŷ−y|/n | Same unit as reference |
| Sensitivity | TP/(TP+FN) | Label-positive denominator |
| Specificity | TN/(TN+FP) | Label-negative denominator |
| Brier | Σ(p−y)²/n | Probability error score |

## 13.3 Exercises with worked answers / 練習與解答

1. **Motion:** A stationary tablet reads approximately (0,0,9.81) and then (9.81,0,0). What can magnitude distinguish?  
   **Answer:** Both are 9.81 m/s², so norm alone cannot encode orientation; a gravity-vector direction can carry orientation information under quasistatic assumptions.  
   **運動：** 兩姿態大小相同 9.81，無法單靠大小區分方向，準靜態可用重力向量方向。

2. **Electrical:** Ideal 10-bit ADC at V_ref=3.3 V: code step? Why isn't this lux?  
   **Answer:** 3.3/1024≈3.223 mV; photometric calibration, circuit and spectral geometry are missing.  
   **電路：** 約 3.223 mV，缺光度校準、電路及光譜幾何，非照度。

3. **Timing:** 800 optical readings first-to-last span 7.990 s, fs? What fraction shared after a 100-sample stride?  
   **Answer:** 799/7.990=100 Hz. 700/800=87.5%; neighboring estimates cannot be treated as independent.  
   **時序：** 100 Hz、87.5% 重疊，不是獨立觀測。

4. **Pulse:** Red peak 101 BPM, IR 95 BPM, both otherwise valid. What should the published estimator do?  
   **Answer:** Difference 6>4 BPM; abstain, not average to 98.  
   **脈搏：** 相差 6>4 應拒絕估計，不平均 98。

5. **Survey:** Of 9,346 marked positive records, 3,744 were label-positive. PPV? Is it chance of a future stair fall?  
   **Answer:** 40.06%; it is a conditional fraction of positive past-year histories in the test data, not future risk.  
   **問卷：** 40.06%，為測試資料預測陽性中自述跌倒史比例，非未來樓梯機率。

6. **Calibration:** A group has average score 0.25 but observed history fraction 0.35. Difference?  
   **Answer:** 0.10 or ten percentage points underprediction for that group. Need group size and uncertainty.  
   **校準：** 低估 10 百分點，仍需群大小及不確定度。

7. **Software:** One CSV line missing a field arrives over USB; should it be padded with zero?  
   **Answer:** No; reject/quarantine the invalid record and account for the gap. Zero may be a meaningful physical/count value.  
   **軟體：** 不可補零，隔離錯列並記缺口，零本身可能有意義。

8. **Research design:** Randomly splitting neighboring 8-second windows into train and test results in near-perfect accuracy. Why suspect leakage?  
   **Answer:** Adjacent windows share 87.5% input and often participant/site context; split whole independent groups.  
   **研究：** 相鄰視窗共享 87.5% 輸入及個案場域特徵，應依完整獨立群切分。

9. **Clinical reasoning:** White paper produces large optical counts, and an older adult has high survey score. Can either establish low oxygen or imminent fall?  
   **Answer:** No. Reflectance is nonspecific, SpO₂ unvalidated, survey target retrospective.  
   **臨床：** 不能；反射非特異，血氧未驗證，問卷回顧性。

10. **Design extension:** Suppose the torch turns on but illuminates the LDR, which reports bright. What fault arises in a naive threshold controller?  
    **Answer:** Repeated on/off oscillation is possible. Independent illumination observation, hysteresis, dwell time and failure-safe behavior need design and validation.  
    **擴充：** 可能反覆開關，需獨立照明觀測、遲滯、維持時間及故障安全設計與驗證。

**Further reading / 延伸閱讀:** [Bibliography / 文獻總表](references.md).
