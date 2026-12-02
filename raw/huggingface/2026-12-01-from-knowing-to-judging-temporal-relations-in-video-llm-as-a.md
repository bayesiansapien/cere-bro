---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.655698+00:00
arxiv_id: 2611.41711
url: https://huggingface.co/papers/2611.41711
arxiv_url: https://arxiv.org/abs/2611.41711
date: 2026-12-01
---

# From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge via Self-Generated Comparisons

Video large language models (video LLMs) are increasingly used as automated judges for scalable assessment of video-grounded responses. Reliable judgment requires verifying both event content and temporal relations. However, even when video LLMs identify the correct event order in comparative question answering, they can still fail when judging standalone claims. We investigate this discrepancy through representation probing and score decomposition. Although temporal information is partially accessible in hidden states, standalone judgment scores primarily reflect event-content consistency. Within a video, order preferences remain weak. Across videos, variation in shared score offsets further obscures temporal differences. To address this limitation, we introduce TemporalJudge, a framework that derives temporal supervision from self-generated, content-preserving comparisons. Using confidence-filtered descriptions of chronological segments, we construct true claims and reordered negatives that share identical event descriptions. Comparing these claims within each video mitigates the influence of shared score offsets and directly supervises temporal order. A complementary content anchor helps preserve sensitivity to errors in event content. Training requires no human-annotated claims or temporal labels, while inference evaluates each claim independently. Evaluated across multiple video LLMs and benchmarks, TemporalJudge consistently improves the judgment of temporal relations. These gains also transfer to coarse temporal localization and connective-based temporal claims.
