---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.123865+00:00
arxiv_id: 2611.36547
url: https://huggingface.co/papers/2611.36547
arxiv_url: https://arxiv.org/abs/2611.36547
date: 2026-12-03
---

# KEEP: Dynamic Expert Sparsification for Mixture-of-Experts Models

Expert pruning, the process of removing a subset of routed experts from a Mixture-of-Experts (MoE) model, is a popular way to reduce the size of MoE models. However, currently, state-of-the-art methods fail to push beyond the 50% sparsity mark without significant accuracy degradation. Specifically, past this mark, models usually become task-specific or collapse in accuracy. In this paper, we show that this accuracy degradation is linked to their pruning objective being static, that is, independent of the specific user prompt. We find that expert importance is concentrated within individual prompts but varies across prompts, domains, and between prefill and decoding. Motivated by this observation, we propose KEEP, which dynamically selects experts for each request. KEEP runs prefill on the full model and uses its routing information with a lightweight, offline-calibrated linear predictor to select the experts retained for decoding. Furthermore, we co-design a serving engine that places the kept set across GPU, host memory and disk, so that decoding never reads from disk. We show that KEEP can successfully push beyond the 50% sparsity barrier while remaining accurate and being deployable: across three MoEs from 35B to 749B parameters, KEEP retains geq99% of dense accuracy at 50% sparsity and 90-97% at 75%, outperforming static pruning methods. Across devices and models, KEEP enables decoding fully on GPU or GPU+host where this was previously not possible, and increases decoding throughput by up to 3times compared to specialized MoE serving engines such as FreeToken, as well as the widely adopted llama.cpp. Code is available at https://github.com/IST-DASLab/keep-engine
