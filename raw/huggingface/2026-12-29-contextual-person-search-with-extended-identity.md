---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44197
url: https://huggingface.co/papers/2612.44197
arxiv_url: https://arxiv.org/abs/2612.44197
date: 2026-12-29
---

# Contextual Person Search with Extended Identity

Person search localizes and identifies a query person in uncropped frames. Most methods represent the identity of a person by one pooled feature of its detection box, although evidence of identity also lies in the context around the box and in the detail within it. Built on a DINOv3 backbone with low-rank adaptation, GLCNet+ uses this context and detail to extend the identity embedding of each person; we call the result its extended identity. Group context, redesigned as a test-time set kernel without learnable parameters, tells look-alikes apart by their companions. Multi-part matching, a new module, fine-tunes two more DINOv3 blocks on the tokens of each person box and compares the detail within it part by part. Identity context trains the embedding against a memory of the training identities, exposing it to how each identity varies. From our earlier work, GLCNet, we retain scene context (where the person is), the idea of group context, and our large-scale movie benchmark, MovieNet-PS. GLCNet+ achieves 75.9 mAP on PRW, 98.5 on CUHK-SYSU, and 61.4 on MovieNet-PS, against 62.0, 97.8, and 47.3 for the strongest previous methods in our comparison. Code is available at https://github.com/ZhengPeng7/GLCNet-Plus.
