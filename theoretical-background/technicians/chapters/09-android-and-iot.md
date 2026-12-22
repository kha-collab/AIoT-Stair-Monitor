# 9. Computer science, Android architecture, IoT and human factors
# 9. 電腦科學、Android 架構、物聯網與人因工程

[Contents / 目錄](../) · [Previous / 上一章](08-firmware-and-communication.md) · [Next / 下一章](10-machine-learning.md)

**Objectives / 目標:** Trace the source architecture, thread and lifecycle choices, schema, UI states, privacy boundaries, and a possible wearable extension. 追蹤程式架構、執行緒與生命週期、資料模式、介面狀態、隱私及可能穿戴擴充。

## 9.1 Program responsibilities / 程式責任

[android/MainActivity.java](../../../android/MainActivity.java) orchestrates an Activity, programmatically builds the bilingual interface, manages sensor listeners, permissions, USB reads, TTS, camera torch, profile, manual trip log and export. [Pulse.java](../../../android/Pulse.java) is the signal-processing state machine. [Model.java](../../../android/Model.java) performs direction classification and binary survey model inference. [Stats.java](../../../android/Stats.java) computes period summaries. [convert.py](../../../android/convert.py) transforms model JSON into the binary asset and generates parity cases. Keep acquisition, inference, user actions and persistence separate when refactoring; ideally each has a defined input/output contract and injectable clock/reference for testing.

MainActivity 統籌 Activity、雙語介面、感測監聽、權限、USB、語音、相機手電筒、問卷、手動日誌及匯出；Pulse 為訊號狀態機，Model 為方向及問卷模型推論，Stats 為期間摘要，convert.py 把 JSON 轉二進位並產生一致性測試案例。重構應分開擷取、推論、使用者操作與儲存，最好各有輸入輸出契約及可注入時鐘／參考測試。

```mermaid
flowchart TD
 A["Activity created 啟動畫面"] --> B["Load model + local profile"]
 B --> C["Idle / ready"]
 C --> D["Start: mode + permissions + direction"]
 D --> E["Demo / IMU / UNO session"]
 E --> F["TTS + torch request"]
 E --> G["Sensors, USB, log, pulse"]
 F --> H["Finish or interruption"]
 G --> H
 H --> I["Stop sensors / request torch off"]
 I --> J["Qualifying direction result + export"]
 J --> C
 C --> K["Manual diary entry + score snapshot"]
 K --> C
```

Modes matter: demo is not a sensor recording; IMU-only uses tablet motion without UNO; UNO mode adds external optical and LDR streams. In the published implementation, manually selected direction controls speech and CSV labels; computed direction follows a qualifying completed walk. The torch is requested on speech start/error or a fallback path, not automatically based on LDR threshold. It is stopped on session end where possible; API failure still requires checking actual state. Android flash availability is optional in the manifest. A torch request must never be presented as confirmed illumination or a safety guarantee.

模式需區分：示範不感測錄製、僅 IMU 不需 UNO、UNO 另收光及 LDR。公開版手選方向控制語音與 CSV 標記，分析方向於符合條件的完整行程後才有。手電筒在語音開始／錯誤或備援路徑請求，不由 LDR 自動啟動。結束時儘可能請求關閉，API 失敗仍需核對實際狀態；manifest 不強制閃光燈硬體。請求不可呈現為已確定照明或安全保證。

## 9.2 Lifecycle, concurrency and deadlines / 生命週期、並行及期限

Android's UI thread processes views and callbacks; blocking it can delay updates. The USB reader runs on a new Thread and posts accepted parsed rows to the UI thread; sensor callbacks, log modifications, pulse processing and UI state interact there. A volatile active token identifies the current session so callbacks from a stale thread do not update a new session, a useful concurrency safeguard. It is not a substitute for systematic synchronization in more complex code. A handler posts the watchdog, torch fallback and 180-second session interruption. onPause stops active capture; onDestroy closes the database and shuts down speech, and attempts torch-off if needed.

Android UI 執行緒處理視圖及回呼，阻塞會延誤更新。USB 在新 Thread 讀取並將解析列發布至 UI，感測回呼、日誌修改、脈搏處理及介面狀態在該處互動。volatile active token 識別目前場次避免陳舊回呼修改新場次，但複雜程式仍需系統化同步。Handler 排程看門狗、手電筒備援及 180 秒中斷。onPause 停擷取，onDestroy 關資料庫及語音並視情況嘗試關燈。

Backpressure: if producer rate exceeds consumer service rate, queue grows; latency increases and memory can exhaust. A robust acquisition design would use one bounded queue per source, timestamp on arrival, process DSP off UI with an explicit drop policy, publish snapshots at a slower UI cadence, and record high-water mark and dropped data. Time-critical behavior must measure end-to-end latency rather than infer it from a nominal sampling frequency. Android is not a guaranteed hard-real-time system.

