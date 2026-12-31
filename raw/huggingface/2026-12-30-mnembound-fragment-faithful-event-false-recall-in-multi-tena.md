---
source: farmer/huggingface
farmed: 2026-12-31T10:38:00+05:30
arxiv_id: 2612.46914
url: https://huggingface.co/papers/2612.46914
arxiv_url: https://arxiv.org/abs/2612.46914
date: 2026-12-30
---

# MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory

Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across confidentiality boundaries. We call this fragment-faithful, event-false recall: every output component may be supported by a real retrieved fragment, yet the composed event does not correspond to any single event within one tenant boundary. The problem is compositional: fragment-level authorization and provenance do not imply event-level correctness.
  We present MnemBound, a controlled boundary-integrity benchmark for multi-tenant agent memory. Across 14,400 responses from two open-weights instruction-tuned models, boundary-preserving retrieval produces 0 of 2,400 boundary-invalid recalls, while cross-boundary retrieval produces 2,378 of 2,400 boundary-invalid recalls (99.1%). This is a failure rate conditional on exposure: it measures what the agent does once evidence from several tenants reaches its context, not how often deployed systems put it there. Neither cautious prompting nor per-tenant block rendering materially reduces the failure. We further show that opaque fragment provenance is insufficient for post-hoc verification: reliable verification requires a trusted signal of whether the supplying fragments share a boundary, which a store can provide without revealing tenant identity.
