---
title: "为什么 GPS 在高楼之间会失灵"
slug: "why-gps-fails-in-cities"
description: "在高楼之间，卫星信号会被遮挡和反射，定位误差可达数十米。本文说明原因，并引用 IPNL 已发表实验中的数据。"
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## 简要说明

在开阔天空下，卫星接收机的定位精度约为 1 米。在高楼密集的城市街道中，误差可达数十米，最坏情况约 100 米。原因在于建筑物：它们会遮挡一部分卫星信号，并反射另一部分。香港理工大学的 IPNL 在香港的高楼街道中测量这一问题，并测试解决方法。

## 问题出在哪里

接收机根据多颗卫星信号的传播时间计算位置。在两旁都是高楼的街道中，有两件事会破坏这一计算。

- **信号被遮挡。** 建筑物挡住了大部分天空，能直接看到的卫星变少，剩下的卫星集中在街道上方一条狭窄的天空带中。
- **信号被反射。** 经建筑物反射后才到达接收机的信号，走过的路程比直线更长。接收机无法分辨，于是把自己的位置算得过远。这称为非视距（NLOS）接收。当直射信号和反射信号同时到达时，称为多径。

<figure style="margin:8px 0 28px;">
<img style="display:block;width:100%;height:auto;border:1px solid #dfe3ee;border-radius:6px;" width="960" height="560" src="/images/explainers/gps-urban-canyon.svg" alt="两栋高楼之间的街道：一条卫星信号直接到达手机，一条经建筑物反射后到达，一条被建筑物遮挡。" loading="lazy">
<figcaption style="font-size:0.85rem;color:#5b6478;margin-top:8px;">卫星信号在高楼之间的街道中可能遇到的三种情况。示意图，未按比例绘制。</figcaption>
</figure>

## 误差有多大

IPNL 已发表实验中的数据：

<table class="co-i-table">
<thead><tr><th>测量内容</th><th>结果</th><th>来源</th></tr></thead>
<tbody>
<tr><td>普通卫星定位，空旷地区与高楼密集地区对比</td><td>空旷地区约 1 米；高楼密集地区因多径和非视距接收，误差可达 100 米</td><td>Bai、Wen、Hsu，2020 [1]</td></tr>
<tr><td>深城市峡谷中的道路使用者</td><td>修正前误差超过 30 米</td><td>Zhang、Ng、Hsu，2020 [2]</td></tr>
<tr><td>在高楼密集区域携带的智能手机</td><td>平滑处理前平均误差 31.64 米</td><td>Zhong、Wen、Hsu，2024 [3]</td></tr>
</tbody>
</table>

## 怎样减小误差

没有单一方法能解决问题。实验室的成果分为三类。

**1. 使用建筑物的 3D 地图。** 如果接收机知道建筑物的位置，就能预测哪些卫星被遮挡、反射信号会延迟多少。这称为 3D 地图辅助（3DMA）GNSS。

- 道路使用者借助 3D 建筑模型共享测量数据，在深城市峡谷中把误差从超过 30 米降到 10 米以下 [2]。
- 利用智能手机的双频数据，3DMA GNSS 的平均定位精度达到 10 米以内 [4]。
- 阴影匹配把手机能看到的卫星与建筑物轮廓进行比对，平均误差 10.27 米，横跨街道方向的误差为 1.44 米 [5]。

**2. 把卫星定位与其他传感器结合。** 当卫星信号失效时，运动传感器、相机和 LiDAR 仍能工作。

- 把手机的卫星定位与计步运动传感器结合，在高楼密集区域把平均误差从 31.64 米降到 18.51 米 [3]。

**3. 在设备允许时，使用更精密的卫星测量。**

- 使用测量级接收机时，3DMA GNSS 结合实时动态定位（RTK），平均精度约 10 厘米 [6]。
- 在香港两条城市峡谷中使用低成本接收机，基于因子图的精密定位方法得到的平均水平误差分别为 1.606 米和 4.055 米 [7]。

## 为什么重要

30 米的误差会把行人放到马路的另一侧，把车辆放到另一条街上。送货机器人、无人机、驾驶辅助和紧急定位，都依赖在高楼之间依然可靠的位置，也依赖知道什么时候不能相信一个位置。

## 可用于测试的数据

UrbanNav 是 IPNL 在香港高楼密集的城市峡谷中采集的开放数据集，包含原始 GNSS 观测、IMU、LiDAR 和相机数据。它的目的是让任何人都能在同样的街道上测试方法并比较结果 [8]。参见 [UrbanNav 数据集]({{< relref "resources/urbannav-dataset" >}})。

