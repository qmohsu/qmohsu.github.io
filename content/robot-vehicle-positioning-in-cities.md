---
title: "Why robots and vehicles lose their position between buildings"
slug: "robot-vehicle-positioning-in-cities"
description: "Delivery robots, autonomous vehicles and other machines lose their position between tall buildings, in tunnels and in car parks. Why it happens, what fixes it, and what IPNL's published Hong Kong experiments show."
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## In short

A robot or vehicle that relies on satellite positioning works well in open sky and badly between tall buildings, where signals are blocked and reflected (see [why GPS fails between tall buildings](/en/why-gps-fails-in-cities/)). Cameras and LiDAR can keep track of movement, but they drift over distance. The answer is to combine them so each covers the other's weakness, and to know when the result cannot be trusted. IPNL, at The Hong Kong Polytechnic University, tests these methods on Hong Kong's streets.

## Where machines lose their position

- **Between tall buildings.** Satellite signals reach the receiver only by bouncing off walls, so the position is pulled sideways by tens of metres.
- **Into covered spaces.** Entrances, ramps, tunnels and car parks cut satellite signals off completely.
- **Over long runs without satellites.** LiDAR and camera odometry keep a good local track but slowly drift away from the true position.

## What the published experiments show

| Method | Result | Source |
|---|---|---|
| Satellite, LiDAR and inertial measurements fused in one estimator (GLIO), tested on the UrbanNav Hong Kong dataset | More than 70% better positioning accuracy than satellite positioning alone or LiDAR-inertial odometry alone | Liu, Wen and Hsu, *IEEE Transactions on Intelligent Vehicles*, 2023 [1] |
| Road users sharing satellite measurements, with a 3D building model | Error cut from over 30 metres to less than 10 metres in a deep urban canyon | Zhang, Ng and Hsu, *IEEE Transactions on Intelligent Transportation Systems*, 2020 [2] |
| LiDAR used to find and correct reflected satellite signals, from both buildings and passing vehicles | Tested in several Hong Kong urban canyons with an automotive-grade receiver | Wen and Hsu, *IEEE Transactions on Intelligent Transportation Systems*, 2022 [3] |
| LiDAR localization against a prior map, with a bound on how wrong it can be | A protection level for both position and heading, tested in Hong Kong urban canyons | Zhang, Liu, Wen and Hsu, *IEEE Transactions on Intelligent Vehicles*, 2024 [4] |

Results are as reported by each paper's authors, on their test routes and equipment. They show what is possible, not what any particular product will achieve.

## Knowing when not to trust the position

For a robot near people or a vehicle on the road, a position that is wrong without warning is worse than no position. IPNL's integrity research puts a bound on the error, so the system can slow down, stop or hand over when the bound is too large. See [when can you trust a position?](/en/when-to-trust-a-position/) and [integrity and trustworthy localization](/en/research/integrity-localization/).

## Current work

- [Seamless vehicle positioning across road-to-parking transitions](/en/projects/road-to-parking-positioning/): keeping a reliable position from the open road, through entrance zones and ramps, into covered car parks.
- [Multi-agent collaborative GNSS](/en/projects/multi-agent-collaborative-gnss/): vehicles and road users correcting each other.
- [Stairio](/en/projects/stairio/): a robot that inspects staircases indoors.

## Get your robot or vehicle checked, wherever you are

Send IPNL data recorded in your own city for remote analysis, or have the lab test your robot, vehicle or sensor kit on-site, in your city or on its Hong Kong urban-canyon routes, against reference ground truth. Either way you get a scored report. It also offers consultancy, joint research and training for engineering teams. All work is contracted through The Hong Kong Polytechnic University. [See how to work with us](/en/engage/#industry), or start with the open [UrbanNav dataset](/en/projects/urbannav/) and test your method on the same streets.

## Sources

1. Liu X., Wen W., Hsu L.-T. (2023). GLIO: Tightly-Coupled GNSS/LiDAR/IMU Integration for Continuous and Drift-Free State Estimation of Intelligent Vehicles in Urban Areas. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2023.3323648](https://doi.org/10.1109/tiv.2023.3323648)
2. Zhang G., Ng H.-F., Hsu L.-T. (2020). 3D Mapping Database Aided GNSS Based Collaborative Positioning Using Factor Graph Optimization. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2020.2988531](https://doi.org/10.1109/tits.2020.2988531)
3. Wen W., Hsu L.-T. (2022). 3D LiDAR Aided GNSS NLOS Mitigation in Urban Canyons. *IEEE Transactions on Intelligent Transportation Systems*. [doi:10.1109/tits.2022.3167710](https://doi.org/10.1109/tits.2022.3167710)
4. Zhang J., Liu X., Wen W., Hsu L.-T. (2024). Safety-Quantifiable Planar-Feature-Based LiDAR Localization With a Prior Map for Intelligent Vehicles in Urban Scenarios. *IEEE Transactions on Intelligent Vehicles*. [doi:10.1109/tiv.2024.3467115](https://doi.org/10.1109/tiv.2024.3467115)
