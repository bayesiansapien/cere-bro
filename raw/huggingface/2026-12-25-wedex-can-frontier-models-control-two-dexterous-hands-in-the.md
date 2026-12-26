---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.40532
url: https://huggingface.co/papers/2612.40532
arxiv_url: https://arxiv.org/abs/2612.40532
date: 2026-12-25
---

# WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?

We present WEDex, a real-world benchmark in which frontier models control a bimanual robot with two five-fingered hands. Every model uses the same harness: at each decision it sees three camera images and a text state report and answers with tool calls that locate points, move the arms and shape the hands. We evaluate seven models, each at its provider's high reasoning setting, on 33 tasks in 4,305 trials, and a human judge scores every trial against a rubric of steps. With the full harness the best model, GPT-6.3 Astra, succeeds in 45.2% of its trials and the weakest in 4.8%. Success does not hold up across repeated trials: the best model solves 22 tasks at least once but only 5 in all ten. Over 40% of full-harness trials complete no rubric step, and those that get further most often stall where a held object has to act on another, such as a key entering a lock. When models declare a task done, Claude Opus 5.5 is wrong in 14 of 33 cases, Gemini 4 Neon and GPT-6.3 Astra in only 3% and 5%. On 19 core tasks, removing depth perception does not lower success; removing calibration as well lowers it by 10.8 percentage points, and removing the library of hand postures lowers it by 6.8 points on average, though not for the best model. Three of the models also ran at lower and higher reasoning settings, in 1,045 more trials: at their highest settings two of them spend most of their trial time waiting for replies and succeed less often. Task cards, trial videos and the data behind each chart are on the project blog (https://worldengine.ai/wedex/), and the harness code is available at https://github.com/worldEngineDev/WEDex-Harness.
