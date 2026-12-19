---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.23707
url: https://huggingface.co/papers/2612.23707
arxiv_url: https://arxiv.org/abs/2612.23707
date: 2026-12-18
---

# Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety

Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates. Online self-play eliminates this distribution shift by generating attacks against the current model throughout training, yet existing safety self-play methods are restricted to single-turn interactions and often share weights across roles, allowing attacker updates to directly modify the defender. We introduce PARRY, the first framework to apply online self-play to multi-turn safety alignment, in which an attacker and a defender derived from the same language model are co-trained with multi-agent reinforcement learning (RL) on multi-turn games. In our default variant, PARRY-Shared, the attacker is a low-rank adapter on the defender's current weights, allowing it to co-evolve with the defender, with the guarantee that attacker gradients never alter the defender's weights. A turn-level guard reward with a discounted reward-to-go penalizes the early concessions that enable a later jailbreak, and a trajectory-level LLM judge penalizes over-refusal. Against X-Teaming, an adaptive multi-turn attack framework whose conversations are more than twice as long as our training games, PARRY-Shared reduces attack success rates by 31 to 47 percentage points across Qwen3-8B, Qwen3.5-9B, and Qwen3.8-27B while preserving general capability and the benign answer rate. It substantially outperforms single-turn adversarial RL and multi-turn supervised fine-tuning baselines, establishing a new state of the art in multi-turn safety as measured by X-Teaming. These results show that online self-play can train robustness to adaptive multi-turn attacks without pre-collected attack conversations or a more capable attacker model.
