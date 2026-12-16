---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.06975
url: https://huggingface.co/papers/2612.06975
arxiv_url: https://arxiv.org/abs/2612.06975
date: 2026-12-15
---

# How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation

Compressing the visual key-value (KV) cache of vision-and-language navigation (VLN) agents involves two decisions: which entries to retain and at what precision to store them. Hybrid methods typically derive both decisions from a single attention-based importance ranking, which assumes that entries worth retaining also deserve higher precision. We find that an entry can be costly to delete yet tolerate low-precision storage. A local analysis explains this mismatch: attention measures how strongly an entry is used, but deletion and quantization alter the entry in different ways. In controlled offline experiments on NaVILA, NaVid, and StreamVLN, matching measured rankings to operations lowers reference-action NLL by 2%-11% compared with reusing the measured deletion ranking, at the same operation counts and bytes. Used as an oracle, these rankings lower NLL by 16%-38% compared with the strongest of five adapted scoring rules, leaving headroom for operation-aware signals. Building on this finding, we introduce OpKV, a training-free method in which attention scores guide deletion and an attention-output reconstruction loss, computed with queries the model has already produced, guides precision allocation. Across 18,372 closed-loop episode executions on R2R-CE and RxR-CE, OpKV retains 95.67%-101.97% of the uncompressed agents' navigation success rate on all three frameworks at a nominal visual-KV compression of approximately 18x. These results identify operation-specific signals, beyond a shared attention ranking, as a complementary axis for KV-cache compression.