## 常见问题

### 为什么我的手机在城市里定位不准？

高楼会遮挡一部分卫星信号，并反射另一部分。反射信号比直射信号走得更远，所以手机会把自己放在错误的位置，常常是在街道的另一侧。

### GPS 在高楼密集的城市里有多准？

取决于街道。IPNL 的实验显示，空旷地区约 1 米，高楼密集地区误差可达 100 米 [1]。

### 使用更多卫星系统能解决问题吗？

同时使用多个系统（GPS、北斗、Galileo、GLONASS）能看到更多卫星，有助于提高可用性。但它不能消除反射信号，所以还需要 3D 地图和其他传感器。

### "GPS"和"GNSS"是一回事吗？

GPS 是美国的系统。GNSS 是所有卫星导航系统的统称。大多数手机会同时使用多个系统。

## 参考文献

1. Bai X., Wen W., Hsu L.-T. (2020). Using Sky-Pointing Fish-eye Camera and LiDAR to Aid GNSS Single Point Positioning in Urban Canyons. *IET Intelligent Transport Systems*. [doi:10.1049/iet-its.2019.0587](https://doi.org/10.1049/iet-its.2019.0587)
2. Zhang G., Ng H.-F., Hsu L.-T. (2020). 3D Mapping Database Aided GNSS Based Collaborative Positioning Using Factor Graph Optimization. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2020.2988531](https://doi.org/10.1109/tits.2020.2988531)
3. Zhong Y., Wen W., Hsu L.-T. (2024). Trajectory Smoothing Using GNSS/PDR Integration Via Factor Graph Optimization in Urban Canyons. *IEEE Internet of Things Journal*. [doi:10.1109/jiot.2024.3396360](https://doi.org/10.1109/jiot.2024.3396360)
4. Ng H.-F., Zhang G., Hsu L.-T. (2021). Urban Positioning: 3D Mapping Aided GNSS using Dual-Frequency Pseudorange Measurements from Smartphones. *NAVIGATION*. [doi:10.1002/navi.448](https://doi.org/10.1002/navi.448)
5. Xu H., Angrisano A., Gaglione S., Hsu L.-T. (2020). Machine Learning based LOS/NLOS Classifier and Robust Estimator for GNSS Shadow Matching. *Satellite Navigation*. [doi:10.1186/s43020-020-00016-w](https://doi.org/10.1186/s43020-020-00016-w)
6. Ng H.-F., Hsu L.-T. (2021). 3D Mapping Database Aided GNSS RTK and Its Assessments in Urban Canyons. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2021.3069271](https://doi.org/10.1109/taes.2021.3069271)
7. Xin S., Geng J., Hsu L.-T. (2024). Factor Graph Optimization-based GNSS PPP-RTK: An Alternative Platform to Study Urban GNSS Precise Positioning. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3360380](https://doi.org/10.1109/taes.2024.3360380)
8. Hsu L.-T. et al. (2023). Hong Kong UrbanNav: An open-source multisensory dataset for benchmarking urban navigation algorithms. *NAVIGATION*. [doi:10.33012/navi.602](https://doi.org/10.33012/navi.602)

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","inLanguage":"zh-CN","mainEntity":[
{"@type":"Question","name":"为什么我的手机在城市里定位不准？","acceptedAnswer":{"@type":"Answer","text":"高楼会遮挡一部分卫星信号，并反射另一部分。反射信号比直射信号走得更远，所以手机会把自己放在错误的位置，常常是在街道的另一侧。"}},
{"@type":"Question","name":"GPS 在高楼密集的城市里有多准？","acceptedAnswer":{"@type":"Answer","text":"取决于街道。IPNL 已发表的实验显示，空旷地区约 1 米，高楼密集地区误差可达 100 米（Bai、Wen、Hsu，2020）。"}},
{"@type":"Question","name":"使用更多卫星系统能解决问题吗？","acceptedAnswer":{"@type":"Answer","text":"同时使用多个系统（GPS、北斗、Galileo、GLONASS）能看到更多卫星，有助于提高可用性。但它不能消除反射信号，所以还需要 3D 地图和其他传感器。"}},
{"@type":"Question","name":"GPS 和 GNSS 是一回事吗？","acceptedAnswer":{"@type":"Answer","text":"GPS 是美国的系统。GNSS 是所有卫星导航系统的统称。大多数手机会同时使用多个系统。"}}
]}
</script>
