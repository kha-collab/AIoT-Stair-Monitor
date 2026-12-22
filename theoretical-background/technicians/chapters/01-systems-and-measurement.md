# 1. Systems engineering and the science of measurement
# 1. 系統工程與量測科學

[Contents / 目錄](../) · [Public guide / 一般讀者篇](../../general-population/) · [Next / 下一章](02-biomechanics.md)

**Learning objectives / 學習目標:** Distinguish physical measurands, observations, derived variables, model targets and system actions; design a traceable measurement chain. 區分物理待測量、觀測值、衍生變數、模型目標及系統動作，建立可追溯的量測鏈。

## 1.1 What is AIoT? / 何謂 AIoT？

The Internet of Things (IoT) joins transducers, computation, communications and human interfaces to observe or act on the physical world. Artificial intelligence of things (AIoT) adds computational inference: transforming observed signals or answers into an estimate, label or decision. A cloud server is not required. Here, the tablet is an edge-computing gateway: the UNO acquires external sensors over a wired link, Android acquires its own inertial signals, and local Java code performs signal processing and model inference. The separate diary is a persistence layer.

物聯網（IoT）連結感測器、運算、通訊與人機介面，以觀測或作用於物理世界。人工智慧物聯網（AIoT）加入計算推論，把訊號或問卷轉換成估計、類別或判定，不一定需要雲端伺服器。本專案的平板是邊緣運算閘道：UNO 透過有線通訊取得外部感測資料，Android 取得內建慣性訊號，Java 在本機執行訊號處理及模型推論，日誌則是獨立持久化層。

A useful system design starts not with a sensor name but with a question. What physical property should be measured? What does the instrument actually return? What decision, if any, may follow? The distinction prevents a measurement of motion from becoming a claim about imminent injury.

良好設計從問題而非感測器名稱開始：想量什麼物理量？儀器真正回傳什麼？是否可以據此作何種判定？此區別可防止將動作量測誤解為即將受傷的預測。

```mermaid
flowchart LR
 M["Motion 動作"] --> I["Tablet IMU"]
 L["Incident light 入射光"] --> D["LDR + ADC"]
 H["Peripheral pulsation 末梢脈動"] --> P["Red + IR optical counts"]
 D --> U["UNO USB stream"]
 P --> U
 I --> A["Walk features"]
 I --> G["Motion gate"]
 U --> B["Median light counts"]
 U --> G
 G --> F["Pulse quality + frequency"]
 A --> C["Post-walk direction estimate"]
 F --> R["BPM or no value"]
 Q["Questionnaire 問卷"] --> E["Encoding + HGB"]
 E --> S["Past-year history score"]
 S --> T["Manual diary snapshot"]
 X["Start / chosen direction"] --> V["Speech + torch request"]
```

The arrows are data dependencies, not evidence that one output predicts another. The direction, optical and questionnaire branches have independent targets; the pulse gate uses motion only to suppress contaminated optical estimates. The torch request is a user-initiated action, not a validated feedback controller.

箭頭表示資料依賴，並非輸出之間具有預測證據。方向、光學及問卷分支各有獨立目標；脈搏分支僅利用動作抑制受干擾的光學估計。開燈請求由使用者操作啟動，並非經驗證的回授控制器。

## 1.2 Measurement layers and units / 量測層級與單位

| Layer / 層級 | Example / 例子 | Unit or scale / 單位或尺度 | Do not confuse with / 不可混同 |
|---|---|---|---|
| Physical input 物理輸入 | Device acceleration | m/s² | Limb force 肢體力量 |
| Physical input | Angular velocity | rad/s | Angle 角度 |
| Sensor observation 感測觀測 | LDR ADC count | integer 0–1023, dimensionless | Calibrated lux 校準照度 |
| Sensor observation | Red + IR samples | digital counts | Blood oxygen saturation 血氧 |
| Derived signal 衍生訊號 | SD, P95 | Same as source unit | Direct muscle activity 肌肉活動 |
| Estimate 估計 | Peripheral pulse rate | beats/min | ECG diagnosis 心電圖診斷 |
| Class label 類別 | Ascent / descent | nominal 類別 | Fall event 跌倒事件 |
| Model score 模型分數 | Reported fall history | 0–1 or percent | Prospective individual risk 未來個人風險 |
| Action 動作 | Torch request, TTS | command/status | Successful illumination 實際照明 |

ADC counts are quantized numbers. A calibration function can map counts to a physical unit only under specified conditions and with a traceable reference. A probability is dimensionless; multiplying it by 100 changes representation, not meaning.

