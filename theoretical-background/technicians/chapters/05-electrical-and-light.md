# 5. Electrical engineering, ambient light and photometry
# 5. 電機電子工程、環境光及光度學

[Contents / 目錄](../) · [Previous / 上一章](04-inertial-sensing.md) · [Next / 下一章](06-cardiovascular-optics.md)

**Objectives / 目標:** Explain resistance, voltage division, ADC quantization, illuminance and calibration; distinguish bench response from a safety claim. 解釋電阻、分壓、ADC 量化、照度及校準，區分桌面感測與安全主張。

## 5.1 Circuit quantities / 電路基本量

Voltage V (volts) is electric potential difference; current I (amperes) is charge flow per time; resistance R (ohms) relates V = IR for an ideal ohmic element. Power is P = VI = I²R = V²/R. Kirchhoff's current law follows conservation of charge at a node; Kirchhoff's voltage law gives the sum of voltage changes around a closed loop (in the lumped low-frequency approximation). Digital circuits still obey these physical laws. A voltage reading must share an appropriate reference ground.

電壓 V 是電位差，電流 I 是單位時間電荷流，理想歐姆元件符合 V = IR。功率 P = VI = I²R = V²/R。克希荷夫電流定律源於節點電荷守恆；電壓定律在低頻集總模型中指出閉合迴路電位變化總和為零。數位電路同樣遵守物理定律，讀取電壓需適當參考地。

Light-dependent resistors (LDRs) change resistance through photoconductivity: absorbed photons can increase charge-carrier availability, reducing resistance. Response is nonlinear, spectrum- and temperature-dependent, and can have slow dark adaptation. Component-to-component variation is significant. A photodiode instead converts optical power into photocurrent, commonly followed by a transimpedance amplifier; a calibrated lux sensor adds a spectral response designed to approximate photopic vision.

光敏電阻因光導效應改變電阻：吸收光子增加可用載子而降低電阻。反應非線性、依光譜與溫度而異，暗適應可能較慢，元件個體差異大。光電二極體則把光功率轉換成電流，常接跨阻放大器；校準照度計加入近似明視覺的光譜反應。

## 5.2 Voltage divider and analog input / 分壓與類比輸入

Illustrative topology (not a verified wiring diagram for this build): place fixed R_f from V_ref supply to sense node and LDR R_L from sense node to ground, assuming the ADC input is high impedance and supply equals ADC reference.

示意電路（非本專案已驗證接線圖）：固定電阻 R_f 接供電至量測節點，光敏電阻 R_L 接該節點至地，假定 ADC 高輸入阻抗且供電等於參考電壓。

```text
Vref ── Rf ──●── RLDR ── GND
             │
             └── analog input (example A1)
Vout = Vref · RLDR / (Rf + RLDR)
```

When light falls, R_L typically rises, and V_out increases. Reversing the resistors reverses polarity. This is consistent with the observed larger count when shaded, but does not independently establish the actual divider topology or resistor value. Inspect the hardware and firmware before reproducing a circuit. ADC source impedance and sample-and-hold settling matter; a buffer may be necessary in a higher-impedance design.

變暗時 R_L 通常上升，輸出增高；交換電阻則極性反轉。此與遮光讀值增高相符，但不能獨立證明實際分壓接法或阻值。重現前需核實硬體及韌體。ADC 來源阻抗及取樣保持穩定時間也重要，高阻抗設計可能需緩衝器。

## 5.3 ADC transfer function and errors / ADC 轉換及誤差

The UNO Rev3 has a 10-bit ADC with 2¹⁰ = 1024 codes. Ideal quantizer step q = V_ref/1024; at a hypothetical 5.000 V reference, q ≈ 4.883 mV. A display convention maps code k to k·V_ref/1023 (end-point approximation). The approximation is not a precision voltage calibration. Quantization error for a non-saturated ideal converter is on the order of half a step; real errors include offset, gain, reference variation, differential/integral nonlinearity and electrical noise.

