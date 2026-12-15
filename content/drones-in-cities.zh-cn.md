---
title: "在高楼之间飞行的无人机：定位难题"
slug: "drones-in-cities"
description: "在密集城市中，无人机面对与汽车相同的卫星信号问题，但容错空间更小。为什么城市无人机定位困难、什么方法有效，以及 IPNL 已发表和获资助的相关工作。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 简要说明

在密集城市的楼顶以下，无人机接收到的卫星信号会被建筑物遮挡和反射，与下方街道上的汽车一样（见[为什么 GPS 在高楼之间会失灵](/zh-cn/why-gps-fails-in-cities/)）。但无人机的容错空间更小：几米的误差就可能让它撞上墙，而且不能像汽车那样靠边停下来修正。城市中的配送、巡检等低空服务，需要在高楼之间依然可靠、并且知道何时不可信的定位。香港理工大学的 IPNL 在香港研究这个问题。

## 难在哪里

- **误差沿航线变化。** 在开阔广场上空定位良好，几秒后进入狭窄街道就可能变差。
- **定位与控制互相影响。** 无人机的控制器通常完全信任它收到的位置；一旦位置变得不确定，航迹就会受影响。
- **安全需要上界，而不只是估计值。** 操作者需要知道位置最多可能错多少，才能让无人机悬停、减速或降落。见[什么时候可以相信一个定位结果？](/zh-cn/when-to-trust-a-position/)

## IPNL 已发表和正在进行的工作

| 方法 | 作用 | 来源 |
|---|---|---|
| 绕开定位差的区域规划航线 | 建立城市区域的卫星定位误差地图，规划避开最差区域的无人机路径 | Zhang 与 Hsu，*Journal of Intelligent & Robotic Systems*，2018 [1] |
| 把定位和控制放进同一个模型 | 将传感器测量和飞行控制器放进同一个因子图模型，使控制考虑定位的不确定性；仿真和真实飞行显示航迹跟踪明显改善 | Yang、Wen、Bai 与 Hsu，*IEEE Transactions on Vehicular Technology*，2025 [2] |
| 面向城市空中交通管理的鲁棒卫星导航 | 获资助的低空无人机多传感器定位项目，2026–2029 | [项目页面](/zh-cn/projects/urban-air-traffic-management/)（RGC/NSFC 联合科研资助基金） |
| 面向无人机与车辆的环境感知卫星定位 | 利用对周边环境的认识修正卫星定位 | [项目页面](/zh-cn/projects/environment-aware-gnss/) |

这两篇论文在摘要中以定性方式报告结果，因此本页不引用精度数字。欢迎联系我们了解适合您情况的细节。

## 与 IPNL 合作

IPNL 可以根据您在自己城市采集的数据或现场测试，评估您的无人机在高楼之间的定位表现，提供低空运行的传感器融合与完好性咨询、联合研究项目，或为您的工程师提供培训。所有合作均通过香港理工大学签约。[了解合作方式](/zh-cn/engage/#industry)。

## 参考文献


1. Zhang G., Hsu L.-T. (2018). A New Path Planning Algorithm Using GNSS Localization Error Map for UAV in Urban Area. *Journal of Intelligent & Robotic Systems*. [doi:10.1007/s10846-018-0894-5](https://doi.org/10.1007/s10846-018-0894-5)
2. Yang P.-W., Wen W., Bai S., Hsu L.-T. (2025). Tightly Joined Positioning and Control Model for Unmanned Aerial Vehicles Based on Factor Graph Optimization. *IEEE Transactions on Vehicular Technology*. [doi:10.1109/tvt.2025.3589556](https://doi.org/10.1109/tvt.2025.3589556)
