# 7. Digital signal processing: from raw optical counts to BPM
# 7. 數位訊號處理：從光學原始計數到每分鐘脈搏

[Contents / 目錄](../) · [Previous / 上一章](06-cardiovascular-optics.md) · [Next / 下一章](08-firmware-and-communication.md)

**Objectives / 目標:** Derive sampling, filtering, windowing and spectral estimation; audit every quality gate in the published pulse algorithm. 推導取樣、濾波、加窗與頻譜估計，逐項核對公開脈搏算法的品質限制。

## 7.1 Continuous to discrete / 連續到離散

An analog signal x(t) sampled at T_s seconds yields x[n] = x(nT_s) for ideal uniform sampling, f_s = 1/T_s. Quantization maps amplitudes to codes and time discretization creates periodic spectral replicas. To illustrate aliasing, a 99 Hz sinusoid sampled at 100 Hz appears at 1 Hz in evenly spaced samples; one cannot distinguish them using that sequence alone. Front-end anti-alias bandwidth and timestamp checking matter. In practice x[n] contains physiology plus baseline drift, artifact and quantization/electronics noise. Removing trend or high frequency reduces certain artifacts but cannot guarantee physiological origin.

理想均勻取樣 x[n] = x(nT_s)，f_s = 1/T_s。量化將振幅轉成碼，時間離散造成頻譜週期複本。例如 99 Hz 正弦以 100 Hz 均勻取樣會呈現 1 Hz，單靠序列無法區分。前端抗混疊頻寬及時戳檢查重要。實際訊號由生理、漂移、干擾及量化電子雜訊組成，去趨勢或高頻只能減少部分干擾，不能證明生理來源。

## 7.2 Buffer, missing data and cadence / 緩衝與缺值、更新間隔

The published [Pulse.java](../../../android/Pulse.java) maintains two 800-element double rings, one timestamp ring, a write index and count. The next array position overwrites the oldest element after the ring fills. Samples arrive with a sequence ID, device microsecond counter, IR and red numbers and a motion flag. Unsigned elapsed time is reconstructed by (new − old) & 0xffffffffL to handle a 32-bit microseconds wrap (~71.58 minutes); nonconsecutive sample IDs, zero interval or interval >40,000 µs reset the window. Motion resets the window. IR <1000, red <500 or either ≥65530 resets as CONTACT. Thresholds are empirical raw-count quality tests, not clinical limits.

公開 Pulse.java 維護兩組 800 元素 double 環形陣列及時間環形陣列、寫入索引與筆數。填滿後新樣本覆蓋最舊。每筆含序號、裝置微秒、IR、紅光及動作旗標。使用 32 位元遮罩求無號時間差，處理微秒計數器約 71.58 分鐘回繞。序號不連續、間隔零或 >40,000 µs 清空；動作清空；IR <1000、紅光 <500 或任一 ≥65530 清空並標 CONTACT。這些是原始值經驗品質門檻，非臨床界值。

The code evaluates when count reaches 800 and every additional 100 valid readings. f_s = 799 × 10⁶ / elapsed_us between first and last samples; must be strictly >95 and <105 Hz. At 100 Hz, 800 readings span 7.99 s between endpoints, with nominal 8-second support and 1-second stride. 700/800 = 87.5% input sharing between successive checks. Rejected windows and restart periods are not equivalent: a rejected scheduled check is counted, while after reset the system must collect new data before checking again.

達 800 筆且每增加 100 有效筆數時估計。以首末 799 間隔計算 f_s，必須嚴格介於 95–105 Hz。100 Hz 下首末相隔 7.99 秒，名義八秒資料支援、每秒一更新；相鄰檢查共享 700/800 = 87.5% 輸入。被拒的已排程視窗與重收集期不同：前者計入檢查數，重設後需重新累積才檢查。

## 7.3 Moving averages and baseline subtraction / 移動平均與基線扣除

For an odd width M = 2k+1, a centered moving average is MA_M[n] = Σ_{j=−k}^{k} x[n+j]/M. Its response is sin(ωM/2)/(M sin(ω/2)) for the centered index (with limiting value 1 at ω=0). The short 11-sample average reduces some high-frequency noise; the 101-sample average tracks slower baseline. Their difference y[n] = MA_11[n] − MA_101[n] has zero response at DC, with a non-ideal frequency-dependent passband. It is not an ideal bandpass and may alter amplitude and waveform shape.

