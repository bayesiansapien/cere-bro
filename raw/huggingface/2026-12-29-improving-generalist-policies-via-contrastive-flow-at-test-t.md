---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.27445
url: https://huggingface.co/papers/2612.27445
arxiv_url: https://arxiv.org/abs/2612.27445
date: 2026-12-29
---

# Improving Generalist Policies via Contrastive Flow at Test-Time

Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs. We make an interesting observation: such a policy already localizes the action-relevant visual regions in its text-to-vision attention, yet the generated actions remain under-conditioned on those regions. To ground the actions in these regions, we propose ContrastFlow, a test-time method that needs no additional training and no auxiliary models. ContrastFlow masks the attended visual tokens to obtain a negative reference from the policy itself, and amplifies the contrast between the velocity predictions with and without those tokens during flow integration. We show that ContrastFlow substantially improves the vision-language-action model π_{0.5} and the world action model Cosmos3 on the out-of-distribution tests of LIBERO-PRO and the 120 tasks of RoboLab in simulation. In real-world evaluations across four fine-grained manipulation tasks, our method improves the performance of five models (π_{0.5}, MolmoAct2, Anchor-Align, Cosmos3-Edge, and Qwen-GR00T) spanning three architectures while incurring minimal inference overhead. We further show, through a detailed analysis, that ContrastFlow shifts action plans toward the target and reduces their variance by about half. Project Page: contrastflow.github.io
