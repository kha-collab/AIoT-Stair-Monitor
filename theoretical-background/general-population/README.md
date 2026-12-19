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

## Research references · 研究文獻

1. Riener, Rabuffetti & Frigo (2002). [Stair ascent and descent at different inclinations](https://doi.org/10.1016/S0966-6362%2801%2900162-X). *Gait & Posture*. DOI `10.1016/S0966-6362(01)00162-X`  
   不同坡度的上下樓梯生物力學。
2. [Fitbit Accuracy Depends on Activity Pace and Placement Location](https://doi.org/10.3233/SHTI200557) (2020). *Studies in Health Technology and Informatics*. DOI `10.3233/SHTI200557`  
   步速與佩戴位置如何影響計步結果。
3. Bent et al. (2020). [Investigating sources of inaccuracy in wearable optical heart rate sensors](https://doi.org/10.1038/s41746-020-0226-6). *npj Digital Medicine*. DOI `10.1038/s41746-020-0226-6`  
   穿戴式光學心率感測器的誤差來源。
4. Montero-Odasso et al. (2022). [World guidelines for falls prevention and management for older adults](https://doi.org/10.1093/ageing/afac205). *Age and Ageing*. DOI `10.1093/ageing/afac205`  
   高齡者跌倒預防、評估與管理的全球指引。
