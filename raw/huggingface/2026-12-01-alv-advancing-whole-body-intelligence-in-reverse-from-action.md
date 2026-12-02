---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.764551+00:00
arxiv_id: 2611.37854
url: https://huggingface.co/papers/2611.37854
arxiv_url: https://arxiv.org/abs/2611.37854
date: 2026-12-01
---

# ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision

Vision-language-action and world-action models have advanced robotic manipulation by learning from large-scale demonstrations. Yet extending this recipe to humanoids is challenging: whole-body demonstrations are scarce, and imperfect motion can compromise balance. We argue that whole-body intelligence should instead be built from the body up, establishing reliable motor capabilities before introducing language and vision. We present ALV, a progressive framework that learns Action, Language, and Vision in this order. First, we construct an execution-grounded action space from tracker-verified motion. We then train a language-conditioned flow policy that generates and continually reconditions whole-body motion from instructions and proprioception, enabling interactive control as intent changes. Finally, we introduce visual conditioning and post-train the generative backbone on teleoperated demonstrations. Experiments show that ALV generates realistic motions with strong execution robustness across trackers, perturbations, and long horizons, while significantly improving online instruction switching. Furthermore, the learned motion prior enhances subsequent VLA training, achieving first-class performance among humanoid models. ALV offers a bottom-up path toward humanoid whole-body intelligence, where higher-level capabilities build upon reliable motion.
