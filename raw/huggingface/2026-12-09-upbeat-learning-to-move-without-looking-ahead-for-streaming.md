---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.12298
url: https://huggingface.co/papers/2612.12298
arxiv_url: https://arxiv.org/abs/2612.12298
date: 2026-12-09
---

# UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation

Embodied agents use gestures while speaking and listening, and thus require online motion generation conditioned only on the observed speech. However, existing methods often leak future information through their speech encoding and motion decoding. A bidirectional encoder, such as HuBERT, run over the whole window, gives every frame access to later speech despite a causal mask, and a symmetric motion decoder makes each frame depend on motion generated after it. To measure such leaks, we propose an end-to-end look-ahead audit that replaces the audio after a cut point with noise and finds the first output frame that changes. Using this approach, we show that even state-of-the-art causal models depend on future speech, one of them by at least 6.9 s. We also propose UpBeat, a streaming co-speech motion model with zero audio look-ahead, built on causally streamed speech representations and a causal residual-VQ motion decoder. To address the missing future context, we introduce on-policy privileged distillation, which trains UpBeat on its own guided rollouts with a token-level KL divergence to an offline teacher that observes the future speech context, while UpBeat observes only past speech. At inference, uncertainty-adaptive guidance lets the model rely more on speech when unsure what comes next. In addition, we build E3D-Online, an online conversational benchmark with speaking and listening subsets and a signed lead/lag timing metric. Our experiments show that on E3D-Online, UpBeat doubles the speech-motion retrieval accuracy of the strongest prior method, EMAGE (33.2% vs. 16.6%), although EMAGE observes 2 s of future speech. It also removes the 67 ms lag of our online baseline without distillation. On BEAT2, UpBeat outperforms StreamTalk run with zero look-ahead in FGD, and its beat consistency is closer to real motion than that of the offline EMAGE and LoM.
