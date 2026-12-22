# 11. Biostatistics, performance evaluation and calibration
# 11. 生物統計、模型效能評估與校準

[Contents / 目錄](../) · [Previous / 上一章](10-machine-learning.md) · [Next / 下一章](12-validation-and-ethics.md)

**Objectives / 目標:** Compute key metrics from the reported counts, distinguish discrimination and calibration, explain agreement, uncertainty and generalizability. 由報告計數計算指標，區別辨識與校準，說明一致性、不確定度及泛化。

## 11.1 Units of inference / 推論單位

A participant, site, session, walk, sample, window and questionnaire are different units. Tens of thousands of samples from a single session do not equal tens of thousands of independent people. A random row split would leak adjacent correlated values; a random overlapping-window split is worse because it can share actual samples. Hold out whole people, sessions or staircases/site as the generalization target requires. In a repeated-measures study, use grouped analysis, cluster bootstrap, mixed-effects methods or other suitable dependence-aware inference.

受試者、場域、場次、行程、樣本、視窗與問卷為不同單位。單場萬筆樣本不等於萬名獨立人。隨機分資料列會洩漏相鄰相關值；隨機分重疊視窗甚至共享原樣本。依泛化目標保留完整個案、場次或場域，重複量測採分組分析、叢集 bootstrap、混合模型或相依性方法。

Stair classifier trained on six walks from staircase A, tested six from B, then reversed (not 12 independent participants). Acc+gyro and acc-only each 12/12; gyro 9/12=75%. These data show no observed improvement from the combined over acceleration alone. A naive independent-binomial exact 95% interval for 12/12 would be about 73.5%–100%, illustrating wide uncertainty even under strong independence assumptions; it is not a valid participant-level interval if walks are correlated.

樓梯分類每折以 A 六趟訓練 B 六趟測試再互換，非 12 名獨立個案。合併及加速度皆 12/12，角速度 9/12=75%，並未觀察合併優於加速度。假設獨立二項分布的 12/12 精確 95% 區間約 73.5%–100%，即使強假設仍寬；行程相關時不是有效個人層區間。

## 11.2 Continuous/count error / 連續值與計步誤差

For paired estimate ŷᵢ and reference yᵢ, eᵢ=ŷᵢ−yᵢ; bias = mean(e), MAE = mean(|e|), RMSE = √mean(e²). MAE gives identical weight per absolute unit; RMSE penalizes large errors more. MAPE=100×mean(|e/y|) is undefined when reference zero and can overweight small denominators. Always preserve the unit.

配對估計與參考的差 e，偏差為平均 e，MAE 為絕對差平均，RMSE 為平方差平均開根。MAE 對每絕對單位同權，RMSE 較重罰大誤差；MAPE 若參考零無定義且可能過重加權小分母。應保留單位。

| Separate step pilot / 另四趟 | Reference / 實際 | Detected / 偵測 | Error / 誤差 |
|---|---:|---:|---:|
| A ascent | 11 | 12 | +1 |
| A descent | 11 | 11 | 0 |
| B ascent | 13 | 14 | +1 |
| B descent | 13 | 15 | +2 |

Bias=(1+0+1+2)/4=+1.00 step; MAE=1.00 step; RMSE=√(6/4)=1.225 steps; MAPE=100×(1/11+0/11+1/13+2/13)/4≈8.04% (rounding from the displayed counts). The [legacy page](../../../legacy.md) reports MAPE 8.39%, inconsistent with its own printed equation/counts; recomputation yields about 8.04%. Keep the discrepancy visible and use the recomputed value for these four displayed pairs pending audit of original records. No step-count correction is applied to source data here.

由表直接計算偏差 +1.00、MAE 1.00、RMSE 1.225 步，MAPE 約 8.04%。[早期頁](../../../legacy.md) 寫 8.39%，與其表及公式不一致；此四對值重算約 8.04%。待原始紀錄核對前保留差異，以表中數值重算；不修改原始資料。

Bland–Altman methodology plots paired difference versus pair mean (ŷ+y)/2, estimates mean difference and commonly limits of agreement bias ±1.96 SD(e) under suitable distributional/independence assumptions. Limits describe expected differences, not the confidence interval of the mean. Repeated paired windows per participant require a repeated-measures agreement adaptation. Correlation measures association; two devices may correlate highly yet have a systematic 10 BPM offset. For pulse validation, report percentage of usable time, coverage, error among paired usable estimates and failure rate; report whole-cohort and strata, not only accepted clean windows.

