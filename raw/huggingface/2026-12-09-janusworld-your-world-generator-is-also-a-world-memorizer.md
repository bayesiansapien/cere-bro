---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13205
url: https://huggingface.co/papers/2612.13205
arxiv_url: https://arxiv.org/abs/2612.13205
date: 2026-12-09
---

# JanusWorld: Your World Generator is Also a World Memorizer

Video world models must preserve scene content throughout camera exploration and revisits. Existing methods retain selected historical frames or compress history with a separate encoder. Frame selection relies on predefined rules that may omit information needed for subsequent generation, while separate encoders require aligning their outputs with the generator's feature space. In contrast to these approaches, our core idea is to make the world generator its own memorizer. Memory writing and reading share a pretrained video diffusion transformer, so memory is formed within the feature space of the model that later uses it for generation. Its generative priors from large-scale video pretraining help compress history into representations suited to generation, while sharing reuses the generator's full capacity without additional memory encoder parameters. We introduce JanusWorld with a two-pass training strategy that encodes historical chunks independently in parallel, then uses their accumulated memory for joint prediction and reconstruction to learn both the retention and use of historical information. At inference, the final denoising call integrates memory compression into generation by producing both video and compact memory without a separate encoding pass. On MBench, JanusWorld outperforms the strongest baseline by 7.56 points. On MIND, it reduces LPIPS by 16.7% over the strongest LPIPS baseline.
