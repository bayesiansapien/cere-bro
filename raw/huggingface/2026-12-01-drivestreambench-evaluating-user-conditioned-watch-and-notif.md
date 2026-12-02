---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.646847+00:00
arxiv_id: 2611.40972
url: https://huggingface.co/papers/2611.40972
arxiv_url: https://arxiv.org/abs/2611.40972
date: 2026-12-01
---

# DriveStreamBench: Evaluating User-Conditioned Watch-and-Notify in Streaming Driving Video

Vision-language models (VLMs) have made steady progress as in-vehicle driving assistants, yet existing evaluations largely remain offline, focusing on perception and short-term reasoning over pre-recorded driving scenes. A complementary capability is still underexplored: whether a model can continuously monitor a causal driving video stream and issue a calibrated alert when a user-specified condition is met. Existing driving benchmarks mainly assess reactive understanding, while recent streaming video benchmarks are developed largely outside the driving domain. To this end, we introduce DriveStreamBench, a driving and streaming video benchmark that organizes this capability spectrum into four cognitive levels constructed from a shared pool of driving events, to support level-wise capability profiling and gated evaluation. We evaluate various vision-language models along with DriveStream-SFT, a supervised reference baseline trained on the benchmark's training split, under a unified streaming protocol. DriveStreamBench tests a basic but necessary capability, and all evaluated models fall short of it; current vision-language models are not yet ready for user-conditioned alerting in driving. Resources are available at https://github.com/AMAP-ML/DriveStreamBench and https://github.com/AMAP-ML/DriveStreamBench/releases.
