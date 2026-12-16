---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.14829
url: https://huggingface.co/papers/2612.14829
arxiv_url: https://arxiv.org/abs/2612.14829
date: 2026-12-15
---

# X-Live: Concurrent Speaking and Acting in Real-Time Voice Agents

Real-time voice agents are evolving from pure conversation to performing tasks for users during interaction, making it essential to sustain natural dialogue while long-running tasks execute. Recent frontend-backend dual-agent architectures separate real-time conversation from backend execution, yet the frontend model still handles speaking and acting within a single generation stream, causing mutual interference. We present X-Live, a full-duplex voice agent system for real-time conversation and asynchronous background task execution. Its frontend model, X-Live Dual, uses an action-gated dual-branch architecture that generates natural dialogue and tool control concurrently across two parallel branches. Existing benchmarks, such as Full-Duplex-Bench v3, primarily focus on synchronous tool invocation and do not cover long-running asynchronous workflows. To bridge this gap, we introduce AsyncVoiceBench, a streaming speech benchmark for concurrent multi-task control and multi-turn dialogue. On Full-Duplex-Bench v3, X-Live leads open-source systems and matches or surpasses GPT-Realtime. On AsyncVoiceBench, it more than doubles the strongest external baseline's Pass@1 (0.470 vs. 0.230) and achieves substantial gains in response quality (0.471), naturalness (0.618), and follow-up answer rate (72.4%), demonstrating the effectiveness of dual-branch parallelism for speaking and acting. Code, models, dataset, and benchmark are available at https://hengtaowu.github.io/xlive.