背壓：生產速率超出消費速率，佇列增大、延遲上升且可耗盡記憶體。韌性設計可每來源有界佇列、到達即予時戳、DSP 離開 UI 執行緒且明定丟棄策略、較慢更新介面快照並記錄佇列峰值及遺失。時間關鍵需量端到端延遲，非由名義頻率推導。Android 非保證硬即時系統。

## 9.3 CSV schema and data modeling / CSV 與資料模型

Published sensor CSV header:

```text
direction,android_ns,source,x,y,z,sample,read_us,ir_raw,red_raw,ldr_a1,fifo_pending,bpm,ppg_state
```

Records are union rows: acc/gyro use x,y,z and event timestamp; UNO rows use serial columns, receipt timestamp, optional BPM and state. Empty numeric fields are missing/not applicable, not zero. Device timestamp is not interchangeable with android_ns. A reliable ingestion script checks header/schema version, parses source-specific data, verifies allowed states, units and timestamps, preserves original row order and logs rejected input. CSV export is a user-directed document; it is not automatically uploaded.

資料列是合併模式：acc／gyro 用 x,y,z 及事件時間，UNO 用序列欄、到達時間、可選 BPM 與狀態。空數值是缺值／不適用，非零；裝置時間與 android_ns 不可互換。可靠匯入核對表頭、版本、來源格式、合法狀態、單位時戳、保留原順序及錯誤紀錄。CSV 為使用者指定匯出文件，不代表自動上傳。

SQLite diary table in the source: `trips(id INTEGER PRIMARY KEY, ts INTEGER, direction TEXT, falls INTEGER, injury TEXT, score REAL)`. The app stores input profiles in private SharedPreferences; a completed manually logged trip snapshots saved score. Sensor runs do not automatically become diary entries. A cleared clinical profile leaves past snapshots (as stated by dialog). Period averages are sum of non-null eligible saved scores divided by number scored; weekly start Monday, monthly first day, yearly first day, via local Calendar. Changing timezone may affect period boundaries. A missing score should remain missing, not zero; averaging repeated profiles weights frequent diary users rather than unique people.

SQLite 表如上；輸入問卷存於私有 SharedPreferences，手動完成行程保存已存問卷分數快照，感測試驗不自動進日誌。清除問卷不清既有快照（對話框有說明）。期間均值為非空合法分數總和除以已評分數；週一、每月第一天、每年第一天依本地 Calendar。時區變更可能影響期間；缺分應保留缺值。重複問卷平均會較重加權頻繁登錄者，而非獨立個人。

Proposed relational schema (future) separates Participant, Session, Sample, Window, SurveySnapshot, ModelVersion and ReferenceOutcome. Use opaque identifiers and foreign keys; keep consent and identifiers in different access domains. Record immutable software/version hashes and calibration IDs to enable traceability. Avoid associating a diary score with a sensor sample unless the linkage and research purpose are explicitly defined.

建議未來關聯式模式分 Participant、Session、Sample、Window、SurveySnapshot、ModelVersion、ReferenceOutcome，以匿名化識別碼及外鍵連結；同意與身份資料分權限域。記錄不可變軟體／版本雜湊及校準識別碼。除非研究目的與連結明確，不可將日誌分數與感測樣本連結。

## 9.4 Security and privacy / 資安及隱私

Local inference limits unnecessary network exposure but is not a complete privacy guarantee. Health-related answers, activity timestamps, location clues and fall history can identify or harm people if disclosed. Android private storage and disabled backup in the current manifest are protections, not proof of encryption, secure deletion or regulatory compliance. Exports can leave the private sandbox; destination, retention and sharing are user decisions.

本機推論減少不必要網路暴露，非完整隱私保證。健康回答、活動時間、位置線索及跌倒史洩漏可識別或傷害個人。Android 私有儲存及 manifest 禁備份為保護，但不證明加密、安全刪除或法規合規。匯出可離開私有沙箱，目的地、保存及分享由使用者決定。

Threat model / 威脅模型:

| Threat / 威脅 | Design mitigation for future deployment / 未來設計 |
|---|---|
| Lost tablet / 遺失平板 | OS lock, device encryption, access control, minimize retained data |
| Untrusted USB data / 不可信 USB | Input validation, bounded parsers, timeouts, reject impossible ranges |
| CSV shared accidentally / CSV 誤分享 | Export warning, user-chosen destination, de-identification, retention limits |
| Modified model/APK / 模型或 APK 被竄改 | Versioned checksums, controlled signing keys, reproducible builds, trusted distribution |
| BLE impersonation or replay / BLE 假冒與重播 | Authenticated pairing/protocol, freshness, session IDs, reject stale packets |
| Cloud exposure if added / 若加雲端 | TLS, authentication, role-based access, minimum logging, security review |

