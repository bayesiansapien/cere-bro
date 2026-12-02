---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.764273+00:00
arxiv_id: 2611.38444
url: https://huggingface.co/papers/2611.38444
arxiv_url: https://arxiv.org/abs/2611.38444
date: 2026-12-01
---

# Mining and Simulating Engineer Workflows for Agentic CAD Modeling

Large Language Models (LLMs) are increasingly employed to automate CAD modeling, yet most Agentic CAD systems either generate intermediate modeling code like CadQuery or emit low-level API calls one by one. The former struggles to generate complex CAD models in a single pass, whereas the latter creates excessively long-horizon tasks in which errors accumulate. To overcome these limitations, we present Workflow-CAD, a closed-loop agentic CAD modeling system whose action space consists of engineer-level workflows extracted from massive feature trees and assembly relations. We also introduce Workflow-CAD-Bench, a holistic Agentic CAD Modeling benchmark spanning text-to-part generation, CAD reconstruction from three-view drawings, and generation of complex, physically plausible and kinematically valid assemblies. Experiments show that Workflow-CAD outperforms existing agentic CAD modeling systems by a large margin. Especially on motion-aware assembly, Workflow-CAD improves pass@1 over CADDesigner by 22 percentage points. Beyond comparing Agentic CAD Modeling systems, Workflow-CAD-Bench also evaluates the underlying LLMs' ability to use tools and perform autonomous spatial modeling. Code and benchmark data are released at https://github.com/workflowcad/Workflow-CAD
