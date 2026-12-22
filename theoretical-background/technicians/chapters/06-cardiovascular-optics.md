# 6. Medical physics: circulation, PPG and pulse oximetry
# 6. 醫學物理：循環、光體積描記與脈搏血氧

[Contents / 目錄](../) · [Previous / 上一章](05-electrical-and-light.md) · [Next / 下一章](07-digital-signal-processing.md)

**Objectives / 目標:** Relate cardiac electrical activity, arterial pulse and tissue optics; derive an ideal absorption model; understand why red/IR counts are not SpO₂. 連結心臟電活動、動脈脈搏與組織光學，推導理想吸收模型，理解紅光／紅外計數不等於血氧。

## 6.1 Physiology of the cardiovascular system / 心血管生理

The sinoatrial node normally initiates electrical activation; conduction through atria, AV node and His–Purkinje network coordinates ventricular contraction. During systole ventricular ejection creates pressure and flow changes; during diastole filling and arterial recoil help sustain circulation. Stroke volume is the volume ejected per beat; cardiac output CO = heart rate × stroke volume (L/min if units are converted). Arterial pressure reflects cardiac output, vascular resistance and compliance. A simplified flow model Q = ΔP/R illustrates the relation; the vascular system is pulsatile, branching and actively regulated.

竇房結通常啟動電活動，經心房、房室結及希氏束－浦肯野系統協調心室收縮。收縮期心室射血造成壓力及流量改變，舒張期充填與動脈彈性回彈協助循環。每搏輸出量為每搏射血體積，心輸出量 CO = 心率 × 每搏輸出量（需轉換 L/min 單位）。動脈壓受心輸出量、血管阻力及順應性影響；簡化 Q = ΔP/R 有助理解，但血管系統具脈動、分支及主動調控。

The pressure wave propagates through arteries faster than mean blood transport. Its arrival at a finger follows electrical activation with electromechanical and propagation delays. Peripheral pulse frequency usually relates to heartbeats when each beat produces a detectable perfusing pulse; ectopic or weak beats may fail to produce a measurable pulse. ECG measures an electrical event while optical PPG measures a peripheral volume-related response. Pulse rate and electrical heart rate are not guaranteed identical during irregular rhythm or low perfusion.

壓力波沿動脈傳播快於血液平均運輸速度。指尖脈波在電活動後到達，包含電機械及傳播延遲。每搏皆產生可偵測灌流脈波時，末梢脈搏頻率通常與心搏相關；異位或弱搏可能無可量脈波。ECG 量電活動，PPG 量末梢血容量相關反應，心律不規則或灌流低時不保證心率與脈率一致。

Autonomic regulation, respiration, temperature, activity, emotion, vascular tone and medicines can change pulse and perfusion. A single estimate does not establish cardiac output, blood pressure, exercise capacity, or disease. Oxygen delivery depends on blood oxygen content and blood flow, not pulse rate alone. The project does not measure any of those variables.

自主神經、呼吸、溫度、活動、情緒、血管張力與藥物皆可改變脈搏及灌流。單一估計不能決定心輸出量、血壓、運動能力或疾病。氧供應取決血液氧含量及流量，不是僅脈率；本專案未量測上述變數。

## 6.2 Light interaction with tissue / 光與組織交互作用

Photon energy E = hc/λ, where h is Planck's constant and c light speed. Red and near-infrared photons pass through tissue to differing degrees; absorption by hemoglobin, water and melanin and scattering by tissue microstructure determine a distribution of photon paths. Reflection geometry places emitter and detector on the same side; transmission places them opposite each other. Detection depends on spacing, contact force, skin properties, perfusion and ambient light. The MAX30100 uses red and IR LEDs and a photodetector in an integrated optical package. Its raw counts are digitized optical responses, not concentrations.

光子能量 E = hc/λ。紅光及近紅外光穿透組織程度不同，血紅素、水、黑色素吸收及組織微結構散射形成不同光路。反射式發光與探測在同側；透射式在兩側。感測受間距、接觸力、皮膚、灌流及環境光影響。MAX30100 整合紅光和紅外 LED 與光偵測器，原始值為數位光學反應而非濃度。

