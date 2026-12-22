# 4. Inertial sensors, kinematics and pattern recognition
# 4. 慣性感測、運動學與模式辨識

[Contents / 目錄](../) · [Previous / 上一章](03-clinical-falls.md) · [Next / 下一章](05-electrical-and-light.md)

**Objectives / 目標:** Explain MEMS sensing, reference frames, noise and filtering; reproduce the exact motion features and interpret the classifier. 說明微機電感測、座標系、雜訊與濾波，重現專案特徵及解讀分類器。

## 4.1 Accelerometers / 加速度計

A MEMS (microelectromechanical system) accelerometer has a small proof mass suspended by flexures. Acceleration produces relative displacement; changes in differential capacitance can be converted to voltage and digitized. A simplified spring-mass-damper equation is m x'' + c x' + kx = −m a. Below its resonance and after calibration, displacement is approximately proportional to acceleration. Real devices have noise density, bandwidth, bias, temperature sensitivity, scale-factor error, cross-axis sensitivity and finite range.

微機電加速度計內部具有由彈性結構懸吊的微小質量塊。加速度產生相對位移，差動電容改變可換成電壓並數位化。簡化彈簧質量阻尼模型為 m x'' + c x' + kx = −m a。在低於共振頻率且校準後，位移約與加速度成正比。實際裝置有雜訊密度、頻寬、偏移、溫度敏感、比例誤差、跨軸敏感及有限量程。

An accelerometer measures specific force rather than position. Android TYPE_ACCELEROMETER reports three components in m/s², including the gravity-related static response. A stationary tablet on a table has magnitude approximately 9.81 m/s², not zero; in ideal free fall the sensor reads approximately zero. TYPE_LINEAR_ACCELERATION is a different Android sensor product with gravity compensation, not the input used here. A device under constant velocity is not distinguishable from a stationary device using ideal acceleration alone.

加速度計量的是比力而非位置。Android TYPE_ACCELEROMETER 以 m/s² 回傳含重力相關靜態反應的三軸值。靜放桌面向量大小約 9.81 m/s²，而非零；理想自由落體反應約零。TYPE_LINEAR_ACCELERATION 是另一種已補償重力的感測輸出，並非本專案輸入。單靠理想加速度無法區分等速運動與靜止。

## 4.2 Gyroscopes / 陀螺儀

A MEMS vibratory gyro senses Coriolis acceleration (proportional to 2 Ω × v) acting on a driven vibrating mass. Its output is angular rate in rad/s. With a fixed-axis constant rate, Δθ = ωΔt; for general 3-D rotation, quaternion or rotation-matrix integration is needed. Bias integrates into angle drift. The repository uses angular-speed magnitude as a descriptor; it does not integrate gyroscopes into accurate absolute orientation.

振動式 MEMS 陀螺儀感測驅動振動質量塊的科氏加速度（與 2 Ω × v 成正比），輸出角速度 rad/s。固定軸等角速率可用 Δθ = ωΔt；三維旋轉則需四元數或旋轉矩陣積分。偏移會累積成角度漂移。儲存庫以角速度大小為特徵，沒有積分求得準確絕對姿態。

A sensor fusion filter may combine accelerometer tilt, gyro dynamics and, when suitable, magnetometer heading. Complementary filters blend frequency responses; Kalman-style filters use a motion model and noise covariance to update a state estimate. In this project, the word **combined** means combining two feature sets in a classifier—not a Kalman orientation estimate or a fusion of falls, pulse and lux.

感測融合可結合加速度傾斜、陀螺儀動態及適當情況下磁力計航向。互補濾波結合不同頻率反應，卡爾曼類濾波利用運動模型及雜訊共變異更新狀態。本專案「合併」指分類器結合兩組特徵，而非卡爾曼姿態估計或跌倒、脈搏與照度融合。

## 4.3 Reference frames / 座標系

Android defines device-fixed x, y, z axes (screen right, screen top, out of screen for its natural orientation). SensorEvent axes should be interpreted using the documented sensor frame, not assuming screen auto-rotation changes the readings. A world coordinate frame may instead use vertical and horizontal directions. With orthogonal rotation R, ||R v||² = vᵀRᵀRv = ||v||². Magnitude is invariant to coordinate rotation of the same vector; actual bag displacement and changes in sensor motion are not removed.

Android 設備固定座標 x、y、z（自然方向螢幕右、上、向外）。應依感測事件定義解讀，不假定畫面旋轉會改變讀值。世界座標可用垂直與水平。正交旋轉 R 滿足長度不變，但背包實際位移及感測器動作改變不會被此方法消除。

**Example / 算例:** v = (3, 4, 0) m/s² has magnitude 5 m/s². Rotating axes by 90° gives (−4, 3, 0), still 5. Rotating a moving bag could change the underlying acceleration and angular velocity. 向量旋轉後長度仍為 5，但實際移動背包會改變原物理運動。

## 4.4 Sampling and timing / 取樣與時序

The Android app requests 20,000 µs sensor delay (nominal 50 Hz), but delivery intervals may vary. The legacy pilot reported acceleration near 52 Hz. From monotonically increasing timestamps, estimate fₛ = (n−1)/(t_last−t_first) in Hz. Examine gaps, median interval, jitter and missing samples per channel. Accel and gyro events arrive independently; their rows need not align. Never pair rows purely by their row numbers. Interpolation needs a common time base and an explicit maximum gap.

