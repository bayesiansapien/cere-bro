# From Filesystems to Databases

**Channel:** AI Engineer  
**Published:** 2026-12-03  
**Source:** https://www.youtube.com/watch?v=EQHbmhPT4oY  

## TL;DR
Joe Zein (co-founder, Soal Labs, a ~30-person forward-deployed data/AI consultancy for private capital firms with **$20B to $100B+ AUM**) argues that harness, model, tools (MCP) and skills are all rented and commoditizing, so the only durable edge is proprietary context. His prescription is not RAG, raw MCP, decision traces or markdown "second brains". It is an **8-stage cost-cascaded pipeline** that turns 20 years of terabyte-scale folders into a typed **Postgres system of record**, served to an off-the-shelf agent through a few thin, permission-scoped MCP servers where each tool is one SQL query.

## Key Takeaways
- **Reasoning is commoditized:** a clean frontier-model session with zero firm data reproduced a credit MD's "hard-won" thesis (customer concentration risk). Anything derivable from the internet is not an edge; records, relationships, past decisions and rejected deals are.
- **Why prior waves failed:** RAG gives inconsistent top-k results over duplicated files and cannot aggregate across 1,000 docs. MCP over fragmented CRMs forces the model to do joins "in its head" at runtime, burning tokens. Decision traces (Foundation Capital, Dec 2025) have a cold-start problem. Karpathy-style markdown second brains lack shared truth, permissions and aggregation.
- **Schema of 5 entities:** people, accounts (LPs, sponsors, lenders, advisors), deals, industry, metrics/financials. Most funds fit it.
- **Three tiers of context:** raw evidence, then resolved facts and relationships (system of record), then derived judgment (partner thesis, explicit rules, learnings inferred from past deals). Every tier traces to source documents.
- **Most underused signal:** what the firm said **no** to (screening notes, rejection emails). IC transcripts carry who objected and why; model version history shows which assumptions moved; board packs let you grade the original thesis.
- **Dedup is massive and free:** SHA-256 exact dedup removes **25 to 35%** of files; MinHash (5-word shingles) + LSH near-dup version chaining removes another **25 to 40%**. Zero model calls.
- **Entity resolution is most of the work:** Splink (Fellegi-Sunter, EM-trained, no labels) with thresholds **>0.95 auto-merge**, **0.5 to 0.95 human review**, **<0.5 stay apart**. Survivorship: CRM beats internal docs beats received CIMs, newest wins ties. Every merge logged and reversible.
- **Relational over graph DB:** Postgres gives ACID transactions, row-level security, dbt/BI adjacency, and models write SQL far better than Cypher. Graphs are a transient compute step (NetworkX/igraph); 2-hop "who do we know" is a recursive CTE.
- **Adoption math:** a tool that is right 70% of the time gets 0% use. Human review is part of the product, not a stopgap.

## Architecture & Optimization Mechanics
The whole design is a **cheapest-method-first cascade**, essentially a router at every stage:

| Stage | Cheap path | Escalation |
|---|---|---|
| Crawl/classify | Metadata, libmagic byte sniffing, path/filename/sheet-name rules | Small model (Haiku-class) reading **1 page**; keep to ~**10 classes**, not 50 to 100 |
| Parse | PyMuPDF text layer if no images; pdfplumber when layout matters; openpyxl cell-by-cell for Excel | Tiny VLM (SmolVLM class) triages page thumbnails; scans to Tesseract/PaddleOCR; tables/charts to Claude or Qwen-VL as markdown |
| Extract | API mapping from CRM/iLevel; spaCy NER on CPU (deterministic); GLiNER zero-shot for custom labels (sponsor, lender, covenant) | Only still-empty fields hit the LLM via forced tool call on a Pydantic/JSON schema |
| Resolve | Coreference, cleanco, nameparser, libpostal; exact-key blocking (domain, CRM ID, LEI), then pg_trgm and pgvector | Splink scoring with Jaro-Winkler + co-occurrence Jaccard/Adamic-Adar; Leiden splits over-chained connected components |

