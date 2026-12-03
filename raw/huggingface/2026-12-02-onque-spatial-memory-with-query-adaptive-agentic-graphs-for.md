---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.01380
url: https://huggingface.co/papers/2612.01380
arxiv_url: https://arxiv.org/abs/2612.01380
date: 2026-12-02
---

# OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding

Open-vocabulary 3D visual grounding from streaming observations requires embodied agents to preserve visual and geometric evidence for queries about previously observed objects. Existing methods based on 3D Gaussian Splatting (3DGS) often precompute and store detailed semantic representations, increasing processing and storage costs as observations accumulate and risking a mismatch with the object granularity and spatial relations required by later queries. We propose OnQue, a novel agentic memory framework for efficient grounding using 3DGS. OnQue separates Persistent Spatial Memory (PSM) from Transient Semantic Structure (TSS), preserving scene geometry and appearance in an incrementally updated Gaussian map. For each query, we render relevant views to construct a Query-adaptive Agentic Graph (Q-Graph) containing only the required objects, parts, and spatial relations, without retaining original RGB observations in PSM. Within Q-Graph, the Node Agent associates candidate objects and parts with Gaussian regions, while the Edge Agent evaluates spatial relations using visual and geometric evidence to select targets from these candidates. The Review Agent checks the results against the original query and guides targeted revisions. After grounding, Q-Release discards Q-Graph while retaining PSM, improving storage efficiency by preventing query-specific semantic structures from accumulating. Using the same Gaussian map across methods, OnQue achieves higher grounding accuracy than streaming and offline 3DGS baselines, despite their precomputed or incrementally maintained semantic representations, while also requiring less processing time, persistent storage, and peak GPU memory usage.
