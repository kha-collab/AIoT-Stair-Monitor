# What can Stair Pulse tell me?  
# 智慧樓梯助手能告訴我什麼？

[Overview / 總覽](../) · [Technical guide / 技術篇](../technicians/)

**If I see a score of 40.32%, does that mean I might fall on the next flight of stairs?**  
**如果畫面顯示 40.32%，代表我下一趟走樓梯有這麼高的跌倒機率嗎？**

That number came from a fictional questionnaire used to check the software. The model learned from answers about falls during the previous year. The project has yet to follow people over time to find out who later falls.  
這個數字來自測試軟體用的虛構問卷。模型學習的是受訪者過去一年自述的跌倒紀錄。團隊尚未追蹤使用者日後實際發生的跌倒事件。

## Three questions on one screen · 同一畫面中的三個問題

```mermaid
flowchart TD
 Q{"What are you checking? 想了解什麼？"}
 Q --> A["Walk 行程"]
 Q --> B["Fingertip 指尖"]
 Q --> C["Survey 問卷"]
 A --> D["Direction after the walk 行程結束後估計方向"]
 B --> E{"Usable signal? 訊號可用嗎？"}
 E -->|Yes 是| F["Estimated pulse 估計脈搏"]
 E -->|No 否| G["Value withheld 暫停顯示"]
 C --> H["Past-year history score 過去一年跌倒史分數"]
```

## Why stairs change the motion pattern · 上下樓時動作為何不同

Going up, your legs lift your body onto the next step. Going down, they control how quickly your body lowers. Stair slope changes the movement required at the hip, knee and ankle [1]. A tablet in a shoulder bag also picks up the swing of the bag. That is why carrying position and pace matter when comparing walks [2].  
上樓時，雙腿把身體抬到上一階。下樓時，雙腿控制身體下降的速度。樓梯坡度會改變髖、膝、踝所需的動作 [1]。放在肩背包裡的平板也會記錄包包的晃動，因此比較行程時要考慮攜帶位置與步速 [2]。

![Direction classification and counting / 方向分類與計步](../../figures/stairs.png)

**Figure 1.** On two staircases, acceleration alone identified the direction of all 12 recorded walks. Counting individual steps was a separate exercise. Across four walks the count differed by one step on average in absolute terms.  
**圖一。** 在兩座樓梯的 12 次紀錄中，單用加速度就能正確判斷每趟方向。另一項實驗測試計步，四趟行程的平均絕對誤差為一步。

You choose the direction at the start. The app estimates direction after a qualifying walk ends. A spoken prompt or a torch request at the start tells you the app began that action.  
開始前由使用者選擇方向。行程結束並符合條件後，程式才會估計方向。開始時的語音提示或開燈請求，表示程式已啟動該項操作。

## Why the pulse number can disappear · 脈搏數值為何會消失

The fingertip sensor shines light into the skin. Blood volume changes slightly with each beat, changing the light that returns. Movement can change the reflection too [3]. In the bench test even white paper raised both optical readings. The software looks for a repeating pattern and checks both channels.  
指尖感測器將光照入皮膚。每次心搏都會使血容量略有變化，影響反射回來的光。移動也會改變反射 [3]。桌面試驗中，連白紙都能提高兩個光學通道的讀值。程式會尋找重複的波形，並比對兩個通道。

![Seated pulse estimates / 坐姿脈搏估計](../../figures/pulse.png)

**Figure 2.** The seated test lasted about 47 seconds. The software accepted 32 of 34 overlapping sections. Each section shared much of its recording with the previous one. A blank value means the app lacks a usable estimate.  
**圖二。** 坐姿測試約 47 秒。34 個重疊時段中有 32 個通過檢查。每段都與前一段共用大部分資料。數值空白表示程式目前無法提供可靠的估計。

## Reading the research record · 如何閱讀研究紀錄

| Entry 名稱 | What to look for 讀法 |
|---|---|
| Trial 行程 | One complete walk, with its staircase and direction.<br>一趟完整行程，附樓梯與方向。 |
| Window 視窗 | A short section of a recording. Several can come from one person.<br>一小段紀錄，同一人可提供多個視窗。 |
| Light reading 光線讀值 | A sensor count affected by the torch. Lux calibration remains unverified.<br>感測器數值會受手電筒影響，尚未驗證照度換算。 |
| Diary 日誌 | A saved survey score. Its weekly mean describes the saved entries.<br>儲存的問卷分數。週平均值描述當週已存的紀錄。 |

