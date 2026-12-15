---
title: "在高樓之間飛行的無人機：定位難題"
slug: "drones-in-cities"
description: "在密集城市中，無人機面對與汽車相同的衛星信號問題，但容錯空間更小。為什麼城市無人機定位困難、什麼方法有效，以及 IPNL 已發表和獲資助的相關工作。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 簡要說明

在密集城市的樓頂以下，無人機接收到的衛星信號會被建築物遮擋和反射，與下方街道上的汽車一樣（見[為什麼 GPS 在高樓之間會失靈](/zh-tw/why-gps-fails-in-cities/)）。但無人機的容錯空間更小：幾米的誤差就可能讓它撞上牆，而且不能像汽車那樣靠邊停下來修正。城市中的配送、巡檢等低空服務，需要在高樓之間依然可靠、並且知道何時不可信的定位。香港理工大學的 IPNL 在香港研究這個問題。

## 難在哪裡

- **誤差沿航線變化。** 在開闊廣場上空定位良好，幾秒後進入狹窄街道就可能變差。
- **定位與控制互相影響。** 無人機的控制器通常完全信任它收到的位置；一旦位置變得不確定，航跡就會受影響。
- **安全需要上界，而不只是估計值。** 操作者需要知道位置最多可能錯多少，才能讓無人機懸停、減速或降落。見[什麼時候可以相信一個定位結果？](/zh-tw/when-to-trust-a-position/)

## IPNL 已發表和正在進行的工作

| 方法 | 作用 | 來源 |
|---|---|---|
| 繞開定位差的區域規劃航線 | 建立城市區域的衛星定位誤差地圖，規劃避開最差區域的無人機路徑 | Zhang 與 Hsu，*Journal of Intelligent & Robotic Systems*，2018 [1] |
| 把定位和控制放進同一個模型 | 將感測器量測和飛行控制器放進同一個因子圖模型，使控制考慮定位的不確定性；模擬和真實飛行顯示航跡追蹤明顯改善 | Yang、Wen、Bai 與 Hsu，*IEEE Transactions on Vehicular Technology*，2025 [2] |
| 面向城市空中交通管理的穩健衛星導航 | 獲資助的低空無人機多感測器定位項目，2026–2029 | [項目頁面](/zh-tw/projects/urban-air-traffic-management/)（RGC/NSFC 聯合科研資助基金） |
| 面向無人機與車輛的環境感知衛星定位 | 利用對周邊環境的認識修正衛星定位 | [項目頁面](/zh-tw/projects/environment-aware-gnss/) |

這兩篇論文在摘要中以定性方式報告結果，因此本頁不引用精度數字。歡迎聯絡我們了解適合您情況的細節。

## 與 IPNL 合作

IPNL 可以根據您在自己城市採集的資料或現場測試，評估您的無人機在高樓之間的定位表現，提供低空運行的感測器融合與完整性諮詢、聯合研究項目，或為您的工程師提供培訓。所有合作均透過香港理工大學簽約。[了解合作方式](/zh-tw/engage/#industry)。

## 參考文獻


1. Zhang G., Hsu L.-T. (2018). A New Path Planning Algorithm Using GNSS Localization Error Map for UAV in Urban Area. *Journal of Intelligent & Robotic Systems*. [doi:10.1007/s10846-018-0894-5](https://doi.org/10.1007/s10846-018-0894-5)
2. Yang P.-W., Wen W., Bai S., Hsu L.-T. (2025). Tightly Joined Positioning and Control Model for Unmanned Aerial Vehicles Based on Factor Graph Optimization. *IEEE Transactions on Vehicular Technology*. [doi:10.1109/tvt.2025.3589556](https://doi.org/10.1109/tvt.2025.3589556)
