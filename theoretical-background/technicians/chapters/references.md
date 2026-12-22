# Reference shelf / 參考文獻及原廠文件

[Contents / 目錄](../) · [Public guide / 一般讀者篇](../../general-population/)

The links below underpin the background chapters. Project figures and numerical results are from the repository ([report](../../../README.md), [figures.py](../../../figures.py), [features.csv](../../../features.csv), [Android source](../../../android/)); the external literature was not collected or used as data for this prototype unless explicitly stated. Textbook derivations and synthetic calculations are educational, not measurements. Consult the original publications for full details and the actual regulatory/clinical setting.

以下為背景章節參考。專案數值及圖表取自儲存庫；除非明示，外部文獻不是原型訓練或測試資料。推導及虛構算例屬教學非實測。完整內容及法規／臨床情境請閱原始文獻。

## Biomechanics and geriatric assessment / 生物力學與高齡評估

1. Riener R, Rabuffetti M, Frigo C. *Stair ascent and descent at different inclinations*. Gait & Posture. 2002;15:32–44. [DOI 10.1016/S0966-6362(01)00162-X](https://doi.org/10.1016/S0966-6362%2801%2900162-X) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/11809579/). Stair biomechanics, instrumented gait analysis and inclination. 樓梯坡度與步態力學。
2. *Fitbit Accuracy Depends on Activity Pace and Placement Location*. Studies in Health Technology and Informatics. 2020. [DOI 10.3233/SHTI200557](https://doi.org/10.3233/SHTI200557). Placement/pace context from earlier guide; not accuracy evidence for this tablet. 位置／步速背景，非本平板準確度證據。
3. Montero-Odasso M et al. *World guidelines for falls prevention and management for older adults: a global initiative*. Age and Ageing. 2022;51:afac205. [DOI 10.1093/ageing/afac205](https://doi.org/10.1093/ageing/afac205) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/36178003/). Multifactorial approaches. 多因子評估。
4. CDC. [STEADI clinical resources](https://www.cdc.gov/steadi/hcp/clinical-resources/), [Timed Up & Go assessment](https://www.cdc.gov/steadi/media/pdfs/STEADI-Assessment-TUG-508.pdf). Clinical assessment context, not unsupervised testing instructions. 臨床工具背景。

## Medical physics, PPG and agreement / 醫學物理、PPG 及一致性

5. Allen J. *Photoplethysmography and its application in clinical physiological measurement*. Physiological Measurement. 2007;28:R1–R39. [DOI 10.1088/0967-3334/28/3/R01](https://doi.org/10.1088/0967-3334/28/3/R01) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/17322588/). Optical waveform and physiology. 光學生理波形。
6. Bent B et al. *Investigating sources of inaccuracy in wearable optical heart rate sensors*. npj Digital Medicine. 2020;3:18. [DOI 10.1038/s41746-020-0226-6](https://doi.org/10.1038/s41746-020-0226-6) · [Open article](https://pmc.ncbi.nlm.nih.gov/articles/PMC7010823/). Measurement limitations. 穿戴光學感測誤差。
7. Jubran A. *Pulse oximetry*. Critical Care. 2015. [Open review](https://pmc.ncbi.nlm.nih.gov/articles/PMC4504215/). Oximetry physics and limitations. 血氧原理與限制。
8. FDA. [Pulse Oximeters](https://www.fda.gov/medical-devices/products-and-medical-procedures/pulse-oximeters). Accuracy and limitations; not certification of this project. 準確度及限制，非本專案認證。
9. NHLBI. [Heart tests](https://www.nhlbi.nih.gov/health/heart-tests). ECG and clinical tests. 心電及臨床檢查。
10. Bland JM, Altman DG. *Statistical methods for assessing agreement between two methods of clinical measurement*. Lancet. 1986;1:307–310. [DOI 10.1016/S0140-6736(86)90837-8](https://doi.org/10.1016/S0140-6736%2886%2990837-8). Agreement, not correlation. 一致性與相關不同。
11. Bland JM, Altman DG. *Agreement between methods of measurement with multiple observations per individual*. J Biopharm Stat. 2007. [PubMed](https://pubmed.ncbi.nlm.nih.gov/17613642/). Repeated observations. 重複量測。
12. PhysioNet. [Wrist PPG During Exercise v1.0.0](https://www.physionet.org/content/wrist/1.0.0/). Example of external researcher dataset with ECG reference; not used in this project. 外部有心電參考資料示例，非專案資料。

## Electrical, embedded, signal processing and software / 電機、嵌入式、訊號與軟體

13. Arduino. [UNO Rev3 specifications](https://store.arduino.cc/products/arduino-uno-rev3). ADC resolution, interface and board properties. ADC、介面及電路。
14. Analog Devices. [MAX30100 product information](https://www.analog.com/en/products/max30100.html) · [Data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX30100.pdf). Power domains, LED/ADC timing and FIFO; check module-specific schematic. 電源域、LED／ADC 時序、FIFO。
15. NIST. [Optical metrology course material](https://www.nist.gov/document/sim-metrology-school-optical-metrology-y-ohno-2pdf). Photometry and radiometry. 光度／輻射度。
16. M Star Labs. [Frequency detection / Goertzel](https://www.mstarlabs.com/dsp/goertzel/goertzel.html). Targeted spectral computation; source for conceptual explanation. 指定頻率估計概念。
17. Android Developers. [Motion sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion), [SensorEvent](https://developer.android.com/reference/android/hardware/SensorEvent). Sensor axes, types, units and timestamps. 感測軸、類型、單位、時間。
18. Android Developers. [USB host overview](https://developer.android.com/develop/connectivity/usb/host), [CameraManager](https://developer.android.com/reference/android/hardware/camera2/CameraManager). Communication and requested torch behavior. USB 通訊及手電筒請求。
19. Android Developers. [Bluetooth Low Energy overview](https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview), [Security checklist](https://developer.android.com/privacy-and-security/security-tips). Wireless architecture and security. 無線架構及資安。
20. Apple Developer. [CBPeripheralManager](https://developer.apple.com/documentation/corebluetooth/cbperipheralmanager). GATT peripheral architecture; not evidence of public beta wearable functionality. BLE 周邊架構，非公開版穿戴功能證據。

## Survey methodology, AI and model evaluation / 問卷、AI 及模型評估

21. CDC. [2020 BRFSS annual data and documentation](https://www.cdc.gov/brfss/annual_data/annual_2020.html), [2020 questionnaire](https://beta.cdc.gov/brfss/questionnaires/pdf-ques/2020-BRFSS-Questionnaire-508.pdf). Source of retrospective target and codebook/design. 回顧標籤及代碼簿／設計來源。
22. Scikit-learn. [Ensemble methods](https://scikit-learn.org/stable/modules/ensemble.html), [probability calibration](https://scikit-learn.org/stable/modules/calibration.html), [permutation importance](https://scikit-learn.org/stable/modules/permutation_importance). Generic methodology; project software versions are recorded in its own sources where available. 通用方法，實際版本依專案文件。
23. Collins GS et al. *TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods*. BMJ. 2024;385:e078378. [DOI 10.1136/bmj-2023-078378](https://doi.org/10.1136/bmj-2023-078378) · [Full text](https://www.bmj.com/content/385/bmj-2023-078378.full). Transparent reporting, not proof of clinical validity. 透明報告非臨床效度證明。
