---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44245
url: https://huggingface.co/papers/2612.44245
arxiv_url: https://arxiv.org/abs/2612.44245
date: 2026-12-30
---

# When Agents Can Rewrite Model Weights

Can an LLM agent improve a model's performance by directly editing its weights? Testing coding agents without gradients, we found improving reasoning difficult: fixing a repetition bug accounted for much of a previously reported gain on MATH-500. Agents had more success controlling reply format, repairing training faults and restructuring architectures. GPT-6.3 achieved 95.6% mean compliance across five output rules, and across twelve damaged RL runs recovered 78.2% of the lost score, compared with 23.5% for a fixed script. In an 800M model, editing about a thousand weights nearly eliminated post-answer restarts. This ability emerged only in recent months: an earlier frontier model (GPT-5.6) failed almost completely without gradients. Directly editing a model's weights could now offer a third way to steer training, alongside data engineering and algorithm design. The sheer number of weights changing at each step has long put this beyond human reach; agent teams could monitor behaviours, trace failures to specific weights and repair them as the model learns.
