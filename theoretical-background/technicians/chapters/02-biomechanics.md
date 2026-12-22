# 2. Human anatomy, biomechanics and stair locomotion
# 2. 人體解剖、生物力學與樓梯步態

[Contents / 目錄](../) · [Previous / 上一章](01-systems-and-measurement.md) · [Next / 下一章](03-clinical-falls.md)

**Objectives / 目標:** Understand why stair movement differs from level walking; derive gravitational work, joint moments and balance concepts; connect mechanical theory to the tablet's limitations. 理解樓梯與平地步態差異，推導重力功、關節力矩及平衡概念，連結平板量測限制。

## 2.1 Planes, joints and muscle actions / 平面、關節與肌肉作用

The sagittal plane divides left/right and contains flexion/extension; frontal plane contains abduction/adduction; transverse plane contains axial rotations. Hip, knee and ankle coordinate to support body weight and reposition the foot. Hip extensors (including gluteus maximus), knee extensors (quadriceps) and ankle plantar flexors contribute to lifting and propulsion, with activation patterns varying by task and person. Dorsiflexors help toe clearance; hip abductors and trunk musculature contribute to lateral stability. Co-contraction can stabilize a joint but may increase energy demand.

矢狀面包含屈曲與伸展；額狀面包含外展與內收；水平面包含軸向旋轉。髖、膝、踝協調承重與移足。臀大肌等髖伸肌、股四頭肌與踝蹠屈肌參與抬升及推進；活化模式隨任務及個人而變。背屈肌有助足尖間隙，髖外展肌及軀幹肌協助側向穩定。共同收縮可穩定關節，但可能增加能量需求。

Concentric muscle action shortens an active muscle under load; eccentric action lengthens it while active, absorbing mechanical energy; isometric action produces tension with approximately constant muscle length. Muscle-tendon mechanics are more complex than a single joint's direction of rotation. During ascent the net demand is to lift the center of mass (COM); descent requires controlled lowering, with substantial eccentric control. Positive and negative joint power can occur within either task.

向心收縮指主動肌肉承重縮短；離心收縮指主動受力延長並吸收機械能；等長收縮則肌長大致不變而產生張力。肌腱複合體較單一關節轉向更複雜。上樓需抬高質心，下樓需控制下降，離心控制需求明顯。兩種任務內都可能出現正與負關節功率。

## 2.2 Gait cycle and stair geometry / 步態週期與樓梯幾何

A stride runs from one foot's contact to its next contact; a step alternates feet. Stance is the weight-bearing phase and swing moves the foot to the next support. During double support both feet are in contact; in single support body stability is more dependent on coordinated motion. Stair gait requires appropriate foot placement, vertical clearance, weight transfer, trunk control and adaptation to the tread. Stair rise h and run d define inclination θ = arctan(h/d). Landing, turns, handrail use, footwear and step-over-step versus step-to patterns alter measured signals. [Riener et al.](https://doi.org/10.1016/S0966-6362%2801%2900162-X) investigated how stair inclination changes biomechanics.

跨步由同一足接觸至下次接觸；一步則左右足交替。支撐期承重、擺盪期移至下一支撐位置。雙支撐時兩足接觸，單支撐更依賴協調控制。樓梯步態需足部定位、垂直間隙、重量轉移、軀幹控制及踏面適應。階高 h 與踏深 d 決定坡度 θ = arctan(h/d)。平台、轉彎、扶手、鞋及交替踏階或併步都改變訊號。

| Mechanical quantity / 力學量 | Definition / 定義 | Unit / 單位 |
|---|---|---|
| Position / 位置 | r(t) | m |
| Velocity / 速度 | dr/dt | m/s |
| Acceleration / 加速度 | d²r/dt² | m/s² |
| Force / 力 | F = ma (net external force / 合外力) | N |
| Moment / 力矩 | τ = r × F | N·m |
| Mechanical power / 機械功率 | P = F·v or τ·ω | W |
| Work / 功 | W = ∫F·dr or ∫τ dθ | J |

## 2.3 Worked example: gravitational work / 算例：重力位能

Suppose a hypothetical 60 kg person climbs 12 risers of 0.17 m each (not a measured Stair Pulse subject or stair). Total height = 2.04 m. Change in gravitational potential energy ΔU = mgh ≈ 60 × 9.81 × 2.04 = 1,201 J. If ascent takes 15 s, mean external power associated with elevation is about 80 W. On descent the potential energy decreases by the same amount, requiring energy dissipation or transfer. Neither value directly equals metabolic energy expenditure or isolated knee muscle work: internal segment motions, efficiency, acceleration and handrail forces also matter.

