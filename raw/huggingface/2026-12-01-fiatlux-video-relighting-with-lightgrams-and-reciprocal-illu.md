---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.765143+00:00
arxiv_id: 2611.35735
url: https://huggingface.co/papers/2611.35735
arxiv_url: https://arxiv.org/abs/2611.35735
date: 2026-12-01
---

# FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning

Video relighting enables creators to reshape the mood and visual emphasis of captured footage. However, existing methods lack real-time visual feedback, limit editing flexibility, and struggle with precise spatiotemporal control, while scarce real-world pairs hinder realistic generation. To address these challenges, we present FiatLux, an interactive video relighting system built around Lightgram---a pixel-aligned video of approximate direct-lighting responses rendered with a standardized material on a screen-space proxy. By driving both real-time shader previews and generative conditioning, lightgrams enable rapid iteration across diverse light types and 3D trajectories. Leveraging this aligned representation, we formulate relighting as in-context video generation and introduce interleaved RoPE alignment to enforce spatiotemporal consistency across input and target streams. To train under limited real-world supervision, we propose reciprocal illumination learning, which jointly optimizes a unified model on relighting, lightgram extraction, and incremental light addition and subtraction. Its three-stage curriculum first establishes illumination grounding on synthetic pairs, then introduces incremental editing before adapting to real-world videos using the model's own lightgram estimates. Extensive experiments show that our method outperforms evaluated baselines while producing realistic, temporally coherent results across diverse real-world scenes.