For a homogeneous nonscattering absorber, Beer–Lambert law follows dI/dz = −μ_a I. Integrating gives I = I₀ exp(−μ_a L). Absorbance A = −log₁₀(I/I₀) = ε c L for a single species with appropriate units. For two absorbing species in a simple model, A_λ = (ε_HbO₂,λ c_HbO₂ + ε_Hb,λ c_Hb)L. Tissue is scattering and nonhomogeneous, so the optical path length and scattering are unknown; this ideal derivation is a conceptual framework, not a direct conversion from project counts.

均勻不散射吸收體滿足 dI/dz = −μ_a I，積分得 I = I₀ exp(−μ_a L)。吸光度 A = −log₁₀(I/I₀) = ε c L（需單位一致）。兩種吸收物簡化模型將各消光係數乘濃度後加總再乘光程。組織具散射且不均勻，光程及散射未知，故理想推導不能直接將專案計數轉濃度。

## 6.3 Photoplethysmogram morphology / 光體積描記波形

PPG (photoplethysmography) detects changes in light associated with blood-volume modulation in perfused tissue. An ideal optical signal consists of a large slowly varying DC component and a smaller pulsatile AC component. Typical pulse morphology has a rapid upstroke, systolic peak and falling limb, sometimes a secondary feature related to arterial wave phenomena; waveform shape changes with vascular properties and sensor location. Detector polarity and subsequent processing determine whether pulse appears upward or downward. PPG waveform shape is not identical to ECG P–QRS–T waves.

PPG（光體積描記）偵測灌流組織血容量調變相關光變化。訊號可分較大緩慢 DC 基線及較小搏動 AC 成分。典型脈波有快速上升、收縮峰、下降，有時有與動脈波現象相關次級特徵；波形隨血管及位置變。探測極性及處理決定脈波向上或下，並非 ECG 的 P–QRS–T 波。

```text
ECG electrical activation ──> contraction ──> peripheral pulse arrival
心臟電活動                  收縮             末梢脈波抵達
PPG = optical baseline (DC) + pulsation (AC) + artifacts and noise
```

A simplified photodiode produces current I_photo = responsivity(λ) × received optical power; responsivity is in A/W. A transimpedance stage converts current into voltage, then filtering, ambient cancellation and ADC convert it into counts. Shot noise arises from discrete charge arrivals (ideal rms ≈ √(2qIB) over bandwidth B); thermal and amplifier noise add uncertainty. Larger LED current can improve some signal-to-noise conditions but also consumes power, changes operating point and may saturate the detector. Manufacturers' allowed currents and thermal/optical safety limits must be respected; raw amplitude is not physiological diagnosis.

光電二極體簡化 I_photo = 光響應度（A/W）× 接收光功率。跨阻級轉成電壓，再透過濾波、環境光消除及 ADC 數位化。散粒雜訊源於離散電荷到達（理想頻寬 B 內 rms 約 √(2qIB)）；熱及放大器雜訊增加不確定。較高 LED 電流在某些條件改善訊雜比，但耗電、改變工作點並可能飽和。應遵守廠商電流、熱與光安全限制；原始振幅不是生理診斷。

## 6.4 Pulse rate, periodicity and oxygen saturation / 脈率、週期及血氧

Pulse rate BPM = 60 f where f is periodic frequency in Hz; a mean inter-beat interval T gives approximate BPM = 60/T. Example: f = 1.625 Hz corresponds to 97.5 BPM; T ≈ 0.615 s. A spectrum is an estimate of dominant repetition rate over a time window, not a beat-by-beat rhythm classification. It can miss irregularity, select a harmonic or follow artifact.

脈率 BPM = 60 f；平均搏間期 T 約換算 60/T。1.625 Hz 對應 97.5 BPM，週期約 0.615 秒。頻譜估計一段內的主重複頻率，非逐搏心律分類，可能漏掉不規則或選到諧波及干擾。

Functional oxygen saturation is related to oxyhemoglobin divided by oxyhemoglobin plus deoxyhemoglobin (under the usual two-species functional definition). Clinical pulse oximetry uses wavelength-dependent absorption changes, often introducing the ratio of ratios:

