# RL-based service orchestration for edge inference

Master's thesis for my engineering degree at ESI Algiers, carried out at Ruhr University Bochum from March to August 2026.

The thesis is my own work. The code lives in the lab's private repository and isn't public, so this repo covers the design, the experiments and the results. I'm happy to walk through the implementation in an interview.

**[Read the full dissertation (PDF)](docs/dissertation.pdf)**

## The problem

An edge cluster runs four inference services: face detection, object detection, heat-anomaly detection and baby-cry detection. Each service comes in a light, a medium and a heavy model variant. Demand changes, boards go down, and the heavier variants need more memory or a GPU. The orchestrator has to keep deciding where each service runs, which variant it uses, and whether moving or switching it is worth the interruption.

![Architecture: the cloud level sends structured requests; the near-edge control host runs the orchestration policy; worker boards execute the inference containers](docs/figures/architecture.png)

## Approach

- **One policy for all lifecycle decisions.** A MaskablePPO policy (sb3-contrib) picks one of 97 actions: do nothing, or place service *s* on node *n* with variant *v*. The service's current state turns that into a deployment, a migration or a variant switch.
- **Hard constraints in a mask, not the reward.** Before sampling, the mask removes:
  - placements whose memory doesn't fit
  - GPU variants on boards without a GPU
  - personal data (faces, audio recorded at home) sent to the cloud
  - actions on services that are still starting or in cooldown
  - more than four reconfigurations in five minutes

  On average, 67% of actions were illegal at a given decision.
- **A reward that prices the trade-offs.** It covers latency against each service's requirement, configured model utility, unserved demand, resource overload, and the cost of deploying, migrating or switching.
- **One decision interface, two backends.** The simulator and the live cluster share the same observation (378 features), mask, action resolver and reward code. The simulator is event-driven and models queueing, demand, heating and the image cache. I calibrated it from a 168-minute measurement campaign on the boards.

## Hardware

A K3s cluster. A Jetson AGX Orin hosts the policy, container registry and Prometheus. Up to four Jetson Orin Nano workers run the inference containers. The cloud slot exists only in simulation.

![Node-slot topology: the AGX Orin control host above eight placement slots, four physical Orin Nano boards, three reserved or excluded slots and one simulated cloud slot](docs/figures/topology.png)

## Results

**Simulation.** The test set was 20 held-out scenarios, with 8 independently trained seeds. PPO had the highest reward of the seven policies, ahead of a threshold-with-hysteresis controller by +0.124 reward per 10 s: about 6%, 95% CI [+0.095, +0.152]. Annealing the learning rate and entropy coefficient beat a constant schedule.

![PPO training reward and validation reward across eight seeds over 12 million transitions](docs/figures/training.png)

**Hardware.** 6 policies × 8 frozen workloads, 48 runs of about 100 minutes each, with cold image caches:

| Policy | Availability | Demand served | Actions per run |
|---|---|---|---|
| Least loaded | 0.926 | 0.996 | 5.1 |
| Threshold + hysteresis | 0.873 | 0.995 | 5.5 |
| **PPO** | **0.805** | **0.949** | 17.4 |
| Greedy utility | 0.660 | 0.671 | 5.5 |
| Random feasible | 0.449 | 0.725 | 66.1 |

![Availability, demand served, latency compliance, configured quality and intervention frequency for six policies on eight hardware workloads](docs/figures/hardware-outcomes.png)

- **Against weaker baselines:** PPO clearly beat greedy, random and round-robin placement, and ran higher-utility model variants than the two conservative heuristics.
- **Against conservative heuristics:** least-loaded and threshold kept services up more often with fewer actions. The reward differences against them were not statistically resolved.
- **The simulator was optimistic.** Measured reward fell below its prediction in 38 of 48 runs. The main causes were cold image pulls (the 6.6 GB GPU image took about 16 minutes to pull) and decision intervals longer than modelled.

<img src="docs/figures/sim-vs-hardware.png" width="520" alt="Predicted versus measured reward rate per policy and workload; most points fall below the diagonal">

## What I'd do next

- Retrain with the measured pull rate.
- Repeat the hardware runs in counterbalanced order.
- Fix the gaps in resource telemetry.
- Measure task accuracy on labelled data instead of configured utility scores.

## Stack

Python, Stable-Baselines3 / sb3-contrib, Gymnasium, Kubernetes (K3s) Python client, Prometheus, Docker, NVIDIA Jetson.
