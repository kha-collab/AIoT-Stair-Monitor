# 10. Machine learning, survey epidemiology and edge inference
# 10. 機器學習、問卷流行病學與邊緣推論

[Contents / 目錄](../) · [Previous / 上一章](09-android-and-iot.md) · [Next / 下一章](11-biostatistics.md)

**Objectives / 目標:** Define target and cohort, encode the 18 features, understand logistic regression, tree ensembles, HGB training and Java inference. 定義標籤與群體、編碼 18 特徵、理解邏輯斯迴歸、樹集成、HGB 訓練及 Java 推論。

## 10.1 Dataset and estimand / 資料集與欲估量

BRFSS is a telephone-based survey of health behaviors and conditions. The 2020 combined dataset includes landline and cellular responses from participating jurisdictions. CDC provides the annual data, questionnaire, codebook, calculated variables and weighting documentation; these are essential for interpretation. Its sampling and nonresponse adjustments support population estimates using the survey design. The project used an unweighted modeled sample aged 65+ with known fall response: 129,260 rows, 37,364 positive histories (28.91% in this selected sample). This fraction is not a national prevalence estimate, a Taiwan estimate or a future risk.

BRFSS 為健康行為與狀況電話調查，2020 合併資料含參與行政區市話及手機回答。CDC 提供年度資料、問卷、代碼簿、計算變數與權重文件，為解讀基礎。抽樣及未回答調整可依調查設計估計人口量。專案使用未加權的 65+ 有效跌倒回答樣本：129,260 筆，其中 37,364 陽性史（選定樣本 28.91%），不是全國盛行率、台灣值或未來風險。

Target Y=1 is a reported positive fall count in the previous 12 months; Y=0 is no falls according to the survey's labeled none code. Codes such as don't know, refusal and special values must be decoded from the 2020 codebook, not interpreted as literal counts. FALL12MN determines the response and FALLINJ4 reflects fall-related injury; both are excluded as predictors to prevent direct target leakage. The current inputs may reflect consequences of prior falls as well as correlates; temporal ordering is not established. Self-report recall and selection bias are important.

Y=1 為過去 12 個月自述有跌倒次數，Y=0 為問卷無跌倒編碼。不知道、拒答及特殊值須依 2020 代碼簿解碼，非字面次數。FALL12MN 決定標籤，FALLINJ4 反映傷害，兩者皆排除防直接標籤洩漏。現行輸入可能是過去跌倒後果或相關因素，時間先後未知；回憶與選擇偏差重要。

The statistical task estimates P(Y_reported_history=1 | X_questionnaire) for the selected survey distribution, not P(fall on next trip | sensors). No IMU, PPG, LDR, diary count or stair geometry enters this 18-feature model. Distinguish model inference from causal inference; confounders and reverse causation can produce associations without causal effects.

任務估計選定問卷分布中 P(自述過去跌倒=1 | 問卷 X)，不是 P(下次跌倒 | 感測器)。IMU、PPG、LDR、日誌數或樓梯幾何皆未輸入 18 特徵模型。模型推論與因果推論不同，混雜及逆因果可形成無因果作用的關聯。

## 10.2 Feature dictionary and encoding / 特徵字典與編碼

The 16 UI questions expand to the following ordered 18 numerical features in [convert.py](../../../android/convert.py), [Model JSON](../../../android/Stair_HGB_Model.json) and [MainActivity.java](../../../android/MainActivity.java). This describes the **app's** encoding, not a universal clinical scale or complete CDC raw-to-trained-data mapping. UI requires all questions; training missing-value routes are retained in the serialized trees. A reproducible cohort pipeline should preserve exact codebook version, original columns, exclusion logic, missing-value mapping and category order.

16 個介面問題擴為以下有序 18 數值特徵。此為**程式編碼**非通用量表，也非完整 CDC 原始訓練前處理映射。介面需全填，序列化樹保留訓練的缺值路由。完整重現群體須存代碼簿版本、原欄位、排除規則、缺值映射及類別次序。

