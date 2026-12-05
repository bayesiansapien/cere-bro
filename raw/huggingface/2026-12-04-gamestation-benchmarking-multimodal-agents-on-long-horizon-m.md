---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05164
url: https://huggingface.co/papers/2612.05164
arxiv_url: https://arxiv.org/abs/2612.05164
date: 2026-12-04
---

# GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games

Advancements in multimodal large language models (MLLMs) have sparked growing interest in their ability to perform long-horizon agentic tasks, with an increasing demand for rigorous evaluation of frontier agents over extended interactions. In this context, video games continue to serve as evaluation platforms due to their inherently diverse challenges, dynamic environments, and measurable outcomes. However, existing game benchmarks often rely on symbolic observations, constrain interaction to fixed agent loops, or focus on short episodes, limiting their coverage of sustained multimodal decision-making and compatibility with modern agent harnesses. To bridge this gap, we introduce GameStation, a benchmark for fine-grained evaluation of multimodal agents on long-horizon tasks in modern video games. It comprises 130 tasks across nine games covering puzzle and spatial reasoning, strategic planning, compositional execution, and sensorimotor control, with task templates supporting further expansion. Furthermore, we introduce GameStationHarness (GSH), an extensible harness designed to support reliable agent execution on game tasks spanning hundreds or thousands of interaction rounds. Evaluations of frontier proprietary and open-source MLLMs and GUI-native models show that even the strongest models struggle to complete these tasks, while overall assessment scores vary by more than 40 points across models. Further experiments demonstrate the effectiveness of GSH compared with existing game harness, as well as provide insights into how harness design affects task performance and decision cost across models.
