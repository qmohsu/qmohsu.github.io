---
title: "GPS jamming and spoofing: what they are and what helps"
slug: "gps-jamming-and-spoofing"
description: "Jamming drowns out satellite signals; spoofing replaces them with false ones. What each does to vehicles, drones, ships and aircraft, how combining sensors helps, and what IPNL's published research shows."
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## In short

Satellite navigation signals are very weak by the time they reach the ground. That makes them easy to disrupt.

- **Jamming** drowns them out with noise. The receiver loses its position, and usually knows it.
- **Spoofing** sends false signals that look real. The receiver keeps reporting a position, but the wrong one, and may not know it.

Spoofing is the more dangerous of the two, because a system that trusts a false position can steer a vehicle, drone or ship off course without any alarm. IPNL, at The Hong Kong Polytechnic University, studies how spoofing affects vehicles that combine satellite positioning with other sensors, and how to resist it.

## What helps

- **Do not rely on satellites alone.** Inertial sensors, cameras and LiDAR do not depend on satellite signals, so they can check them.
- **Check each satellite update against the other sensors.** A sudden jump that the vehicle's own motion does not explain is a warning sign.
- **Know your weak spots.** Some places and sensor settings make an attack easier to succeed; knowing them tells you where to add protection.
- **Put a bound on the error.** Integrity monitoring tells the system when its position can no longer be trusted. See [when can you trust a position?](/en/when-to-trust-a-position/)

## What the published research shows

| Question | Finding | Source |
|---|---|---|
| When can a spoofer take over a vehicle that fuses satellite, inertial and LiDAR data? | It depends on how often each sensor updates: with satellite-to-LiDAR update ratios of 1, 2, 5 and 10, attacks succeeded when the satellite noise level was set below 4, 2.7, 1.1 and 0.7 m respectively | Chang, Zhang, Hsu, Xu, Huang and Xu, *IEEE Sensors Journal*, 2022 [1] |
| Where are attacks most effective? | Classifying the surroundings with a spatial database showed that attack success depends strongly on the scenario, which tells defenders where to focus | Chang, Huang, Zhang, Xu and Hsu, *IEEE Transactions on Vehicular Technology*, 2023 [2] |
| Can LiDAR protect the vehicle? | A model that uses LiDAR between satellite updates significantly reduced the position errors caused by spoofing, without hurting normal accuracy, on real-world data | Chang, Zhang, Fan, Huang, Xu and Hsu, *IEEE Transactions on Intelligent Vehicles*, 2023 [3] |

Results are as reported by each paper's authors. Studying how an attack succeeds is how defences are designed; the papers are published research, not tools.

## For journalists

When GPS jamming or spoofing is in the news, Prof. Li-Ta Hsu can explain what is happening and what protects against it. Contact: lt.hsu@polyu.edu.hk.

## Work with IPNL on it

IPNL can assess how your vehicle, drone or receiver behaves when satellite signals are degraded, advise on sensor fusion and integrity, run a joint research project, or train your engineers. All work is contracted through The Hong Kong Polytechnic University. [See how to work with us](/en/engage/#industry).

## Sources

1. Chang J.-C., Zhang L., Hsu L.-T., Xu B., Huang F., Xu D.-J. (2022). Analytic Models of a Loosely Coupled GNSS/INS/LiDAR Kalman Filter Considering Update Frequency Under a Spoofing Attack. *IEEE Sensors Journal*. [doi:10.1109/JSEN.2022.3212977](https://doi.org/10.1109/JSEN.2022.3212977)
2. Chang J.-C., Huang F., Zhang L., Xu D.-J., Hsu L.-T. (2023). Selection of Areas for Effective GNSS Spoofing Attacks to a Vehicle-Mounted MSF System Based on Scenario Classification Models. *IEEE Transactions on Vehicular Technology*. [doi:10.1109/tvt.2023.3279831](https://doi.org/10.1109/tvt.2023.3279831)
3. Chang J.-C., Zhang Y., Fan S.-W., Huang F., Xu D.-J., Hsu L.-T. (2023). An Anti-Spoofing Model Based on MVM and MCCM for a Loosely-Coupled GNSS/INS/LiDAR Kalman Filter. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3335356](https://doi.org/10.1109/tiv.2023.3335356)
