---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.162800+05:30
arxiv_id: 2612.09835
url: https://huggingface.co/papers/2612.09835
arxiv_url: https://arxiv.org/abs/2612.09835
date: 2026-12-17
---

# Words as Coordinates: Replacing Sparse Autoencoders with Counterfactual Lexical Bases

Across GPT-2 Small, Gemma-2-2B, and Llama-3.1-8B, replacing individual words in natural text induces layerwise hidden-state directions that generalize to unseen contexts (even sentences where those words never appear) and causally steer predictions. Building on this finding, we introduce the Counterfactual Lexical Basis (CLB), a zero-training, natively named coordinate system replacing train-then-label Sparse Autoencoders (SAEs). Using a frozen Transformer strictly in forward mode, a CLB separates an explicit linear backbone from a selectable reference layer, averages same-position real-corpus word replacement shifts by canonical word name and source role (self vs. context) across all layers simultaneously, and encodes unseen states as sparse signed combinations of these named directions, requiring zero gradient updates and zero post-hoc LLM labeling. Across three evaluation protocols, CLBs win 581/600 reconstruction and language-modeling comparisons against 20 public Gemma Scope and Llama Scope checkpoints, sweep 120/120 across four Gemma depths from 8,192 articles (0.003% of Gemma Scope's tokens), and beat 3-seed 70-epoch residual SAEs on 71/72 GPT-2 disambiguation panels under identical corpus, backbone, width, and solver. Causally, full-code swaps (S=512) on Gemma L24 and Llama L30 reproduce 78.7% to 82.3% of true-residual flips at >99.6% precision, while matched-solver audits uncover a clean geometric division between word-anchored CLB coordinates and concentrated cross-word SAE features.
