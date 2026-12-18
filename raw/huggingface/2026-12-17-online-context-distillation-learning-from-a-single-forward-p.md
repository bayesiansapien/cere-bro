---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.162581+05:30
arxiv_id: 2612.26372
url: https://huggingface.co/papers/2612.26372
arxiv_url: https://arxiv.org/abs/2612.26372
date: 2026-12-17
---

# Online Context Distillation: Learning from a Single Forward Pass

Context distillation usually requires a separate training pipeline to learn some form of adapter that is then lifecycle-managed and applied to a serving model. We propose a method called online-context-distillation that simultaneously learns a LoRA adapter at the same time as serving inference in an online fashion. Initially we keep a document in-context, then as queries arrive we mask those (document) tokens in the attention computation and use the block-wise residual as the target for ridge regression. By using a fused kernel we are able to simultaneously perform inference with the document in-context but doing direct adapter updates, thus keeping the VRAM and compute to a minimum during the training phase. Thus, we learn the adapter using predominantly a single forward pass (something that would be performed anyway as part of normal inference serving), eliminating the need for a separate training infrastructure. Across 3 classification tasks using Mistral-7B, our method reaches 81.6% accuracy with 10% document-free passes, compared with 81.9% with the document in-context. During training, our fused kernel cost ~4% more compute than the pure inference pass on vLLM. But already after ~50 requests, the model is close to convergence and the document can be removed from in-context and purely be served as an adapter. After which point our method is 26.6%-46.9% cheaper than a statically KV-cached document, and 75.5%-90% cheaper under more realistic production cache-hit scenarios. This means that the training is breaking even already at 3 requests after the switch. Additionally, our LoRA adapter uses about 80 MiB VRAM, as compared to about 1 GiB KV-cache for a 8K token document. That's VRAM that can potentially be used for more KV-cache or larger models.