程式要求 20,000 µs 感測延遲（名義 50 Hz），實際傳遞間距可變，早期試驗約 52 Hz。可用單調遞增時間戳估算取樣率，另檢查每通道缺值、間隔中位數、抖動與缺樣。兩感測器獨立事件，不可僅依資料列配對。插值需共同時間基準及最大容許缺口。

Nyquist sampling requires the sampling rate to exceed twice the highest retained signal frequency for ideal band-limited signals. Anti-alias filtering should precede downsampling. Digital filtering after aliasing cannot generally reconstruct the original high-frequency component. For real-time algorithms, centered smoothing uses future samples relative to a point, so its latency must be accounted for.

奈奎斯特取樣對理想限頻訊號要求取樣率高於保留最高頻率兩倍。降採樣前應先抗混疊濾波；混疊後通常不能恢復原高頻。即時算法若使用居中平滑，需計入相對於時間點的未來樣本等待。

## 4.5 Exact features / 確切特徵

For each sensor independently, let mᵢ = √(xᵢ²+yᵢ²+zᵢ²). Compute μ = Σmᵢ/n and σ = √(Σ(mᵢ−μ)²/n). This is population SD, not the sample SD with n−1. Sort m in ascending order and let r = 0.95(n−1), j = floor(r), α = r−j. P95 = m[j] + α(m[ceil(r)]−m[j]). Four inputs are ordered as acc_SD, acc_P95, gyro_SD, gyro_P95 ([Model.java](../../../android/Model.java)).

分別計算各感測器向量大小。平均 μ，標準差使用 n 分母而非 n−1。排序後用零起算第 0.95(n−1) 位置線性內插取得 P95。四項依加速度 SD、P95、角速度 SD、P95 排列。

**Worked example / 算例:** vector magnitudes [9, 9, 10, 10, 12] m/s² yield μ = 10, σ = √(6/5) ≈ 1.095, P95 = 10 + 0.8(12−10) = 11.6. A single extreme transient raises SD and may influence P95; neither metric conveys temporal order. 序列打亂不改變 SD 與 P95，因此無法單靠它們辨識動作先後、步態相位或突發跌倒。

Standardization zⱼ = (xⱼ−μ_train,ⱼ)/σ_train,ⱼ places features on comparable scales. The Java deployed direction score is:

```text
s = -0.08453598
    - 1.0528928  * (acc_SD   - 1.07199324) / 0.06056662
    + 1.13077362 * (acc_P95  - 11.89594062) / 0.23930012
    - 0.51426087 * (gyro_SD  - 0.41351793) / 0.05731992
    - 0.37934331 * (gyro_P95 - 1.25113232) / 0.17168491
ascent if s > 0; otherwise descent
```

This is a linear decision boundary in standardized feature space (logistic-regression form); it is not an acceleration threshold for a fall. The app reports only after a completed non-demo trial if BOTH sensors have at least 250 events, acc_SD > 0.3 and gyro_SD > 0.05. At nominal 50 Hz, 250 events represent roughly five seconds per channel, but a complete walk can be longer. Direction is manually chosen before starting; the model's later direction estimate does not trigger the initial reminder.

此為標準化特徵空間中的線性分類邊界（邏輯斯迴歸形式），不是跌倒加速度門檻。非示範行程完成後，兩感測器皆至少 250 筆且加速度 SD > 0.3、角速度 SD > 0.05 才顯示估計。50 Hz 下 250 筆約需五秒，但完整行程可更長。開始前由使用者選方向，事後方向估計不觸發初始提醒。

## 4.6 Counting steps and recognizing activity / 計步與動作辨識

A generic step detector may smooth acceleration magnitude, subtract baseline, find local maxima/troughs with prominence thresholds and enforce a minimum interval to avoid duplicate detections. Cadence = 60 × number of steps / duration in seconds (when the counting interval is defined consistently). Step time is obtained from adjacent validated events. Harmonics, landings, pauses, handrail adjustments and bag oscillation can produce false peaks. A detector tuned on one session may fail on new participants. The early four-walk count experiment was separate from the current Java direction estimator; do not infer a production streaming counter.

一般計步器可平滑加速度大小、扣除基準、找具有顯著度的局部峰谷，並設定最小間隔避免重複。步頻為 60 × 步數 / 秒數（須一致定義時間區間），步時由相鄰獨立驗證事件取得。諧波、平台、停頓、扶手調整及包包擺動可造成偽峰。一個場次調整的偵測器未必適用新個案。早期四趟計步實驗與目前 Java 方向分類器不同，不可視為即時商用計步。

For activity recognition beyond two classes, add level walking, sitting, standing, turns, elevators, stopped/unknown and non-use data before training. Specify segment boundaries and online causal windows, report transition latency and false activations per hour, not just accuracy on presegmented stairs. Group split by person/session/site is essential to avoid inflated scores.

若做超過兩類的動作辨識，訓練前需加入平地走路、坐立、轉彎、電梯、停止或未知及未使用裝置資料。明定分段及即時因果視窗，報告轉換延遲與每小時誤啟動，不能只看預切樓梯準確率。應依個案、場次與場域分組切分以避免分數虛高。

**Review / 複習:** What information is lost by taking a norm? Why is double integration of biased acceleration unreliable for height? 取向量大小會失去何種資訊？有偏差加速度二次積分為何難以估計高度？

**Reading / 閱讀:** [Android motion sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion), [SensorEvent API](https://developer.android.com/reference/android/hardware/SensorEvent), [legacy methods](../../../legacy.md).
