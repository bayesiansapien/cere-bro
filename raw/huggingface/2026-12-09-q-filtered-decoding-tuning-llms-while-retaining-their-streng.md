---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.11172
url: https://huggingface.co/papers/2612.11172
arxiv_url: https://arxiv.org/abs/2612.11172
date: 2026-12-09
---

# Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths

LLMs are highly capable, yet they may still be imperfect with respect to a variety of success criteria, such as safety, contextual faithfulness, or reasoning. Given such a criterion, we seek to take a capable, trained LLM and tune it to increase its rate of successful responses. Raising this rate requires changing the responses that would fail. Changing a response that would succeed is, in contrast, an unnecessary intervention: it cannot raise the success rate, and it risks properties that the criterion does not measure. We formalize this tradeoff as raising the success probability while controlling the rate of unnecessary interventions, and derive Q-Filtered Decoding (QFD) from this formulation. At each step, QFD removes the candidate tokens whose probability of leading to a successful generation falls below a threshold. With these probabilities known exactly, QFD's threshold determines a lower bound on the probability that it leaves a successful generation of the base model unchanged. In practice, QFD estimates these probabilities for all candidate tokens at once with a single matrix applied to the model's final hidden state, adding at most 0.25% to its parameters and leaving the base model's weights frozen. QFD achieves a median throughput of 99.7% of the base model's. On nine task-model pairs covering mathematical reasoning, contextual faithfulness and harmful compliance, QFD at the largest intervention strength we evaluate raises the success rate by 0.02-0.21 while leaving 17-41% of the base model's successful generations unchanged. We compare it with the baselines that reach its success rate. On seven of the nine pairs, each of these baselines leaves less than 4% unchanged. On seven, QFD tuning overcorrects the least, for example by refusing the fewest safe requests.
