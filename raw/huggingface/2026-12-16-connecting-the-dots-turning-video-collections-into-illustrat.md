---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.21700
url: https://huggingface.co/papers/2612.21700
arxiv_url: https://arxiv.org/abs/2612.21700
date: 2026-12-16
---

# Connecting the Dots: Turning Video Collections into Illustrated Learning Reports

Video understanding systems answer questions about individual videos and retrieve evidence across large collections. Learning from educational collections requires coherent, illustrated resources that connect dispersed knowledge. Generating such reports presents two challenges: organizing this dispersed knowledge and recovering fine-grained visual evidence, such as boardwork and example explanations. To address these challenges, we introduce Educational Video Agent (EVA), a multimodal deep research framework with two complementary agents. The Memorizer dynamically synthesizes concepts, derivations, and examples scattered across videos into a source-linked hierarchy that serves as both a knowledge memory and an evolving report outline. Guided by this memory, the Researcher generates the report while selectively revisiting original video segments and frames to recover fine-grained visual evidence missing from the memory. To evaluate this task, we introduce Video2ReportBench, comprising 240 educational video collections with independently constructed, source-localized knowledge references and exam questions. On Video2ReportBench, EVA achieves 100.0%, 90.9%, and 73.1% overall preference over adapted STORM, AutoSurvey, and WebWeaver, respectively. Shared memory boosts knowledge coverage by +6.18 percentage points, and up to +10.36 pp on highly complementary collections, while transferring across writer models. Just-intime source inspection and visual presentation earn 64.6% and 93.9% preference over their respective ablations. Across 14 model readers, reports generated with memory improve average exam accuracy by 7.14 percentage points over reports generated without memory.
