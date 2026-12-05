---
title: "Finding people indoors: positioning without satellites"
slug: "finding-people-indoors"
description: "Satellite positioning does not work inside buildings. How a phone's own motion sensors, Wi-Fi and building maps can locate people indoors, for emergency response, hospitals, care homes and large venues, with IPNL's published results."
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## In short

Inside a building, satellite signals are too weak to use. Yet many services need to know where a person is indoors: emergency responders in a burning or unfamiliar building, staff and patients in a hospital, residents in a care home, visitors in a station or mall. IPNL, at The Hong Kong Polytechnic University, works on indoor positioning that uses what a person already carries, a phone and its sensors, and needs little or nothing installed in the building.

## Three ways to find a person indoors

- **Count steps and turns.** A phone's motion sensors can track steps, heading and height. This is called pedestrian dead reckoning. It needs no equipment in the building, but errors grow with distance.
- **Recognise places by behaviour.** Turning a corner or climbing stairs happens at fixed places. Treating these moments as landmarks lets the system correct its drift, much as a camera-based system recognises a place it has seen before.
- **Use signals and maps already there.** Wi-Fi round-trip-time ranging and the building's floor plan can fix the position, if the system models how walls distort the signal.

## What the published research shows

| Method | Result | Source |
|---|---|---|
| Phone motion sensors only, with turns used as landmarks to correct drift | Indoor localization with no installed equipment, tested in different scenarios | Bai, Wen, Hsu and Yang, *IEEE Transactions on Aerospace and Electronic Systems*, 2024 [1] |
| 3D tracking across floors from phone motion sensors, with corners and stairs as landmarks, for emergency response | Better location tracking than current learning-based and filtering-based methods, in smartphone tests | Bai, Wen, Su and Hsu, *IEEE Transactions on Mobile Computing*, 2025 [2] |
| Wi-Fi round-trip-time ranging with a model of how walls distort the signal, plus the floor map | Outperformed existing methods under poor line-of-sight and with few access points | Liang, Zhang and Hsu, *IEEE Transactions on Instrumentation and Measurement*, 2026 [3] |
| Combining a phone's satellite positions with its step counting, outdoors between tall buildings | Average error reduced from 31.64 m to 18.51 m in a deep urban area | Zhong, Wen and Hsu, *IEEE Internet of Things Journal*, 2024 [4] |

Results are as reported by each paper's authors, on their test sites. IPNL has no dedicated healthcare project yet; the uses named on this page are where the methods apply, not completed deployments.

## Learn more

- Book: [*Principles of Indoor Positioning and Indoor Navigation*](/en/publications/book-2025-principles-of-indoor-positioning-and-indoor-navigation/) (Artech House, 2026), by Li-Ta Hsu, Guohao Zhang and Weisong Wen, with companion code in [IPIN-Examples](/en/resources/ipin-examples/).
- Review: Bai et al., *IEEE Transactions on Instrumentation and Measurement*, 2024, on pedestrian dead reckoning for indoor positioning [5].
- Research: [seamless positioning indoors and outdoors](/en/research/seamless-pnt-embodied/).

## Work with IPNL on it

IPNL can test how your device or app locates people indoors and between indoor and outdoor, advise on the design, run a joint research project, or train your engineers. All work is contracted through The Hong Kong Polytechnic University. [See how to work with us](/en/engage/#industry).

## Sources

1. Bai S.-Y., Wen W., Hsu L.-T., Yang P.-W. (2024). Factor Graph Optimization-Based Smartphone IMU-Only Indoor SLAM With Multi-Hypothesis Turning Behavior Loop Closures. *IEEE Transactions on Aerospace and Electronic Systems*. [doi:10.1109/taes.2024.3430256](https://doi.org/10.1109/taes.2024.3430256)
2. Bai S.-Y., Wen W., Su D., Hsu L.-T. (2025). Graph-Based Indoor 3D Pedestrian Location Tracking With Inertial-Only Perception. *IEEE Transactions on Mobile Computing*. [doi:10.1109/tmc.2025.3526196](https://doi.org/10.1109/tmc.2025.3526196)
3. Liang Q., Zhang G., Hsu L.-T. (2026). Accurate Wi-Fi RTT Indoor Positioning with NLOS Mitigation by Floor Map: A Multi-Wall Modeling Approach. *IEEE Transactions on Instrumentation and Measurement*. [doi:10.1109/TIM.2024.3436101](https://doi.org/10.1109/TIM.2024.3436101)
4. Zhong Y., Wen W., Hsu L.-T. (2024). Trajectory Smoothing Using GNSS/PDR Integration Via Factor Graph Optimization in Urban Canyons. *IEEE Internet of Things Journal*. [doi:10.1109/jiot.2024.3396360](https://doi.org/10.1109/jiot.2024.3396360)
5. Bai S.-Y., Wen W., Li Y., Shi C., Hsu L.-T. (2024). Towards Persistent Spatial Awareness: A Review of Pedestrian Dead Reckoning-Centric Indoor Positioning. *IEEE Transactions on Instrumentation and Measurement*. [doi:10.1109/tim.2024.3470043](https://doi.org/10.1109/tim.2024.3470043)
