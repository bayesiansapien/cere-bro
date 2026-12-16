---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18396
url: https://huggingface.co/papers/2612.18396
arxiv_url: https://arxiv.org/abs/2612.18396
date: 2026-12-15
---

# Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration

Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper and wrist camera are replicated on the robot, while controller-native interfaces such as SONIC's motion tokens are tied to their source robot-controller configuration and require frequent re-adaptation as that configuration changes. This limits direct pooling of demonstrations across systems. To address this limitation, we present Σ-0, which learns from achieved geometry: head, root, and wrist poses and ten fingertip positions, computed from measured states by forward kinematics or from human motion tracking. Each source provides these labels without matching hardware or converting data into a controller's action space. To make such lossy labels sufficient, Σ-0 supervises fingertips where they act in the scene and executes predicted chunks continuously under inference and tracking delays, using one whole-body controller fixed across all tasks and sources. On three local G1 tasks, adding human demonstrations and a second teleoperation source raises mean success from 53.3% to 83.3% in distribution and from 8.3% to 61.7% on objects unseen in the initial teleoperation pool. Policies trained entirely on public demonstrations achieve 65-100% success across five evaluated tasks, including the first stage of a longer sorting sequence. These results show that dexterous whole-body demonstrations can be reused across collection systems without matching hardware or controllers.
