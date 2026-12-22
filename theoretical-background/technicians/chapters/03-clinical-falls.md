# 3. Clinical counterparts: geriatric falls, mobility and rehabilitation
# 3. 臨床對應：高齡跌倒、活動能力與復健

[Contents / 目錄](../) · [Previous / 上一章](02-biomechanics.md) · [Next / 下一章](04-inertial-sensing.md)

**Objectives / 目標:** Distinguish clinical assessment from retrospective model scoring, explain multifactorial mechanisms and map instruments to their actual measurement targets. 區分臨床評估與回顧性模型分數，理解多因子機制及儀器待測目標。

> Educational background, not clinical instructions or a screening recommendation. The prototype is not a medical device validated for diagnosis, treatment, fall prediction, fall prevention or emergency response.
>
> 本章為教學背景，非臨床處置或篩檢建議。原型未經診斷、治療、跌倒預測、預防或緊急應變之醫療器材確效。

## 3.1 Definitions and differential mechanisms / 定義與不同機制

A fall is an unintended event in which a person comes to rest at a lower level; an actual event differs from a near-fall, fear of falling, difficulty walking, an injury, or a history of falls. A person may fall without injury, be injured without a fall, or report difficulty without falling. Specify the case definition and time window before building a model. BRFSS asks about the previous 12 months; it does not identify stair-only falls or exact event timing.

跌倒是非故意到達較低位置的事件，與差點跌倒、害怕跌倒、行走困難、受傷及過去跌倒史不同。可能跌倒未受傷、未跌倒卻受傷，或有行走困難但未跌倒。建模前需定義事件及時間範圍。BRFSS 詢問過去 12 個月，並不辨別樓梯跌倒或事件細部時間。

A clinical fall assessment considers intrinsic, extrinsic and task-related factors. Intrinsic examples include mobility limitation, weakness, sensory changes, medication effects, cognition and cardiovascular symptoms. Extrinsic examples include lighting, slippery surfaces, loose obstacles and inconsistent step geometry. Task examples include dual-task attention or carrying objects. A specific event can involve several interacting factors. Mechanisms such as tripping, slipping, a balance perturbation or transient loss of consciousness require different clinical reasoning. The project cannot distinguish these mechanisms.

臨床跌倒評估考量內在、外在及任務因素。內在包含活動受限、肌力下降、感覺改變、藥物作用、認知及心血管症狀；外在包含照明、濕滑、障礙物及不一致階梯幾何；任務包含雙重任務注意力或搬運物品。單一事件可由多因子交互作用造成，絆倒、滑倒、平衡擾動或短暫意識喪失需不同臨床推理。本專案無法區分這些機制。

## 3.2 Functional domains / 功能領域

| Domain / 領域 | Clinical rationale / 臨床原理 | Project counterpart and gap / 專案對應與差距 |
|---|---|---|
| Gait and balance / 步態平衡 | Foot clearance, dynamic stability, turning and transfers | Whole-walk device motion only; no validated balance score |
| Strength / 肌力 | Lower-limb force production and controlled landing | No dynamometry, force plate or direct muscle force |
| Vision / 視覺 | Contrast, depth, acuity and adaptation | LDR raw counts; not vision or contrast testing |
| Hearing / 聽覺 | Accessibility of spoken cues | TTS request; not hearing assessment |
| Cognition / 認知 | Attention, memory, executive function and task planning | Self-reported difficulty, not cognitive examination |
| Cardiovascular / 心血管 | Rhythm, perfusion, blood pressure and symptoms | Seated optical pulse rate only; no BP, ECG or syncope diagnosis |
| ADL / 日常活動 | Dressing, bathing and independent errands reflect function | Questionnaire answers; no observed performance |
| Environment / 環境 | Tread, rails, lighting, hazards and behavior | Bench light response; no staircase safety audit |

The World Falls Guidelines and CDC STEADI resources use multidomain evaluation rather than a single proxy. A positive or negative survey classification from this project does not rule in or out a medical condition.

全球跌倒指引與 CDC STEADI 使用多領域評估，而不是單一代理指標。本專案問卷陽性或陰性標記皆不能確認或排除疾病。

## 3.3 Clinical counterpart instruments / 臨床對應儀器及量表

The following descriptions explain constructs, not instructions for unsupervised testing. Standard administration, population-specific interpretation and clinician judgment matter.

下列為測量概念介紹，而非自行無監督施測指令；標準化流程、族群差異與臨床判斷皆重要。

