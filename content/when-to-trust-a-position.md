---
title: "When can you trust a position? Positioning integrity explained"
slug: "when-to-trust-a-position"
description: "For vehicles, drones, robots, airports and ports, a position that is wrong without warning is a safety problem. What positioning integrity means, how a protection level works, and what IPNL's published research shows."
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## In short

Every positioning system is sometimes wrong. For a phone map that is an annoyance. For a vehicle, a drone, a robot near people or a machine in an airport or port, a position that is wrong *without warning* is a safety problem. Integrity is the part of positioning that answers a second question after "where am I?": **"how wrong could this be, and should I still use it?"** IPNL, at The Hong Kong Polytechnic University, works on integrity for the places where it is hardest: dense cities, where satellite signals are blocked and reflected.

## Three ideas behind integrity

- **Protection level.** Alongside each position, the system states a bound: "the true position is within this many metres, with very high confidence." A smaller bound that is still safe means the system can be used more of the time.
- **Alert limit.** The application decides how large an error it can tolerate: a lane-keeping vehicle needs far less than a ship at sea. If the protection level is larger than the alert limit, the system raises an alert instead of carrying on.
- **Fault detection and exclusion.** The system checks its own measurements for ones that do not fit, such as a reflected satellite signal or a spoofed one, and removes them before they corrupt the position.

Aviation has used these ideas for decades, in open sky. The hard part is a city street, where errors do not follow the neat statistical patterns that classic methods assume.

## What the published research shows

| Problem | Result | Source |
|---|---|---|
| Bounds that are too cautious in cities, so the system alerts too often | A new way to bound heavy-tailed urban errors cut the mean vertical protection level by more than 78% on an urban dataset, computed in about 0.08 s | Yan, Zhong and Hsu, *IEEE Transactions on Aerospace and Electronic Systems*, 2024 [1] |
| Finding and removing faulty satellite measurements in urban canyons | Modelling errors by satellite elevation and signal strength reduced mean positioning error by 16% and 9% (slightly and medium urbanised data) against the conventional method | Yan, Xia, Brizzi, Wen and Hsu, *IEEE Transactions on Intelligent Vehicles*, 2024 [2] |
| Detecting faults in LiDAR and inertial localization | 30% better detection rate and 17–23% shorter detection delay than the conventional method, in a simulated urban environment | Yan, Li, Huang, Wen and Hsu, *NAVIGATION*, 2025 [3] |
| A safety bound for LiDAR localization, which uses thousands of measurements instead of tens | Protection levels for both position and heading, tested in Hong Kong urban canyons | Zhang, Liu, Wen and Hsu, *IEEE Transactions on Intelligent Vehicles*, 2024 [4] |
| Spoofed satellite signals on a vehicle with satellite, inertial and LiDAR sensors | A model that uses LiDAR to check satellite updates and resist spoofing | Chang, Zhang, Fan, Huang, Xu and Hsu, *IEEE Transactions on Intelligent Vehicles*, 2023 [5] |

Results are as reported by each paper's authors, on their data. The simulated result is marked as such.

## Who needs this

- **Autonomous and assisted driving:** knowing when to hand control back.
- **Drones in cities:** knowing when a flight path is no longer safe to hold.
- **Robots near people:** slowing or stopping when the position is uncertain.
- **Airports, ports and logistics yards:** vehicles and equipment that must stay in their lanes and zones.
- **Anyone facing GPS jamming or spoofing:** detecting that the signals cannot be trusted. See [GPS jamming and spoofing](/en/gps-jamming-and-spoofing/).

## Work with IPNL on it

IPNL can test how your system's position and its error bound behave on Hong Kong's urban-canyon routes against reference ground truth, advise on integrity design, run a joint research project, or train your engineers. All work is contracted through The Hong Kong Polytechnic University. [See how to work with us](/en/engage/#industry). Background: [integrity and trustworthy localization](/en/research/integrity-localization/), [why GPS fails between tall buildings](/en/why-gps-fails-in-cities/) and [why robots and vehicles lose their position between buildings](/en/robot-vehicle-positioning-in-cities/).

## Sources

1. Yan P.-G., Zhong Y.-H., Hsu L.-T. Principal Gaussian Overbound for Heavy-Tailed Error Bounding. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3448405](https://doi.org/10.1109/taes.2024.3448405)
2. Yan P.-G., Xia X., Brizzi M., Wen W., Hsu L.-T. Subspace-Based Adaptive GMM Error Modeling for Fault-Aware Pseudorange-Based Positioning in Urban Canyons. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3450198](https://doi.org/10.1109/tiv.2024.3450198)
3. Yan P.-G., Li Z.-D., Huang F., Wen W., Hsu L.-T. Fault Detection Algorithm for Gaussian Mixture Noises: An Application in Lidar/IMU Integrated Localization Systems. *NAVIGATION*. [doi:10.33012/navi.684](https://doi.org/10.33012/navi.684)
4. Zhang J., Liu X., Wen W., Hsu L.-T. Safety-Quantifiable Planar-Feature-Based LiDAR Localization With a Prior Map for Intelligent Vehicles in Urban Scenarios. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3467115](https://doi.org/10.1109/tiv.2024.3467115)
5. Chang J.-C., Zhang Y., Fan S.-W., Huang F., Xu D.-J., Hsu L.-T. An Anti-Spoofing Model Based on MVM and MCCM for a Loosely-Coupled GNSS/INS/LiDAR Kalman Filter. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3335356](https://doi.org/10.1109/tiv.2023.3335356)
