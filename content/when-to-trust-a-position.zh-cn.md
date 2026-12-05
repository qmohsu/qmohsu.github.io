---
title: "什么时候可以相信一个定位结果？定位完好性解读"
slug: "when-to-trust-a-position"
description: "对车辆、无人机、机器人、机场和港口而言，没有警告的错误定位是安全问题。什么是定位完好性、保护级如何工作，以及 IPNL 已发表的研究结果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 简要说明

任何定位系统都会出错。对手机地图来说只是不便；但对车辆、无人机、在人群附近工作的机器人，或机场和港口里的机器来说，*没有警告*的错误定位就是安全问题。完好性回答的是“我在哪里？”之后的第二个问题：**“这个结果最多可能错多少？我还应该用它吗？”**香港理工大学的 IPNL 专注于最困难场景下的完好性：卫星信号被遮挡和反射的密集城市。

## 完好性的三个概念

- **保护级。** 系统在给出每个定位结果的同时给出一个上界：“真实位置以极高置信度落在这个范围内。”上界越小而仍然安全，系统可用的时间就越多。
- **告警限值。** 由应用决定能容忍多大的误差：车道保持车辆的要求远比海上船只严格。保护级超过告警限值时，系统会告警，而不是继续运行。
- **故障检测与排除。** 系统检查自身的测量，找出不吻合的部分（例如反射或被欺骗的卫星信号），在它们破坏定位之前将其剔除。

航空业在开阔天空下使用这些概念已有数十年。难点在城市街道：那里的误差不符合传统方法所假设的规整统计规律。

## 已发表的研究结果

| 问题 | 结果 | 来源 |
|---|---|---|
| 城市中的上界过于保守，导致系统频繁告警 | 一种界定城市重尾误差的新方法，在城市数据集上将平均垂直保护级降低 78% 以上，计算约需 0.08 秒 | Yan、Zhong 与 Hsu，*IEEE Transactions on Aerospace and Electronic Systems*，2024 [1] |
| 在城市峡谷中发现并剔除有故障的卫星测量 | 按卫星仰角和信号强度建模误差，与传统方法相比，平均定位误差在轻度和中度城市化数据中分别降低 16% 和 9% | Yan、Xia、Brizzi、Wen 与 Hsu，*IEEE Transactions on Intelligent Vehicles*，2024 [2] |
| 检测 LiDAR 与惯性定位中的故障 | 在模拟城市环境中，检测率比传统方法提高 30%，检测延迟缩短 17–23% | Yan、Li、Huang、Wen 与 Hsu，*NAVIGATION*，2025 [3] |
| 为使用数千个测量（而非数十个）的 LiDAR 定位给出安全上界 | 同时为位置和航向给出保护级，在香港城市峡谷中测试 | Zhang、Liu、Wen 与 Hsu，*IEEE Transactions on Intelligent Vehicles*，2024 [4] |
| 装有卫星、惯性和 LiDAR 传感器的车辆遭遇卫星信号欺骗 | 利用 LiDAR 检验卫星更新、抵御欺骗的模型 | Chang、Zhang、Fan、Huang、Xu 与 Hsu，*IEEE Transactions on Intelligent Vehicles*，2023 [5] |

以上结果均为各论文作者在其数据上报告的结果；模拟结果已注明。

## 谁需要它

- **自动驾驶与辅助驾驶：**知道何时把控制交还给驾驶者。
- **城市无人机：**知道何时航线已不再安全。
- **在人群附近工作的机器人：**定位不确定时减速或停下。
- **机场、港口与物流场地：**车辆和设备必须留在指定车道和区域内。
- **面对 GPS 干扰或欺骗的任何人：**发现信号已不可信。

## 与 IPNL 合作

IPNL 可以在香港城市峡谷路线上，对照参考真值测试您系统的定位及其误差上界的表现，提供完好性设计咨询、联合研究项目，或为您的工程师提供培训。所有合作均通过香港理工大学签约。[了解合作方式](/zh-cn/engage/#industry)。延伸阅读：[完好性与可信定位](/zh-cn/research/integrity-localization/)、[为什么机器人和车辆在高楼之间会丢失定位](/zh-cn/robot-vehicle-positioning-in-cities/)，以及[为什么 GPS 在高楼之间会失灵](/en/why-gps-fails-in-cities/)（英文）。

## 参考文献


1. Yan P.-G., Zhong Y.-H., Hsu L.-T. Principal Gaussian Overbound for Heavy-Tailed Error Bounding. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3448405](https://doi.org/10.1109/taes.2024.3448405)
2. Yan P.-G., Xia X., Brizzi M., Wen W., Hsu L.-T. Subspace-Based Adaptive GMM Error Modeling for Fault-Aware Pseudorange-Based Positioning in Urban Canyons. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3450198](https://doi.org/10.1109/tiv.2024.3450198)
3. Yan P.-G., Li Z.-D., Huang F., Wen W., Hsu L.-T. Fault Detection Algorithm for Gaussian Mixture Noises: An Application in Lidar/IMU Integrated Localization Systems. *NAVIGATION*. [doi:10.33012/navi.684](https://doi.org/10.33012/navi.684)
4. Zhang J., Liu X., Wen W., Hsu L.-T. Safety-Quantifiable Planar-Feature-Based LiDAR Localization With a Prior Map for Intelligent Vehicles in Urban Scenarios. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3467115](https://doi.org/10.1109/tiv.2024.3467115)
5. Chang J.-C., Zhang Y., Fan S.-W., Huang F., Xu D.-J., Hsu L.-T. An Anti-Spoofing Model Based on MVM and MCCM for a Loosely-Coupled GNSS/INS/LiDAR Kalman Filter. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3335356](https://doi.org/10.1109/tiv.2023.3335356)
