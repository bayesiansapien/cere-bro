---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.46239
url: https://huggingface.co/papers/2612.46239
arxiv_url: https://arxiv.org/abs/2612.46239
date: 2026-12-30
---

# Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving

Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse. Whether these opportunities become cache hits depends on which agents share a serving instance: their KV traffic determines prefix survival, and missed prefixes introduce prefill that delays co-located decoding. On Mixture-of-Experts models, the same grouping also determines expert-weight sharing. Therefore, agent placement changes both the work that the serving system must perform and its execution cost. We present Cast, which determines which agents to co-locate into serving-level agent groups using a cost model that jointly predicts prefix retention, missed-prefill demand, and shared step time from reusable agent profiles. Its runtime adapts placement as workloads change while preserving reusable KV. Across four multi-agent workflows, Cast reduces mean call latency by up to 44% and mean job completion time by up to 42% relative to Agentix.
