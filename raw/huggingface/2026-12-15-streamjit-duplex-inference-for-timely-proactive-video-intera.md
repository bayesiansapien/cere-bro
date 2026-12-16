---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.15490
url: https://huggingface.co/papers/2612.15490
arxiv_url: https://arxiv.org/abs/2612.15490
date: 2026-12-15
---

# StreamJIT: Duplex inference for Timely Proactive Video Interaction

Proactive streaming video interaction requires systems to continuously execute monitoring requests and respond promptly when target events occur. Existing methods leave answer generation on the post-trigger critical path, while event coverage alone does not establish whether notification timing and frequency satisfy the monitoring request. To address these limitations, we propose StreamJIT (Just-in-Time), which decouples answer preparation from notification delivery to enable low-latency responses and accurate proactive notifications. Its duplex architecture advances perception and candidate answer generation in parallel on shared visual features, moving part of answer computation before triggering while maintaining continuous observation. A temporal notification module learns when to deliver these candidates through request-level sequence supervision, treating valid notification times for each event as alternatives while jointly constraining event coverage, response timing, and notification counts. We further introduce JIT-Respond and request fulfillment rate (RFR) to evaluate complete request fulfillment across single-occurrence, recurring-event, and no-event monitoring scenarios. On JIT-Respond, StreamJIT achieves an RFR of 38.96%, compared with 15.58% for its Qwen3-VL-4B-Instruct backbone baseline. This work highlights the effectiveness of duplex architecture for streaming video models, paving the way for future bounded-memory streaming systems.
