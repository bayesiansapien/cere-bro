# SageMaker searches your serving settings for you, on your own cluster

**TL;DR:** Choosing how to serve a model is now a job you submit, with speculative decoding and kernel tuning included.

**Source:** AWS Machine Learning blog (lab release feed)  
**Links:** [AWS post](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/)

<div class="dg-title">Measure, do not guess</div>
<div class="dg-sub">Each candidate is deployed and load tested on one temporary node.</div>

```mermaid
flowchart LR
  T["Your traffic<br/><small>and one goal</small>"] --> N["Narrow choices<br/><small>container, GPUs, batch</small>"]
  N --> O["Optimize<br/><small>draft model or kernels</small>"]
  O --> B["Benchmark node<br/><small>added then removed</small>"]
  B --> R["Ranked configs<br/><small>ready to deploy</small>"]
  B -->|disturbed| X["Discard<br/><small>noisy measurement</small>"]
  class T input
  class N,O loop
  class B core
  class R exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is your input, amber is the search, purple is real hardware, green is the answer, red is thrown away.</div>

## What it is
A managed service that finds a good way to serve a large language model on a HyperPod cluster (AWS managed GPU clusters).

## Problem
Speed and cost depend on five settings per model: serving software, GPUs per copy, speculative decoding (a small model guesses, the big one checks), copies per machine and requests at once. Hand tuning means deploy, test, repeat.

## Core novelty
You give your traffic pattern and one goal: throughput, first-token delay or cost. The job picks candidates, optionally trains an EAGLE 3 draft model or tunes kernels, then benchmarks each on a temporary node in your cluster.

## Key takeaways
- It now runs on your own Kubernetes cluster and returns the exact deployment file it measured.
- Measurements disturbed by other workloads are thrown away.
- AWS shows the pain: one new node took 12 minutes to get a first request, and testing three settings took another 58.
- A cost goal skips model optimization entirely.

## Gaps
The captured text shows no measured speedup or saving, and the worked example is a 3B model. It tests one instance type per cluster job.

## Implication
Serving configuration is turning into automated search. Teams that hand tune will be compared against this baseline.

## Relation to prior wiki pages
Follows the 12-30 DAIR pick MARS (also Amazon: searches hardware, framework and precision, benchmarking under 0.3% of options). The post does not say the two share a system.