Bland–Altman 以配對平均為橫軸、差為縱軸，在適當分布獨立假設下估平均偏差與一致性界限偏差 ±1.96 差標準差。界限描述預期差值，非平均信賴區間。每人多重視窗需重複量測調整。相關表示關聯，兩儀器高度相關仍可能固定差 10 BPM。脈搏應報可用時間、覆蓋率、可配對誤差及失敗率、整群及分層，不只乾淨視窗。

## 11.3 Confusion matrix and threshold / 混淆矩陣與門檻

A positive target here is *reported past-year fall history*. The prediction is score ≥0.25547 for the validation-selected operating point. Test 19,389 rows:

| Reported history / 自述 | Predicted no / 判無 | Predicted yes / 判有 | Total / 合計 |
|---|---:|---:|---:|
| No / 無 | TN 8,183 | FP 5,602 | 13,785 |
| Yes / 有 | FN 1,860 | TP 3,744 | 5,604 |
| Total / 合計 | 10,043 | 9,346 | 19,389 |

| Metric / 指標 | Formula | Test / 測試 |
|---|---|---:|
| Sensitivity / 敏感度 (recall) | TP/(TP+FN) | 66.81% |
| Specificity / 特異度 | TN/(TN+FP) | 59.36% |
| False negative rate / 漏判率 | FN/(FN+TP) | 33.19% |
| False positive rate / 誤判率 | FP/(FP+TN) | 40.64% |
| PPV / 陽性預測值 (precision) | TP/(TP+FP) | 40.06% |
| NPV / 陰性預測值 | TN/(TN+FN) | 81.48% |
| Accuracy / 準確率 | (TP+TN)/N | 61.51% |
| Balanced accuracy / 平衡準確率 | (sensitivity+specificity)/2 | 63.09% |
| F1 | 2TP/(2TP+FP+FN) | 50.09% |
| Youden J / Youden 指數 | sensitivity+specificity−1 | 0.2617 |

Reported-history frequency in test =5604/19389≈28.90%. An always-no classifier would yield 71.10% accuracy but zero sensitivity. Accuracy alone is therefore a poor summary of this chosen sensitivity/specificity tradeoff. Youden J was optimized on validation, not test; test J describes the resulting operating point. J weights the two conditional error rates equally, not health consequences, costs or prevalence. Raising cutoff generally reduces sensitivity and increases specificity; lowering cutoff generally does the opposite.

測試自述陽性比例約 28.90%。全判無準確率 71.10% 卻敏感度零，因此單準確率不適合摘要此取捨。Youden J 在驗證最佳化，測試 J 描述結果；J 等權兩條件錯誤率，不代表臨床代價、傷害或盛行。提高門檻通常降低敏感度增特異度，降低則相反。

Bayes relation if sensitivity Se and specificity Sp transport unchanged to a population with prevalence π: PPV = Seπ/[Seπ+(1−Sp)(1−π)], NPV = Sp(1−π)/[Sp(1−π)+(1−Se)π]. Hypothetical π=0.10 with Se=.6681, Sp=.5936 gives PPV≈15.4%, NPV≈94.2%. This is an illustrative calculation only: the condition that metrics transport is untested, and the target is still historical self-report.

假設敏感與特異可不變轉移至盛行率 π 族群，貝氏公式如上。虛構 π=0.10 得 PPV 約 15.4%、NPV 約 94.2%。僅示意算例，轉移假設未驗證，目標仍為自述過去跌倒。

![Survey model and test matrix / 問卷與測試矩陣](../../../figures/model.png)

## 11.4 ROC, AUROC and precision-recall / ROC、AUROC 及精確率－召回率

ROC plots true positive rate against false positive rate over decision thresholds. AUROC is probability that a randomly drawn positive ranks above a randomly drawn negative, counting ties half. 0.5 represents chance ranking under ordinary nondegenerate conditions; 1.0 perfect ranking. It is not the percent of people correctly classified. Test AUROC 0.6845 with 95% participant-bootstrap interval 0.6762–0.6926 (1,000 replicates) describes modest discrimination in the same-survey sample. Repeated resampling estimates sampling variation conditional on data/design, not external validity or clinical efficacy. ROC can appear favorable under imbalance despite many false positives; precision-recall curves show precision versus sensitivity and depend on prevalence (random baseline approximately positive proportion).

ROC 為各門檻真陽性率對假陽性率；AUROC 表隨機正例比負例排序高的機率，平手算半。通常 0.5 為機會排序，1 為完美；非正確分類個案百分比。測試 AUROC 0.6845，1,000 個案 bootstrap 95% 區間 0.6762–0.6926，表示同問卷資料中有限辨識。重抽樣估資料設計條件下抽樣變異，非外部效度或臨床效益。失衡資料 ROC 可能看似佳但仍多誤判，PR 曲線展示精確率對召回率、受盛行率影響（隨機基準約正例比例）。

