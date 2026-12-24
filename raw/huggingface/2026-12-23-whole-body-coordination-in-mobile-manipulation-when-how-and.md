---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.37522
url: https://huggingface.co/papers/2612.37522
arxiv_url: https://arxiv.org/abs/2612.37522
date: 2026-12-23
---

# Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?

We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Prior surveys largely study mobile manipulation by embodiment, planning method, or learning paradigm in isolation rather than comparing how systems coordinate. That comparison is pressing as module boundaries blur: robot-use agents issue motion commands via tools or code, learned policies assist task planning, and whole-body controllers handle more coordinated motion. Reviewing wheeled, legged, and hybrid robots, we ask how coordination responsibilities should be distributed across a system, distinguishing the functions of Planning, Acting, and Controlling (PAC) from the modules performing them. This division shapes what a policy must learn: depending on what the controller handles, it may jointly predict base and arm motions or simply output hand targets. We also examine how robots learn coordination across embodiments from real and simulated sources, from human videos to robot data, and compare how observation representations and action spaces capture body-hand and mobility-manipulation coupling. Assessing these choices requires more than task success, which rarely reveals whether a robot relied on a good starting stance, active body adjustment, or low-level control, or whether it can recover from disturbances. Comparing benchmarks with real-world applications, we analyze when whole-body coordination is needed, its practical gains, and the open challenges limiting its reliability. We hope this survey encourages researchers across robotics to recognize shared coordination problems and explore new solutions.
