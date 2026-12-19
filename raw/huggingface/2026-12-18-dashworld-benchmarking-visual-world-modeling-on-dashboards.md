---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.17885
url: https://huggingface.co/papers/2612.17885
arxiv_url: https://arxiv.org/abs/2612.17885
date: 2026-12-18
---

# DashWorld: Benchmarking Visual World Modeling on Dashboards

Interactive dashboards are critical for data analysis in healthcare, business, and other domains. To collaborate effectively in this setting, however, an AI model must do more than understand what a dashboard currently shows: it must predict the visual consequences of an interaction, such as filtering, selection, or navigation, before observing its outcome. In essence, it needs a reliable world model of the dashboard, allowing it to plan and evaluate candidate interactions without executing them. Yet whether recent vision-language models (VLMs) and instruction-based image editing (IIE) models can serve as such world models remains largely unexplored. To investigate this capability, we introduce DashWorld, a benchmark comprising 188 real-world dashboards across six categories and 12 languages. DashWorld includes five complementary tasks that require models to select, generate, or describe either the outcome of an interaction or the action behind an observed transition. Experiments on open- and closed-source VLMs and IIE models indicate that recognizing the outcome of an interaction is far easier than predicting it and establish DashWorld as a benchmark for advancing interactive dashboard understanding and visual world modeling.
