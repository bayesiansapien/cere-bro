---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.32383
url: https://huggingface.co/papers/2612.32383
arxiv_url: https://arxiv.org/abs/2612.32383
date: 2026-12-22
---

# LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework

End-to-end full-duplex speech models continuously process incoming audio and autonomously decide when to listen and speak, enabling more natural interaction than turn-based cascades. However, full-duplex dialogue demands second-level immediacy, whereas agentic tasks require long-horizon reasoning, schema binding, and variable-latency tool execution. Existing approaches either embed tools inside monolithic acoustic models, which scales poorly under spoken disfluency, or train collaborative architectures with tens of thousands of hours of supervised fine-tuning and costly reinforcement learning. We propose LiveAct, a lightweight agentic full-duplex framework that decouples floor control from asynchronous tool execution while utilizing only 1,082 hours of speech. LiveAct combines a minimalist 1s-clock delegation interface, a two-stage distractor-aware training strategy, and a non-blocking harness with optional causal speech recognition grounding and instant mid-turn barge-in abort. Across multiple benchmarks spanning duplex agentic evaluation, full-duplex interaction, and spoken dialogue, LiveAct achieves frontier open-source performance, matches or surpasses leading proprietary real-time systems in several aspects, and preserves general spoken intelligence with sub-second steady-state speaking latency.
