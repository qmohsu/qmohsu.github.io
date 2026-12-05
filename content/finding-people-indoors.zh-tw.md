---
title: "在室內找到人：沒有衛星時如何定位"
slug: "finding-people-indoors"
description: "衛星定位在建築物內無法使用。手機自身的運動感測器、Wi-Fi 和建築平面圖如何在室內為人定位，用於緊急救援、醫院、護理院和大型場館，以及 IPNL 已發表的結果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 簡要說明

在建築物內，衛星信號太弱，無法使用。但許多服務需要知道人在室內的位置：在著火或陌生建築裡的救援人員、醫院的員工和病人、護理院的住客、車站或商場的訪客。香港理工大學的 IPNL 研究的室內定位，利用人本來就隨身攜帶的手機及其感測器，幾乎不需要在建築物內安裝任何設備。

## 在室內找到人的三種方法

- **計算步數和轉向。** 手機的運動感測器可以追蹤步數、方向和高度，這稱為行人航位推算。它不需要建築物內的設備，但誤差會隨距離增大。
- **用行為識別地點。** 轉過某個拐角或走上樓梯總發生在固定地點。把這些時刻當作地標，系統就能修正漂移，就像視覺系統認出曾經見過的地方一樣。
- **利用現有的信號和地圖。** 如果系統能模擬牆壁如何扭曲信號，Wi-Fi 往返時間測距和建築平面圖就能確定位置。

## 已發表的研究結果

| 方法 | 結果 | 來源 |
|---|---|---|
| 只用手機運動感測器，把轉向當作地標來修正漂移 | 無需安裝設備的室內定位，在不同場景中測試 | Bai、Wen、Hsu 與 Yang，*IEEE Transactions on Aerospace and Electronic Systems*，2024 [1] |
| 用手機運動感測器跨樓層進行 3D 追蹤，以拐角和樓梯為地標，用於緊急救援 | 在智慧型手機測試中，追蹤效果優於現有的基於學習和基於濾波的方法 | Bai、Wen、Su 與 Hsu，*IEEE Transactions on Mobile Computing*，2025 [2] |
| Wi-Fi 往返時間測距，加上牆壁扭曲信號的模型和平面圖 | 在視距條件差、接入點稀少時優於現有方法 | Liang、Zhang 與 Hsu，*IEEE Transactions on Instrumentation and Measurement*，2026 [3] |
| 在高樓之間的戶外，把手機的衛星定位與步數計算結合 | 在深城市區域，平均誤差由 31.64 米降至 18.51 米 | Zhong、Wen 與 Hsu，*IEEE Internet of Things Journal*，2024 [4] |

以上結果均為各論文作者在其測試地點報告的結果。IPNL 目前尚無專門的醫療項目；本頁提到的用途是這些方法適用的領域，並非已完成的部署。

## 延伸閱讀

- 著作：[《Principles of Indoor Positioning and Indoor Navigation》](/zh-tw/publications/book-2025-principles-of-indoor-positioning-and-indoor-navigation/)（Artech House，2026），Li-Ta Hsu、Guohao Zhang、Weisong Wen 著，配套程式碼見 [IPIN-Examples](/zh-tw/resources/ipin-examples/)。
- 綜述：Bai 等，*IEEE Transactions on Instrumentation and Measurement*，2024，關於以行人航位推算為核心的室內定位 [5]。
- 研究方向：[室內外無縫定位](/zh-tw/research/seamless-pnt-embodied/)。

## 與 IPNL 合作

IPNL 可以測試您的設備或應用在室內以及室內外之間為人定位的表現，提供設計諮詢、聯合研究項目，或為您的工程師提供培訓。所有合作均透過香港理工大學簽約。[了解合作方式](/zh-tw/engage/#industry)。

## 參考文獻


1. Bai S.-Y., Wen W., Hsu L.-T., Yang P.-W. (2024). Factor Graph Optimization-Based Smartphone IMU-Only Indoor SLAM With Multi-Hypothesis Turning Behavior Loop Closures. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3430256](https://doi.org/10.1109/taes.2024.3430256)
2. Bai S.-Y., Wen W., Su D., Hsu L.-T. (2025). Graph-Based Indoor 3D Pedestrian Location Tracking With Inertial-Only Perception. *IEEE Transactions on Mobile Computing*. [doi:10.1109/tmc.2025.3526196](https://doi.org/10.1109/tmc.2025.3526196)
3. Liang Q., Zhang G., Hsu L.-T. (2026). Accurate Wi-Fi RTT Indoor Positioning with NLOS Mitigation by Floor Map: A Multi-Wall Modeling Approach. *IEEE Transactions on Instrumentation and Measurement*. [doi:10.1109/TIM.2024.3436101](https://doi.org/10.1109/TIM.2024.3436101)
4. Zhong Y., Wen W., Hsu L.-T. (2024). Trajectory Smoothing Using GNSS/PDR Integration Via Factor Graph Optimization in Urban Canyons. *IEEE Internet of Things Journal*. [doi:10.1109/jiot.2024.3396360](https://doi.org/10.1109/jiot.2024.3396360)
5. Bai S.-Y., Wen W., Li Y., Shi C., Hsu L.-T. (2024). Towards Persistent Spatial Awareness: A Review of Pedestrian Dead Reckoning-Centric Indoor Positioning. *IEEE Transactions on Instrumentation and Measurement*. [doi:10.1109/tim.2024.3470043](https://doi.org/10.1109/tim.2024.3470043)
