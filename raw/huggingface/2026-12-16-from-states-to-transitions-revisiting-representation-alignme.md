---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.24271
url: https://huggingface.co/papers/2612.24271
arxiv_url: https://arxiv.org/abs/2612.24271
date: 2026-12-16
---

# From States to Transitions: Revisiting Representation Alignment in World-Action Models

World-Action Models (WAMs) adapt pretrained video generators for robot manipulation, but pixel-level future prediction entangles action-induced visual changes with scene appearances unrelated to the action, making control brittle under visual distribution shifts. Aligning policies with future static representation, such as semantic or geometric features, offers an alternative source of supervision, but these representations may still retain irrelevant background information. We propose DRAWAM, which disentangles physical dynamics from visual appearance through Dynamic Representation Alignment. DRAWAM uses learnable action queries to predict latent action targets provided by a pretrained Unified Latent Action Model (UniLAM). UniLAM integrates semantic and geometric transitions into a single latent action space for alignment, providing the policy with comprehensive and robust dynamic guidance. Experiments show that DRAWAM achieves strong in-distribution performance on the standard LIBERO benchmark and robust zero-shot OOD generalization on LIBERO-Plus and real-world robot deployments. In particular, DRAWAM attains an 83.7% average success rate on LIBERO-Plus, improving over the Fast-WAM-Joint baseline by 9.7%. Code will be released.