- **Classification drives compute allocation:** teasers get a light pass, CIMs and IC decks get deep extraction. Class plus origin picks the schema: internal IC memo yields judgment, received CIM yields financials.
- **Extraction mirrors tables, not triples.** Output rows go into join tables with NOT NULL provenance (source page, confidence, run ID) and FK to the document. REBEL proposes open-ended triples, but they still land in typed tables.
- **Co-occurrence graph as a feature:** names tell you if two records could be one entity; shared document neighborhoods tell you if they are. Adamic-Adar weights rare shared neighbors (an obscure portfolio company) above common ones (Goldman Sachs).
- **Serving:** 4 domain MCP servers (deals, people, portfolio, documents) split along permission boundaries, which keeps tool menus small. Tools return rows, not pages of notes, so answers are deterministic and context windows stay lean. Writes land as proposals in a review screen.
- **Freshness:** backfill, nightly **batch API** runs (roughly **50% price** for hours of latency), intake UIs that capture structure at arrival, and harness write-backs. A confidence router auto-accepts high (sampled), humans review middle, low gets re-extracted.

Transcript caveats: the talk says Postgres has "no transactions" and "no role level security". That is a transcription garble. The point is the opposite: atomic transactions and **row-level** security are why Postgres wins.

## Grounded Context (Web Enrichment)
The "context graph" framing he dismisses comes from Jaya Gupta and Ashu Garg's December 2025 Foundation Capital essay, which pitched decision traces (exceptions, overrides, approvals) as the missing layer of enterprise software and a "trillion-dollar opportunity." Zein's cold-start critique matches the 2026 pushback: Forrester called context graphs "a convergence, not an invention" and argued fidelity, not persistence, is the hard part, while others noted most decision context (a Zoom call) never reaches any system. His backfill-from-archive approach is a reasonable answer, and his "mine rejections and IC debates" idea is effectively reconstructing decision traces retroactively, so the two views are more complementary than he implies.

On tooling, the stack is well chosen. Splink is actively maintained, label-free, and runs on DuckDB or Spark, but independent benchmarks show it near **0.998 F1** on clean PII-style fields and as low as **~0.73 F1** on messy non-PII fields like company descriptions, which is exactly the private-capital regime. That validates his mandatory human band and co-occurrence features. The March 2026 OpenSanctions Pairs paper found LLMs already match expert judgment on pairwise matching and argued the remaining hard problems are blocking, clustering and provenance, which is precisely where this pipeline invests. Weak spot: no accuracy, cost or recall numbers for his own pipeline beyond dedup ratios, so the cascade's claimed efficiency is asserted rather than measured.

## Real-World Application / Actionable Step
- **Treat extraction as an LLM-routing problem.** The cascade (rules, CPU NER, GLiNER, small VLM, frontier LLM) is a cost router with confidence-based escalation. Prototype a learned router over it: predict per-field which tier will succeed, and measure cost-per-correct-field versus the hand-coded cascade. That is a clean, publishable benchmark for routing work beyond chat queries.
- **Apply the 3-band confidence router to your own model outputs:** auto-accept above a calibrated threshold, human/stronger-model review in the middle, re-run below. Calibrate thresholds with EM-style unsupervised estimates where labels are scarce.
- **For this wiki:** it is the exact Karpathy markdown second brain he critiques. It works for one person. If it ever needs aggregation ("all videos claiming X% speedup from quantization method Y"), add a thin SQLite/Postgres layer with typed fields (claim, method, metric, value, source) rather than more markdown, and run MinHash dedup on overlapping transcripts before synthesis.
- **Steal the "rows, not pages" MCP pattern** for any internal agent tooling: one typed SQL query per tool keeps outputs small, deterministic and cheap in tokens.
