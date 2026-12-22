---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.04365
url: https://huggingface.co/papers/2612.04365
arxiv_url: https://arxiv.org/abs/2612.04365
date: 2026-12-21
---

# Spinning Straw into Gold: Small Amounts of Synthetic Derivations Improve Reasoning in Instruction-Tuned Models

Synthetic instruction-tuning data is usually written by another language model. We study the opposite extreme, multi-hop deduction problems and solutions written by a short program, which are correct by construction and contain no world knowledge. Replacing 5-40% of an instruction-tuning mixture with such documents raises the accuracy of Qwen2.5-7B on ProofWriter at depth 3 by up to 15 points, above Qwen2.5-14B and 32B trained on the same corpus, and by up to 6.4 points on FOLIO, 6.7 on the multi-step subtasks of BIG-Bench Hard and 4.4 on GPQA-Diamond, while general benchmarks stay mostly unchanged. With 1% of the mixture, 93-98% of the model's derivations for held-out 25-step problems are correct, against 0.3% for the baseline. The same number of additional model-written reasoning examples gains at most a fifth as much. Procedural traces without logic recover much of the ProofWriter and FOLIO gain, whereas the gain on held-out generator problems and most of the gain on web of lies need the deduction data. With English derivations the ProofWriter gain holds on six models from three families, and the direct-answer gains persist through reinforcement learning on math. Since such data needs neither a teacher model nor human annotation, program-written procedures could play a larger role in future instruction-tuning corpora.
