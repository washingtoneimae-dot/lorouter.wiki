# lorouter

Profile-based LoRA adapter selection for multi-adapter LLM serving.

## The problem

Multi-LoRA serving systems (Punica, S-LoRA, dLoRA, LoRAX, vLLM) batch and
load LoRA adapters efficiently — but every one of them requires the request
to *name* its adapter. None decides which adapter a query actually needs.

**lorouter is that missing selection layer**: it decides which adapter a
query needs, from the query itself, with **zero learned router parameters**
and fully traceable decisions.

## How it works (in one paragraph)

Each adapter carries a **calibrated profile vector** — its measured
competence per domain, minted by calibration (a measurement, not a learned
representation). A shared **profiler** maps each query into the same domain
space. The router selects the top-k adapters by **cosine similarity**.
Every decision reduces to a score: "adapter X won because it scored Y on
domain Z."

## Key verified results

| Result | Value | Evidence |
|---|---|---|
| Profile routing vs learned router (5 seeds) | 96.4% = 96.4% — ties with zero learned parameters | F1–F3 |
| Swap isolation (text setting) | 0 flips on other-domain inputs (0.00%, structural) | F4, F18 |
| Real-LoRA routing (SmolLM2-135M, r8, 10 ep) | 96.4% (54/56) | F5, F6, F9 |
| Model-size & seed stability (360M; seeds 42/7/2026) | 96.4% across both | F26, F27 |
| Semantic embeddings arm (bge-small-en-v1.5) | 98.2% — beats centroid routing | F28, F29 |
| Six-domain scale-up (v3 corpus, ~300 QA pairs/domain) | 95.7%, 6/6 diagonal dominance | F42 |
| Adapter-pool scaling to 1024 | flat 96.74% at zero profile noise | F32–F36 |
| Selection latency at 10k adapters | sub-millisecond (cosine 380 µs) | F30 |

The complete evidence record lives in `FINDINGS.md` (42 numbered findings),
with canonical tables and charts in `experiments/lorouter_results.xlsx`.

## Status

Research prototype. Three layers of verification — stand-in benchmark,
real-LoRA integration, and unseen-task generalization — all honest about
scope. See [[Experiments]] for the full record and [[Roadmap]] for what is
proven versus open.

## Wiki contents

- [[Architecture]] — the mechanism: profiles, profiler, cosine top-k, isolation properties
- [[Experiments]] — evidence tiers and every measured result
- [[Getting Started]] — clone, run the benchmark, reproduce the numbers
- [[Roadmap]] — status, honest limits, future work
- [[Related Work]] — the serving and routing landscape

*Source of truth: the repository itself — scripts are runnable, numbers are reproducible.*
