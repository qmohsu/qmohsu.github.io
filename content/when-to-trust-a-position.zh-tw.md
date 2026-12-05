---
title: "什麼時候可以相信一個定位結果？定位完整性解讀"
slug: "when-to-trust-a-position"
description: "對車輛、無人機、機器人、機場和港口而言，沒有警告的錯誤定位是安全問題。什麼是定位完整性、保護級如何運作，以及 IPNL 已發表的研究結果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 簡要說明

任何定位系統都會出錯。對手機地圖來說只是不便；但對車輛、無人機、在人群附近工作的機器人，或機場和港口裡的機器來說，*沒有警告*的錯誤定位就是安全問題。完整性回答的是「我在哪裡？」之後的第二個問題：**「這個結果最多可能錯多少？我還應該用它嗎？」**香港理工大學的 IPNL 專注於最困難場景下的完整性：衛星信號被遮擋和反射的密集城市。

## 完整性的三個概念

- **保護級。** 系統在給出每個定位結果的同時給出一個上界：「真實位置以極高置信度落在這個範圍內。」上界越小而仍然安全，系統可用的時間就越多。
- **告警限值。** 由應用決定能容忍多大的誤差：車道維持車輛的要求遠比海上船隻嚴格。保護級超過告警限值時，系統會告警，而不是繼續運行。
- **故障偵測與排除。** 系統檢查自身的量測，找出不吻合的部分（例如反射或被欺騙的衛星信號），在它們破壞定位之前將其剔除。

航空業在開闊天空下使用這些概念已有數十年。難點在城市街道：那裡的誤差不符合傳統方法所假設的規整統計規律。

## 已發表的研究結果

| 問題 | 結果 | 來源 |
|---|---|---|
| 城市中的上界過於保守，導致系統頻繁告警 | 一種界定城市重尾誤差的新方法，在城市資料集上將平均垂直保護級降低 78% 以上，計算約需 0.08 秒 | Yan、Zhong 與 Hsu，*IEEE Transactions on Aerospace and Electronic Systems*，2024 [1] |
| 在城市峽谷中發現並剔除有故障的衛星量測 | 按衛星仰角和信號強度建模誤差，與傳統方法相比，平均定位誤差在輕度和中度城市化資料中分別降低 16% 和 9% | Yan、Xia、Brizzi、Wen 與 Hsu，*IEEE Transactions on Intelligent Vehicles*，2024 [2] |
| 偵測 LiDAR 與慣性定位中的故障 | 在模擬城市環境中，偵測率比傳統方法提高 30%，偵測延遲縮短 17–23% | Yan、Li、Huang、Wen 與 Hsu，*NAVIGATION*，2025 [3] |
| 為使用數千個量測（而非數十個）的 LiDAR 定位給出安全上界 | 同時為位置和航向給出保護級，在香港城市峽谷中測試 | Zhang、Liu、Wen 與 Hsu，*IEEE Transactions on Intelligent Vehicles*，2024 [4] |
| 裝有衛星、慣性和 LiDAR 感測器的車輛遭遇衛星信號欺騙 | 利用 LiDAR 檢驗衛星更新、抵禦欺騙的模型 | Chang、Zhang、Fan、Huang、Xu 與 Hsu，*IEEE Transactions on Intelligent Vehicles*，2023 [5] |

以上結果均為各論文作者在其資料上報告的結果；模擬結果已註明。

## 誰需要它

- **自動駕駛與輔助駕駛：**知道何時把控制交還給駕駛者。
- **城市無人機：**知道何時航線已不再安全。
- **在人群附近工作的機器人：**定位不確定時減速或停下。
- **機場、港口與物流場地：**車輛和設備必須留在指定車道和區域內。
- **面對 GPS 干擾或欺騙的任何人：**發現信號已不可信。

## 與 IPNL 合作

IPNL 可以在香港城市峽谷路線上，對照參考真值測試您系統的定位及其誤差上界的表現，提供完整性設計諮詢、聯合研究項目，或為您的工程師提供培訓。所有合作均透過香港理工大學簽約。[了解合作方式](/zh-tw/engage/#industry)。延伸閱讀：[完整性與可信定位](/zh-tw/research/integrity-localization/)、[為什麼機器人和車輛在高樓之間會失去定位](/zh-tw/robot-vehicle-positioning-in-cities/)，以及[為什麼 GPS 在高樓之間會失靈](/en/why-gps-fails-in-cities/)（英文）。

## 參考文獻


1. Yan P.-G., Zhong Y.-H., Hsu L.-T. Principal Gaussian Overbound for Heavy-Tailed Error Bounding. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3448405](https://doi.org/10.1109/taes.2024.3448405)
2. Yan P.-G., Xia X., Brizzi M., Wen W., Hsu L.-T. Subspace-Based Adaptive GMM Error Modeling for Fault-Aware Pseudorange-Based Positioning in Urban Canyons. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3450198](https://doi.org/10.1109/tiv.2024.3450198)
3. Yan P.-G., Li Z.-D., Huang F., Wen W., Hsu L.-T. Fault Detection Algorithm for Gaussian Mixture Noises: An Application in Lidar/IMU Integrated Localization Systems. *NAVIGATION*. [doi:10.33012/navi.684](https://doi.org/10.33012/navi.684)
4. Zhang J., Liu X., Wen W., Hsu L.-T. Safety-Quantifiable Planar-Feature-Based LiDAR Localization With a Prior Map for Intelligent Vehicles in Urban Scenarios. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3467115](https://doi.org/10.1109/tiv.2024.3467115)
5. Chang J.-C., Zhang Y., Fan S.-W., Huang F., Xu D.-J., Hsu L.-T. An Anti-Spoofing Model Based on MVM and MCCM for a Loosely-Coupled GNSS/INS/LiDAR Kalman Filter. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3335356](https://doi.org/10.1109/tiv.2023.3335356)
