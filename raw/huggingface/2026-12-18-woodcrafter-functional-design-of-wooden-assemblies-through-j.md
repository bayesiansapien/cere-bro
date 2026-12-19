---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.09051
url: https://huggingface.co/papers/2612.09051
arxiv_url: https://arxiv.org/abs/2612.09051
date: 2026-12-18
---

# WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning

Turning a design brief into a geometric shape that can be built and used means supplying what the brief leaves out: the loads, the joints, and whether they will withstand loading. We study this problem for wooden shelving. Frontier agents built upon multimodal large language models (MLLMs) generate plausible 3D shapes; however, even when given a finite element simulator, they write simplified self-tests and produce freestanding designs that fail under realistic loads. We introduce WoodCrafter, a semi-agentic design method built on a division of labor: an MLLM agent decides what to build and how it will be used, while prescribed, non-overridable joint and physics procedures, whose physical model and checks the agent invokes but cannot alter, determine whether the design holds. These procedures construct and check joints, perform an assembly-level finite element analysis with glued and dry interfaces, grain-dependent timber, and floor contact, and test every part and joint against its capacity. Guided by their diagnostics, the agent repairs failing components under frozen loads/limits. We introduce MakerBench with ten shelving tasks, each with 15 loading scenarios at three difficulties. Our designs pass 86.7% of the 150 scenarios, compared to 38.0% for a token-matched simulator-equipped agent using the same base model (GPT-Sol 6.1), and at most 51.3% with stronger ones (Claude Opus 5.5 or GPT-Astra 6).
