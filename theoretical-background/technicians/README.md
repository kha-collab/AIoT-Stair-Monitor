# Measurement and validation in Stair Pulse
# 智慧樓梯助手的量測與驗證

[Overview / 總覽](../) · [Public guide / 一般讀者篇](../general-population/)

## Full interdisciplinary textbook / 完整跨領域技術教科書

Each chapter introduces theory, derives relevant equations, connects them to the actual implementation, distinguishes clinical counterparts, and gives references or review questions. The sections below retain the numerical project summary.  
各章介紹理論、推導相關公式，連結實際實作、區分臨床對應，並提供文獻或複習問題。後段保留專案數值摘要。

1. [Systems engineering and metrology / 系統工程與計量](chapters/01-systems-and-measurement.md)
2. [Anatomy and stair biomechanics / 解剖與樓梯生物力學](chapters/02-biomechanics.md)
3. [Clinical falls and rehabilitation / 臨床跌倒與復健](chapters/03-clinical-falls.md)
4. [Inertial sensor physics and motion features / 慣性感測與特徵](chapters/04-inertial-sensing.md)
5. [Electronic circuits, ADC and photometry / 電路、ADC 與光度](chapters/05-electrical-and-light.md)
6. [Cardiovascular physiology, PPG, SpO₂ / 循環生理、PPG 與血氧](chapters/06-cardiovascular-optics.md)
7. [DSP, filtering and spectral algorithms / 數位訊號、濾波及頻譜](chapters/07-digital-signal-processing.md)
8. [Embedded systems and communications / 嵌入式及通訊](chapters/08-firmware-and-communication.md)
9. [Android, AIoT, databases, security and human factors / Android、物聯網、資料庫、資安及人因](chapters/09-android-and-iot.md)
10. [Epidemiology, encoding and machine learning / 流行病學、編碼及機器學習](chapters/10-machine-learning.md)
11. [Biostatistics and validation metrics / 生物統計及確效指標](chapters/11-biostatistics.md)
12. [Research design, quality and ethics / 研究設計、品質及倫理](chapters/12-validation-and-ethics.md)
13. [Glossary, formulas and solved exercises / 術語、公式與解答](chapters/13-glossary-and-exercises.md)

[Reference shelf / 參考文獻](chapters/references.md) · [General reader lessons / 一般讀者入門課](../general-population/)

## Original project evidence summary / 原專案證據摘要

The Android prototype runs three analyses with different units of observation. Keep the identifiers and denominators separate throughout analysis. The repository reports no linked prospective stair-fall outcome study.  
Android 原型執行三種分析，各有不同的觀察單位。分析時應分別管理識別碼與分母。儲存庫尚未報告連結樓梯行程與未來跌倒事件的前瞻研究。

```mermaid
flowchart TD
 A["Tablet IMU 平板慣性感測器"] --> B["Walk features 行程特徵"]
 B --> C["Direction 方向"]
 A --> D{"Motion gate 動作檢查"}
 E["UNO red + IR 紅光與紅外光"] --> D
 D -->|Pass 通過| F["Spectral checks 頻譜檢查"]
 D -->|Fail 未通過| G["Clear buffer 清空緩衝區"]
 F --> H["BPM or withheld 顯示或暫停"]
 I["Survey 問卷"] --> J["18 encoded inputs 編碼特徵"]
 J --> K["121 trees 決策樹"]
 K --> L["History score 跌倒史分數"]
```

## 1. Stair biomechanics and feature construction · 樓梯生物力學與特徵建構

Ascent requires net positive work to raise the centre of mass. Descent requires controlled energy absorption. Inclination alters joint demands [1]. Tablet motion is a proxy affected by placement, pace and bag swing [2]. A device cannot infer individual joint moments from these four features alone.  
上樓需做正淨功以抬高質心，下樓需控制能量吸收。坡度會改變關節負荷 [1]。平板動作是間接量測，會受到位置、步速與背包晃動影響 [2]。僅靠這四項特徵無法推算個別關節力矩。

For each time point compute m = √(x² + y² + z²) separately for acceleration and angular velocity. A rotation of the coordinate axes preserves this magnitude. Repositioning the bag can change the actual motion. The acceleration magnitude retains gravity unless preprocessing removes it.  
每一時間點分別計算加速度與角速度的向量大小 m = √(x² + y² + z²)。旋轉座標軸仍保留向量大小。改變背包位置則可能改變實際運動。若前處理未移除重力，加速度大小仍包含重力。

