---
title: "為什麼機器人和車輛在高樓之間會失去定位"
slug: "robot-vehicle-positioning-in-cities"
description: "配送機器人、自動駕駛車輛等機器在高樓之間、隧道和停車場裡會失去定位。原因是什麼、怎樣解決，以及 IPNL 在香港發表的實驗結果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 簡要說明

依賴衛星定位的機器人或車輛，在開闊天空下表現良好，但在高樓之間就會出問題：衛星信號被遮擋和反射（見[為什麼 GPS 在高樓之間會失靈](/zh-tw/why-gps-fails-in-cities/)）。攝影機和 LiDAR 能持續追蹤運動，但距離一長就會漂移。解決方法是把它們結合起來，互補短處，並且知道何時結果不可信。香港理工大學的 IPNL 在香港街道上測試這些方法。

## 機器在哪裡失去定位

- **高樓之間。** 衛星信號只能經牆面反射後才到達接收機，定位因此偏移數十米。
- **進入有遮蓋的空間。** 出入口、坡道、隧道和停車場會完全切斷衛星信號。
- **長時間沒有衛星。** LiDAR 和視覺里程計能保持良好的局部軌跡，但會慢慢偏離真實位置。

## 已發表的實驗結果

| 方法 | 結果 | 來源 |
|---|---|---|
| 在同一估計器中融合衛星、LiDAR 和慣性量測（GLIO），在香港 UrbanNav 資料集上測試 | 定位精度比單用衛星定位或單用 LiDAR-慣性里程計提高 70% 以上 | Liu、Wen 與 Hsu，*IEEE Transactions on Intelligent Vehicles*，2023 [1] |
| 道路使用者共享衛星量測，並結合 3D 建築模型 | 在深城市峽谷中，誤差由 30 米以上降至 10 米以下 | Zhang、Ng 與 Hsu，*IEEE Transactions on Intelligent Transportation Systems*，2020 [2] |
| 用 LiDAR 識別並修正來自建築物和過往車輛的反射衛星信號 | 使用車規級接收機在多個香港城市峽谷中測試 | Wen 與 Hsu，*IEEE Transactions on Intelligent Transportation Systems*，2022 [3] |
| 基於先驗地圖的 LiDAR 定位，並給出誤差上界 | 同時為位置和航向給出保護級，在香港城市峽谷中測試 | Zhang、Liu、Wen 與 Hsu，*IEEE Transactions on Intelligent Vehicles*，2024 [4] |

以上結果均為各論文作者在其測試路線和設備上報告的結果，說明可以做到什麼，並不代表任何具體產品的表現。

## 知道何時不該相信定位

對於在人群附近工作的機器人或在路上行駛的車輛，沒有警告的錯誤定位比沒有定位更糟。IPNL 的完整性研究為誤差設定上界，當上界過大時，系統可以減速、停下或交還控制。見[完整性與可信定位](/zh-tw/research/integrity-localization/)和[什麼時候可以相信一個定位結果](/zh-tw/when-to-trust-a-position/)。

## 目前工作

- [道路到停車場過渡的無縫車輛定位](/zh-tw/projects/road-to-parking-positioning/)：從開放道路經出入口和坡道進入室內停車場，全程保持可靠定位。
- [多智能體協同 GNSS](/zh-tw/projects/multi-agent-collaborative-gnss/)：車輛和道路使用者互相修正。
- [Stairio](/zh-tw/projects/stairio/)：在室內巡檢樓梯的機器人。

## 無論您在哪裡，都可以檢測您的機器人或車輛

您可以把在自己城市採集的資料傳給 IPNL 遠端分析，也可以請實驗室在您的城市或香港城市峽谷路線上對您的機器人、車輛或感測器套件進行現場測試，與參考真值比較。兩種方式都會提供評分報告；也提供技術諮詢、聯合研究和工程團隊培訓。所有合作均透過香港理工大學簽約。[了解合作方式](/zh-tw/engage/#industry)，或先用開放的 [UrbanNav 資料集](/zh-tw/projects/urbannav/)在同一批街道上測試您的方法。

## 參考文獻

1. Liu X., Wen W., Hsu L.-T. (2023). GLIO: Tightly-Coupled GNSS/LiDAR/IMU Integration for Continuous and Drift-Free State Estimation of Intelligent Vehicles in Urban Areas. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3323648](https://doi.org/10.1109/tiv.2023.3323648)
2. Zhang G., Ng H.-F., Hsu L.-T. (2020). 3D Mapping Database Aided GNSS Based Collaborative Positioning Using Factor Graph Optimization. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2020.2988531](https://doi.org/10.1109/tits.2020.2988531)
3. Wen W., Hsu L.-T. (2022). 3D LiDAR Aided GNSS NLOS Mitigation in Urban Canyons. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2022.3167710](https://doi.org/10.1109/tits.2022.3167710)
4. Zhang J., Liu X., Wen W., Hsu L.-T. (2024). Safety-Quantifiable Planar-Feature-Based LiDAR Localization With a Prior Map for Intelligent Vehicles in Urban Scenarios. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3467115](https://doi.org/10.1109/tiv.2024.3467115)
