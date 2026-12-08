---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.046309+00:00
arxiv_id: 2612.03691
url: https://huggingface.co/papers/2612.03691
arxiv_url: https://arxiv.org/abs/2612.03691
date: 2026-12-07
---

# EventWorld: Forecasting Future Geometry from Events Alone

Recent geometry world models accurately forecast future geometry from RGB videos. However, forecasting depends on scene motion, which RGB frames capture poorly under fast motion and extreme illumination. Event cameras instead respond directly to motion with microsecond temporal resolution and high dynamic range. In this paper, we propose EventWorld, a novel framework that exploits this property to forecast future geometry from events alone. Our key insight is that forecasting geometry requires scene structure and motion rather than appearance, and events alone carry both because they also occur at scene edges. Specifically, EventWorld extracts structure and motion features from events with pretrained encoders. Structure and motion are entangled in events, so EventWorld lets the structure guide how the motion is used. It then predicts future geometry at a queried horizon in a single forward pass. Its training needs no depth or pose labels because events are continuous in time and provide targets at any future horizon. Extensive experiments show that EventWorld reduces the average depth error by 19.1% over the best RGB-based method. When transferred to real low-light scenes without fine-tuning, it reduces this error by 50.4% over an RGB-based geometry world model. Code: https://github.com/yan391/EventWorld.