UNO Rev3 具有 10 位元 ADC 共 1024 碼。理想量化間距為參考電壓除以 1024；假設參考 5.000 V，約 4.883 mV。顯示換算常用 k·V_ref/1023 的端點近似，不是精密校準。理想未飽和轉換器的量化誤差約半階，實際另有偏移、增益、參考電壓變動、微分及積分非線性、電氣雜訊。

Worked example: with endpoint mapping and assumed 5.000 V, code 827 ≈ 4.04 V; code 914 ≈ 4.47 V; code 898 ≈ 4.39 V. In the illustrative divider, R_L/R_f ≈ k/(1023−k), so codes 827 and 914 correspond to resistance ratios ~4.22 and ~8.39. These are illustrative electrical conversions, NOT measured voltages, resistor values or illuminance.

算例：以端點換算且假設 5.000 V，827 約 4.04 V，914 約 4.47 V，898 約 4.39 V。示意分壓下兩個阻值比約 4.22、8.39。僅為電氣換算示例，不是實測電壓、阻值或照度。

Decoupling capacitors reduce local supply transients, especially with pulsed LED currents. Ground return, cable resistance, contact reliability, supply current limits, and voltage-domain compatibility matter. UNO digital logic uses nominal 5 V; a bare MAX30100 IC uses separate low-voltage rails. A breakout board may have regulators and level shifting, but its actual schematic must be checked. Never assume all modules accept 5 V on power or signal pins. Keep educational circuits low-voltage, intact and supervised; do not improvise body-connected mains equipment or attach clinical electrodes to a USB-powered hobby board.

去耦電容減少局部供電暫態，尤其 LED 脈衝電流。接地回路、線阻、接點、供電電流限制及電壓域相容重要。UNO 邏輯名義 5 V，MAX30100 裸晶片需不同低壓電源。轉接板可能有穩壓及準位轉換，必須核對實際電路。不可假設所有模組電源或訊號腳能耐 5 V。教學電路應維持低壓、完整並受監督，不可自行組裝連人體市電設備或將臨床電極接到 USB 愛好者電路板。

## 5.4 Radiometry and photometry / 輻射度與光度

Radiometry describes physical optical energy; photometry weights visible radiation by the human eye's standard photopic spectral sensitivity V(λ). The photopic luminous flux Φ_v = 683 lm/W × ∫V(λ)Φ_e,λ dλ (with consistent spectral units). Illuminance E_v = incident luminous flux/area, lux = lm/m². Luminous intensity is candela (lm/sr); luminance is cd/m², describing directional light emitted or reflected from a surface. A source may have high luminous flux but low illuminance on a distant step. The human eye adapts and contrast is not determined by lux alone.

輻射度描述物理光能；光度使用標準明視覺光譜靈敏度 V(λ) 加權可見輻射。光通量 Φ_v 依光譜積分，照度 E_v 為入射光通量除面積，lux 等於 lm/m²。發光強度單位坎德拉（lm/sr），輝度 cd/m² 表示表面特定方向發射或反射的光。光源可有高光通量但遠處階梯照度低；人眼會適應，對比不僅由 lux 決定。

For an ideal small source of luminous intensity I_v and a receiving plane, E = I_v cos θ/r². Example: 10 cd at 1 m normal incidence gives 10 lx; at 2 m, 2.5 lx. Real torch beams have spatial patterns, obstacles and reflections. An LDR's angle, spectrum and placement mean that its reading is not necessarily the illuminance at the tread or eye.

理想小光源於接收平面符合 E = I_v cos θ/r²。10 cd 在 1 m 正入射為 10 lx，2 m 為 2.5 lx。實際手電筒有光束分布、遮蔽與反射；光敏電阻角度、光譜及位置代表其數值不一定是踏面或眼睛處照度。

## 5.5 Median logic, threshold and feedback / 中位數、門檻與回授

