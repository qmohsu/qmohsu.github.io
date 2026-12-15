---
title: "为什么机器人和车辆在高楼之间会丢失定位"
slug: "robot-vehicle-positioning-in-cities"
description: "配送机器人、自动驾驶车辆等机器在高楼之间、隧道和停车场里会丢失定位。原因是什么、怎样解决，以及 IPNL 在香港发表的实验结果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 简要说明

依赖卫星定位的机器人或车辆，在开阔天空下表现良好，但在高楼之间就会出问题：卫星信号被遮挡和反射（见[为什么 GPS 在高楼之间会失灵](/zh-cn/why-gps-fails-in-cities/)）。摄像头和 LiDAR 能持续跟踪运动，但距离一长就会漂移。解决方法是把它们结合起来，互补短处，并且知道何时结果不可信。香港理工大学的 IPNL 在香港街道上测试这些方法。

## 机器在哪里丢失定位

- **高楼之间。** 卫星信号只能经墙面反射后才到达接收机，定位因此偏移数十米。
- **进入有遮盖的空间。** 出入口、坡道、隧道和停车场会完全切断卫星信号。
- **长时间没有卫星。** LiDAR 和视觉里程计能保持良好的局部轨迹，但会慢慢偏离真实位置。

## 已发表的实验结果

| 方法 | 结果 | 来源 |
|---|---|---|
| 在同一估计器中融合卫星、LiDAR 和惯性测量（GLIO），在香港 UrbanNav 数据集上测试 | 定位精度比单用卫星定位或单用 LiDAR-惯性里程计提高 70% 以上 | Liu、Wen 与 Hsu，*IEEE Transactions on Intelligent Vehicles*，2023 [1] |
| 道路使用者共享卫星测量，并结合 3D 建筑模型 | 在深城市峡谷中，误差由 30 米以上降至 10 米以下 | Zhang、Ng 与 Hsu，*IEEE Transactions on Intelligent Transportation Systems*，2020 [2] |
| 用 LiDAR 识别并修正来自建筑物和过往车辆的反射卫星信号 | 使用车规级接收机在多个香港城市峡谷中测试 | Wen 与 Hsu，*IEEE Transactions on Intelligent Transportation Systems*，2022 [3] |
| 基于先验地图的 LiDAR 定位，并给出误差上界 | 同时为位置和航向给出保护级，在香港城市峡谷中测试 | Zhang、Liu、Wen 与 Hsu，*IEEE Transactions on Intelligent Vehicles*，2024 [4] |

以上结果均为各论文作者在其测试路线和设备上报告的结果，说明可以做到什么，并不代表任何具体产品的表现。

## 知道何时不该相信定位

对于在人群附近工作的机器人或在路上行驶的车辆，没有警告的错误定位比没有定位更糟。IPNL 的完好性研究为误差设定上界，当上界过大时，系统可以减速、停下或交还控制。见[完好性与可信定位](/zh-cn/research/integrity-localization/)和[什么时候可以相信一个定位结果](/zh-cn/when-to-trust-a-position/)。

## 当前工作

- [道路到停车场过渡的无缝车辆定位](/zh-cn/projects/road-to-parking-positioning/)：从开放道路经出入口和坡道进入室内停车场，全程保持可靠定位。
- [多智能体协同 GNSS](/zh-cn/projects/multi-agent-collaborative-gnss/)：车辆和道路使用者互相修正。
- [Stairio](/zh-cn/projects/stairio/)：在室内巡检楼梯的机器人。

## 无论您在哪里，都可以检测您的机器人或车辆

您可以把在自己城市采集的数据发给 IPNL 远程分析，也可以请实验室在您的城市或香港城市峡谷路线上对您的机器人、车辆或传感器套件进行现场测试，与参考真值比较。两种方式都会提供评分报告；也提供技术咨询、联合研究和工程团队培训。所有合作均通过香港理工大学签约。[了解合作方式](/zh-cn/engage/#industry)，或先用开放的 [UrbanNav 数据集](/zh-cn/projects/urbannav/)在同一批街道上测试您的方法。

## 参考文献

1. Liu X., Wen W., Hsu L.-T. (2023). GLIO: Tightly-Coupled GNSS/LiDAR/IMU Integration for Continuous and Drift-Free State Estimation of Intelligent Vehicles in Urban Areas. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3323648](https://doi.org/10.1109/tiv.2023.3323648)
2. Zhang G., Ng H.-F., Hsu L.-T. (2020). 3D Mapping Database Aided GNSS Based Collaborative Positioning Using Factor Graph Optimization. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2020.2988531](https://doi.org/10.1109/tits.2020.2988531)
3. Wen W., Hsu L.-T. (2022). 3D LiDAR Aided GNSS NLOS Mitigation in Urban Canyons. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2022.3167710](https://doi.org/10.1109/tits.2022.3167710)
4. Zhang J., Liu X., Wen W., Hsu L.-T. (2024). Safety-Quantifiable Planar-Feature-Based LiDAR Localization With a Prior Map for Intelligent Vehicles in Urban Scenarios. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3467115](https://doi.org/10.1109/tiv.2024.3467115)