**How often did a flag match a reported fall?** Of 9,346 flagged survey records, 3,744 reported a past fall. That is about 40 out of 100 flagged records in this particular test sample. This group statistic and the fictional example at the top answer different questions.  
**有多少被標記的紀錄曾自述跌倒？** 9,346 筆被標記的問卷中，3,744 筆自述曾跌倒。在這批測試資料裡，每 100 筆被標記的紀錄約有 40 筆自述曾跌倒。這個群體統計量與開頭的虛構個案分數各有不同意義。

Fall assessment considers several factors, including gait, balance and the environment [4]. The prototype cannot establish whether a particular staircase is safe for an individual.  
跌倒評估需要考量步態、平衡與環境等多項因素 [4]。此原型無法判定某個人走某座樓梯是否安全。

[Project results and figures / 專案結果與圖表](../../README.md) · [Survey data / 問卷資料](https://www.cdc.gov/brfss/annual_data/annual_2020.html)


## A short course in how the body, sensors and software work / 人體、感測器及軟體入門

### Lesson 1. What happens when we climb or descend? / 上下樓時身體發生什麼事？

Stairs require the legs and trunk to lift and lower the body's center of mass (its balance point in a simplified physical model). Going up, muscles help generate positive mechanical work against gravity. Going down, they often act like brakes to absorb energy. The hip, knee and ankle coordinate to place the foot safely, clear the edge of a step and transfer weight. Vision helps locate the tread; the vestibular system in the inner ear senses movement; nerves and receptors in muscles and joints help the brain judge body position. The brain integrates this information to coordinate movement.

樓梯需要下肢與軀幹抬升及降低人體質心（簡化力學的平衡點）。上樓時肌肉克服重力做正功；下樓常如煞車吸收能量。髖、膝、踝協調足部定位、越過階緣及轉移重量。視覺協助辨別踏面；內耳前庭系統感知運動；肌肉與關節的神經受器提供身體位置資訊，腦整合後協調動作。

A tablet in a bag senses how the **tablet** accelerates and rotates. It cannot tell which muscle is working, how much pressure is in a knee, or whether someone has a neurological disease. Think of the difference between a pedometer and a gait laboratory: a gait lab can use cameras, force plates and other instruments with controlled procedures; the tablet is an inexpensive proxy. A brisk ascent, bag swing or pause can change its measurement without indicating illness.

背包內的平板感知**平板本身**加速與旋轉，不能告訴哪個肌肉工作、膝關節壓力多少或有無神經疾病。計步器與步態實驗室不同；後者可用攝影與測力板等儀器及控制程序，平板則是低成本間接量測。較快上樓、包包晃動或停頓皆會改變讀值，不一定代表生病。

### Lesson 2. How is motion translated into a number? / 動作如何變成數值？

An accelerometer is a tiny electromechanical instrument; three axes measure acceleration-related forces. At rest on Earth its total acceleration reading is typically about 9.8 m/s² because it senses the supporting force associated with gravity. A gyroscope measures how fast the device rotates, not its absolute direction. Software combines axes into a magnitude and summarizes the variation and high readings over a whole walk. It then compares the four features with a learned rule. Rotating a coordinate system doesn't change magnitude, but carrying the device differently changes its physical motion.

加速度計為微型電機械元件，三軸量加速度相關力。地球上靜止仍約 9.8 m/s²，因感知與重力相關的支撐力。陀螺儀量旋轉速度，非絕對方向。程式將三軸組向量大小，在完整行程摘要變異與高值，再用四特徵與學習規則比對。旋轉座標系不改長度，改變攜帶方式卻改變實際動作。

In the small two-staircase experiment, 12 of 12 walks had matching direction estimates using acceleration or the combined features. Twelve walks are not twelve independent people, nor does the result mean the system can recognize all staircases or distinguish a fall. The counting pilot was separate. The beginning speech is based on the chosen direction, not a real-time identification. [Technical motion chapter / 慣性感測技術章](../technicians/chapters/04-inertial-sensing.md)

兩座樓梯小試驗中加速度或合併特徵皆 12/12 方向相符。12 趟非 12 名獨立個案，也非能判全部樓梯或辨跌倒。計步另試。開始語音依手選方向，不是即時辨識。

### Lesson 3. Why do light and electricity matter? / 為何光和電有關？

The LDR changes resistance with incident light. Electronics turn this change into a voltage, and an Arduino turns that voltage into a digital number. Bigger numbers in this particular test corresponded to shading, not necessarily more light. ADC counts are not lux (the calibrated measure of how much visible light falls on a surface). A sensor facing the torch might show bright even when the next step is poorly illuminated. Light visibility also depends on contrast and view angle; an LDR does not measure a person's eyesight.

光敏電阻隨入射光改電阻，電路把變化轉電壓，Arduino 再數位化。本試驗遮光數值較大，不一定越大越亮。ADC 非 lux（表面可見光照度校準值）。感測器朝手電筒可能顯亮，但下一階仍照不佳。能見度也受對比和角度影響，LDR 不測視力。

The torch is requested by the app at the start of a speech reminder or a fallback. It is not verified automatic low-light control. The request can fail if the device lacks a flash or it is unavailable. It is unsafe to use the prototype as one's primary lighting or wayfinding system. [Electrical and photometry chapter / 電機及光度章](../technicians/chapters/05-electrical-and-light.md)

程式於語音提示開始或備援請求開燈，非已驗證低光自動控制；裝置無閃光燈或不可使用時可能失敗。不可作主要照明或引導系統。

### Lesson 4. What is a pulse? / 脈搏是什麼？

Every effective heartbeat ejects blood and produces pressure and volume changes in arteries. A fingertip optical sensor shines light and measures how much comes back as small blood-volume changes alter absorption and scattering. That repeating pattern is called photoplethysmography (PPG). Electrical heart activity is measured differently, using ECG. A clinical blood pressure instrument measures pressure; a pulse oximeter uses calibrated optical methods to estimate oxygen saturation; these tests answer different questions.

每次有效心搏射血，造成動脈壓力及容積改變。指尖光學感測照光並量回光，血容量微變使吸收散射改變，重複波形稱光體積描記 PPG。心電圖 ECG 以不同方法量心電活動。臨床血壓計量壓力，血氧計以校準光學估血氧飽和度，各回答不同問題。

A static white paper can reflect enough light to yield high counts, but it has no pulse. Even both channels showing rhythm might reflect finger or cable movement instead of the heart. This is why the app checks motion, contact, data continuity, and both red/infrared frequency agreement rather than always displaying a number. When contact ends, movement is large or information is unreliable, withholding an estimate is better than pretending to know. A withheld reading means no usable app estimate, not a diagnosis. The 97.5 BPM median in one seated test was unconfirmed by an independent instrument. No blood oxygen estimate is implemented or validated. [Medical physics / 醫學物理](../technicians/chapters/06-cardiovascular-optics.md) · [Signal processing / 訊號處理](../technicians/chapters/07-digital-signal-processing.md)

靜止白紙也可反射大量光但無脈搏；雙通道節律可能為手指或線材動作。故程式檢查動作、接觸、資料連續及雙光頻率一致，不一定顯值。接觸結束、動作大或資訊不可靠時不顯比假裝知道好。空白僅代表程式無可用估計，非診斷。一次坐姿 97.5 BPM 中位數無獨立儀器確認，未實作或確效血氧估計。

### Lesson 5. What is an AI score really? / AI 分數是什麼？

The model learned associations between questionnaire answers and whether U.S. BRFSS respondents aged 65+ said they had fallen during the preceding year. Inputs include age, BMI, difficulties with daily activities or walking, reported diagnosed conditions, housing and days of poor health. It never sees the optical pulse, light or motion data. A model groups patterns in past survey answers: it cannot know whether the next stair will be wet, a person stumbles or a new condition develops.

模型學美國 BRFSS 65+ 問卷答案與過去一年是否自述曾跌倒的關聯，包括年齡、BMI、活動及行走困難、已診斷病況、住宅及健康不佳天數。不讀脈搏、光或動作資料。模型歸納歷史問卷模式，不知道下一階是否濕滑、個案絆倒或新病況。

Imagine 100 people **flagged by this model with that threshold in this particular test data**. Roughly 40 reported a previous fall; roughly 60 did not. Among people with reported prior falls, the model flagged about 67 in 100. Both numbers can be true because they have different denominators. Neither is the proportion of future stair falls prevented, and the model can miss about one-third of reported history positives in this test. The developer's fictional 40.32% profile is a demonstration of numerical calculation, not a personalized clinical recommendation. [Machine learning / 機器學習](../technicians/chapters/10-machine-learning.md) · [Statistics / 統計](../technicians/chapters/11-biostatistics.md)

在此測試、此門檻**被模型標記的 100 人**中，約 40 自述曾跌倒、60 未自述。若從自述已跌倒者看，每百約標記 67 人。兩數分母不同所以可同時成立，皆非未來跌倒預防比例，測試中約三分之一自述陽性漏判。虛構 40.32% 為數值示範，非個人臨床建議。

### Lesson 6. How does a real fall assessment differ? / 真實跌倒評估有何不同？

Professional assessment may combine history, observed mobility, balance, strength, vision, medication review, cardiovascular symptoms, environment and individual goals. Timed Up & Go evaluates a standardized mobility task; a dynamometer estimates force; an ECG measures electrical activity. Each test answers a specific question. A clinician interprets results in context; an app showing an estimated direction or history score cannot replace this process. Do not use the beta app to decide whether stairs are safe or to diagnose, treat or respond to an emergency. [Clinical counterparts / 臨床對應](../technicians/chapters/03-clinical-falls.md)

專業評估可能整合病史、觀察活動能力、平衡、肌力、視覺、用藥、心血管症狀、環境及個人目標。起立行走計時測標準活動任務，肌力計估力量，心電圖量電活動，各回答特定問題。專業人員依情境解讀，方向或病史估分的程式不能取代流程。不可用測試版判樓梯安全、診斷、治療或急症應對。

### Lesson 7. How are the measurements kept and tested? / 量測如何儲存與測試？

Android handles sensors, USB and the screen; the app stores manual diary entries and questionnaire scores locally. Exporting creates a separate file that may contain sensitive information; avoid public sharing of personal logs. The saved weekly or monthly average is just the average of recorded scores. It isn't a probability of falling over that week or month. Local software tests show that Python and Java can produce the same result and that recorded signals can be replayed. The next research step is comparing against independent references and different people, devices and settings—not simply repeating the same software calculation.

Android 處理感測、USB 及畫面；手動日誌與問卷分存本機。匯出另外產檔，可能含敏感資訊，避免公開個人日誌。每週或每月平均只是已存分數平均，非期間跌倒機率。軟體測試表明 Python、Java 可同結果，訊號可回放。下一研究步驟與獨立參考、不同人裝置場域比對，而非僅重算。

| If the display says... / 若顯示 | What it means / 意義 | What it cannot establish / 無法證明 |
|---|---|---|
| Ascent / 上樓 | Whole-walk pattern estimate or manually chosen label; check which / 完整行程估計或手選 | Safe movement / 安全 |
| Dim / 低光 | Raw sensor crossed its threshold / 計數達門檻 | A calibrated lux value or safe/unsafe step / 照度或樓梯安全 |
| Stable BPM / 穩定脈搏 | Signal passed internal algorithm checks / 通過流程 | Reference heart rate, blood oxygen or diagnosis / 參考心率、血氧、診斷 |
| Blank BPM / 空白 | No current usable estimate / 無可用估計 | A medical event / 醫療事件 |
| Survey percentage / 問卷% | Estimated past-year survey label score / 過去一年標籤分數 | Next-trip forecast / 下趟預測 |
| Torch requested / 已請求開燈 | Software attempted an action / 嘗試動作 | Actual light delivered to stairs / 踏面實照 |

## Check your understanding / 自我檢查

- Why can a device measure acceleration while sitting still? Because a supported sensor has a gravity-related static response. 為何靜置仍有加速度讀數？有與重力相關的支撐反應。
- Is pulse detection clinical heart rate validation? No; independent reference comparison and usable-time reporting are missing. 脈搏偵測等於臨床確效？否，缺獨立參考與可用時間報告。
- Does a larger history score guarantee a future fall? No; it studies past self-reported history. 高分保證未來跌倒？否，只研究過去自述史。
- Is the device a substitute for a physician, physical therapist, safe stair lighting or handrail? No. 能取代醫師、物理治療師、安全照明或扶手？不能。

For a deeper mathematical and engineering treatment, continue to the [13-chapter technical textbook / 十三章技術教科書](../technicians/) or [bilingual glossary / 雙語術語](../technicians/chapters/13-glossary-and-exercises.md).


## Research references · 研究文獻

1. Riener, Rabuffetti & Frigo (2002). [Stair ascent and descent at different inclinations](https://doi.org/10.1016/S0966-6362%2801%2900162-X). *Gait & Posture*. DOI `10.1016/S0966-6362(01)00162-X`  
   不同坡度的上下樓梯生物力學。
2. [Fitbit Accuracy Depends on Activity Pace and Placement Location](https://doi.org/10.3233/SHTI200557) (2020). *Studies in Health Technology and Informatics*. DOI `10.3233/SHTI200557`  
   步速與佩戴位置如何影響計步結果。
3. Bent et al. (2020). [Investigating sources of inaccuracy in wearable optical heart rate sensors](https://doi.org/10.1038/s41746-020-0226-6). *npj Digital Medicine*. DOI `10.1038/s41746-020-0226-6`  
   穿戴式光學心率感測器的誤差來源。
4. Montero-Odasso et al. (2022). [World guidelines for falls prevention and management for older adults](https://doi.org/10.1093/ageing/afac205). *Age and Ageing*. DOI `10.1093/ageing/afac205`  
   高齡者跌倒預防、評估與管理的全球指引。
