---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.11030
url: https://huggingface.co/papers/2612.11030
arxiv_url: https://arxiv.org/abs/2612.11030
date: 2026-12-18
---

# Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It

Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays correct is hard to study: in existing long-horizon benchmarks a failure may come from a hard step or from wrong state, and worlds that react to the agent leave no matched runs to compare. We present Vendor Onboarding, a scalable, controllable testbed in which every step is easy on its own, the amount of state is set by parameters, and a fixed stream of events gives every action a reference. Evaluating four frontier models in four agent harnesses, we find two failure patterns: one model misses required actions as its context grows, and the others act on wrong values, some from records and programs they wrote themselves. Controlled interventions show that compaction ends the first pattern but leaves the second, and that an agent follows its own record even after the record is silently edited. These results indicate that harnesses should check the state an agent holds against its source, not only preserve it.
