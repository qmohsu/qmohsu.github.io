---
title: "為什麼 GPS 在高樓之間會失靈"
slug: "why-gps-fails-in-cities"
description: "在高樓之間，衛星信號會被遮擋和反射，定位誤差可達數十米。本文說明原因，並引用 IPNL 已發表實驗中的資料。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 簡要說明

在開闊天空下，衛星接收機的定位精度約為 1 米。在高樓密集的城市街道中，誤差可達數十米，最壞情況約 100 米。原因在於建築物：它們會遮擋一部分衛星信號，並反射另一部分。香港理工大學的 IPNL 在香港的高樓街道中測量這一問題，並測試解決方法。

## 問題出在哪裡

接收機根據多顆衛星信號的傳播時間計算位置。在兩旁都是高樓的街道中，有兩件事會破壞這一計算。

- **信號被遮擋。** 建築物擋住了大部分天空，能直接看到的衛星變少，剩下的衛星集中在街道上方一條狹窄的天空帶中。
- **信號被反射。** 經建築物反射後才到達接收機的信號，走過的路程比直線更長。接收機無法分辨，於是把自己的位置算得過遠。這稱為非視距（NLOS）接收。當直射信號和反射信號同時到達時，稱為多徑。

<figure style="margin:8px 0 28px;">
<img style="display:block;width:100%;height:auto;border:1px solid #dfe3ee;border-radius:6px;" width="960" height="560" src="/images/explainers/gps-urban-canyon.svg" alt="兩棟高樓之間的街道：一條衛星信號直接到達手機，一條經建築物反射後到達，一條被建築物遮擋。" loading="lazy">
<figcaption style="font-size:0.85rem;color:#5b6478;margin-top:8px;">衛星信號在高樓之間的街道中可能遇到的三種情況。示意圖，未按比例繪製。</figcaption>
</figure>

## 誤差有多大

IPNL 已發表實驗中的資料：

<table class="co-i-table">
<thead><tr><th>測量內容</th><th>結果</th><th>來源</th></tr></thead>
<tbody>
<tr><td>普通衛星定位，空曠地區與高樓密集地區對比</td><td>空曠地區約 1 米；高樓密集地區因多徑和非視距接收，誤差可達 100 米</td><td>Bai、Wen、Hsu，2020 [1]</td></tr>
<tr><td>深城市峽谷中的道路使用者</td><td>修正前誤差超過 30 米</td><td>Zhang、Ng、Hsu，2020 [2]</td></tr>
<tr><td>在高樓密集區域攜帶的智慧型手機</td><td>平滑處理前平均誤差 31.64 米</td><td>Zhong、Wen、Hsu，2024 [3]</td></tr>
</tbody>
</table>

## 怎樣減小誤差

沒有單一方法能解決問題。實驗室的成果分為三類。

**1. 使用建築物的 3D 地圖。** 如果接收機知道建築物的位置，就能預測哪些衛星被遮擋、反射信號會延遲多少。這稱為 3D 地圖輔助（3DMA）GNSS。

- 道路使用者藉助 3D 建築模型共享測量資料，在深城市峽谷中把誤差從超過 30 米降到 10 米以下 [2]。
- 利用智慧型手機的雙頻資料，3DMA GNSS 的平均定位精度達到 10 米以內 [4]。
- 陰影匹配把手機能看到的衛星與建築物輪廓進行比對，平均誤差 10.27 米，橫跨街道方向的誤差為 1.44 米 [5]。

**2. 把衛星定位與其他感測器結合。** 當衛星信號失效時，運動感測器、相機和 LiDAR 仍能工作。

- 把手機的衛星定位與計步運動感測器結合，在高樓密集區域把平均誤差從 31.64 米降到 18.51 米 [3]。

**3. 在設備允許時，使用更精密的衛星測量。**

- 使用測量級接收機時，3DMA GNSS 結合即時動態定位（RTK），平均精度約 10 公分 [6]。
- 在香港兩條城市峽谷中使用低成本接收機，基於因子圖的精密定位方法得到的平均水平誤差分別為 1.606 米和 4.055 米 [7]。

## 為什麼重要

30 米的誤差會把行人放到馬路的另一側，把車輛放到另一條街上。送貨機器人、無人機、駕駛輔助和緊急定位，都依賴在高樓之間依然可靠的位置，也依賴知道什麼時候不能相信一個位置。

## 可用於測試的資料

UrbanNav 是 IPNL 在香港高樓密集的城市峽谷中採集的開放資料集，包含原始 GNSS 觀測、IMU、LiDAR 和相機資料。它的目的是讓任何人都能在同樣的街道上測試方法並比較結果 [8]。參見 [UrbanNav 資料集]({{< relref "resources/urbannav-dataset" >}})。

