---
title: "Why GPS fails between tall buildings"
slug: "why-gps-fails-in-cities"
description: "Between tall buildings, satellite signals are blocked and reflected, and position errors can reach tens of metres. What causes it, with figures from IPNL's published experiments."
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## In short

In open sky, a satellite receiver can find its position to about a metre. In a dense city street it can be wrong by tens of metres, and in the worst cases by about 100 metres. The cause is the buildings: they block some satellite signals and reflect others. IPNL, at The Hong Kong Polytechnic University, measures the problem in Hong Kong's high-rise streets and tests ways to fix it.

## What goes wrong

A receiver works out its position from the travel time of signals from several satellites. Two things break that in a street lined with towers.

- **Blocked signals.** Buildings hide much of the sky, so fewer satellites are in direct view, and those that remain sit in a narrow strip overhead along the street.
- **Reflected signals.** A signal that reaches the receiver only after bouncing off a building has travelled further than the straight line. The receiver cannot tell, so it places itself too far away. This is called non-line-of-sight (NLOS) reception. When the direct and the reflected signal arrive together, it is called multipath.

<figure style="margin:8px 0 28px;">
<img style="display:block;width:100%;height:auto;border:1px solid #dfe3ee;border-radius:6px;" width="960" height="560" src="/images/explainers/gps-urban-canyon.svg" alt="A street between two tall buildings: one satellite signal reaches the phone directly, one arrives after reflecting off a building, and one is blocked by a building." loading="lazy">
<figcaption style="font-size:0.85rem;color:#5b6478;margin-top:8px;">Three things can happen to a satellite signal in a street between towers. Illustration, not to scale.</figcaption>
</figure>

## How large the error is

Figures from IPNL's published experiments:

<table class="co-i-table">
<thead><tr><th>What was measured</th><th>Result</th><th>Source</th></tr></thead>
<tbody>
<tr><td>Ordinary satellite positioning, sparse area against dense urban area</td><td>About 1 m in sparse areas; "up to 100 m in dense urban areas due to the multipath effects and non-line-of-sight (NLOS) receptions"</td><td>Bai, Wen and Hsu, 2020 [1]</td></tr>
<tr><td>Road users in a deep urban canyon</td><td>Error "over 30 meters" before correction</td><td>Zhang, Ng and Hsu, 2020 [2]</td></tr>
<tr><td>A smartphone carried in a deep urban area</td><td>Average error of 31.64 m before smoothing</td><td>Zhong, Wen and Hsu, 2024 [3]</td></tr>
</tbody>
</table>

## What reduces it

No single method solves it. The lab's results fall into three groups.

**1. Use a 3D map of the buildings.** If the receiver knows where the buildings are, it can predict which satellites are blocked and how reflected signals are delayed. This is called 3D-mapping-aided (3DMA) GNSS.

- Sharing measurements between road users with a 3D building model cut the error "from over 30 meters to less than 10 meters" in a deep urban canyon [2].
- With smartphone data on two frequencies, 3DMA GNSS reached "a positioning accuracy within 10 m on average" [4].
- Shadow matching, which compares the satellites a phone can see with the building outlines, gave a mean error of 10.27 m, and 1.44 m across the street [5].

**2. Combine satellite positioning with other sensors.** Motion sensors, cameras and LiDAR keep working when the satellite signals do not.

- Combining a phone's satellite positions with its step-counting motion sensors reduced the average error "from 31.64 m to 18.51 m in a deep urban area" [3].

**3. Use more precise satellite measurements where the equipment allows.**

- With a survey-grade receiver, 3DMA GNSS combined with real-time kinematic positioning gave about 10 cm on average [6].
- With a low-cost receiver in two Hong Kong urban canyons, a factor-graph method for precise positioning gave mean horizontal errors of 1.606 m and 4.055 m [7].

## Why it matters

A 30-metre error puts a pedestrian on the wrong side of the road and a vehicle in the wrong street. Delivery robots, drones, driver assistance and emergency location all depend on positions that hold up between buildings, and on knowing when a position cannot be trusted.

## Data you can test against

UrbanNav is IPNL's open dataset collected in Hong Kong's dense urban canyons, with raw GNSS measurements, IMU, LiDAR and camera data. It exists so that anyone can test a method on the same streets and compare results [8]. See the [UrbanNav dataset]({{< relref "resources/urbannav-dataset" >}}).

