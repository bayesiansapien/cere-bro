---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.46746
url: https://huggingface.co/papers/2612.46746
arxiv_url: https://arxiv.org/abs/2612.46746
date: 2026-12-30
---

# LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers

In multi-turn agent training, short actions alternate with long tool outputs. Only 9--15% of positions contribute to the loss in two agent corpora, yet later predictions can depend on the entire preceding context. We show that retaining access to this context does not require updating every position at every layer. In Shared-KV Transformers, upper layers can read keys and values (KV) computed by lower layers. We introduce LossSlice, which traces dependencies from supervised positions and distributes the remaining work across GPUs. When upper layers read context solely through shared KV, LossSlice preserves all parameter gradients while updating only supervised positions in those layers. On Gemma-4-E4B, this speeds up three epochs of fine-tuning by 1.47times on search and 1.37times on coding over full training. It also accelerates online GRPO policy updates by 1.20times. When upper layers also exchange local states, sensitivity to distant context persists even as the influence of local connections decays with distance. On DeepSeek-V4.1-Flash, replaying one window removes 94% of the post-tool prediction divergence caused by omitting local history and speeds up 32K LoRA updates by 1.54times over full training. Our results suggest that looped Transformers can add depth at low training cost by repeating read-only layers under sparse supervision.
