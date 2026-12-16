---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.17541
url: https://huggingface.co/papers/2612.17541
arxiv_url: https://arxiv.org/abs/2612.17541
date: 2026-12-15
---

# Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners

A robot arm that works with an uncontrolled partner, such as another robot or a person, must keep pace with that partner. We ask whether a policy learned from demonstrations can keep pace with a partner whose timing differs from that of its demonstrations. To find out, we introduce CollaParte, a benchmark built from bimanual demonstrations in which the two arms no longer share one policy. The learned policy controls only the left arm, and the right arm moves on its own as the partner. The partner keeps its role and trajectory but changes its timing by pausing or by moving slower or faster. We find that the success rates of current policies drop sharply under these changes. When the partner takes a long pause at a point where the left arm must wait for it, as in a handover, the success rate of π_{0.5} falls from 46% to 10%. Yet the same policy recovers its full 46% success if held still until the partner is ready. The policies know what to do, but not when. They follow the timing of their demonstrations rather than their partner's. We trace this to action leakage in action chunking. While a policy waits, the chunk of actions it learns to predict already contains the departure that follows the wait, so it learns to guess when to move on instead of waiting for its partner. We propose Fermata, three simple remedies that prevent early departures: they replace the leaked departure with the held waiting pose, mask it from the loss, or hold the left arm with a learned wait detector. Each remedy more than doubles the success rate of π_{0.5} under long pauses, from 10% to between 27% and 34%. On a physical bimanual robot, replacing this departure with the held waiting pose raises success under an 8 s pause from 22% to 50%.