假設一名 60 kg 的虛構個案爬上 12 階、每階 0.17 m（非本研究受試者或實測樓梯）。總高度 2.04 m，位能改變約 1,201 J；若用時 15 秒，抬升相關平均外部功率約 80 W。下降時位能減少相同數值，需能量吸收或轉移。這些數值不等同代謝耗能或單一膝關節肌肉做功，因尚有肢段活動、效率、加速度及扶手作用力。

Joint loading cannot be calculated from this equation alone. Inverse dynamics requires segment kinematics, inertial properties and external contact forces. A force plate measures ground reaction force and center of pressure; optical motion capture estimates segment poses. Together they allow estimates of net joint moments and power, not individual muscle force without a further musculoskeletal model. Surface EMG records summed motor-unit electrical activity near electrodes, affected by crosstalk, skin and normalization; it is not a direct force transducer. The tablet IMU is not an EMG or force platform.

單靠位能公式無法計算關節負荷。逆向動力學需要肢段運動學、慣性參數與外部接觸力。測力板量得地面反作用力及壓力中心，光學動作捕捉估計肢段姿勢，兩者可推估淨關節力矩與功率；要推估個別肌力仍需肌骨模型。表面肌電圖量到電極附近的運動單位合成電活動，受串音、皮膚及正規化影響，並非直接力量換能器。平板 IMU 不是肌電圖或測力板。

## 2.4 Postural control / 姿勢控制

The base of support is the contact region formed by feet (and potentially a supported hand). COM is the mass-weighted average position of body segments. Static stability is often introduced using COM projection relative to the base, but moving stability also depends on momentum, sensory integration and corrective steps. Vision supplies tread edges, depth and contrast; vestibular organs respond to angular and linear motion; proprioceptive signals convey joint/muscle state and somatosensation provides contact information. The nervous system integrates these signals and adapts muscle activity.

支撐基底是足部（及可能的扶手支撐）接觸區域，質心是肢段位置依質量加權的平均。靜態穩定常用質心投影相對支撐基底說明；動態穩定還需考慮動量、感覺整合與矯正步。視覺提供踏階邊緣、深度與對比；前庭器官感測角及線性運動；本體感覺反映關節與肌肉狀態，體感提供接觸資訊。神經系統整合訊號及調整肌肉活動。

Reduced contrast, pain, limited joint range, sensory impairment, fatigue or distraction can change stair strategy. These mechanisms are plausible clinical context, not measured variables in the stair trials. The same acceleration magnitude could represent deliberate quick gait, a swinging bag, or disturbed balance. Different mechanisms can produce similar measurements (non-identifiability).

低對比、疼痛、關節活動受限、感覺障礙、疲勞或分心皆可能改變樓梯策略。這些是合理臨床背景，非本樓梯試驗的量測變數。同樣加速度值可能來自刻意快走、背包晃動或失去平衡，表示多種機制可能造成相似測值（不可識別性）。

## 2.5 Connection to Stair Pulse / 與專案的關聯

Ascent/descent signals summarize whole-walk movement, not individual limb phases. The [aggregate features](../../../features.csv) consist of acceleration/gyro SD and P95 only. The 12-walk split is an environmental pilot. To connect tablet signals to biomechanics, a future evaluation could synchronize force plates or video reference labels, place sensors on specified body segments, record stair dimensions and handrail use, and compare independently annotated steps under a safe supervised protocol. Do not induce falls or ask a vulnerable participant to manipulate a tablet on stairs.

上下樓訊號為整趟行程的動作摘要，並非個別肢段步態期。[彙總特徵](../../../features.csv) 僅含加速度與角速度 SD、P95，12 趟測試是探索性環境驗證。未來若連結生物力學，可在安全受監督流程同步測力板或影像標記、規範身體感測位置、記錄樓梯尺寸及扶手使用，並比對獨立標記步數。不可誘發跌倒或要求脆弱族群在樓梯操作平板。

![Directional and counting pilot / 方向與計步試驗](../../../figures/stairs.png)

**Review / 複習:** Why is descent not simply ascent with a negative acceleration sign? Why would a bag sensor not recover knee moment? 為何下樓不是上樓加速度符號反轉？為何包包感測器不能重建膝力矩？

**Reading / 閱讀:** [Riener, Rabuffetti & Frigo, 2002](https://pubmed.ncbi.nlm.nih.gov/11809579/); [World falls guidelines](https://doi.org/10.1093/ageing/afac205). 
