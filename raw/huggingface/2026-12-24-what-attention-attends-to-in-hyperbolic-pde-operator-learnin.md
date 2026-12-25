---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.39322
url: https://huggingface.co/papers/2612.39322
arxiv_url: https://arxiv.org/abs/2612.39322
date: 2026-12-24
---

# What Attention Attends to in Hyperbolic PDE Operator Learning with PITT

Transformers such as the Physics-Informed Token Transformer (PITT) are increasingly applied to time-dependent PDEs, yet what their attention actually does, or whether it is even used, is rarely tested. Attention maps offer only correlational evidence: a model can achieve comparable accuracy while ignoring attention. We therefore intervene directly on the attention mechanism of a lightweight grid-token variant of PITT on inviscid Burgers and variable-coefficient linear advection, testing whether it performs characteristic backtracking, that is, attending upstream along the characteristic line. On multi-jump Burgers, blocking attention to the characteristic key set raises the L_1 error 57--263times more than blocking a mass-matched control, and the attended offset correlates with the backtracking displacement (Spearman ρ=+0.608pm0.091 over three seeds). Tracking is however bounded: on single Riemann problems it is partial, with causal dependence but contracted offset magnitude. On single Riemann problems we rule out a diagnostic artifact, but the residual contraction remains unattributed. On variable-coefficient advection it is strong at large gaps but reverses sign at short gaps; under the pre-registered criterion the overall verdict is negative. Moreover, attention does not reduce error relative to a parameter-matched convolution: the learned model nearly matches the convolution control in L_1 on Burgers. The contribution is given as a causal, scenario- and gap-bounded account of characteristic-line backtracking rather than an accuracy gain.