## 11.5 Calibration and proper scores / 校準與適當評分

Discrimination asks whether higher scores rank positive outcomes higher; calibration asks whether cases with similar predicted probabilities have similar observed fractions. Reliability diagram: sort scores, bin into groups, plot each group's mean predicted probability against observed positive fraction. The perfect reference is y=x. Equal-width versus equal-frequency bins, sparse extremes and uncertainty affect the diagram. Calibration intercept/slope can be obtained by a logistic recalibration of logit predictions on independent data (ideal intercept 0, slope 1).

辨識問高分是否排序高陽性；校準問相近機率者的觀察陽性比例是否相稱。可靠圖將分數排序分群，每群預測平均對觀察比例，理想 y=x。等寬／等頻、尾端稀少及不確定度影響圖。可在獨立資料上對 logit 進行邏輯斯重校準得到截距及斜率（理想 0、1）。

Brier score = (1/N)Σ(pᵢ−yᵢ)², lower better for same target/data. Expected calibration error ECE=Σ(n_b/N)|mean_p_b−mean_y_b|; depends on binning. Reported test Brier 0.18616 and 10-group ECE 0.00998. A predicted group mean 0.43631 with observed 0.46519 differs by 0.02888 (2.888 percentage points). A small average calibration error can hide subgroup or tail errors, and same-survey historical calibration cannot validate future Taiwan outcomes. Any recalibration must use independent appropriately labeled data without peeking at final test.

Brier 為預測機率與二元結果均方差，同資料目標越低越佳。ECE 為各分箱人數加權絕對校準差，依分箱。測試 Brier 0.18616、十分組 ECE 0.00998。某群預測平均 0.43631、觀察 0.46519，差 0.02888（2.888 百分點）。小平均誤差可掩蓋亞群／尾端錯誤，同問卷回顧校準不能驗證未來台灣結果；重校準需獨立適當標籤資料，不可偷看最終測試集。

![Calibration and permutation / 校準與置換](../../../figures/calibration.png)

## 11.6 Permutation importance, causal inference and decision utility / 置換重要性、因果及效用

Permutation importance measures loss of a selected metric when one feature is shuffled while others remain. Ten permutations in this test dataset showed largest mean AUROC drop for walking difficulty (~0.03170), followed by poor physical health days (~0.02374), depression (~0.01319), arthritis (~0.00867) and poor mental health days (~0.00655). Correlated features can substitute for one another or shuffling may create improbable combinations. Importance is model dependence, not a biological effect or an intervention estimate. Model interpretability tools (e.g., feature attributions) are also conditional on assumptions and reference distribution.

置換重要性將單特徵打亂其餘保留，看指標跌幅。此測試十次置換平均 AUROC 下降最大行走困難，後身體不佳天數、憂鬱、關節炎、心理不佳天數。相關特徵可互相替代，打亂可能產生不合理組合。重要性為模型依賴，非生物效應或介入估計；特徵歸因亦依賴假設與參考分布。

Clinical decision analysis must specify what action follows a score, the harms of false flags and missed cases, existing standard care, resource cost and population. Decision-curve analysis can compare net benefit to treat-all/treat-none at meaningful prospective risk thresholds, but would require an appropriate clinical outcome and decision context. The retrospective history threshold is not a clinically selected action threshold. Diary average is neither probability of at least one fall nor cumulative hazard.

臨床決策需明定分數後行動、漏判誤判傷害、標準照護、資源及族群。決策曲線可在有意義前瞻風險門檻比較淨效益與全介入／全不介入，前提適當臨床結果與情境。回顧歷史門檻非臨床行動門檻；日誌平均並非至少一次跌倒機率或累積危險。

**Review / 複習:** Why can accuracy be lower than always-negative yet sensitivity improve? What must be independently collected to calibrate a future-fall model? 為何準確率低於全陰性仍改善敏感度？未來跌倒模型校準需獨立收集什麼？

**Reading / 閱讀:** [Bland & Altman repeated observations](https://pubmed.ncbi.nlm.nih.gov/17613642/), [scikit-learn calibration](https://scikit-learn.org/stable/modules/calibration.html), [permutation importance](https://scikit-learn.org/stable/modules/permutation_importance), [TRIPOD+AI](https://doi.org/10.1136/bmj-2023-078378).
