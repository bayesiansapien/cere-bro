---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.16507
url: https://huggingface.co/papers/2612.16507
arxiv_url: https://arxiv.org/abs/2612.16507
date: 2026-12-15
---

# Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models

Typed decision models are cheap to build: developers quickly adapt a few public backbone checkpoints and deploy them for sensitive decisions such as financial risk assessment. We show that this also makes them easy to attack. The sibling attack crafts adversarial image perturbations on a public sibling adapted from the same checkpoint as a private target. Across six held-out targets, sibling-crafted perturbations flip 55.9\% of initially correct decisions, compared with 15.4\% for the shared ancestor and 62.5\% for white-box attacks on the same targets. Layer-depth and gradient analyses reveal that this sibling advantage crystallizes at the final decision readout and siblings retain shared spatial sensitivities and aligned perturbation directions. We then propose alignment-based fusion rules on a bank of public models to improve transfer across scales. Across six held-out targets and three seeds, fusion raises the mean ASR over a single D3-9B source from 12.9\% to 27.3\% on Hateful Memes, 20.1\% to 48.7\% on FinMME, 13.6\% to 39.6\% on KIE, and 21.0\% to 52.1\% on DecisionRobust. We also evaluate the model-bank attack on two commercial APIs, including Jev. Adversarial training mitigates model-bank attacks within the training domain, whereas its effects on other domains are smaller and less consistent, underscoring the need for lineage-aware defenses for private decision models.
  Keywords: AI Safety, Jev, System One Models, Adversarial Attacks, Red Teaming
