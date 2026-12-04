# Cerebro prediction ledger

Bootstrapped 2026-12-02 from the episode transcripts of 2026-11-18, 2026-11-22 and 2026-11-25 (host-spoken predictions, recorded in the version the audience heard) plus the Looking Ahead sections of the 2026-11-23, 2026-11-24 and 2026-11-25 digests (marked "digest, not aired"). Before 2026-12-02 no ledger existed, so nothing here was scored on air until the 2026-12-02 edition.

Statuses: OPEN, CONFIRMED, PARTIAL, CONTRADICTED, NO SIGNAL (stays open), EXPIRED.
Edition calendar: Wednesday and Sunday. Upcoming: 2026-12-06 (Sun), 2026-12-09 (Wed), 2026-12-13 (Sun), 2026-12-16 (Wed).

---

## Aired predictions

### P-2026-11-18-01 · Cache telemetry ships
- **Claim (as said on air):** Within 60 days a major agent harness (Claude Code or an open framework like OpenHands) releases a "cache-safe mode" or exposes per-session prefix cache hit ratios on the user dashboard.
- **Made:** 2026-11-18 (host-spoken). **Horizon:** 2027-01-17.
- **Signal:** a harness release note or dashboard showing per-session prefix cache hit rate.
- **Basis:** the Harvard KV-cache cost study discussed on 11-18.
- **Status:** OPEN. 2026-12-02 check: NO SIGNAL. Closest item is Google Antigravity raising Neon's cache hit rate 4.5% for "28% more tasks within quota" (digest 11-27), which is a vendor claim, not user-facing telemetry.

### P-2026-11-18-02 · Memory products add abstain
- **Claim:** Within 90 days, commercial agent memory products or vector databases add an explicit abstain or clarify action to their core APIs.
- **Made:** 2026-11-18 (host-spoken). **Horizon:** 2027-02-16.
- **Signal:** an API changelog from a memory product (Mem0, Zep, Letta) or vector DB adding an abstain/clarify action.
- **Basis:** CoreMem and Discern memory papers discussed 11-18.
- **Status:** OPEN. 2026-12-02 check: NO SIGNAL.

### P-2026-11-18-03 · Hopper prices stay high
- **Claim:** Over the next 30 days, hard data confirms H100s consistently staying above 1.5x their original lease rates.
- **Made:** 2026-11-18 (host-spoken). **Horizon:** 2026-12-18.
- **Signal:** secondary-market or cloud pricing data for H100 leases.
- **Basis:** Colette Kress's comment that Hoppers were recontracting at about 2x.
- **Status:** OPEN. 2026-12-02 check: NO SIGNAL on H100 lease rates specifically. Counter-lean noted, not scored: the 12-02 digest cites The Information's "chip glut" report that GPU rental rates are falling, and the 11-26 digest cites falling spot GPU prices in Gary Marcus's bear list. Neither gives an H100 lease number.

### P-2026-11-22-01 · Cross-model KV sharing in open serving engines
- **Claim:** By Friday 2026-11-27, at least two major open-source inference engines (vLLM, SGLang) announce native cross-model KV cache sharing.
- **Made:** 2026-11-22 (host-spoken). **Horizon:** 2026-11-27.
- **Signal:** vLLM or SGLang release notes.
- **Basis:** G-MTP and LoopCache, 11-22.
- **Status:** EXPIRED (resolved 2026-12-02). Evidence: the 11-27 digest's cache-aware routing Deep Dive states "Cross-model cache reuse is the missing piece for routing. Today, switching a long task to a cheaper model throws the cache away." The only cross-model item was a proposal ("speculative encoding", via Elvis Saravia), with no engine release.

