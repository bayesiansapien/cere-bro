---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.24370
url: https://huggingface.co/papers/2612.24370
arxiv_url: https://arxiv.org/abs/2612.24370
date: 2026-12-16
---

# AstroWM: Recursive World Modeling for Astronomical Transient Forecasting

We present AstroWM, an astronomical world model for transient forecasting. We build a recursive update-predict loop conditioned on elapsed time (when to observe) and observing configuration (how to measure). To sustain this loop as the observation history grows, we continually reconfigure an updatable, bounded memory layer. This memory operates at two timescales: short-term buffering keeps recent contents, while long-term consolidation preserves a summary of the past. The reconfigured memory corrects the predicted state for subsequent forecasts. To explicitly regularize latent dynamics within this loop, we introduce two self-consistency principles: next-hop prediction aligns the predicted state with the next observation-updated state, while multi-hop invariance encourages direct and composed forecasts from the same initial state to agree at the same future time. To evaluate transient forecasting, we establish a benchmark using data from the Zwicky Transient Facility. Across four benchmark tasks, AstroWM achieves superior performance in comparisons involving 21 baselines. Further evaluation shows more stable and consistent latent evolution as the prediction interval increases.
