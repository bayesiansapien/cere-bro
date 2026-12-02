---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.656013+00:00
arxiv_id: 2611.38946
url: https://huggingface.co/papers/2611.38946
arxiv_url: https://arxiv.org/abs/2611.38946
date: 2026-12-01
---

# Privileged Teachers Were Never About Teaching Knowledge:They Were Thinking Switches All Along

On-Policy Self-Distillation (OPSD) is commonly interpreted as knowledge transfer from privileged teachers to students. We challenge this interpretation. Directly minimizing forward KL degrades reasoning performance and shortens responses, whereas the clipped forward-KL objective adopted by OPSD improves performance while increasing student--teacher KL divergence, revealing that its effective optimization drives students away from the teacher. We identify an underlying mechanism: alignment toward privileged teachers induces less thinking, whereas moving away induces more thinking. To validate this mechanism, we introduce Teacher Reversal Alignment (TRA), which explicitly drives students away from privileged teachers. Across three Qwen3 models (1.7B, 4B, and 8B), TRA consistently achieves substantial improvements in reasoning performance alongside pronounced increases in reasoning length. Remarkably, these gains persist even when privileged solutions are completely irrelevant, demonstrating that task-specific solution knowledge is unnecessary for such improvements. Our findings reveal that privileged teachers are not knowledge providers but thinking switches: they control how much students think, rather than teaching them what to think. Our code is available at https://github.com/qiangqiang-he/thinking-switches.
