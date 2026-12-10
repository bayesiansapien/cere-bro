---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.10316
url: https://huggingface.co/papers/2612.10316
arxiv_url: https://arxiv.org/abs/2612.10316
date: 2026-12-09
---

# Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large Audio-Language Models

Optimization-based acoustic jailbreaks can achieve high attack success against undefended large audio-language models (LALMs), but their effectiveness under test-time defenses remains unclear. We evaluate this transfer by optimizing each adversarial input only against the undefended model, freezing it, and evaluating it without adaptation across four defenses and three LALMs. Under this protocol, we find that existing acoustic perturbation attacks lose much of their effectiveness once defenses are introduced. We therefore propose Behavioral Acoustic Cloak (Cloak), which combines a target-continuation loss that encourages a fixed affirmative response with a behavioral loss that guides the model's hidden representation toward a compliance region calibrated from refusal and compliance examples. We further show that perturbation design materially affects defense transfer: attacks with similar undefended success can behave differently when optimized in waveform versus log-Mel space or when applied to a fixed-size region versus the full utterance. With direct write access to log-Mel features, Cloak (log-Mel) achieves the highest mean attack success rate (ASR) across the four defenses on all three LALMs: 64.5% on Qwen2-Audio, 79.4% on Kimi-Audio, and 40.1% on Qwen2.5-Omni. Compared with the strongest evaluated prior baseline on each model, Cloak improves this defended-average ASR by 21.9, 42.2, and 11.4 percentage points, respectively. Our code is available at https://github.com/snooow1029/cloak.