The app stores the latest 21 ADC readings in a circular array, sorts a copy and takes element 10, the 11th ordered value. Median is a nonlinear robust smoother: up to 10 extreme samples in a 21-sample window cannot alone determine its middle element if the remaining 11 are identical. At ~100 Hz it spans ~0.21 s (20 intervals ≈ 0.20 s). A sudden sustained step typically needs 11 new samples to overtake the old median. Startup needs 21 readings before counting. The code counts median ≥ 898, equivalent to >897.5 for integer medians, and reports percent n_dark/(n−20) × 100 for n≥21. Sample fraction and time fraction only coincide under sufficiently uniform sampling; integrate intervals for exact duration.

程式將最新 21 筆 ADC 值存入環形陣列，排序副本取第 11 個值。中位數為非線性抗離群濾波，若另外 11 筆相同，10 筆極端值無法單獨改變中位值。約 100 Hz 時跨 ~0.21 秒（20 間隔約 0.20 秒）；持續階躍通常須 11 個新樣本才超越舊值。啟動需 21 筆，程式統計中位數 ≥ 898（整數等效 >897.5），比例為 n_dark/(n−20) × 100。樣本比例只在近均勻時序相當於時間比例，精確時間應積分間隔。

![Bench plot / 桌面測試](../../../figures/bench.png)

60.71 s bench run: 5,765 UNO rows, 6,316 IMU events; 14.42 s under the low-light criterion (~23.75% by time). Baseline/shade/paper/recovery median LDR codes 827/914/826/825. Paper condition raised IR to 10,764 and red to 3,250 while LDR returned near baseline. This is a controlled response to optical reflection, not a pulse or calibrated lighting demonstration.

60.71 秒桌面試驗：5,765 筆 UNO、6,316 筆 IMU；低光門檻 14.42 秒（時間比約 23.75%）。基準、遮光、白紙、恢復 LDR 中位數 827/914/826/825。白紙使 IR 升到 10,764、紅光 3,250，LDR 回基準附近。為光反射控制實驗，非脈搏或校準照明證明。

The app requests the torch at TTS onset (and fallback), not from this light threshold. A future closed-loop system would need an independently measured output, threshold hysteresis (different on/off thresholds), dwell time and detection of failed actuators. If the torch illuminates the LDR, a threshold-only controller can oscillate. Control lighting safety requires more than stabilizing a sensor number.

程式是在語音啟動（及備援情況）請求開燈，而非由低光門檻啟動。未來閉迴路需獨立量測實際輸出、遲滯（開關不同門檻）、維持時間及致動器失效偵測。手電筒若照到 LDR，單門檻可能反覆開關。照明安全不只是穩定感測數字。

## 5.6 Calibration experiment / 校準實驗

Proposed, not performed: acquire paired count and calibrated lux-meter readings with a fixed geometry across several illumination levels, spectra and torch states; repeat dark-to-bright and bright-to-dark runs; record supply, temperature, time and reference uncertainty. Fit a monotone calibration or empirical log relation only where supported; hold out conditions, inspect residuals and report uncertainty and saturation. Avoid extrapolation. Assess tread-plane illumination separately from device sensor position. Do not choose building-safety lighting standards from an uncalibrated value; requirements depend on setting and jurisdiction.

建議而未執行：固定幾何，在多照度、光譜及手電筒狀態下配對計數及校準照度計；重複暗到亮及亮到暗，記錄供電、溫度、時間、參考不確定度。僅在資料支持範圍擬合單調校準或經驗對數關係；保留條件測試、分析殘差及報告不確定度和飽和，避免外插。踏面照度要與裝置位置分開評估，不得依未校準數值判定建築照明法規合格。

**Review / 複習:** Why can two different light spectra give the same ADC count but different lux? What happens if the ADC reference fluctuates? 為何兩種光譜可造成相同 ADC 數值但不同照度？參考電壓波動時會怎樣？

**Reading / 閱讀:** [Arduino UNO Rev3 specifications](https://store.arduino.cc/products/arduino-uno-rev3), [NIST optical metrology](https://www.nist.gov/document/sim-metrology-school-optical-metrology-y-ohno-2pdf), [MAX30100 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX30100.pdf).
