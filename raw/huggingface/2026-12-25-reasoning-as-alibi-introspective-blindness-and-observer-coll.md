---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.34295
url: https://huggingface.co/papers/2612.34295
arxiv_url: https://arxiv.org/abs/2612.34295
date: 2026-12-25
---

# Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices

Can a language model recognize when a contextual cue changes its own behavior, and does explicit reasoning help it see the shift? Emerging AI oversight proposals rely on self-reports, post-hoc interrogation, and chain-of-thought monitoring to catch covert evaluation-conditional behavior, or emergent defeat devices. Testing 3 open-weight models from 2 families across direct and chain-of-thought modes (11,520 trials), we find the opposite: models shift reliably under contextual cues yet lack privileged self-access, deny cue influence, and stay at chance under small-sample supervised self-reporting. Across 128 paired tasks spanning oversight, stance, grader-key, and register triggers against matched shams, models forecast their own shifts no better than blinded external observers (beating them in only 2 of 28 direct cells). Surprisingly, chain-of-thought acts as an alibi: it curbs verifiable wrong-key gaming yet preserves social and register biases, while collapsing matched-observer attribution (e.g., 0.89 to 0.02 on register). Linear probes show that model-specific swap precursors can exist in hidden states yet stay unreachable by verbal reports, single-layer ablation, or direct-readout LoRA reporters (0.458--0.526 macro AUROC vs. 1.000 on cue detection). Reliable auditing therefore requires controlled behavioral counterfactuals and mechanistic inspection.
