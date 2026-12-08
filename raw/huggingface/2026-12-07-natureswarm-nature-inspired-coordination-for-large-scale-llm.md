---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.041889+00:00
arxiv_id: 2612.06455
url: https://huggingface.co/papers/2612.06455
arxiv_url: https://arxiv.org/abs/2612.06455
date: 2026-12-07
---

# NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

LLM multi-agent systems increasingly rely on a coordinator, one agent that reads every report and gives every order, so its load grows with the team and its failure halts it. Animal groups coordinate without one. Here we measure the limit of central coordination in LLM multi-agent systems and show when mechanisms from leaderless animal groups do better. In three test beds with up to 1,024 agents (collective decisions of animal groups, a drone rescue and an epidemic response), we compare a coordinator with designs that each use one such mechanism, and with NatureSwarm, an adaptive organization that adopts such mechanisms by task and follows a coordinator only while it serves the team promptly. As teams grew, coordinators run by smaller LLMs fell behind: with 128 drones in a wildfire rescue, they saved 41% of victims, against 79% for drones that took tasks by response thresholds, a model of how social insects divide labour. Control experiments traced this decline to assigning every drone in one reply, and a span-of-control law fitted on small teams predicted its pace for six of seven models. With 1,024 drones, NatureSwarm run by a smaller model came close to a frontier model's coordinator at under a third of the price per episode, and once the world kept moving during model calls, NatureSwarm outperformed even that coordinator in teams of 32 and 64 drones. When radio range was cut or the base fell silent, NatureSwarm rescued 9.9 to 46.9 percentage points more victims than each of the strongest central designs we tested, and in the epidemic response it averted more infections than state coordinators run by the same models. When organizations evolved, smaller models' populations dropped the coordinator. Central control works while every agent can be reached in time; when it cannot, mechanisms that evolved in leaderless animal groups keep LLM multi-agent systems working.
