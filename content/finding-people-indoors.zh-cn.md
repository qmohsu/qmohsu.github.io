---
title: "在室内找到人：没有卫星时如何定位"
slug: "finding-people-indoors"
description: "卫星定位在建筑物内无法使用。手机自身的运动传感器、Wi-Fi 和建筑平面图如何在室内为人定位，用于紧急救援、医院、护理院和大型场馆，以及 IPNL 已发表的结果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 简要说明

在建筑物内，卫星信号太弱，无法使用。但许多服务需要知道人在室内的位置：在着火或陌生建筑里的救援人员、医院的员工和病人、护理院的住客、车站或商场的访客。香港理工大学的 IPNL 研究的室内定位，利用人本来就随身携带的手机及其传感器，几乎不需要在建筑物内安装任何设备。

## 在室内找到人的三种方法

- **计算步数和转向。** 手机的运动传感器可以跟踪步数、方向和高度，这称为行人航位推算。它不需要建筑物内的设备，但误差会随距离增大。
- **用行为识别地点。** 转过某个拐角或走上楼梯总发生在固定地点。把这些时刻当作地标，系统就能修正漂移，就像视觉系统认出曾经见过的地方一样。
- **利用现有的信号和地图。** 如果系统能模拟墙壁如何扭曲信号，Wi-Fi 往返时间测距和建筑平面图就能确定位置。

## 已发表的研究结果

| 方法 | 结果 | 来源 |
|---|---|---|
| 只用手机运动传感器，把转向当作地标来修正漂移 | 无需安装设备的室内定位，在不同场景中测试 | Bai、Wen、Hsu 与 Yang，*IEEE Transactions on Aerospace and Electronic Systems*，2024 [1] |
| 用手机运动传感器跨楼层进行 3D 跟踪，以拐角和楼梯为地标，用于紧急救援 | 在智能手机测试中，跟踪效果优于现有的基于学习和基于滤波的方法 | Bai、Wen、Su 与 Hsu，*IEEE Transactions on Mobile Computing*，2025 [2] |
| Wi-Fi 往返时间测距，加上墙壁扭曲信号的模型和平面图 | 在视距条件差、接入点稀少时优于现有方法 | Liang、Zhang 与 Hsu，*IEEE Transactions on Instrumentation and Measurement*，2026 [3] |
| 在高楼之间的户外，把手机的卫星定位与步数计算结合 | 在深城市区域，平均误差由 31.64 米降至 18.51 米 | Zhong、Wen 与 Hsu，*IEEE Internet of Things Journal*，2024 [4] |

以上结果均为各论文作者在其测试地点报告的结果。IPNL 目前尚无专门的医疗项目；本页提到的用途是这些方法适用的领域，并非已完成的部署。

## 延伸阅读

- 著作：[《Principles of Indoor Positioning and Indoor Navigation》](/zh-cn/publications/book-2025-principles-of-indoor-positioning-and-indoor-navigation/)（Artech House，2026），Li-Ta Hsu、Guohao Zhang、Weisong Wen 著，配套代码见 [IPIN-Examples](/zh-cn/resources/ipin-examples/)。
- 综述：Bai 等，*IEEE Transactions on Instrumentation and Measurement*，2024，关于以行人航位推算为核心的室内定位 [5]。
- 研究方向：[室内外无缝定位](/zh-cn/research/seamless-pnt-embodied/)。

## 与 IPNL 合作

IPNL 可以测试您的设备或应用在室内以及室内外之间为人定位的表现，提供设计咨询、联合研究项目，或为您的工程师提供培训。所有合作均通过香港理工大学签约。[了解合作方式](/zh-cn/engage/#industry)。

## 参考文献


1. Bai S.-Y., Wen W., Hsu L.-T., Yang P.-W. (2024). Factor Graph Optimization-Based Smartphone IMU-Only Indoor SLAM With Multi-Hypothesis Turning Behavior Loop Closures. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3430256](https://doi.org/10.1109/taes.2024.3430256)
2. Bai S.-Y., Wen W., Su D., Hsu L.-T. (2025). Graph-Based Indoor 3D Pedestrian Location Tracking With Inertial-Only Perception. *IEEE Transactions on Mobile Computing*. [doi:10.1109/tmc.2025.3526196](https://doi.org/10.1109/tmc.2025.3526196)
3. Liang Q., Zhang G., Hsu L.-T. (2026). Accurate Wi-Fi RTT Indoor Positioning with NLOS Mitigation by Floor Map: A Multi-Wall Modeling Approach. *IEEE Transactions on Instrumentation and Measurement*. [doi:10.1109/TIM.2024.3436101](https://doi.org/10.1109/TIM.2024.3436101)
4. Zhong Y., Wen W., Hsu L.-T. (2024). Trajectory Smoothing Using GNSS/PDR Integration Via Factor Graph Optimization in Urban Canyons. *IEEE Internet of Things Journal*. [doi:10.1109/jiot.2024.3396360](https://doi.org/10.1109/jiot.2024.3396360)
5. Bai S.-Y., Wen W., Li Y., Shi C., Hsu L.-T. (2024). Towards Persistent Spatial Awareness: A Review of Pedestrian Dead Reckoning-Centric Indoor Positioning. *IEEE Transactions on Instrumentation and Measurement*. [doi:10.1109/tim.2024.3470043](https://doi.org/10.1109/tim.2024.3470043)
