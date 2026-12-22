# 12. Experimental design, reproducibility, quality and research ethics
# 12. 實驗設計、再現性、品質及研究倫理

[Contents / 目錄](../) · [Previous / 上一章](11-biostatistics.md) · [Next / 下一章](13-glossary-and-exercises.md)

**Objectives / 目標:** Design a defensible replication protocol, identify hazards and missing evidence, and establish traceable documentation. 設計可辯護的重現研究、辨識風險與缺證及建立追溯文件。

## 12.1 Define independent questions / 定義獨立問題

| Module / 模組 | Current evidence / 現有證據 | Future independent reference / 未來參考 | Report / 報告 |
|---|---|---|---|
| Direction | 12 presegmented walks, 2 staircases | Safely annotated complete walks across participants/sites and non-stair activity | Confusion by site/person, latency, false cues, no estimate |
| Step count | Four pilot walks | Independent annotated foot contacts/steps | Bias, MAE, RMSE, event matching tolerance |
| Ambient light | Bench counts, threshold crossing | Calibrated lux meter with fixed geometry and torch status | Calibration residuals, error, response time, uncertainty |
| Fingertip pulse | Seated run; 32/34 accepted; replay parity | Synchronized independent ECG-derived rate or validated pulse reference appropriate to target | Bias, MAE, limits of agreement, coverage, rejected time |
| Survey model | Retrospective BRFSS holdout | External labeled history survey for same target; a separate prospective cohort for future events | AUROC, PR, calibration, threshold metrics, subgroup performance |
| Reminder/torch | Source behavior and prototype request | Independent audible/observed action logs, failure tests | Availability, delays, acknowledgement, false warnings |
| Fall prevention | No outcome comparison | Approved comparative prospective study of intervention vs appropriate care | Defined falls/outcomes, adverse events, exposure, attrition |

A new study should have a primary research question, explicit unit, eligibility criteria, sampling design, reference measurement, missing-data plan, analysis plan and feasibility/safety review. Do not try to answer all questions with one accuracy number. Never intentionally expose participants to hazardous stairs or induce falls in order to collect data.

新研究需主要問題、單位、納排條件、抽樣設計、參考量測、缺值及分析計畫與可行性安全審查。不可用單一準確率回答所有問題，絕不可為收資料故意使受試者暴露危險或誘發跌倒。

## 12.2 Example study design / 研究設計範例

**Phase A (bench):** fix sensor mounting and lighting; use calibrated light reference and optical phantom/controlled reflectance (not a biological surrogate for clinical accuracy). Independently vary illumination, contact, supply conditions and torch state. Include known static nonpulsatile controls, repeated runs, and test parser/time gap handling. Document module part/revision, wiring, supply, firmware commit and register settings.

**A 階段（桌面）：** 固定位置與光線，以校準照度參考及光學假體／控制反射（非臨床準確度的生物替代）。獨立變動環境光、接觸、供電及燈況。納入已知無搏動控制、重複、解析與時間缺口測試。文件記錄模組版本、接線、供電、韌體提交及暫存器。

**Phase B (seated reference):** under approved safe protocol, define pulse/heart rate target and reference, align time bases, record expected start/end contact and motion quality independently, include representative participants and conditions without risky provocation. Predefine what counts as missing, how windows are paired and tolerance, then analyze participant-clustered errors and coverage, not just accepted windows.

**B 階段（坐姿參考）：** 核准安全流程中定義脈率／心率目標及參考，對時、獨立記接觸起迄及動作品質，納入代表性個案與條件而不危險誘發。預定缺值、配對方式及容許差，再依個案叢集分析誤差與覆蓋率，不只通過視窗。

**Phase C (mobility):** only under appropriate supervision and approved safe designs: evaluate annotated normal stair activity across sites, styles and device placements, including non-stair confounders. Do not compel unsafe movement, deny support or require device handling during movement. Collect event labels independently from model and selected UI direction. Freeze test groups; quantify non-coverage and latency. If the study needs vulnerable populations, obtain institution-specific review first.