ADC 計數是量化整數。校準函式只在指定條件及有可追溯參考儀器時，才可以將計數換成物理單位。機率沒有量綱，乘以 100 僅改變表示方法，不改變意義。

## 1.3 Metrology / 計量學

A simple sensor model is y(t) = S·x(t) + b + ε(t), where S is sensitivity, b is offset and ε is random error. Real sensors add nonlinearity, hysteresis, thermal drift, saturation, quantization and dependence on placement. Accuracy is closeness to a reference; precision is spread under repetition. Repeatability holds conditions fixed, while reproducibility changes operators, devices or sites. Resolution is the smallest displayed or encoded increment, not accuracy. A 1 BPM grid does not establish 1 BPM error.

簡化感測模型為 y(t) = S·x(t) + b + ε(t)，其中 S 為靈敏度，b 為偏移，ε 為隨機誤差。實際感測器還有非線性、遲滯、溫度漂移、飽和、量化及位置效應。準確度描述接近參考值的程度；精密度描述重複量測的分散。重複性固定條件，再現性則改變人員、裝置或場域。解析度是最小顯示或編碼間隔，不代表準確度；1 BPM 搜尋間隔不代表誤差為 1 BPM。

Measurement uncertainty can be estimated with a model of input tolerances, reference uncertainty, variability and systematic effects. For independent small uncertainties, first-order propagation gives u²(y) ≈ Σ(∂y/∂xᵢ)²u²(xᵢ); correlated quantities need covariance terms. If the calibration model is nonlinear or strongly uncertain, simulation or empirical replication may be preferable. Report the method and conditions rather than a fabricated uncertainty number.

量測不確定度來自輸入公差、參考不確定度、變異及系統偏差。獨立小誤差可用一階傳播公式；若變數相關則需加入共變異數。非線性或高不確定度可用模擬或實驗重複估計；應說明方法及條件，而不是捏造數值。

## 1.4 Verification versus validation / 驗證與確效

- **Software verification:** Does code implement its specified algorithm? Python–Java agreement and replay are examples.
- **Analytical validation:** How well does the sensor-derived value agree with an independent reference under specified conditions?
- **Clinical validation:** Does an intended-use output accurately address a clinically meaningful target in the intended population and setting?
- **Clinical utility:** Does use improve care or outcomes compared with current practice, and with what harms or burdens?

- **軟體驗證：** 程式是否依規格運算？Python–Java 一致性及回放是例子。
- **分析確效：** 特定條件下，感測估計與獨立參考值有多一致？
- **臨床確效：** 在目標族群及環境，輸出能否正確解決具臨床意義的問題？
- **臨床效益：** 相較現有做法，使用系統是否改善照護或結果，又有何傷害及負擔？

Example: a program may perfectly replay 97 BPM while an independent ECG says 90 BPM. Replay verifies algorithmic consistency, not physiological accuracy. Even an accurate pulse reading does not prove it predicts a fall. These are separate hypotheses.

例：程式可完全重現 97 BPM，但獨立心電圖可能為 90 BPM。回放驗證運算一致性，並非生理準確度。即使脈搏準確，也不代表能預測跌倒，兩者是不同假設。

## 1.5 Evidence hierarchy in this repository / 儲存庫中的證據層級

| Claim / 主張 | Evidence / 證據 | Scope / 範圍 |
|---|---|---|
| Whole-walk direction | 12 walks / 2 stairs | Exploratory cross-staircase data, not streaming classification |
| Step counting | Four separate walks | Small pilot, not a production live counter |
| Raw-light threshold response | 60.71 s bench | No traceable lux calibration |
| Optical pulse | 34 overlapping windows in one seated recording | No independent pulse or oxygen reference |
| Survey classifier | 19,389 held-out records | Retrospective self-report classification |
| App behavior | Source, local replay/build | Not proven prevention or clinical deployment |

For a scientific report, attach a unit of observation, reference, denominator, evaluation protocol and limitation to every result. The above results must not be multiplied into a composite accuracy.

科學報告每一結果應附觀察單位、參考值、分母、評估流程及限制，不可將上述結果相乘得到綜合準確度。

**Review / 複習:** Why is data replay insufficient to prove clinical performance? What experiment would independently validate the light estimate? 為何資料回放不足以證明臨床表現？如何獨立驗證光線估計？

**Reading / 閱讀:** [TRIPOD+AI](https://doi.org/10.1136/bmj-2023-078378) for transparent reporting; [project evidence](../../../README.md) and [source](../../../android/). See [references](references.md).
