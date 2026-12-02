---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.770879+00:00
arxiv_id: 2611.33474
url: https://huggingface.co/papers/2611.33474
arxiv_url: https://arxiv.org/abs/2611.33474
date: 2026-12-01
---

# Streaming Tax: Can Streaming VLMs Replace Their Offline Parents?

Most vision-language models (VLMs) specialize in offline video understanding; in contrast, their post-trained versions, streaming VLMs, can perform live interactions. We investigate whether streaming VLMs can replace their offline parent models on offline tasks. Such replacement could reduce deployment costs and improve efficiency. We propose Streaming Tax to systematically evaluate streaming VLMs on offline tasks. Our exploration spans three core dimensions: understanding, trustworthiness, and generalization across 15 benchmarks. Our findings reveal a critical gap between offline capability preservation and practical replaceability. This gap emerges at two stages: streaming adaptation can alter trustworthy behavior even when offline understanding is largely preserved, while the native streaming protocol can introduce further performance losses. Our analyses show that some of these losses arise from restricted access to historical visual evidence and failures to deliver usable responses. Importantly, regarding safety, streaming models often leave both harmful and legitimate requests unanswered rather than genuinely refusing unsafe ones. We then propose Stream++, a training-free plugin to improve streaming VLMs on offline tasks.
