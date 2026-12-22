# 8. Embedded systems, buses, sampling clocks and communications
# 8. 嵌入式系統、匯流排、取樣時鐘及通訊

[Contents / 目錄](../) · [Previous / 上一章](07-digital-signal-processing.md) · [Next / 下一章](09-android-and-iot.md)

**Objectives / 目標:** Understand microcontroller acquisition, ADC versus optical digital interface, USB addressing/framing, buffering, clock domains and data loss. 理解微控制器擷取、類比及光學數位介面、USB 尋址與框架、緩衝、時鐘域及資料遺失。

## 8.1 Microcontroller architecture / 微控制器架構

The Arduino UNO Rev3 uses an ATmega328P microcontroller with integrated CPU, program flash, SRAM, EEPROM, timers, GPIO, 10-bit ADC and serial peripherals, plus a USB-to-serial bridge on the classic board. Program memory stores firmware; SRAM holds volatile buffers and stack; EEPROM is nonvolatile with finite write endurance. The CPU runs a repeated acquisition loop or interrupt-driven tasks. A timer schedules work; an interrupt signals a hardware event. Blocking serial writes or long delays can cause acquisition backlog. The public repository contains Android decoding and aggregate evidence; the exact UNO firmware and hardware revision should be checked from the experiment record rather than assumed from the host parser.

UNO Rev3 以 ATmega328P 微控制器為主，含 CPU、程式 flash、SRAM、EEPROM、計時器、GPIO、10 位 ADC、序列週邊，經典板另有 USB 序列橋接。程式記憶體存韌體，SRAM 存揮發緩衝與堆疊，EEPROM 非揮發但寫入壽命有限。CPU 以循環擷取或中斷工作；計時器排程，中斷通知硬體。阻塞式序列輸出或長延遲會積壓。公開庫含 Android 解碼及彙總證據，確切 UNO 韌體與硬體版本需核對實驗紀錄，不可從主機解析器推定。

GPIO digital input thresholds are voltage-domain dependent. Analog inputs use the ADC; a digital optical front end (such as MAX30100) sends conversion codes rather than analog voltage on its data bus. A FIFO (first in, first out) stores samples until the host reads them. Data acquisition must separate actual sensor sample generation from read-out events.

GPIO 高低邏輯門檻與電壓域有關。類比端用 ADC；數位光學前端（如 MAX30100）以數位匯流排傳轉換碼，非類比電壓。FIFO 先進先出儲存樣本至主控讀取，需區分真正產生樣本時間與讀出時間。

## 8.2 I²C principles / I²C 原理

I²C consists of SDA (data) and SCL (clock) lines, generally open-drain with pull-up resistors. Devices pull low and release high; the controller sends START, address plus read/write bit, and bytes with ACK/NACK before STOP or repeated START. A register read often writes the register address then reads returned data. Pull-up resistance and bus capacitance determine rise time (first-order RC), while too-low resistance increases sink current. Check actual device logic-level limits, module schematic and bus timing. A 7-bit address is not the same as the 8-bit address-plus-direction byte. Communication errors should be reported, not silently treated as zeros.

I²C 由 SDA 資料、SCL 時鐘組成，常為開漏搭上拉電阻，拉低或釋放高。控制器送 START、位址與讀寫位、資料位元組及 ACK/NACK，再 STOP 或重啟。暫存器讀取常先寫位址後讀資料。上拉與電容決定 RC 上升時間，阻值過小增加下拉電流。須核對邏輯域、模組電路及時序。7 位位址與含方向的 8 位元組不同；通訊錯誤不得默默轉零。

MAX30100 manufacturer documentation describes programmable sampling rate, LED current and ADC resolution depending on pulse width, power supplies, FIFO and ambient cancellation. The app expects red/IR values in a six-column stream and a measured sample rate near 100 Hz. The code's expectation does not prove exact sensor configuration or timing. The chip is listed obsolete by its manufacturer; substitutes differ in registers, FIFO, power and optical response and require new validation.

廠商文件說明 MAX30100 可設取樣率、LED 電流、隨脈寬變化之 ADC 解析度、電源、FIFO 及環境光消除。程式期待六欄紅光／紅外資料及約 100 Hz。此期待不證明實際暫存器設定及時序。廠商已標示晶片停產，替代品暫存器、FIFO、電源及光學反應不同，須重新驗證。

## 8.3 UART, USB CDC and data framing / UART、USB CDC 及資料框架

UART sends asynchronous serial characters with agreed baud, start/data/stop and optional parity bits. At 115,200 baud, 8 data bits, no parity, 1 stop bit (8N1), ideal payload capacity is ~11,520 bytes/s because each byte takes 10 line bits. An illustrative 40 ASCII bytes/row ×100 rows/s=4,000 bytes/s, ~35% of capacity, ignoring overhead and stalls. USB uses packet transactions, not UART-style character boundaries; the UNO bridge exposes a CDC-compatible interface. One USB transfer may contain part of a line, multiple lines or an empty response. Application framing must reconstruct records.

UART 以共同鮑率、起始／資料／停止及可選同位位元非同步傳字元。115,200 baud、8N1 時每位元組 10 線位，理想約 11,520 bytes/s；若每列假設 40 字元且每秒 100 列，4,000 bytes/s 約 35%，尚未計開銷停滯。USB 採封包交易，非 UART 字元界線，UNO 橋接 CDC 相容介面。一個 USB 交易可含部分列、多列或空回應，應用層需重組。

Android source selects UNO vendor ID 9025 (0x2341) and product ID 67 (0x0043), requests user USB permission and opens the control/data interfaces (classes 2/10), finds bulk IN endpoint, sends CDC line coding and control-line requests and reads 64-byte chunks with 300 ms timeout in a background thread. Line coding bytes encode 115,200 little-endian and 8N1. It accumulates characters until LF/newline with bounded line length and regex of six nonnegative integer columns; lines with ERROR prefix end acquisition. Other USB boards or clones may use different identifiers/protocols.

