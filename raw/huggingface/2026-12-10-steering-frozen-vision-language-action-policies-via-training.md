---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14234
url: https://huggingface.co/papers/2612.14234
arxiv_url: https://arxiv.org/abs/2612.14234
date: 2026-12-10
---

# Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back

Vision-language-action (VLA) policies follow instructions reliably on training scenes. However, given a new instruction in a familiar scene, a frozen policy often starts toward the named object and drifts back to the side its training prior prefers in closed loop. On two mugs differing only in color, π_{0.5} aims its first action at the named mug on every start, yet picks it in only half of episodes, failing on the same side as visual feedback overwhelms the language cue. Probing nine VLA families, we find two regimes: instruction-infused (Type A) models carry language features into the image keys and values read by the action expert, while text-confined (Type B) models do not. In Type A models like π_{0.5}, this visual cue is too weak to resist the prior. Leveraging this property, instruction write-back amplifies the differential signal in image keys and values attended by the action expert without retraining, masks, or action-space guidance. At every call, it writes the frozen model's own difference between the instruction and a neutral prompt back at a fixed norm, needing no competing prompt. On fresh held-out starts, it lifts named-mug picks from 50.8% to 94.2% (a same-size random direction does nothing), outperforms tuned action guidance and Pathway-Separated Guidance in paired runs, and doubles LIBERO-CF success (11.4% to 22.8%) at a 4.05-point cost on original LIBERO.