[Model.java](../../android/Model.java) computes population SD with divisor n and interpolates P95 at zero-based rank 0.95(n−1). The direction rule standardizes four features and compares their weighted sum plus intercept with zero. SD captures overall dispersion and P95 emphasizes the upper tail. For a port, compare all four intermediate values before checking the sign.  
[模型程式](../../android/Model.java) 以 n 為分母計算母體標準差，並在由零起算的 0.95(n−1) 位置內插第 95 百分位數。方向規則將四項特徵標準化，再比較加權總和加截距是否大於零。標準差描述整體離散程度，P95 反映高值區。移植時應先核對四項中間值，再核對正負號。

![Cross-staircase results / 跨樓梯測試結果](../../figures/stairs.png)

**Figure 1.** Train on staircase A and test on B, then reverse. Acceleration and fusion each achieved 12/12, gyro 9/12. The tie provides no observed gain for fusion on these walks. Two staircases give limited coverage of environmental variability. A new evaluation should hold out participants and sites, keeping all windows from each walk together.  
**圖一。** 以樓梯 A 訓練、B 測試，再交換。加速度與融合各答對 12/12，角速度為 9/12。這批行程未觀察到融合帶來額外提升。兩座樓梯涵蓋的環境差異有限。後續評估宜保留獨立受試者及場域作測試，同一行程的所有視窗應放在同一組。

## 2. Bench controls and optics · 桌面對照與光學

![Bench response / 桌面測試](../../figures/bench.png)

**Figure 2.** The trailing 21-reading light median met the low-light criterion for 14.42 of 60.71 s (23.8%). This is time under a sensor threshold. Torch state can feed back into the measurement. Log requested and observed torch state independently and compare fixed lighting with torch off and on.  
**圖二。** 最近 21 筆光線讀值的中位數在 60.71 秒中有 14.42 秒符合低光條件（23.8%）。這是符合感測門檻的時間。手電筒可反過來影響量測。應分開記錄開燈請求與實際燈況，並在固定環境光下比較開關燈的差異。

[Pulse.java](../../android/Pulse.java) clears its buffer on motion, contact failure or sequence gaps. It estimates sampling frequency from 799 elapsed intervals in 800 samples. The acceptance range is strictly 95 < fs < 105 Hz. At 100 Hz, each estimate uses about 8 s of data and advances 100 samples, giving 87.5% overlap.  
[脈搏程式](../../android/Pulse.java) 遇到動作干擾、接觸失敗或序號中斷時會清空緩衝區。程式用 800 筆樣本中的 799 個間隔估算取樣率，要求 95 < fs < 105 Hz。在 100 Hz 下，每次估計使用約 8 秒資料，每次前進 100 筆，重疊率為 87.5%。

The filtered channel vectors need normalized inner product ≥ 0.75 and valid spectral peaks within 4 bpm of one another. Common motion can affect both channels [3]. Agreement between channels is an internal quality check.  
濾波後兩通道向量的正規化內積須達 0.75，且有效頻譜峰值相差最多每分鐘 4 次。共同的動作干擾可影響兩通道 [3]。通道一致性屬於內部品質檢查。

**Replay and agreement.** Java reproduced 4,703 exported rows. The seated run yielded 32/34 accepted windows. To measure physiological error, pair estimates with a synchronized independent reference, report rejected time as well as accepted-window error, and account for within-person dependence when estimating limits of agreement [5]. The prototype provides no validated SpO₂ estimate.  
**回放與一致性。** Java 回放重現了 4,703 筆匯出結果。坐姿測試有 32/34 個視窗通過。若要量測生理誤差，應配對同步的獨立參考值，同時報告被排除時間與通過視窗的誤差，估計一致性界限時需考慮個人內重複量測的相依性 [5]。原型未提供經驗證的血氧飽和度估計。

## 3. Survey classification · 問卷分類

