---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.19990
url: https://huggingface.co/papers/2612.19990
arxiv_url: https://arxiv.org/abs/2612.19990
date: 2026-12-21
---

# Can Video Generation Models Really Learn to Reason?

Recent studies suggest that pretrained video generation models already have visual reasoning potential, and apply post-training to develop generalizable reasoning. Yet a core question remains: can video generation models really learn to reason through post-training, or do they merely fit familiar task patterns? To answer this, we build VideoGym to train and evaluate models across seven generalization levels. It verifies the full video frame by frame, measuring generalization from trained tasks to combined rules, new tasks in the same categories, and another benchmark. Across these levels, tested base models can hardly complete our reasoning tasks, scoring near zero; post-trained models improve only within familiar task patterns and drop near zero on unseen tasks and on combined rules, even when each rule is mastered alone. The same generalization boundary holds across different model backbones, training sets, and SFT or RLVR post-training. Thus, current video generation models cannot really learn to reason through post-training alone: they replay familiar task patterns and remain visual renderers. Because standard video pretraining mainly teaches models to render described scenes rather than work out unknown solutions, our results suggest that building visual reasoners will likely require large-scale pretraining on visual reasoning tasks.
