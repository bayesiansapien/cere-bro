---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.45578
url: https://huggingface.co/papers/2612.45578
arxiv_url: https://arxiv.org/abs/2612.45578
date: 2026-12-30
---

# MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps

Can a robot navigate Disneyland with only a visitor map, or locate victims after an earthquake using a map from before? Maps made for people, such as visitor maps, floor plans and hand-drawn sketches, could let a robot reach a named destination without first scanning the place. A vision-language model (VLM) that calls tools can steer such a robot, but the map is never the world: it is simplified, out of scale, or out of date. We present MapNavBench, a benchmark that makes this map-to-world gap measurable. We formalize the gap as two ladders: a Map Ladder M1-M5, from a to-scale top view down to a sketch of landmarks and their links, and a World Ladder W1-W5, in which one fixed map meets the same building at successive stages of its construction. We construct 75 ladder maps, 68 worlds and nine robot embodiments to cover diverse terrain and application tasks. We propose an agentic harness using the Model Context Protocol (MCP) to give every model the same atomic tools for looking and moving. Across 1,120 episodes, the success rate (SR) falls from 90% on M1 to 52% on M5; once told its position on the map, SR on M5 returns to 98%, indicating that frontier models lack grounding rather than navigation itself, and stale maps cause backtracking detours even when localized. Code, data and run records: https://muxin-zhou.github.io/MapNavBench
