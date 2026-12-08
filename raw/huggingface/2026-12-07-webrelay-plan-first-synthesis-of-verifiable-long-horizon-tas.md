---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.044976+00:00
arxiv_id: 2612.02298
url: https://huggingface.co/papers/2612.02298
arxiv_url: https://arxiv.org/abs/2612.02298
date: 2026-12-07
---

# WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents

Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported results. Furthermore, answer-only grading misses such failures in the execution process. Therefore, we address this with WebRelay, a plan-first, phrase-last synthesis framework that locks cross-site routes, deliverables, and trajectory-checkable requirements over a 517-site typed information-flow graph before a language model chooses entities and phrases goals, yielding 3,549 tasks. From this pool, we curate LH-LiveWeb, 100 human-audited live-web tasks across 100 distinct hosts with page-grounded, drift-tolerant answer keys, evaluated across artifact, process, and answer layers from recorded trajectories and screenshots. To unify execution, training, and evaluation, we develop BrowseHarness, an integrated browser infrastructure that pairs consistent live interaction with grounding gates filtering covert execution shortcuts from teacher trajectories. On LH-LiveWeb, seven frontier models achieve 45.0% to 70.0% strict success, averaging 56.7%, whereas answer-only grading overstates performance by 18 to 33 percentage points. Comparing four agent harnesses across the same five frontier models reveals a performance spread of nearly 20 points, with BrowseHarness ranking highest in mean delivery and performing on par with the best in strict success. Fine-tuning Qwen3.5-9B and Qwen3.5-27B solely on 733 verified WebRelay trajectories lifts strict success from 10.3% and 14.7% to 35.0% and 57.3%, placing the 27B model within the frontier range, and these gains transfer to three external web benchmarks.
