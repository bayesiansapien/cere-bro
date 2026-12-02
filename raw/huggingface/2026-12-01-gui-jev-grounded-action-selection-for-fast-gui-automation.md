---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.765028+00:00
arxiv_id: 2611.35786
url: https://huggingface.co/papers/2611.35786
arxiv_url: https://arxiv.org/abs/2611.35786
date: 2026-12-01
---

# GUI-JEV: Grounded Action Selection for Fast GUI Automation

Everyday type-free workflows, such as organizing files and adjusting settings, require interface understanding, progress tracking, and constraint-aware decisions. Strong GUI agents often rely on explicit reasoning for these decisions, adding decoding latency at each interaction. Yet type-free GUI execution uses fixed operation types and structured parameters. GUI-JEV turns this structured interface into single-pass grounded control, predicting executable action blocks without generating explicit reasoning traces. A shared visual pointer with within-patch offset refinement grounds targets directly in screenshots, while specialized heads predict operations and finite parameters. A replay-verified data flywheel provides demonstrations validated by native task evaluation and exact replay on fresh desktops. We further introduce OSWorld-JEV, a 129-task benchmark evaluating grounded action selection and constraint-aware execution across six categories of everyday type-free workflows. With a 35B-total, 3B-active backbone, GUI-JEV leads the evaluated models on ScreenSpot-v2 and ScreenSpot-Pro at 97.72 and 79.95. On OSWorld-JEV, it reaches 48.84 at 1.65\,s per step, exceeding Qwen-CUA by 5.44 points with a 4.30times relative speedup. Composed with an on-demand writer, the same policy reaches 62.33 on OSWorld-Verified.
