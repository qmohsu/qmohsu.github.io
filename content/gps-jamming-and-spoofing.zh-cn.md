---
title: "GPS 干扰与欺骗：是什么，怎样应对"
slug: "gps-jamming-and-spoofing"
description: "干扰用噪声淹没卫星信号；欺骗则用虚假信号取而代之。两者对车辆、无人机、船舶和飞机的影响，多传感器融合如何帮助应对，以及 IPNL 已发表的研究结果。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 简要说明

卫星导航信号到达地面时已经非常微弱，因此很容易被扰乱。

- **干扰**用噪声把信号淹没。接收机失去定位，而且通常知道自己失去了定位。
- **欺骗**发送看起来真实的虚假信号。接收机继续报告位置，但位置是错的，而且可能察觉不到。

欺骗是两者中更危险的，因为信任虚假位置的系统可能在没有任何警报的情况下把车辆、无人机或船只引离航线。香港理工大学的 IPNL 研究欺骗如何影响结合卫星定位与其他传感器的车辆，以及如何抵御。

## 有效的应对

- **不要只依赖卫星。** 惯性传感器、摄像头和 LiDAR 不依赖卫星信号，因此可以用来核对卫星信号。
- **用其他传感器核对每次卫星更新。** 车辆自身运动无法解释的突然跳变就是警示信号。
- **了解自己的薄弱环节。** 某些地点和传感器设置会让攻击更容易成功；了解它们，就知道该在哪里加强防护。
- **为误差设定上界。** 完好性监测会告诉系统何时其定位已不可信。见[什么时候可以相信一个定位结果？](/zh-cn/when-to-trust-a-position/)

## 已发表的研究结果

| 问题 | 发现 | 来源 |
|---|---|---|
| 欺骗者在什么情况下能接管融合卫星、惯性和 LiDAR 数据的车辆？ | 取决于各传感器的更新频率：卫星与 LiDAR 的更新频率比为 1、2、5 和 10 时，若卫星噪声水平分别设定在 4、2.7、1.1 和 0.7 米以下，攻击即可成功 | Chang、Zhang、Hsu、Xu、Huang 与 Xu，*IEEE Sensors Journal*，2022 [1] |
| 攻击在哪里最有效？ | 借助空间数据库对环境分类，发现攻击成功率很大程度上取决于场景，这告诉防御方应把重点放在哪里 | Chang、Huang、Zhang、Xu 与 Hsu，*IEEE Transactions on Vehicular Technology*，2023 [2] |
| LiDAR 能保护车辆吗？ | 一个在卫星更新之间利用 LiDAR 的模型，在真实数据上显著降低了欺骗造成的定位误差，且不影响正常精度 | Chang、Zhang、Fan、Huang、Xu 与 Hsu，*IEEE Transactions on Intelligent Vehicles*，2023 [3] |

以上结果均为各论文作者报告的结果。研究攻击如何得逞，是设计防御的方法；这些论文是已发表的研究，并非工具。

## 媒体联系

当 GPS 干扰或欺骗成为新闻时，许立达教授可以解释发生了什么以及如何防护。联系：lt.hsu@polyu.edu.hk。

## 与 IPNL 合作

IPNL 可以评估您的车辆、无人机或接收机在卫星信号受损时的表现，提供传感器融合与完好性方面的咨询、联合研究项目，或为您的工程师提供培训。所有合作均通过香港理工大学签约。[了解合作方式](/zh-cn/engage/#industry)。

## 参考文献


1. Chang J.-C., Zhang L., Hsu L.-T., Xu B., Huang F., Xu D.-J. (2022). Analytic Models of a Loosely Coupled GNSS/INS/LiDAR Kalman Filter Considering Update Frequency Under a Spoofing Attack. *IEEE Sensors Journal*. [doi:10.1109/JSEN.2022.3212977](https://doi.org/10.1109/JSEN.2022.3212977)
2. Chang J.-C., Huang F., Zhang L., Xu D.-J., Hsu L.-T. (2023). Selection of Areas for Effective GNSS Spoofing Attacks to a Vehicle-Mounted MSF System Based on Scenario Classification Models. *IEEE Transactions on Vehicular Technology*. [doi:10.1109/tvt.2023.3279831](https://doi.org/10.1109/tvt.2023.3279831)
3. Chang J.-C., Zhang Y., Fan S.-W., Huang F., Xu D.-J., Hsu L.-T. (2023). An Anti-Spoofing Model Based on MVM and MCCM for a Loosely-Coupled GNSS/INS/LiDAR Kalman Filter. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3335356](https://doi.org/10.1109/tiv.2023.3335356)
