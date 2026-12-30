---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44397
url: https://huggingface.co/papers/2612.44397
arxiv_url: https://arxiv.org/abs/2612.44397
date: 2026-12-29
---

# ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models

Looped Transformers give each token more computation by applying the same layers repeatedly. Existing approaches typically train looped models from scratch or adapt pretrained base models to use loops. We introduce ReDAPT, a two-stage pipeline that converts fully post-trained non-recurrent Transformers into looped models with three passes through their middle layers. Supervised fine-tuning (SFT) first adapts the model to recurrence. On-policy distillation (OPD) then uses feedback on the model's own responses to help it reason more effectively with the added depth. We apply ReDAPT to six models across the Qwen3, OLMo 3, and Ministral 3 families, ranging from a 1.7B dense model to a 30B mixture-of-experts model. The average gains over the starting models are 13.4 percentage points on competition math and 19.3 points on code generation for all six models, and 17.1 points on multi-turn tool use for the four Qwen3 models. With the same training recipe, the looped models also outperform their non-recurrent counterparts in all three domains. We find that (1) SFT teaches the model to use recurrent depth, (2) recurrence shifts OPD gains toward harder math problems, and (3) the same OPD update improves accuracy more in the later passes than in the first. Together, our experiments establish ReDAPT as an effective route for converting existing reasoning models into stronger looped models.