| Index (0-based) / 索引 | Model feature | UI encoding / 介面編碼 |
|---:|---|---|
| 0 | Age / 年齡 | 65–120 integer; cap at 80 internally |
| 1 | Female / 女性 | Male=0, female=1 (survey/app binary categories) |
| 2 | BMI / 身體質量指數 | Numeric kg/m²; UI bounds 12.20–93.86, rounded two decimals |
| 3 | Visual_impairment / 視覺障礙 | 0 no, 1 yes |
| 4 | Hearing_impairment / 聽覺障礙 | 0/1 |
| 5 | Cognitive_difficulty / 認知困難 | 0/1 |
| 6 | Walking_difficulty / 行走或爬梯困難 | 0/1 |
| 7 | Dressing_difficulty / 穿衣或沐浴困難 | 0/1 |
| 8 | Independent_errand_difficulty / 獨自辦事困難 | 0/1 |
| 9 | Arthritis_history / 關節炎等病史 | 0/1 |
| 10 | Depression_history / 憂鬱症病史 | 0/1 |
| 11 | Stroke_history / 中風病史 | 0/1 |
| 12 | Diabetes / 糖尿病 | Diagnosed diabetes=1, otherwise 0 |
| 13 | Prediabetes / 糖尿病前期 | Prediabetes=1, otherwise 0; no/pregnancy-only both 0 |
| 14 | Renting_home / 租屋 | Rent=1, otherwise 0 |
| 15 | Other_housing / 其他住宅 | Other=1, otherwise 0; own both 0 |
| 16 | Poor_physical_health_days / 身體不佳天數 | Days integer 0–30 |
| 17 | Poor_mental_health_days / 心理不佳天數 | Days integer 0–30 |

BMI = mass (kg)/height² (m²); it is a population-derived descriptor, not direct body composition or an individual diagnosis. The age cap and numeric bounds are software encoding rules, not medical thresholds. Categorical dummy coding uses two mutually exclusive flags with a baseline category, avoiding arbitrary ordinal distance. Never encode unavailable answers as zero without the training specification. In the JSON-to-Java path, IEEE NaN follows each split's recorded missing-left flag. The UI does not directly permit missing fields, creating an important distinction from model capability.

BMI 為公斤體重除公尺身高平方，非直接身體組成或個人診斷。年齡上限及數值範圍是程式編碼規則，非醫學界值。類別虛擬編碼用互斥旗標加基準類別，避免任意順序距離。缺值不得未經訓練規格轉零；JSON 至 Java 路徑 IEEE NaN 依分割 missing-left 路由，介面不直接允許缺欄，與模型能力不同。

## 10.3 Training, validation and test / 訓練、驗證及測試

Supervised classification learns a mapping x→y from labeled examples. Training fits parameters; validation compares models, hyperparameters and decision thresholds; final test evaluates the frozen procedure. Sizes in this study are 90,482 / 19,389 / 19,389 (70/15/15%). Transformations that learn information (imputation, scaling, feature selection, tuning) must be fitted on training only; validation may select model/cutoff; test should not direct repeated tuning. If the test influences changes, a new independent test is necessary. The reported split is unweighted and same-survey; not independently collected prospectively.

監督式分類從標記資料學 x→y。訓練配參數，驗證比較模型、超參數與門檻，最後測試評估固定流程。本研究大小 90,482 / 19,389 / 19,389（70/15/15%）。學習前處理只從訓練擬合，驗證選模型門檻，測試不可用來反覆調整；若影響改版需新獨立測試。現有切分未加權且同年度問卷，非獨立前瞻收案。

## 10.4 Candidate models / 候選模型

Logistic regression models log odds as β₀+Σβⱼxⱼ, with p=1/(1+e^(−s)). A 0.5 threshold corresponds to s=0, but other thresholds may be appropriate for chosen goals. Binary cross-entropy for outcome y is L=−[y log p+(1−y)log(1−p)]. Fit weights to minimize aggregate loss, typically with regularization. A coefficient represents conditional log-odds association given the encoding and other predictors, not a causal effect.

邏輯斯迴歸將對數勝算建為線性式，映射 sigmoid 機率。0.5 對應 s=0，也可依目標選其他門檻。交叉熵懲罰錯且自信預測；以最小化總損失通常加正則擬合。係數代表依編碼及其他特徵條件下對數勝算關聯，非因果效果。

A decision tree asks threshold questions to split groups into leaves; criteria can optimize impurity (e.g., Gini 1−Σp_k²) or a loss reduction. Deep trees may overfit small or noisy subsets. Random forests use many randomized trees (typically bootstrap examples and feature subsetting) to reduce variance. Extremely randomized trees add stronger split randomness. Gradient boosting trains trees sequentially to improve an additive score; each new tree targets current error/gradient. Histogram gradient boosting (HGB) bins continuous features for efficient candidate splits and can learn missing-value directions.