奇數寬度 M 的居中移動平均為相鄰樣本平均，頻率反應如上，DC 極限為 1。11 筆短平均減少部分高頻雜訊，101 筆長平均追蹤慢基線，兩者相減在 DC 為零、具非理想頻帶，非理想帶通濾波器，可能改變振幅及波形。

Use prefix sums S[0]=0, S[i+1]=S[i]+x[i]. Any inclusive range a…b sums to S[b+1]−S[a] in constant time after O(N) construction. The published filter unwraps the ring chronologically, computes y for indices 50…749 (700 samples), avoiding edge extrapolation. At nominal 100 Hz, averages span about 0.11 s and 1.01 s; the output support is ~7 s. All required data have already arrived when the retrospective window is computed. A centered filter cannot output the newest sample without waiting for its right-side neighbors.

前綴和建立後可 O(1) 查任一區間總和。公開濾波器依時間攤開環形陣列，計算索引 50…749 共 700 筆，避免邊界外插。100 Hz 下短長平均約 0.11、1.01 秒，輸出約七秒。回溯視窗計算時所需資料已到齊；居中濾波不能於最新樣本立即輸出、需等右側樣本。

RMS = √(Σy²/700). The filter rejects either channel if RMS <3 counts, RMS >0.04 × raw mean, or peak absolute y >4.5 × RMS. These detect weak variation, excessive fractional modulation or sharp transients; they can also exclude legitimate physiology. The two filtered vectors then require dot(x,y) ≥ 0.75√(dot(x,x)dot(y,y)). This is a normalized inner product (cosine similarity), not necessarily Pearson correlation because no additional demeaning is performed. Same-frequency artifacts can pass both checks.

RMS 為均方根。任通道 RMS <3、RMS >原始均值 4%、或最大絕對值 >4.5 RMS 即拒絕。這些可偵測微弱變化、過大相對調變或尖峰，也可能排除真實生理。濾波向量需正規化內積 ≥0.75；因未額外去均值，不必然等於 Pearson 相關。同頻干擾可能通過。

## 7.4 Spectral analysis / 頻譜分析

The discrete-time Fourier projection at normalized ω is X(ω) = Σ_{n=0}^{L−1} x[n]exp(−jωn), with j²=−1. The ordinary DFT evaluates equally spaced bins k f_s/L; FFT efficiently computes those bins, O(L log L). A rectangular finite window creates spectral leakage when a tone is not bin-centered. The Hann taper w[n] = 0.5−0.5cos(2πn/(L−1)) lowers sidelobes but broadens the main lobe; it reduces leakage at the expense of resolution and amplitude scaling.

離散時間傅立葉投影為複數指數加權和；DFT 評估等距頻格 k f_s/L，FFT 為有效 O(L log L) 實作。有限矩形視窗遇非整頻格產生頻譜洩漏。Hann 加窗降低旁瓣但加寬主瓣，以解析力及振幅尺度交換較低洩漏。

Goertzel evaluates selected frequencies via a real-valued recurrence, convenient for a small targeted set of frequencies. For ω = 2π·BPM/(60 f_s) let s[n] = x_w[n]+2cos(ω)s[n−1]−s[n−2] with zeros at startup. After L samples, power P = s[L−1]² + s[L−2]² − 2cos(ω)s[L−1]s[L−2]. The app sweeps 45…180 BPM inclusive (136 candidates) for each channel, choosing the largest P. It keeps the peak only if 2P > 0.26 L × Σ x_w[n]². This spectral concentration test is an empirical quality criterion, not a formal probability.

Goertzel 透過實數遞迴評估特定頻率，適合目標頻帶。公開程式每通道搜尋 45…180 BPM 共 136 候選，以最大功率選峰，且 2P >0.26 L × 加窗平方和才通過。此為經驗頻譜集中度門檻，非正式機率。

At f_s=100 Hz and L=700, ordinary Fourier spacing ≈0.143 Hz or 8.57 BPM. A 1 BPM search grid samples the finite-duration spectrum more densely, not independently resolved bins; exact-frequency estimates may be closer for high-SNR stable signals, but grid step does not establish accuracy. At 90 BPM, ω≈0.09425 rad/sample. If IR peak is 96 BPM and red 99 BPM, the code accepts their 3 BPM difference and integer rounds (96+99+1)/2 = 98. A gap >4 BPM rejects them.

