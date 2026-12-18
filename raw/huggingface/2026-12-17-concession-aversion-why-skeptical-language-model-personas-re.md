---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.163451+05:30
arxiv_id: 2612.25095
url: https://huggingface.co/papers/2612.25095
arxiv_url: https://arxiv.org/abs/2612.25095
date: 2026-12-17
---

# Concession Aversion: Why Skeptical Language Model Personas Reject True Claims

A skeptical persona can evade a true claim even when a linear readout predicts the truth label from its model's prompt state. We call the failure to acknowledge a correct viewer Concession Aversion. On Russian claims, both a persona-prompted Gemma-4-31B base model and its low-rank adaptation (LoRA) refuted 59/60 myths but affirmed only 34/60 truths. A tagless checking instruction gave correct spoken stance on 120/120 Russian items for both, and on 119/120 and 120/120 English items for the base and adapter. On the BF16 base, replacing the last prompt position at every layer with the state from the checked version of the same claim yielded correct spoken stance on 120/120 Russian and 118/120 English items. In a separate experiment, three flagship models prescribed weight edits from a trained adapter's spectral profile. The highest automatic strict score was 203/240, compared with 200 for a fixed ablation, 196 for base, 194 for the full adapter and 193 for a random mask. No tested weight-edit contrast passed Holm correction. A separate item-specific audit found factual errors in 222 of 3,505 stance-positive legacy replies. Three blinded flagship judges agreed more closely on stance than on explanation factuality (Fleiss' κ=0.937 and 0.513). Checking also shifted the persona's vocabulary, while judges rated checked replies as more natural than neutral stock on this sample.