No real profiles, raw recordings, keys or personal data should enter public version control. Consent, purpose limitation, minimization and deletion policy should precede actual participant studies. A public source repository does not imply authorization to redistribute raw participant data.

真實問卷、原始紀錄、金鑰或個資不可放公開版本庫。收案研究前應有同意、目的限制、最小化與刪除政策。公開原始碼不代表可散布原始受試者資料。

## 9.5 Wearables and networking / 穿戴裝置與網路

Bluetooth Low Energy uses advertising for discovery; a central may connect to a peripheral and exchange attributes using GATT services and characteristics. Notifications can deliver samples without polling each value, subject to connection interval, MTU, availability and OS restrictions. A wearable-to-phone-to-tablet relay would add another clock, buffering, permission and battery domain. A packet should carry source, sequence, capture time, units, version and quality flags; receive time alone cannot establish acquisition sequence. Reconnect must invalidate old data and distinguish fresh from replayed packets. Watch sensors vary; wireless link success does not validate heart rate, light or fall prediction.

BLE 以廣播探索，中央裝置可連周邊並透過 GATT 服務、特徵交換屬性，通知可不逐筆輪詢，但受連線間距、MTU、可用性及 OS 限制。手錶至手機至平板中繼增加時鐘、緩衝、權限及電池域。封包含來源、序號、取得時間、單位、版本及品質；到達時間不能確立取得次序。重連需使舊資料失效、辨別新資料與重播。手錶感測器各異；無線連線成功不等於心率、光線或跌倒預測確效。

This chapter describes possible relay architecture, **not a feature independently demonstrated or represented by the current public Android snapshot**. In particular, do not infer direct Apple Watch–Android pairing, validated watch ambient light, or delivery of an installable app from background documentation. The public source's manifest and build scripts describe its actual functionality. Future changes should have their own versioned release evidence.

本章為可能的中繼架構，**並非當前公開 Android 快照已獨立展示或包含的功能**。尤其不能推定 Apple Watch 直接配 Android、已驗證手錶環境光或背景文件提供可安裝程式。公開原始碼 manifest 與建置腳本反映其現行功能，未來版本應附獨立發行證據。

An alternative cloud architecture may use message topics (e.g. MQTT publish/subscribe) or authenticated HTTPS APIs; store-and-forward manages outages while encryption and authorization protect transport and storage. Choose offline-first where latency, reliability and sensitive data make it appropriate. Connectivity loss must produce explicit unknown state, not stale normal.

另一雲端架構可用訊息主題（如 MQTT 發布／訂閱）或認證 HTTPS API，存後轉送處理斷線，加密與授權保護傳輸儲存。依延遲、可靠性及敏感資料選擇離線優先。連線失敗需顯示未知，非陳舊的正常。

## 9.6 Human factors and build process / 人因與建置

Use readable high-contrast multilingual text, meaningful no-data state, explicit manual direction, accessible interaction and distinction between requested/confirmed actions. Avoid demanding attention or handling while stair walking, or implying a cue guarantees safety. Assess audibility, comprehension, alert fatigue, false cues, delayed cues and interruption recovery while stationary or safely supervised. TTS is output; speech recognition is not required by this published feature.

應使用可讀高對比雙語文字、清楚無資料狀態、手動方向、無障礙互動並區分請求／確認動作。避免走樓梯時要求注意操作或暗示提示保證安全。靜止或安全監督下評估可聽、理解、警報疲乏、誤提示、延遲及中斷恢復。TTS 為輸出，本公開功能不需語音辨識。

The [build script](../../../android/build.sh) compiles Java against Android 35, D8 converts bytecode to DEX, aapt2 packages manifest/assets, zip adds classes.dex, zipalign prepares APK alignment, and apksigner signs a temporary key then verifies it. Each ephemeral key changes signing identity, so these are test builds, not a stable update channel. Verify APK provenance and signature before installing or distributing; consistent signing and versioning are needed for production distribution.

建置腳本以 Android 35 編譯 Java，D8 轉 DEX，aapt2 包裝 manifest／資產，zip 加 classes.dex，zipalign 對齊，apksigner 暫時金鑰簽署並驗證。每次臨時金鑰改變簽署身份，屬測試建置非穩定更新管道。安裝或散布前驗證 APK 來源與簽署，正式發行需一致版本及簽署。

**Reading / 閱讀:** [Android security checklist](https://developer.android.com/privacy-and-security/security-tips), [USB host](https://developer.android.com/develop/connectivity/usb/host), [CameraManager](https://developer.android.com/reference/android/hardware/camera2/CameraManager), [BLE overview](https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview), [Apple peripheral manager](https://developer.apple.com/documentation/corebluetooth/cbperipheralmanager).