### P-2026-11-22-02 · Chinese lab trains on Huawei Ascend
- **Claim:** By midweek (2026-11-25), a major Chinese lab announces a large training run executed entirely on Huawei Ascend NPUs.
- **Made:** 2026-11-22 (host-spoken). **Horizon:** 2026-11-25.
- **Signal:** a Chinese lab announcement naming an Ascend-only training run.
- **Basis:** new US export rules freezing Southeast Asian compute rentals (Moonshot's $150M Indonesia deal).
- **Status:** EXPIRED (resolved 2026-12-02). No Ascend training run appears in the 11-23 to 12-02 digests. The window shows the opposite response: Z.ai and Moonshot delayed their next flagships and turned to Google and Meta data after losing distillation access (digest 11-27, The Decoder).

### P-2026-11-22-03 · AI translates the Lean Riemann proof back to human math
- **Claim:** By Sunday 2026-11-29, an open-source team publishes a tool that uses a frontier model to translate a chunk of the 17-million-line Lean proof into readable human math.
- **Made:** 2026-11-22 (host-spoken). **Horizon:** 2026-11-29.
- **Signal:** a released tool or repo doing Lean-to-prose translation of the proof.
- **Basis:** the social debate over the unreadable Lean GRH proof.
- **Status:** PARTIAL (resolved 2026-12-02). Evidence: digest 11-27 Industry Pulse, "A mathematician released a 1,200-page human-readable version of the Lean GRH proof, produced by orchestrated AI agents" (X post); digest 11-28 Industry Pulse, "The Lean proof of the Riemann Hypothesis was compressed from 17.4M to about 76K lines" (github.com/lsernau/grh-lean). Missed conditions: the output came from one mathematician, not a published tool from an open-source team, and the 1,200-page claim is a single social post.

### P-2026-11-22-04 · A cloud raises H100 hourly prices
- **Claim:** By Friday 2026-11-27, a major cloud provider officially raises its hourly H100 rental rate.
- **Made:** 2026-11-22 (host-spoken). **Horizon:** 2026-11-27.
- **Signal:** a published price change from AWS, Azure, GCP, CoreWeave or similar.
- **Basis:** Kress's 2x recontracting comment.
- **Status:** EXPIRED (resolved 2026-12-02). No price increase appears in the window. The 12-02 digest instead reports GPU rental rates falling (The Information, "chip glut").

### P-2026-11-25-01 · A second lab publishes a loss curve
- **Claim (as said on air):** Within 30 days, a second frontier lab (Google DeepMind, Anthropic or Meta) publishes absolute pretraining loss curves on a named public dataset. If none does, Pachocki's shared perplexity limit stalls.
- **Made:** 2026-11-25 (host-spoken; the 11-23 digest version said 60 days, to 2027-01-22). **Horizon:** 2026-12-25.
- **Signal:** a DeepMind, Anthropic or Meta post with log-loss values and the dataset named.
- **Basis:** OpenAI's "Perplexity and Intelligence" essay (0.91, 0.80, 0.76, proposed 0.68 to 0.70 window).
- **Status:** OPEN. 2026-12-02 check: NO SIGNAL from a second lab. OpenAI itself doubled down: Altman called the essay "the most important thing OpenAI has published in awhile" (digest 11-28) and OpenAI published "People must remain in control", proposing perplexity as a shared capability cap (digest 12-02). Anthropic delayed its next pretraining run six weeks but published no loss values.

### P-2026-11-25-02 · Aggregators add provider attestation
- **Claim (as said on air):** Within 30 days, a major inference aggregator like OpenRouter launches a verified provider tier or cryptographic provider attestation.
- **Made:** 2026-11-25 (host-spoken; the 11-23 digest version said 90 days, to 2027-02-21). **Horizon:** 2026-12-25.
- **Signal:** a "verified provider" tier, signed endpoints or enclave-backed serving announced by an aggregator.
- **Basis:** the Dragos sting (2M decoy requests, planted AWS keys used) and OpenRouter banning 3 providers and 125 endpoints.
- **Status:** OPEN. 2026-12-02 check: NO SIGNAL. OpenAI testing "Private Inference" with zero retention (digest 11-26) is a model lab, not an aggregator, so it does not count.

### P-2026-11-25-03 · LingSante MXFP4 gets benchmarked
- **Claim:** Within 30 days, a community benchmark of the LingSante MXFP4 medical model appears; a drop above 1 point on medical benchmarks would put data-free quantization in trouble.
- **Made:** 2026-11-25 (host-spoken; matches the 11-23 digest). **Horizon:** 2026-12-25 (digest said 2026-12-23).
- **Signal:** a HealthBench or EHR-Complex eval of the MXFP4 checkpoint versus the source model.
- **Basis:** LingSante's RTN 4-bit expert weights with zero calibration data.
- **Status:** OPEN. 2026-12-02 check: NO SIGNAL.

---

## Digest predictions (not aired, bootstrapped for tracking)

### P-2026-11-23-D1 · No numeric perplexity threshold in a cross-lab agreement
- **Claim:** No cross-lab agreement names a numeric perplexity threshold within 90 days. **Horizon:** 2027-02-21. **Source:** digest 11-23.
- **Status:** OPEN. 2026-12-02: NO SIGNAL. OpenAI's 12-02 essay proposes the cap and Altman links it to the White House Accords (digest 11-28), but no agreement text with a number exists.

### P-2026-11-24-D1 · GLM-5.4 open weights
- **Claim:** A zai-org Hugging Face repo with GLM-5.4 weights and a card describing the loop and 128-token window appears by 2027-01-23. **Source:** digest 11-24.
- **Status:** OPEN. 2026-12-02: NO SIGNAL. Z.ai instead delayed its next flagship after losing distillation access (digest 11-27).

### P-2026-11-24-D2 · Serving engine adds per-loop KV windows
- **Claim:** vLLM or SGLang supports looped models whose extra passes use a sliding KV window by 2027-01-23. **Source:** digest 11-24.
- **Status:** OPEN. 2026-12-02: NO SIGNAL. Loop-KV designs this window were papers (MoLT 11-27, TALA 12-02), not engine releases. Inkling 2 Mini reached Ollama 0.40.18 (digest 11-27), which is a runtime, but no per-loop KV window was described.

### P-2026-11-24-D3 · Independent long-context test of ERNIE 5.5 Flash
- **Claim:** A third-party RULER or AA-LCR run of ERNIE 5.5 Flash at 512K to 1M by 2026-12-24. **Source:** digest 11-24.
- **Status:** OPEN. 2026-12-02: NO SIGNAL.

### P-2026-11-25-D1 · Calibrate-once KV eviction exponent in a runtime
- **Claim:** A vLLM, SGLang or TensorRT-LLM PR references a per-model age exponent (NoHairCache-style) by 2027-02-23. **Source:** digest 11-25.
- **Status:** OPEN. 2026-12-02: NO SIGNAL.

### P-2026-11-25-D2 · Loop fine-tune in an open model card (7B+)
- **Claim:** A Hugging Face card describes loops added by post-training on a 7B+ base by 2027-02-23. **Source:** digest 11-25.
- **Status:** OPEN. 2026-12-02: NO SIGNAL. MoLT's retrofit of Qwen3.5-0.8B (digest 11-27) is a paper at 0.8B; a practitioner looping frozen Qwen3-0.6B (digest 11-28) is 0.6B with no training.

### P-2026-11-25-D3 · The Jevons stall resolves
- **Claim:** A second independent spend dataset confirms or reverses flat AI inference spend against falling unit cost by 2027-01-24. **Source:** digest 11-25.
- **Status:** OPEN. 2026-12-02: NO SIGNAL.

---

## New predictions, 2026-12-02 edition

### P-2026-12-02-01 · A looped-model result gets a matched control
- **Claim:** By the 2026-12-16 edition, at least one new looped-model paper or model card reports its gain against a shape-matched, compute-matched non-looped baseline (LoopTitan-style).
- **Horizon:** 2026-12-16 (four editions).
- **Signal:** a paper or card from Thinking Machines, Z.ai, SenseTime, the MoLT authors or any looped-model group that includes a non-looped control at equal parameters and FLOPs, or cites LoopTitan (2611.34821).
- **Basis:** LoopTitan (digest 12-02): a non-looped control kept all of the looped MoE's gain at matched parameters, FLOPs and KV; MoLT (11-27) and GLM-5.4 (11-24) had no such control.
- **Status:** OPEN.

### P-2026-12-02-02 · Someone reports agent cost per task at a stated cache-hit rate
- **Claim:** By the 2026-12-13 edition, at least one paper on agent context management (compaction, state abstraction or memory) reports dollars or tokens per completed task together with a measured prefix-cache hit rate.
- **Horizon:** 2026-12-13 (three editions).
- **Signal:** a paper table pairing cost per task with cache hit rate, in the line of NVIDIA's context API (2611.34147) or the learned state abstraction paper (2611.31800).
- **Basis:** the 11-28 digest noted neither NVIDIA's suffix-KV reuse (up to 15% prefill saved) nor learned state (71% less input) reports cost per task at a realistic cache-hit rate.
- **Status:** OPEN.

### P-2026-12-02-03 · A second decode-only tier appears
- **Claim:** By 2027-01-31, a second cloud or neocloud (Google, Microsoft, Meta, CoreWeave, Together or Nebius) announces a decode-only or SRAM-resident serving tier with separate pricing.
- **Horizon:** 2027-01-31.
- **Signal:** a product announcement or price sheet that prices decode separately from prefill or names dedicated decode hardware.
- **Basis:** Amazon's Trainium3SR (SRAM decode, Ergo at 2,200 tok/s turbo) and the NVIDIA plus Cerebras prefill/decode deal (digest 12-02); SemiAnalysis's Trainium3 margin of 73.5% vs 53% for GB300 (digest 11-28).
- **Status:** OPEN.

### P-2026-12-02-04 · A coding agent ships small-model delegation
- **Claim:** By 2027-01-13, Claude Code, Codex, Cursor or a major open harness documents a mode that hands file reads, searches or test runs to a smaller or local model, with a stated cost reduction.
- **Horizon:** 2027-01-13.
- **Signal:** official docs or release notes naming the delegation mode and a cost number.
- **Basis:** Delegent (digest 11-26): frontier cost down 67% on coding with a 27B local subagent and 66% with a 2B one; Measure Then Revise (digest 12-02): compute routers are the only harness edit that transfers.
- **Status:** OPEN.