[CDC BRFSS 2020](https://www.cdc.gov/brfss/annual_data/annual_2020.html) supplied 129,260 eligible responses aged 65+, including 37,364 positive histories. The project excluded FALL12MN and FALLINJ4 from predictors. The unweighted training, validation and test sizes were 90,482, 19,389 and 19,389. Generalization to future outcomes would require a defined index date, follow-up horizon and prospectively ascertained events [4,6].  
[美國 CDC 2020 年 BRFSS](https://www.cdc.gov/brfss/annual_data/annual_2020.html) 提供 129,260 筆符合條件的 65 歲以上回答，其中 37,364 筆自述曾跌倒。特徵排除 FALL12MN 與 FALLINJ4。未加權的訓練、驗證與測試集分別有 90,482、19,389、19,389 筆。若要推論未來結果，需界定起始日、追蹤期間，並前瞻性確認事件 [4,6]。

![Survey validation and test matrix / 問卷驗證與測試混淆矩陣](../../figures/model.png)

**Figure 3.** Validation selected histogram gradient boosting and a cutoff of 0.25547 using Youden J = sensitivity + specificity − 1. Java sums the intercept and tree leaf contributions, then applies the logistic function. The cutoff reflects the validation criterion. Practical use requires explicit costs for missed cases and false flags.  
**圖三。** 驗證集依 Youden 指數 J = 敏感度 + 特異度 − 1 選定門檻 0.25547，模型採直方圖梯度提升法。Java 加總截距與各樹葉節點的貢獻，再套用邏輯斯函數。門檻反映驗證準則，實務應用仍需明定漏判與誤判的代價。

| Test metric 測試指標 | Calculation 計算 | Result 結果 |
|---|---:|---:|
| Sensitivity 敏感度 | 3744 / 5604 | 66.81% |
| Specificity 特異度 | 8183 / 13785 | 59.36% |
| Positive predictive value 陽性預測值 | 3744 / 9346 | 40.06% |
| Negative predictive value 陰性預測值 | 8183 / 10043 | 81.48% |

![Calibration and permutation / 校準與置換](../../figures/calibration.png)

**Figure 4.** Test AUROC was 0.6845 (95% bootstrap interval 0.6762–0.6926). AUROC assesses ranking. Calibration compares predicted scores with observed fractions. The largest average AUROC drop after shuffling walking difficulty shows model reliance in this dataset. Causal effects require a different study design.  
**圖四。** 測試 AUROC 為 0.6845（95% 自助法區間 0.6762–0.6926）。AUROC 衡量排序能力，校準則比較預測分數與實際比例。打亂行走困難欄位後，AUROC 平均下降最多，顯示模型在此資料集中依賴該特徵。因果效應需另行設計研究。

## 4. Recommended research metadata · 建議研究後設資料

Proposed fields for a replication dataset. Confirm the actual export schema before importing.  
以下為重現研究建議欄位，匯入前應核對實際匯出格式。

| Unit 單位 | Fields 欄位 | Purpose 用途 |
|---|---|---|
| Walk 行程 | participant_id, trial_id, stair_id, placement, direction_ref, steps_ref | Group splits and independent labels<br>分組切分與獨立標記 |
| IMU sample 慣性感測樣本 | monotonic_ns, sensor_type, x, y, z, unit | Distinguish m/s² from rad/s and check timing<br>區分加速度與角速度單位並核對時序 |
| UNO sample 微控制器樣本 | sequence, device_us, host_rx_ns, ir, red, ldr, torch_state | Detect gaps and clock drift<br>辨識缺號與時鐘漂移 |
| Pulse window 脈搏視窗 | start_us, end_us, state, bpm, reference_bpm | Separate rejected windows from valid pairs<br>區分被排除視窗與有效配對 |
| Survey snapshot 問卷快照 | snapshot_id, model_version, encoding_version, score, cutoff | Reconstruct decisions without pooling repeated diary scores<br>重建判定並避免混合重複日誌分數 |

[Aggregate plotting code / 彙總繪圖程式](../../figures.py) · [Build and replay instructions / 建置與回放](../../README.md)

## Research references · 研究文獻

1. Riener, Rabuffetti & Frigo (2002). [Stair ascent and descent at different inclinations](https://doi.org/10.1016/S0966-6362%2801%2900162-X). *Gait & Posture*. DOI `10.1016/S0966-6362(01)00162-X`  
   不同坡度的上下樓梯生物力學。
2. [Fitbit Accuracy Depends on Activity Pace and Placement Location](https://doi.org/10.3233/SHTI200557) (2020). *Studies in Health Technology and Informatics*. DOI `10.3233/SHTI200557`  
   步速與佩戴位置如何影響計步結果。
3. Bent et al. (2020). [Investigating sources of inaccuracy in wearable optical heart rate sensors](https://doi.org/10.1038/s41746-020-0226-6). *npj Digital Medicine*. DOI `10.1038/s41746-020-0226-6`  
   穿戴式光學心率感測器的誤差來源。
4. Montero-Odasso et al. (2022). [World guidelines for falls prevention and management for older adults](https://doi.org/10.1093/ageing/afac205). *Age and Ageing*. DOI `10.1093/ageing/afac205`  
   高齡者跌倒預防、評估與管理的全球指引。
5. Bland & Altman (1986). [Statistical methods for assessing agreement between two methods of clinical measurement](https://doi.org/10.1016/S0140-6736%2886%2990837-8). *The Lancet*. DOI `10.1016/S0140-6736(86)90837-8`  
   兩種量測方法的一致性分析。
6. Collins et al. (2024). [TRIPOD+AI statement](https://doi.org/10.1136/bmj-2023-078378). *BMJ*. DOI `10.1136/bmj-2023-078378`  
   臨床預測模型的透明報告指引。
