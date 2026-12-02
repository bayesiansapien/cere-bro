---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.654972+00:00
arxiv_id: 2611.37211
url: https://huggingface.co/papers/2611.37211
arxiv_url: https://arxiv.org/abs/2611.37211
date: 2026-12-01
---

# Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation

Vision-language-action (VLA) policies have greatly expanded the range of robotic manipulation behaviors learned from large-scale imitation data. However, adapting them to new long-horizon tasks remains challenging, as a single policy must identify, sequence, and execute multiple skills within a novel task composition. We introduce SPELL, a Skill-level Parameter Encoding framework for Long-horizon Learning that addresses this problem by composing task-specific adaptations directly in weight space. SPELL starts from LoRA experts trained on individual skills and learns a meta-network that, given a language instruction and visual demonstration, generates the adapters required for the skills composing a new task. During execution, SPELL dynamically activates the appropriate skill adapter as the task progresses, enabling adaptation to unseen compositions without target-task action labels or test-time gradient updates. We evaluate SPELL on held-out task compositions in CALVIN and LIBERO-10, on state-dependent compositions in Isaac Sim, and on a real-world Franka Emika Panda setup. Across these settings, SPELL improves long-horizon execution over monolithic policies and non-compositional adapter generation, showing that skill-level weight-space composition provides an effective mechanism for reusing learned expertise in novel task sequences.
