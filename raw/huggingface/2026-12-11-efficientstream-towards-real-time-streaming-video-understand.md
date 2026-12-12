---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.17232
url: https://huggingface.co/papers/2612.17232
arxiv_url: https://arxiv.org/abs/2612.17232
date: 2026-12-11
---

# EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices

A video assistant on a phone or smart glasses must keep pace with the camera, retrieve events from long ago, and speak only when it should. Current streaming video LLMs miss at least one of these needs. Rebuilding the context at every step is slower than real time, keeping only recent frames forgets the past, and most models answer before the awaited event and keep answering after it. The fix for all three is to avoid redundant work, which a video assistant pays for at every chunk. We present EfficientStream, a streaming video LLM that does not rebuild its context at every step, stores each chunk once, and is trained to answer once per event. It caches the context and, in hybrid models, evicts old chunks only from the attention layers. Evicted keys and values go to disk, and a question about the past places them back without re-encoding any frame. We trace early and redundant answers to training streams that end at the answer and do not show the model its mistakes. Timing correction extends these streams past the answer and trains on the model's rollouts, relabeling only its wrong answers, which raises OVO-Timing F1 by 7.8%. By avoiding redundant work, EfficientStream sets a new accuracy-latency frontier among streaming video LLMs. On a GPU, caching makes EfficientStream-0.8B 2.6x faster than rebuilding its context, at comparable accuracy. On an iPhone 17 Pro, EfficientStream-0.8B streams live video for an hour on 8% of the battery, with a time to first token of 0.12 s. Code and models will be released. Code: https://github.com/ahmedheakl/EfficientStream