**C 階段（活動）：** 僅於適當監督與核准安全設計，跨場域、策略及裝置位置評估標記正常樓梯活動，包含非樓梯干擾。不強迫危險動作、取消支撐或活動操作裝置。事件標籤獨立於模型及手選方向，固定測試群，量未覆蓋與延遲；脆弱族群先取得機構審查。

**Phase D (clinical outcomes):** only once intended use, analytical performance, oversight and safety support progression, design an external/prospective study with clearly defined index date, horizon, fall ascertainment, missing follow-up and exposure. For prevention, comparative intervention design and adverse-event monitoring are necessary; sample size is determined by outcome and precision/effect assumptions, not by number of sensor samples.

**D 階段（臨床結果）：** 僅當預定用途、分析表現、監管及安全足以推進，設外部／前瞻研究定義起始日、期間、事件確認、追蹤遺失及暴露。預防需比較介入設計及不良事件監測，樣本量依結果與精度／效應假設而非感測樣本數。

## 12.3 Sample size and statistical plan / 樣本量及統計計畫

For independent Bernoulli observations and a rough normal approximation, estimating proportion p with half-width d at 95% uses n≈1.96² p(1−p)/d². Example only: p=0.8,d=0.05 gives ~246 independent observations; clusters, site variation, missing/reference failures and estimator assumptions change this. It is not a prescribed participant count or a valid design for a clustered clinical study. Use power/precision calculations appropriate to the primary outcome; uncertainty for repeated measurements must be assessed at the relevant cluster level. Prediction models need adequate events and non-events, external calibration and sufficient data for subgroup uncertainty.

獨立 Bernoulli 且常態近似下比例估計半寬 d 的粗略公式 n≈1.96²p(1−p)/d²。示例 p=.8,d=.05 約 246 獨立觀測；叢集、場域、缺值及假設會改變數值，非規定受試者數或叢集臨床設計。依主要結果做檢定力／精度計算，重複量測依相關叢集估不確定度。預測模型需足夠事件與非事件、外部校準及亞群不確定度資料。

Pre-register primary metrics and error tolerance before testing to avoid selective reporting. Describe exclusion and withdrawal counts, quality criteria, reference failure and algorithm abstention. A system that refuses to estimate on hard cases may have low accepted-case error but low overall availability. Report conditional and unconditional coverage, denominator, interval method and assumptions.

測試前預先登錄主指標與容許誤差，避免選擇性報告。描述排除及退出數、品質準則、參考失敗與算法拒絕。困難時拒絕估計可能讓通過案例誤差小但總可用率低，應報條件及整體覆蓋、分母、區間方法及假設。

## 12.4 Traceability and data dictionary / 追溯性與資料字典

Proposed metadata (not all fields are currently exported):

| Entity / 實體 | Proposed fields / 建議欄位 |
|---|---|
| Hardware | device_id, revision, sensor_model, firmware_sha, ADC reference, calibration_id, config |
| Session | pseudonymous participant_id, session_id, site_id, operator code, mode, start monotonic/wall clock, placement |
| Stair | stair_id, rise/run/unit, number of risers, handrail conditions, lighting geometry |
| Sample | source, seq, device_us, host_rx_ns, event_ns, x/y/z, units, optical codes, FIFO, validity |
| Window | start/end indices/time, preprocessing version, fs, rejection reason, peak red/IR, BPM, reference pair ID |
| Outcome | source of independent label, event interval, labeler and adjudication, consented linkage |
| Survey | dataset year, eligibility version, raw-variable mapping, feature version, model SHA, cutoff, score, missingness |
| Export | schema version, row count, SHA-256 checksum, timestamp, deidentification and sharing status |

Raw files read-only and access-controlled; derived tables generated by versioned scripts. Logs should record exclusions and transformations. A hash verifies byte integrity but does not anonymize data. A calibration ID identifies calibration record (instrument, date, reference uncertainty and conditions). Ensure relative file paths and reproducible environments, including dependency versions, language runtime and actual hardware.

