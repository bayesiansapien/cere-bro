---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.764666+00:00
arxiv_id: 2611.36484
url: https://huggingface.co/papers/2611.36484
arxiv_url: https://arxiv.org/abs/2611.36484
date: 2026-12-01
---

# MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds

Agents that build 3D worlds need assets they can inspect, edit and reuse through code, yet dense generators such as TRELLIS.2 and Pixal3D produce hundreds of thousands to millions of triangles from one image. We present MeshAxiom, an agent-native 3D foundation stack for building programmable worlds from explicit low-polygon meshes. Its geometry backend, MeshAxiom-Base, generates vertices and triangles from a single image and a target face count. We train it on 600,000 real-world Unreal Engine (UE) assets, each with fewer than 20,000 faces. On a development set of 500 objects, MeshAxiom-Base at 2K, 4K and 8K requested faces obtains lower Chamfer, Hausdorff and edge distances and higher ULIP similarity than TRELLIS, TRELLIS.2 and Pixal3D after their official simplification to 8K faces. Requests of 2K, 4K and 8K faces yield 1,978, 4,188 and 8,837 faces on average. At a budget of 4K faces, generation takes a median of 6.7 s on one NVIDIA H200 GPU. In our export, rigging and assembly tests, the agent used 2% to 32% fewer language model tokens and took 7% to 76% less time with low-polygon inputs than with dense inputs. The agent checks geometry, makes bounded repairs to mesh files and calls external tools to refine materials. It records accepted assets for reuse in assembly and scene programs. In a pilot of skill-level recursive self-improvement (RSI) with fixed model weights, a workflow learned from episode traces used fewer tokens and took less time per successful asset than the original workflow under the same quality checks. We use the stack to build 123 assets, 19 assemblies and 12 animated scenes. The asset library, inference code and model weights are publicly available.
