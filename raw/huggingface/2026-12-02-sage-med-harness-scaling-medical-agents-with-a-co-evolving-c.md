---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.02356
url: https://huggingface.co/papers/2612.02356
arxiv_url: https://arxiv.org/abs/2612.02356
date: 2026-12-02
---

# Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem

Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we introduce Sage-Med-Harness, an open framework that builds medical agents on demand by pairing a unified component ecosystem with a co-evolving harness composer. The ecosystem standardizes over 10,000 medical components, combining open-source domain resources with runtime controls extracted from published studies. It audits each component for runnability and safety, and links dependencies, compatibility, and alternatives in a relation graph. For each task, the composer queries this graph to assemble a candidate agent, and an independent evaluator reviews trial runs to guide revisions before verified configurations return to the ecosystem for reuse. We applied Sage-Med-Harness in five case studies spanning cancer target prioritization, clinical trial analysis, viral genomics, clinical diagnosis, and digital pathology. Notably, assembled agents surpassed the per-rank best of 74 nucleotide foundation models across all five viral taxonomic ranks on ViroBench (85.8% versus 76.0% Macro-F1), and reproduced AI-based PD-L1 whole-slide scoring with 0.930 intraclass correlation against pathologist scores. More broadly, Sage-Med-Harness turns community-wide biomedical advances and verified workflows into an open, continually evolving foundation for generalist medical AI.