## Common questions

### Why is my phone's location wrong in the city?

Tall buildings block some satellite signals and reflect others. A reflected signal travels further than a direct one, so the phone places itself in the wrong spot, often on the wrong side of the street.

### How accurate is GPS in a dense city?

It depends on the street. IPNL's experiments report about 1 m in sparse areas and errors of up to 100 m in dense urban areas [1].

### Do more satellite systems fix it?

Using more systems (GPS, BeiDou, Galileo, GLONASS) gives more satellites in view, which helps availability. It does not remove reflected signals, which is why 3D maps and other sensors are used as well.

### Is "GPS" the same as "GNSS"?

GPS is the United States' system. GNSS is the general term for all satellite navigation systems. Most phones use several at once.

## References

1. Bai X., Wen W., Hsu L.-T. (2020). Using Sky-Pointing Fish-eye Camera and LiDAR to Aid GNSS Single Point Positioning in Urban Canyons. *IET Intelligent Transport Systems*. [doi:10.1049/iet-its.2019.0587](https://doi.org/10.1049/iet-its.2019.0587)
2. Zhang G., Ng H.-F., Hsu L.-T. (2020). 3D Mapping Database Aided GNSS Based Collaborative Positioning Using Factor Graph Optimization. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2020.2988531](https://doi.org/10.1109/tits.2020.2988531)
3. Zhong Y., Wen W., Hsu L.-T. (2024). Trajectory Smoothing Using GNSS/PDR Integration Via Factor Graph Optimization in Urban Canyons. *IEEE Internet of Things Journal*. [doi:10.1109/jiot.2024.3396360](https://doi.org/10.1109/jiot.2024.3396360)
4. Ng H.-F., Zhang G., Hsu L.-T. (2021). Urban Positioning: 3D Mapping Aided GNSS using Dual-Frequency Pseudorange Measurements from Smartphones. *NAVIGATION*. [doi:10.1002/navi.448](https://doi.org/10.1002/navi.448)
5. Xu H., Angrisano A., Gaglione S., Hsu L.-T. (2020). Machine Learning based LOS/NLOS Classifier and Robust Estimator for GNSS Shadow Matching. *Satellite Navigation*. [doi:10.1186/s43020-020-00016-w](https://doi.org/10.1186/s43020-020-00016-w)
6. Ng H.-F., Hsu L.-T. (2021). 3D Mapping Database Aided GNSS RTK and Its Assessments in Urban Canyons. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2021.3069271](https://doi.org/10.1109/taes.2021.3069271)
7. Xin S., Geng J., Hsu L.-T. (2024). Factor Graph Optimization-based GNSS PPP-RTK: An Alternative Platform to Study Urban GNSS Precise Positioning. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3360380](https://doi.org/10.1109/taes.2024.3360380)
8. Hsu L.-T. et al. (2023). Hong Kong UrbanNav: An open-source multisensory dataset for benchmarking urban navigation algorithms. *NAVIGATION*. [doi:10.33012/navi.602](https://doi.org/10.33012/navi.602)

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"Why is my phone's location wrong in the city?","acceptedAnswer":{"@type":"Answer","text":"Tall buildings block some satellite signals and reflect others. A reflected signal travels further than a direct one, so the phone places itself in the wrong spot, often on the wrong side of the street."}},
{"@type":"Question","name":"How accurate is GPS in a dense city?","acceptedAnswer":{"@type":"Answer","text":"It depends on the street. IPNL's published experiments report about 1 m in sparse areas and errors of up to 100 m in dense urban areas (Bai, Wen and Hsu, 2020)."}},
{"@type":"Question","name":"Do more satellite systems fix it?","acceptedAnswer":{"@type":"Answer","text":"Using more systems (GPS, BeiDou, Galileo, GLONASS) gives more satellites in view, which helps availability. It does not remove reflected signals, which is why 3D maps and other sensors are used as well."}},
{"@type":"Question","name":"Is GPS the same as GNSS?","acceptedAnswer":{"@type":"Answer","text":"GPS is the United States' system. GNSS is the general term for all satellite navigation systems. Most phones use several at once."}}
]}
</script>
