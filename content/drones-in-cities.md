---
title: "Flying drones between tall buildings: the positioning problem"
slug: "drones-in-cities"
description: "Drones in dense cities face the same satellite-signal problems as cars, with less room for error. Why urban drone positioning is hard, what helps, and IPNL's published and funded work on it."
date: 2026-12-05
layout: "explainer"
hero_bg: "/images/explainers/urban-canyon-hero.jpg"
---

## In short

Below the rooftops of a dense city, a drone receives satellite signals that are blocked and reflected by buildings, just as a car does in the street below (see [why GPS fails between tall buildings](/en/why-gps-fails-in-cities/)). But a drone has less margin: a few metres of error can put it into a wall, and a wrong position cannot be corrected by stopping at the kerb. Delivery, inspection and other low-altitude services in cities need positioning that holds up between buildings and that knows when it cannot be trusted. IPNL, at The Hong Kong Polytechnic University, works on this problem in Hong Kong.

## What makes it hard

- **Errors change along the route.** Positioning can be good over an open square and poor in a narrow street a few seconds later.
- **Positioning and control affect each other.** A drone's controller usually trusts whatever position it is given. When the position becomes uncertain, the flight path suffers.
- **Safety needs a bound, not just an estimate.** An operator needs to know how wrong the position might be, so the drone can hold, slow down or land. See [when can you trust a position?](/en/when-to-trust-a-position/)

## What IPNL has published and is working on

| Approach | What it does | Source |
|---|---|---|
| Plan the route around poor positioning | Builds a map of expected satellite-positioning error across a city area and plans drone paths that avoid the worst parts | Zhang and Hsu, *Journal of Intelligent & Robotic Systems*, 2018 [1] |
| Join positioning and control in one model | Puts the sensor measurements and the flight controller into one factor-graph model, so control takes positioning uncertainty into account; simulations and real-world flights showed significantly better trajectory following | Yang, Wen, Bai and Hsu, *IEEE Transactions on Vehicular Technology*, 2025 [2] |
| Robust satellite navigation for urban air traffic management | A funded programme on multi-sensor positioning for low-altitude drones, 2026–2029 | [Project page](/en/projects/urban-air-traffic-management/) (RGC/NSFC Joint Research Scheme) |
| Environment-aware satellite positioning for drones and vehicles | Uses knowledge of the surroundings to correct satellite positioning | [Project page](/en/projects/environment-aware-gnss/) |

The two papers report their results in qualitative terms in their abstracts, so this page quotes no accuracy figure. Ask us for the detail that fits your case.

## Work with IPNL on it

IPNL can assess how your drone's positioning behaves between tall buildings, from data you record in your own city or by testing on-site, advise on sensor fusion and integrity for low-altitude operations, run a joint research project, or train your engineers. All work is contracted through The Hong Kong Polytechnic University. [See how to work with us](/en/engage/#industry).

## Sources

1. Zhang G., Hsu L.-T. (2018). A New Path Planning Algorithm Using GNSS Localization Error Map for UAV in Urban Area. *Journal of Intelligent & Robotic Systems*. [doi:10.1007/s10846-018-0894-5](https://doi.org/10.1007/s10846-018-0894-5)
2. Yang P.-W., Wen W., Bai S., Hsu L.-T. (2025). Tightly Joined Positioning and Control Model for Unmanned Aerial Vehicles Based on Factor Graph Optimization. *IEEE Transactions on Vehicular Technology*. [doi:10.1109/tvt.2025.3589556](https://doi.org/10.1109/tvt.2025.3589556)