100 Hz、700 筆下普通傅立葉頻格約 0.143 Hz 或 8.57 BPM。1 BPM 搜尋是更密取樣有限頻譜，非獨立解析頻格；高訊雜比穩定訊號或可更精準估頻，但搜尋間格非準確度。90 BPM 的 ω 約 0.09425 rad/sample。IR 96、紅光 99 差三，程式整數四捨五入為 98；相差 >4 則拒絕。

## 7.5 State machine and quality gate / 狀態機與品質管制

```mermaid
flowchart TD
 A["Receive sample 接收資料"] --> B{"Sequence / timing valid?"}
 B -->|No| C["Clear old buffer: GAP"]
 B -->|Yes| D{"Motion / contact valid?"}
 C --> D
 D -->|No| E["Reset: MOTION or CONTACT"]
 D -->|Yes| F["Append valid sample"]
 F --> G{"800 samples and scheduled update?"}
 G -->|No| H["Collect or retain last accepted display"]
 G -->|Yes| I{"95 < fs < 105 + 2 channel checks"}
 I -->|Fail| J["GAP or WEAK; no BPM"]
 I -->|Pass| K{"Valid peaks within 4 BPM?"}
 K -->|No| J
 K -->|Yes| L["STABLE; rounded mean"]
```

The app also tests motion: accelerometer abs(m−9.81)>1.2 m/s² or gyro magnitude >0.3 rad/s extends a 0.5 s motion exclusion. The host watchdog clears the display after >1 s no UNO data (checks every 250 ms). These are empirical engineering rules; unknown orientation/motion or subtle local fingertip movement can still contaminate. Stable inter-check display gets updated at scheduled checks; contact/gap clears immediately in data processing. In the code, a sequence gap clears the old buffer and may still accept the new valid sample as the first of the restart.

程式另依加速度偏離 9.81 >1.2 m/s² 或角速度 >0.3 rad/s，延長 0.5 秒動作排除。主機看門狗每 250 ms 檢查，UNO 資料 >1 秒未到會清顯示。屬經驗工程規則，局部指尖動作仍可能干擾。檢查間保留上次有效值，接觸或缺號在資料處理時清除。序號缺口清舊緩衝，但新有效樣本可作重新收集第一筆。

## 7.6 Interpretation and computational cost / 解讀及運算成本

![Pulse pilot / 脈搏試驗](../../../figures/pulse.png)

At every scheduled evaluation, two 136 × 700 frequency sweeps require approximately 190,400 recurrence steps plus filtering and checks. Ring storage is O(800); prefix sums avoid recomputing windows quadratically. This computation is run on Android; benchmarking UI-thread load, allocation and battery cost is a future task. 32/34 = 94.12% acceptance in one seated recording is not 94% clinical accuracy. Overlapping windows are highly dependent, no reference was acquired, and collection/contact downtime is distinct from rejected checks. Java replay agreement on 4,703 rows verifies consistency with exported algorithm outputs only.

每次兩通道 136 × 700 掃描約 190,400 遞迴步，另有濾波與品質檢查，環形存儲 O(800)，前綴和避免視窗平方重算。Android 執行，介面執行緒負載、配置與耗電需日後評估。一次坐姿 32/34 = 94.12% 通過率不是 94% 臨床準確率。重疊視窗高度相依，無參考，重收集／接觸停機與檢查拒絕不同。4,703 筆 Java 回放僅證明匯出算法一致。

**Review / 複習:** Why can't a 1-second display update be an independent 1-second measurement? What would be a fair experiment for comparing an FFT and Goertzel implementation? 為何每秒更新非獨立一秒量測？如何公平比較 FFT 與 Goertzel？

**Reading / 閱讀:** [Pulse.java](../../../android/Pulse.java), [Goertzel frequency detection](https://www.mstarlabs.com/dsp/goertzel/goertzel.html), [Allen PPG review](https://pubmed.ncbi.nlm.nih.gov/17322588/), [PhysioNet ECG/PPG exercise dataset](https://www.physionet.org/content/wrist/1.0.0/) (external example, not used here).