決策樹用門檻問題分割成葉節點；準則可改善不純度或損失。深樹可能過擬合小或噪音群。隨機森林以多棵隨機樹（常有 bootstrap 與特徵抽樣）降低變異，極端隨機樹增分割隨機性。梯度提升依序訓練樹改善加性分數，每棵針對現有錯誤／梯度；HGB 將連續特徵分箱加速候選分割，可學缺值方向。

A simplified second-order boosting derivation: at current logit sᵢ, pᵢ=sigmoid(sᵢ), gradient gᵢ=pᵢ−yᵢ and Hessian hᵢ=pᵢ(1−pᵢ). For a leaf with constant update w, approximate local objective Σ(gᵢw+0.5 hᵢw²)+0.5λw²; derivative zero gives w*=−Σgᵢ/(Σhᵢ+λ). Shrink updates with learning rate and constrain leaf counts/depth/minimum leaf examples, use early stopping or regularization to reduce overfit. This explains generic HGB mechanics; the exact training hyperparameter search is not fully documented by the public inference export.

二階提升簡化：現有 logit 轉 p，梯度 g=p−y，Hessian h=p(1−p)。葉常數更新 w 的二階近似加 L2 正則後求導為零，得 w*=−Σg/(Σh+λ)。配學習率縮減更新及葉數、深度、最小葉樣本限制、早停或正則控制過擬合。為通用 HGB 原理，公開推論匯出未完整記載訓練超參數搜尋。

## 10.5 Export and exact inference / 匯出及確切運算

Model selection by validation AUROC: HGB 0.69317, RF 0.69187, Extra Trees 0.68976, logistic 0.68432. Differences are small, not proof of statistical superiority. Test performance is in the next chapter. The exported model is 121 trees, 18 inputs. Python converter serializes base logit, cutoff, tree count, node arrays, thresholds and child indexes (big-endian matching Java DataInputStream); leaves carry score contribution, not a vote. Java walks from root until leaf, sends NaN according to recorded missing-left, otherwise goes left if v≤threshold. Sum leaf values with base then sigmoid. Do not average the tree outputs or apply sigmoid to every tree.

驗證 AUROC：HGB 0.69317、RF 0.69187、Extra Trees 0.68976、logistic 0.68432，差小不代表顯著優越。匯出 121 樹、18 輸入。Python 序列化基準 logit、門檻、樹數、節點陣列、閾值與子索引（大端序符合 Java）；葉為分數貢獻非投票。Java 從根至葉，NaN 用缺值路由，其他 v≤門檻向左。基準加全部葉再 sigmoid，不可平均或逐棵轉 sigmoid。

```text
s = base_logit
for tree in model:
    node = root
    while not leaf:
        node = left if (missing ? missing_left : x[k] <= threshold) else right
    s += leaf_value
p = 1 / (1 + exp(-s))
```

Worked hypothetical logit: s = −0.4 gives p ≈ 0.4013; this is not a real exported prediction. The real fictional profile used for parity gave 40.32% in Python, Java and tablet. At threshold 0.25547 this score is above cutoff, but it is a synthetic example and no prediction about someone's future. The converter embeds 32 parity checks and produces a 2,000-case check binary; Java verification checks absolute differences <10⁻¹² and label-threshold agreement under its test cases. This proves numerical consistency for tested cases, not correct training, external calibration or clinical value.

假設 logit −0.4，p 約 0.4013；非實際模型輸出。實際虛構測試在 Python、Java、平板為 40.32%，高於 0.25547 門檻但屬虛構且非未來預測。轉換器內嵌 32 一致性樣本並建 2,000 檢查案例；Java 對案例核對絕對差 <10⁻¹² 及門檻類別一致。僅證明測試案例數值一致，非正確訓練、外部校準或臨床價值。

**Review / 複習:** Why would including FALL12MN in X inflate retrospective accuracy? What changes if current walking difficulty developed after a fall? 為何輸入跌倒標籤會虛增準確率？若行走困難發生在跌倒之後有何影響？

**Reading / 閱讀:** [CDC BRFSS 2020 documentation](https://www.cdc.gov/brfss/annual_data/annual_2020.html), [2020 questionnaire](https://beta.cdc.gov/brfss/questionnaires/pdf-ques/2020-BRFSS-Questionnaire-508.pdf), [scikit-learn gradient boosting](https://scikit-learn.org/stable/modules/ensemble.html), [TRIPOD+AI](https://doi.org/10.1136/bmj-2023-078378).