| Instrument / 工具 | Measures / 主要測量 | Not equivalent to / 不等同於 |
|---|---|---|
| Timed Up & Go (TUG) / 起立行走計時 | Time for a standardized chair-rise, walk, turn, return and sit task; mobility/transfer performance | Stair direction or fall probability |
| Short Physical Performance Battery (SPPB) / 簡易身體表現量表 | Composite of standing balance, gait speed and chair stands | Tablet acceleration SD |
| Berg Balance Scale / 伯格平衡量表 | Structured functional balance tasks | A bag's angular velocity |
| Gait speed / 步行速度 | Distance per time over a defined path (m/s) | Stair count |
| Dynamometer / 肌力計 | Force or torque in standardized testing | Accelerometer magnitude |
| Force plate / 測力板 | Ground reaction force and center of pressure | Device acceleration alone |
| Surface EMG / 表面肌電圖 | Muscle electrical activation near electrodes | Mechanical force or PPG |
| ECG / 心電圖 | Electrical activity, rhythm and timing | Optical pulse waveform |
| Clinical pulse oximeter / 血氧計 | Validated optical SpO₂ estimate and pulse | Uncalibrated red/IR counts |
| Sphygmomanometer / 血壓計 | Arterial pressure estimate (mmHg) | BPM or waveform amplitude |
| Functional and environmental history / 功能及環境病史 | Circumstances, prior events, medications, sensory and mobility factors | Model's single number |

Orthostatic symptoms and medication-related risks are examples of information that requires a clinical history and appropriate measurements. A pulse number alone does not identify these. A normal pulse cannot demonstrate that an individual is safe to climb stairs; a blank pulse display is insufficient evidence of an emergency. Serious symptoms or injuries require appropriate clinical assessment, not a beta app.

姿位相關症狀與藥物風險是需臨床病史及適當量測的例子，單一脈搏值無法辨識。正常脈搏不能證明某人可安全走樓梯；無脈搏顯示也不足以證明急症。嚴重症狀或受傷需適當臨床評估，非依賴測試版程式。

## 3.4 Motor control and rehabilitation context / 動作控制與復健背景

Musculoskeletal disorders may affect pain, range of motion and strength. Neurological conditions may affect balance, coordination, sensory processing or motor control. Visual deficits may affect edge and depth perception. These pathways illustrate why clinical assessment integrates history, observed function, environment and patient goals. A clinician may use multiple instruments because each measures different constructs. Rehabilitation research can measure change over time using standardized outcomes, but a before/after comparison without an appropriate comparator may reflect learning, recovery, regression to the mean or other influences.

肌骨疾病可能影響疼痛、關節活動及肌力；神經疾病可能影響平衡、協調、感覺處理或動作控制；視覺缺損可影響階梯邊緣及深度感知。因此臨床評估需整合病史、實際功能、環境及個案目標。各工具測量不同構念，故專業人員可能並用。復健研究可透過標準化結果量測變化，但無適當對照的前後比較可能反映學習、自然恢復、向平均迴歸或其他因素。

## 3.5 Distinguish detection, prediction and prevention / 區分偵測、預測及預防

- **Detection:** identify an event occurring now or recently, with an independent event label.
- **Prospective prediction:** estimate a future defined event over a specified time from information available before the outcome. Follow-up, censoring and competing risks may matter.
- **Retrospective classification:** distinguish survey responders with and without a reported past event. That is the current questionnaire task.
- **Prevention:** an intervention reduces events relative to a comparator in an appropriate study. Neither direction accuracy nor a history score provides this evidence.

- **偵測：** 以獨立事件標記確認現在或近期事件。
- **前瞻預測：** 以結果發生前資料估計特定時間內的未來事件，需考量追蹤、截尾及競爭風險。
- **回顧分類：** 區分自述過去有無事件的受訪者，即現行問卷任務。
- **預防：** 介入相較適當對照降低事件，方向準確率或跌倒史分數都不能證明。

A future clinical study must define the population, setting, outcome ascertainment and comparator before enrollment. Do not substitute a survey score for the outcome, and do not use a fall history field as both predictor and outcome in the same retrospective model.

未來臨床研究需在收案前定義族群、環境、結果確認方式及對照。不可將問卷分數當成結果，也不可在同一回顧模型中以跌倒史同時當預測與結果變數。

**Review / 複習:** A user reports walking difficulty and the model flags their survey. Does this diagnose balance impairment? Which reference outcome would be needed to assess prediction of future stair falls? 問卷標記能診斷平衡障礙嗎？若要評估未來樓梯跌倒預測，需要哪些結果？

**Reading / 閱讀:** [World falls guidelines (2022)](https://pubmed.ncbi.nlm.nih.gov/36178003/), [CDC STEADI clinical resources](https://www.cdc.gov/steadi/hcp/clinical-resources/), [CDC TUG assessment](https://www.cdc.gov/steadi/media/pdfs/STEADI-Assessment-TUG-508.pdf), [NHLBI heart tests](https://www.nhlbi.nih.gov/health/heart-tests).