## 常見問題

### 為什麼我的手機在城市裡定位不準？

高樓會遮擋一部分衛星信號，並反射另一部分。反射信號比直射信號走得更遠，所以手機會把自己放在錯誤的位置，常常是在街道的另一側。

### GPS 在高樓密集的城市裡有多準？

取決於街道。IPNL 的實驗顯示，空曠地區約 1 米，高樓密集地區誤差可達 100 米 [1]。

### 使用更多衛星系統能解決問題嗎？

同時使用多個系統（GPS、北斗、Galileo、GLONASS）能看到更多衛星，有助於提高可用性。但它不能消除反射信號，所以還需要 3D 地圖和其他感測器。

### "GPS"和"GNSS"是一回事嗎？

GPS 是美國的系統。GNSS 是所有衛星導航系統的統稱。大多數手機會同時使用多個系統。

## 參考文獻

1. Bai X., Wen W., Hsu L.-T. (2020). Using Sky-Pointing Fish-eye Camera and LiDAR to Aid GNSS Single Point Positioning in Urban Canyons. *IET Intelligent Transport Systems*. [doi:10.1049/iet-its.2019.0587](https://doi.org/10.1049/iet-its.2019.0587)
2. Zhang G., Ng H.-F., Hsu L.-T. (2020). 3D Mapping Database Aided GNSS Based Collaborative Positioning Using Factor Graph Optimization. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2020.2988531](https://doi.org/10.1109/tits.2020.2988531)
3. Zhong Y., Wen W., Hsu L.-T. (2024). Trajectory Smoothing Using GNSS/PDR Integration Via Factor Graph Optimization in Urban Canyons. *IEEE Internet of Things Journal*. [doi:10.1109/jiot.2024.3396360](https://doi.org/10.1109/jiot.2024.3396360)
4. Ng H.-F., Zhang G., Hsu L.-T. (2021). Urban Positioning: 3D Mapping Aided GNSS using Dual-Frequency Pseudorange Measurements from Smartphones. *NAVIGATION*. [doi:10.1002/navi.448](https://doi.org/10.1002/navi.448)
5. Xu H., Angrisano A., Gaglione S., Hsu L.-T. (2020). Machine Learning based LOS/NLOS Classifier and Robust Estimator for GNSS Shadow Matching. *Satellite Navigation*. [doi:10.1186/s43020-020-00016-w](https://doi.org/10.1186/s43020-020-00016-w)
6. Ng H.-F., Hsu L.-T. (2021). 3D Mapping Database Aided GNSS RTK and Its Assessments in Urban Canyons. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2021.3069271](https://doi.org/10.1109/taes.2021.3069271)
7. Xin S., Geng J., Hsu L.-T. (2024). Factor Graph Optimization-based GNSS PPP-RTK: An Alternative Platform to Study Urban GNSS Precise Positioning. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3360380](https://doi.org/10.1109/taes.2024.3360380)
8. Hsu L.-T. et al. (2023). Hong Kong UrbanNav: An open-source multisensory dataset for benchmarking urban navigation algorithms. *NAVIGATION*. [doi:10.33012/navi.602](https://doi.org/10.33012/navi.602)

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","inLanguage":"zh-TW","mainEntity":[
{"@type":"Question","name":"為什麼我的手機在城市裡定位不準？","acceptedAnswer":{"@type":"Answer","text":"高樓會遮擋一部分衛星信號，並反射另一部分。反射信號比直射信號走得更遠，所以手機會把自己放在錯誤的位置，常常是在街道的另一側。"}},
{"@type":"Question","name":"GPS 在高樓密集的城市裡有多準？","acceptedAnswer":{"@type":"Answer","text":"取決於街道。IPNL 已發表的實驗顯示，空曠地區約 1 米，高樓密集地區誤差可達 100 米（Bai、Wen、Hsu，2020）。"}},
{"@type":"Question","name":"使用更多衛星系統能解決問題嗎？","acceptedAnswer":{"@type":"Answer","text":"同時使用多個系統（GPS、北斗、Galileo、GLONASS）能看到更多衛星，有助於提高可用性。但它不能消除反射信號，所以還需要 3D 地圖和其他感測器。"}},
{"@type":"Question","name":"GPS 和 GNSS 是一回事嗎？","acceptedAnswer":{"@type":"Answer","text":"GPS 是美國的系統。GNSS 是所有衛星導航系統的統稱。大多數手機會同時使用多個系統。"}}
]}
</script>
