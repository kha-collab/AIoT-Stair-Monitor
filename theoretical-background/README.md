# Stair Pulse knowledge textbook / 智慧樓梯助手跨領域知識教科書

**Research and education reference · English + Traditional Chinese / 研究及教學參考 · 英文＋繁體中文**

This learning resource explains the interdisciplinary foundations of Stair Pulse—from anatomy and physiology through biomedical optics, mechanics, electronics, embedded systems, digital signal processing, mobile computing, machine learning, biostatistics and clinical research. It is a companion to, not a replacement for, the [project report](../README.md) and code. The theory includes textbook principles and clearly labeled examples, not additional experimental results.

本學習資源由解剖、生理、生物醫學光學、力學、電子電路、嵌入式系統、數位訊號處理、行動運算、機器學習、生物統計延伸至臨床研究，是[專案報告](../README.md)與程式碼的補充非替代。理論含教科書原理及明標算例，並非新增實驗結果。

> Research prototype, not a clinically validated device. The pulse estimate is unreferenced, ambient light is uncalibrated, the stair experiments are small, and the survey model classifies self-reported past-year fall history, not future stair falls. Do not rely on it for clinical or safety decisions.
>
> 本原型非經臨床確效之醫材。脈搏無獨立參考、環境照度未校準、樓梯試驗規模小、問卷分類為自述過去一年跌倒史而非未來樓梯跌倒。不可依賴做臨床或安全決策。

## Choose your level / 選擇閱讀層級

- **[General population / 一般讀者篇](general-population/):** accessible explanation of stairs, body systems, pulse, light, scores and safe interpretation; start here for a non-specialist.
- **[Technical textbook / 技術教科書](technicians/):** structured chapters with physical equations, implementation details, medical counterparts, evaluation, worked examples and review exercises.

## Technical table of contents / 技術篇目錄

| Chapter / 章 | Topic / 主題 |
|---|---|
| [1](technicians/chapters/01-systems-and-measurement.md) | Systems engineering and metrology / 系統工程及計量 |
| [2](technicians/chapters/02-biomechanics.md) | Anatomy, biomechanics and stair locomotion / 解剖、生物力學及步態 |
| [3](technicians/chapters/03-clinical-falls.md) | Clinical falls, geriatric medicine and rehabilitation instruments / 跌倒臨床、高齡醫學及復健工具 |
| [4](technicians/chapters/04-inertial-sensing.md) | MEMS, acceleration/gyro, features and direction / 慣性感測、特徵及方向 |
| [5](technicians/chapters/05-electrical-and-light.md) | Circuit theory, ADC, ambient light and photometry / 電路、類比數位轉換、光度 |
| [6](technicians/chapters/06-cardiovascular-optics.md) | Cardiovascular physiology, tissue optics, PPG and pulse oximetry / 循環、組織光學、PPG 與血氧 |
| [7](technicians/chapters/07-digital-signal-processing.md) | Sampling, filters, Goertzel, algorithm and quality gates / 取樣、濾波、Goertzel、品質 |
| [8](technicians/chapters/08-firmware-and-communication.md) | Microcontrollers, I²C, USB CDC, FIFO and clocks / 微控制器、通訊、緩衝、時鐘 |
| [9](technicians/chapters/09-android-and-iot.md) | Android, databases, IoT, BLE, privacy and human factors / Android、資料庫、物聯網、資安、人因 |
| [10](technicians/chapters/10-machine-learning.md) | BRFSS epidemiology, encoding, HGB, model inference / 流行病學、編碼、模型推論 |
| [11](technicians/chapters/11-biostatistics.md) | Errors, discrimination, confusion, calibration and interpretation / 誤差、辨識、混淆矩陣、校準 |
| [12](technicians/chapters/12-validation-and-ethics.md) | Validation, experiments, reproducibility, ethics and safety / 確效、實驗、再現性及倫理 |
| [13](technicians/chapters/13-glossary-and-exercises.md) | Bilingual glossary, equations and worked exercises / 雙語術語、公式及練習 |
| [Bibliography / 文獻](technicians/chapters/references.md) | Clinical publications, official datasheets and developer documentation / 臨床文獻、原廠資料及開發文件 |

**Reading path for medical/clinical learners / 醫學讀者：** 2 → 3 → 6 → 10 → 11 → 12.  
**Reading path for electrical/IT students / 電機資訊讀者：** 1 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11.  
**For defense or exam revision / 口試及考試複習：** 1 → 13 plus the [project results](../README.md).

The figures and counts come from the December 2026 project report and chart source. The research papers provide background on measurement and interpretation. Direction, pulse and questionnaire results have separate evaluations. Each chapter distinguishes established science, the published implementation, worked examples, and proposed future validation. No additional study, prospective outcomes, algorithm accuracy or new hardware support is claimed by this documentation update.

圖表及數據來自 2026 年 12 月專案報告及繪圖原始碼。文獻提供量測與解讀背景，方向、脈搏及問卷結果各自驗證。各章區分已建立科學原理、公開實作、算例及未來確效。本文件更新未主張新增研究、前瞻結果、算法準確度或硬體支援。
