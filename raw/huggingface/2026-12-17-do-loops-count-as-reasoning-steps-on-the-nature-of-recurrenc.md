---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.161606+05:30
arxiv_id: 2612.25599
url: https://huggingface.co/papers/2612.25599
arxiv_url: https://arxiv.org/abs/2612.25599
date: 2026-12-17
---

# Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models

Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers. What does each loop compute in a pretrained language model? We examine the next-token predictions and hidden states of open-weight models after each loop and intervene on the hidden states. We find that loops do not generally correspond one-to-one to reasoning steps. A later loop refines an existing prediction far more often than it changes it: in every model it keeps the top-ranked token and raises its probability for 42\% to 68\% of generated tokens and replaces it for 3\% to 22\%. Gains in reasoning accuracy saturate near the default loop count, and the most likely next token stabilizes whether the hidden state converges, drifts, or cycles. Late loops still build representations for later tokens, which non-looped models build in their early layers. In our experiments, extending a chain of thought (CoT) raises reasoning accuracy more than adding loops at matched compute. Recurrence remains effective when reasoning length is constrained, and it allows the model to generate fewer tokens without losing accuracy. As predictions stabilize early, speculative decoding from early loops reduces latency, and cross-loop KV sharing increases throughput under a memory limit.