原始檔唯讀及存取控制、衍生表由版本脚本產生，記排除及轉換。雜湊驗證位元完整性非匿名化。校準識別指向儀器、日期、參考不確定度及條件。使用相對路徑與可重現環境，含依賴版本、執行環境及硬體。

## 12.5 Reproduction checklist / 重現清單

- Obtain repository source and pin a commit, not only a moving branch.
- Review [README](../../../README.md), [legacy analysis](../../../legacy.md), [features.csv](../../../features.csv), [figures.py](../../../figures.py), and [Android scripts](../../../android/).
- Use the project-specified JDK/SDK and Python environment; run convert/verify before build, and replay with an independently retained authorized CSV.
- Record console output, software/hardware version and whether test or physical installation occurred. Passing build, signature and parity tests is not physical validation.
- Reproduce figures from aggregate source only; raw participant logs, full training pipeline and independent references are not all in the public repo. When they are unavailable, report reproducibility level honestly.
- Make synthetic test inputs clearly labeled. Never mix fictional example profiles with real subject results.

- 取得原始碼固定提交，不只分支。
- 閱讀上列專案說明、特徵、圖及腳本。
- 以專案指定 JDK／SDK／Python 執行 convert／verify 再 build，已授權本地 CSV 才可回放。
- 記錄終端輸出、版本、是否實體安裝。通過建置、簽名、一致性不等於實體確效。
- 由彙總原始碼重繪圖；原受試者、完整訓練及獨立參考未全公開，誠實報重現層級。
- 合成輸入明標，不與真實受試者混合。

## 12.6 Safety and ethics / 安全與倫理

| Hazard / 風險 | Possible consequence / 後果 | Research control / 研究控制 |
|---|---|---|
| Distraction on stairs / 樓梯分心 | Trip or loss of support / 絆倒或失支撐 | Stationary setup, no device manipulation while walking |
| False reassurance / 錯誤安心 | Overreliance / 過度依賴 | Explicit research-only labeling; no personalized safety decision |
| False warnings / 誤警報 | Anxiety, distraction / 焦慮、分心 | Explicit unknown/uncertain states; usability testing |
| Torch failure/glare / 手電筒失效或眩光 | Reduced visibility / 能見降低 | Observe state, do not depend on prototype lighting |
| Optical/contact failure / 光學接觸不良 | Misleading pulse / 誤導脈搏 | Suppress invalid display, independent reference |
| Electrical fault / 電氣故障 | Device or user harm / 裝置或人身傷害 | Proper low-voltage supplies, compatible components, no unsafe patient connections |
| Data disclosure / 資料洩漏 | Privacy harm / 隱私傷害 | Minimize, restrict, deidentify and document sharing |

Human-participant research requires appropriate institution review, informed consent when applicable, privacy safeguards, eligibility and withdrawal procedures; exact regulatory obligations depend on jurisdiction, intended use and institution. Medical-device standards and approvals cannot be inferred from educational hardware or a successful APK build. Regulatory claims, clinical instructions and use on patients require qualified review. The repository contains no established clinical safety certification or outcome trial.

人體研究依適當機構審查、適用同意、隱私保護、納排及退出流程；法規義務由地區、用途及機構而異。教學硬體及 APK 成功建置不證明醫材標準合規或核准。法規、臨床指示及病人使用需專業審查。儲存庫未報已確立臨床安全認證或結果試驗。

**Reading / 閱讀:** [TRIPOD+AI](https://doi.org/10.1136/bmj-2023-078378), [World falls guidelines](https://doi.org/10.1093/ageing/afac205), [FDA pulse oximeters](https://www.fda.gov/medical-devices/products-and-medical-procedures/pulse-oximeters), [CDC BRFSS documents](https://www.cdc.gov/brfss/annual_data/annual_2020.html).
