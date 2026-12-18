---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.162917+05:30
arxiv_id: 2612.27229
url: https://huggingface.co/papers/2612.27229
arxiv_url: https://arxiv.org/abs/2612.27229
date: 2026-12-17
---

# Cardea: Learning How Much Robot Policies Should Rely on Imagination

Joint video-action models, or world action models, generate an imagined future with each action chunk, which their actions attend to. The joint-modeling policy always fully relies on it and the video-free policy never does, yet neither is best on every task. We present Cardea, which learns how much to rely on the imagined future in each state. An imagination gate scales the attention from action tokens to the imagined future and leaves the future itself unchanged. Its two ends recover the two fixed policies exactly, and training only at these ends yields plausible actions at every gate in between. A lightweight gate policy, learned from task success on top of the frozen model, then sets the gate before each action chunk. On RoboTwin 2.0, Cardea reaches a success rate of 63.8% on seven hard tasks, outperforming the best endpoint policies (59.7%) and best-of-three fixed gate oracle (61.3%). On a real robot, Cardea (45%) also outperforms both fixed policies (25.0% and 30.0%). Moreover, the learned gates reveal how the reliance on the imagined future changes as the state evolves. Code and models will be released at https://orangesodahub.github.io/Cardea/
