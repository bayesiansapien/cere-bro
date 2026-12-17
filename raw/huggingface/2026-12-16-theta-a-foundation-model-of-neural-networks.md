---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.25075
url: https://huggingface.co/papers/2612.25075
arxiv_url: https://arxiv.org/abs/2612.25075
date: 2026-12-16
---

# Theta: A Foundation Model of Neural Networks

Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, differentiable latent space and decodes latents back into functional weights. Although Theta is only pretrained with a reconstruction objective, it shows several capabilities out of the box: (i) Embedding, (ii) Reconstruction and refinement, and (iii) Latent optimization. Larger Theta models are better on most tasks, and at equal compute a larger model helps more than more training tokens.
