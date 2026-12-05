---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2611.41695
url: https://huggingface.co/papers/2611.41695
arxiv_url: https://arxiv.org/abs/2611.41695
date: 2026-12-04
---

# Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World

Understanding a physical scene from streaming egocentric video requires following how objects are handled, moved, and related to one another while the observer moves, often after the relevant objects have left view. Past observations may remain accurate records yet no longer describe the scene at the moment a question is asked. We introduce Dynamics-Claw, an agentic framework for streaming video understanding in the physical 4D world. Its core is an event-and-object-aware 4D state graph, in which persistent object identities link time-scoped spatial states, interaction events, and supporting evidence; the graph serves as structured context for the agent. A harness coordinates two loops around a frozen vision-language model: the observation loop binds interaction events to tracked objects and updates their states as the stream arrives, while the query loop lets the agent call graph operators to retrieve, compute, and verify the states required by each question. We evaluate Dynamics-Claw on UCS-Bench, OVO-S-Bench, and Beyond3D against streaming, spatial, and retrieval-based memories. It achieves the best overall accuracy on all three benchmarks, and ablations show that state-graph access, event processing, and graph-operator readout each contribute.
