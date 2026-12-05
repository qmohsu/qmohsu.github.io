---
title: "GPS 干擾與欺騙：是什麼，怎樣應對"
slug: "gps-jamming-and-spoofing"
description: "干擾用雜訊淹沒衛星信號；欺騙則用虛假信號取而代之。兩者對車輛、無人機、船舶和飛機的影響，多感測器融合如何幫助應對，以及 IPNL 已發表的研究結果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 簡要說明

衛星導航信號到達地面時已經非常微弱，因此很容易被擾亂。

- **干擾**用雜訊把信號淹沒。接收機失去定位，而且通常知道自己失去了定位。
- **欺騙**發送看起來真實的虛假信號。接收機繼續報告位置，但位置是錯的，而且可能察覺不到。

欺騙是兩者中更危險的，因為信任虛假位置的系統可能在沒有任何警報的情況下把車輛、無人機或船只引離航線。香港理工大學的 IPNL 研究欺騙如何影響結合衛星定位與其他感測器的車輛，以及如何抵御。

## 有效的應對

- **不要只依賴衛星。** 慣性感測器、攝影機和 LiDAR 不依賴衛星信號，因此可以用來核對衛星信號。
- **用其他感測器核對每次衛星更新。** 車輛自身運動無法解釋的突然跳變就是警示信號。
- **了解自己的薄弱環節。** 某些地點和感測器設置會讓攻擊更容易成功；了解它們，就知道該在哪裡加強防護。
- **為誤差設定上界。** 完整性監測會告訴系統何時其定位已不可信。見[什麼時候可以相信一個定位結果？](/zh-tw/when-to-trust-a-position/)

## 已發表的研究結果

| 問題 | 發現 | 來源 |
|---|---|---|
| 欺騙者在什麼情況下能接管融合衛星、慣性和 LiDAR 資料的車輛？ | 取決於各感測器的更新頻率：衛星與 LiDAR 的更新頻率比為 1、2、5 和 10 時，若衛星雜訊水平分別設定在 4、2.7、1.1 和 0.7 米以下，攻擊即可成功 | Chang、Zhang、Hsu、Xu、Huang 與 Xu，*IEEE Sensors Journal*，2022 [1] |
| 攻擊在哪裡最有效？ | 借助空間資料庫對環境分類，發現攻擊成功率很大程度上取決於場景，這告訴防御方應把重點放在哪裡 | Chang、Huang、Zhang、Xu 與 Hsu，*IEEE Transactions on Vehicular Technology*，2023 [2] |
| LiDAR 能保護車輛嗎？ | 一個在衛星更新之間利用 LiDAR 的模型，在真實資料上顯著降低了欺騙造成的定位誤差，且不影響正常精度 | Chang、Zhang、Fan、Huang、Xu 與 Hsu，*IEEE Transactions on Intelligent Vehicles*，2023 [3] |

以上結果均為各論文作者報告的結果。研究攻擊如何得逞，是設計防御的方法；這些論文是已發表的研究，並非工具。

## 媒體聯絡

當 GPS 干擾或欺騙成為新聞時，許立達教授可以解釋發生了什麼以及如何防護。聯絡：lt.hsu@polyu.edu.hk。

## 與 IPNL 合作

IPNL 可以評估您的車輛、無人機或接收機在衛星信號受損時的表現，提供感測器融合與完整性方面的諮詢、聯合研究項目，或為您的工程師提供培訓。所有合作均透過香港理工大學簽約。[了解合作方式](/zh-tw/engage/#industry)。

## 參考文獻


1. Chang J.-C., Zhang L., Hsu L.-T., Xu B., Huang F., Xu D.-J. (2022). Analytic Models of a Loosely Coupled GNSS/INS/LiDAR Kalman Filter Considering Update Frequency Under a Spoofing Attack. *IEEE Sensors Journal*. [doi:10.1109/JSEN.2022.3212977](https://doi.org/10.1109/JSEN.2022.3212977)
2. Chang J.-C., Huang F., Zhang L., Xu D.-J., Hsu L.-T. (2023). Selection of Areas for Effective GNSS Spoofing Attacks to a Vehicle-Mounted MSF System Based on Scenario Classification Models. *IEEE Transactions on Vehicular Technology*. [doi:10.1109/tvt.2023.3279831](https://doi.org/10.1109/tvt.2023.3279831)
3. Chang J.-C., Zhang Y., Fan S.-W., Huang F., Xu D.-J., Hsu L.-T. (2023). An Anti-Spoofing Model Based on MVM and MCCM for a Loosely-Coupled GNSS/INS/LiDAR Kalman Filter. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3335356](https://doi.org/10.1109/tiv.2023.3335356)
