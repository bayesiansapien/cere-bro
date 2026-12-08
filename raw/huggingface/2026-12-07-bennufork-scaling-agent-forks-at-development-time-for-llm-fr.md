---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.048950+00:00
arxiv_id: 2612.07080
url: https://huggingface.co/papers/2612.07080
arxiv_url: https://arxiv.org/abs/2612.07080
date: 2026-12-07
---

# BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies

The strongest entries on robot manipulation benchmarks spend their compute at inference, calling a large model at every step. We spend it at development time instead: coding agents write the robot controllers, and we scale per-task effort by forking parallel agent sessions. Under our protocol, Sprout-and-Graft, each task is owned by a long-running trunk session; when it stalls, fresh agents (sprouts) are forked from its frozen code with distinct briefs and told to treat the trunk's conclusions as testable hypotheses. Because simulator noise lets a lucky run masquerade as a better idea, a sprout is grafted back only if it clears a paired, interleaved gate pre-registered before the round begins. Over twelve rounds and about 17,000 simulator batches, 147 sprouts ran and 31 were grafted. The resulting frozen code forms BennuFork, a robot policy that makes no LLM or VLM calls at inference and reads only the official observation. In a self-test on the public seed-2 layouts under the official protocol across all 54 RoboDojo task variants, BennuFork reaches a score of 86.4 and a success rate of 81.0%, outperforming the best official entry (74.2 / 68.9%). The same loop transfers to a physical dual-arm robot: agents iterate in a simulator rebuilt from one demonstration of the real scene, and the frozen controllers execute directly on the real arms.
