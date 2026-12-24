---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.36354
url: https://huggingface.co/papers/2612.36354
arxiv_url: https://arxiv.org/abs/2612.36354
date: 2026-12-23
---

# Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels

Panels of LLM judges increasingly evaluate model outputs, and agreement among the judges is often read as evidence that they track human judgment. Across seven benchmarks spanning chatbot preferences, summarization and machine translation, we find that six judges agree more with one another than with humans. However, this gap cannot distinguish noisy human ratings from shared judge bias. We adapt Spearman's correction for attenuation, used before to compare two groups of human raters, into the Shared Judge Divergence Percentage (SDP), which estimates how much of the variation shared by judges is unexplained by human preference once independent noise among human raters is removed. On five of the seven benchmarks, SDP finds that 19-48% of the variation the judges share is not explained by human preference, assuming human raters share no systematic bias. We test five common mitigation strategies intended to improve alignment with humans and find that none consistently reduces shared judge divergence across the tasks we test. Some increase it, while others improve agreement with humans without materially reducing it. Our findings motivate measuring both human agreement and shared judge divergence: better agreement with humans does not necessarily mean less shared judge divergence.