Android 選 VID 9025、PID 67 的 UNO，請求 USB 權限並開啟控制／資料介面（類別 2/10），找 bulk IN 傳輸端點，送 CDC 線路設定與控制訊號請求，在背景執行緒以 300 ms 超時讀 64 位元組。線路設定以小端序編碼 115,200、8N1。累積字元至 LF，限制字串長度並用正則驗證六欄非負整數；ERROR 開頭終止。其他板或相容板可能有不同識別碼及協定。

| Wire field / 線路欄位 | Type / 型態 | Meaning / 意義 |
|---|---|---|
| sample | integer | Sequence counter / 序號 |
| read_us | integer | Device read timestamp µs / 裝置讀取微秒 |
| ir_raw | integer | IR digital count / 原始紅外光計數 |
| red_raw | integer | Red digital count / 原始紅光計數 |
| ldr_a1 | integer | A1 ADC reading / A1 ADC 計數 |
| fifo_pending | integer | FIFO-related pending field / FIFO 待處理欄位（須核對韌體精確定義） |

Illustrative record, not experimental data: `42,420000,11000,3300,827,0`. The parser consumes decimal ASCII and explicitly uses seq, timestamp, red/IR and LDR values. It stores the FIFO field but does not enforce a FIFO-pending limit in this reader. A future protocol should reserve version, valid ranges, packet CRC/length, device identity and explicit status bits; validate overflow and malicious/malformed input. Neither USB transport reliability nor regex proves the signals are physiologically trustworthy.

示意列非實測值。解析十進位 ASCII，使用序號、時間、紅外／紅光及 LDR；存 FIFO 欄位但目前讀取器未強制 FIFO 門檻。未來協定可加入版本、合法範圍、CRC／長度、裝置識別及狀態位，驗證溢位與畸形資料。USB 傳輸可靠及正則通過皆不等於生理訊號可靠。

## 8.4 Timestamps and synchronization / 時戳與同步

A microcontroller has its own oscillator and monotonic counter. Android SensorEvent.timestamp is in ns in the elapsed-realtime time base; UNO arrival uses Android elapsedRealtimeNanos. The device read_us counter is in a different clock domain and may mark readout, not exact optical sample timing. Host arrival includes USB queueing, parsing and scheduling. An offset plus drift model t_host ≈ a·t_device + b can estimate alignment from repeated synchronization events; a single offset ignores drift. Unwrap counters before regression and distinguish wall-clock diary timestamps from monotonic sampling clocks.

微控制器有獨立振盪器及單調計數器。Android 感測 timestamp 單位 ns 採 elapsed-realtime 時基；UNO 到達用 elapsedRealtimeNanos，裝置 read_us 為不同時鐘域，可能是讀取而非實際光學取樣時間。主機接收包含排隊、解析與排程。可透過重複同步事件擬合偏移與漂移模型，單偏移忽略漂移；迴歸前需展開計數回繞，區分日誌日曆時間及單調取樣時鐘。

Worked example: if a clock's rate is 100 ppm fast (hypothetical), drift relative to a reference is 100×10⁻⁶×60 = 6 ms per minute, or 0.36 s per hour. At 100 Hz this is 36 sample intervals over one hour. Time alignment is essential for comparison with an external reference. A FIFO may produce near-identical host arrivals for physically distinct acquisition times; never estimate the waveform's sampling rate directly from USB arrival intervals without accounting for buffering.

假設時鐘快 100 ppm，每分鐘相對漂移 6 ms，每小時 0.36 秒，相當於 100 Hz 的 36 個間隔。與外部參考比較需對時。FIFO 可使不同取得時間的樣本幾乎同時到主機，故未考慮緩衝時不可直接以 USB 到達間隔估波形取樣率。

## 8.5 Robustness and observability / 韌性及可觀測性

The 4,703-row seated replay had six duplicate rows and one skipped sample ID at startup; checks should quantify duplicates, sequence gaps, FIFO, timing distributions and parser-invalid counts rather than silently drop them. Current pulse handling rejects sequence discontinuity, but light sample statistics follow accepted parser rows. USB reader stops if no valid six-column data for about seven seconds; the pulse watchdog suppresses stale values earlier. The app may exit or stop on interruption; verify cleanup with unplug/reconnect and timeout tests. For a future robust design, use a bounded queue, explicit backpressure/drop counters and transport status, keep raw immutable input, and distinguish acquisition loss from algorithm rejection.

4,703 列坐姿回放啟動有六筆重複及一缺號；應統計重複、缺號、FIFO、間距及解析錯誤，不可默默丟棄。目前脈搏遇序號不連續重設，光線統計依解析通過列。約七秒無六欄有效資料時 USB 讀取器停止，脈搏看門狗更早抑制陳舊值。中斷可能停止程式，應測拔插及超時清理。未來可採有界佇列、背壓／丟棄計數、通訊狀態及不可變原始資料，區分擷取遺失與算法拒絕。

**Review / 複習:** If one USB read ends halfway through a CSV line, how should the parser behave? Why are device clocks necessary for FFT timing? USB 讀取只收到半列時該如何解析？為何頻譜計時需裝置時間？

**Reading / 閱讀:** [Arduino UNO](https://store.arduino.cc/products/arduino-uno-rev3), [MAX30100 data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX30100.pdf), [Android USB host overview](https://developer.android.com/develop/connectivity/usb/host), [SensorEvent](https://developer.android.com/reference/android/hardware/SensorEvent), [Android source](../../../android/MainActivity.java).