```text
R = (AC_red / DC_red) / (AC_IR / DC_IR)
SpO₂ ≈ f_calibrated(R)
```

An empirical calibration and a validated optical device are required; scattering, dyshemoglobins, low perfusion, motion, pigmentation, external light and nail products may affect accuracy. The two-species expression omits other hemoglobin species; arterial co-oximetry can measure hemoglobin species in a blood sample. Clinical pulse-oximeter performance must be assessed using accepted reference methods and the intended population. Do not derive a blood oxygen value from the project's red/IR counts, a generic linear formula, the BPM, or agreement of red and IR frequencies.

功能性血氧飽和度通常指氧合血紅素占氧合加去氧血紅素之比。臨床脈搏血氧利用不同波長吸收變化的比值之比 R，再透過實證校準函式估計。散射、異常血紅素、低灌流、動作、色素、外光及指甲產品可能影響準確度；兩物種模型未計其他血紅素型態，動脈血液共氧測定可量多種血紅素。臨床性能需對參考方法及目標族群確效。不可把專案紅外／紅光計數、通用線性公式、BPM 或雙通道頻率一致換算血氧值。

**Related engineering concepts, not implemented:** PPG-derived pulse rate variability differs from ECG-derived heart rate variability, especially with motion/irregular beats; pulse transit time research needs synchronized reference landmarks and is not equivalent to cuff blood pressure. The project is not a respiratory-rate, HRV, ECG, BP or SpO₂ system.

**相關工程概念（未實作）：** PPG 脈率變異與 ECG 心率變異不同，尤其動作及不規則搏動；脈波傳遞時間需同步參考點研究，不等同袖帶血壓。本專案非呼吸率、HRV、心電、血壓或血氧系統。

## 6.5 Artifact mechanisms and reference comparison / 干擾機制與參考比對

- Motion changes the emitter–tissue–detector optical path, sometimes generating a periodic signal near pulse frequencies.
- Contact pressure can alter perfusion and optical coupling. Too little coupling leaks ambient light; variable pressure causes baseline drift.
- Ambient light and torch may change the detector baseline or saturate it.
- White paper can increase counts without any blood or pulsation, as demonstrated by the bench.
- Poor perfusion and individual optical characteristics can affect both amplitude and acceptance. Selection of only stable windows can bias evaluation.

- 動作改變發光器－組織－探測器光路，有時產生接近脈率頻帶的週期。
- 接觸壓力影響灌流及光耦合；過弱耦合漏外光，變動壓力使基線漂移。
- 環境光與手電筒可改變基線或造成飽和。
- 白紙無血無脈搏也會增高計數，桌面測試已示範。
- 低灌流及個人光學特性影響振幅及通過率；只選穩定視窗可能偏倚評估。

Appropriate analytical validation could pair seated optical recordings with time-aligned ECG-derived rate or an appropriate independently validated pulse reference, defining whether the intended target is electrical heart rate or peripheral pulse. Include motion, different contact and demographic/physiological conditions in a safe approved protocol, report error and missingness separately. ECG reference does not itself validate SpO₂. The recorded 97.5 BPM median is an unreferenced estimate, not a conclusion about the participant's health.

分析確效可將坐姿光學資料與時間對齊心電率或適當獨立驗證脈搏參考配對，先定義欲量電心率或末梢脈率。安全核准流程中納入動作、接觸及人口與生理條件，分別報告誤差與缺值。心電參考本身也不能驗證血氧。記錄中位數 97.5 BPM 為無獨立參考的估計，不代表受試者健康狀態。

**Review / 複習:** Why could both wavelengths have the same artifactual peak? Why is a ratio of ratios insufficient without calibration? 為何雙波長可能有相同干擾峰？為何無校準的比值之比不足以量血氧？

**Reading / 閱讀:** [Allen, PPG review (2007)](https://doi.org/10.1088/0967-3334/28/3/R01), [Jubran, Pulse oximetry (2015)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4504215/), [Bent et al., wearable optical HR errors](https://doi.org/10.1038/s41746-020-0226-6), [FDA pulse oximeters](https://www.fda.gov/medical-devices/products-and-medical-procedures/pulse-oximeters), [MAX30100](https://www.analog.com/en/products/max30100.html).
