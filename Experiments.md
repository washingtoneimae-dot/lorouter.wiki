# Experiments

Every number in this wiki is produced by a runnable script in the
repository — **the scripts are the source of truth**. Rerun them before
quoting these numbers elsewhere.

Evidence tiers (parent-suite convention): **proven** (reproducible by
script), **bounded/conditional** (proven under stated conditions with known
limits), **designed** (specified, not tested), **open** (hypothesis).

## Stand-in benchmark (`experiments/benchmark.py`, 5 seeds)

56 test inputs/seed; random floor 19.3%.

| Strategy | Accuracy | Note |
|---|---|---|
| centroid (task-embedding routing) | 97.9% | LORAUTER-style; ahead by ~1 example/seed |
| **profile (lorouter)** | **96.4%** | zero learned router params; stable across all 5 seeds |
| learned router (query→adapter map) | 96.4% | the MoE-LoRA line, simplified |
| random | 19.3% | floor |

Profile routing **ties a learned router at 96.4% with zero learned router
parameters**, while keeping every decision traceable. Swap isolation
verified in the text setting: replacing the code adapter with a
deliberately weak specialist changed routing on **0 other-domain inputs**.

## Real-LoRA integration (`experiments/real_lora_integration.py`)

SmolLM2-135M-Instruct, rank-8 LoRA (alpha 16, dropout 0.05, 10 epochs),
QA pairs built from brick 2, profiled by answer-conditional calibration
loss:

- **Routing: 96.4% (54/56)** — identical to the stand-in, robust across
  profile metrics.
- **Adapter differentiation: 2/4 diagonal at 62 QA pairs/domain → 6/6 at
  ~300 QA pairs/domain (F42).** The differentiation bound was **data
  volume**, not base priors (revises F7/F8).
- Model-size and seed checks: 96.4% on SmolLM2-360M (F27) and across seeds
  42/7/2026 (F26).

## Unseen-task generalization (`experiments/unseen_task_generalization.py`)

Education fully held out (no education adapter; profiler never saw
education):

- **Stable, interpretable routing**: education queries → finance 10/14,
  code 2, law 2 — identical across the real-LoRA and stand-in arms.
- **Without an aligned adapter**: quality at the noise floor (oracle
  agreement 42.9%) — the failure mode is *missing coverage*, not broken
  routing.
- **With an aligned adapter (F13/F31)**: routing 14/14, routed adapter
  produces the best generation output (0.5932 vs 0.5887 semantic
  similarity, +0.45pp).

## Semantic embeddings arm (`experiments/semantic_embeddings.py`)

bge-small-en-v1.5 features: profile routing improves to **98.2%** and beats
embedding-centroid routing — a ranking flip vs lexical features (F28); the
F12 lexical artifact disappears (F29).

## Adapter-pool scaling (`experiments/adapter_pool_scaling.py`, F32–F36)

- **Zero profile noise**: accuracy flat at 96.74% from 8 to 1024 adapters.
- **Under profile noise**: U-shaped accuracy vs pool size.
- **Compounding law does NOT transfer**: Bonferroni-style independent-gate
  compounding does not apply to correlated adapter variants — 22.6%
  measured false capture vs 100% naive bound at 128 variants.
- **Swap isolation: 0.00% at N=128/512.**
- Raw table: `experiments/results/pool_scaling.csv`.

## Eight-adapter pool (`experiments/eight_adapter_space.py`)

Two adapters per domain on disjoint data: domain accuracy holds at 96.4%;
profile separation bounded by adapter diversity (F15–F17); swap isolation
0/56 flips (F18).

## Selection latency (`experiments/latency_spike.py`, F30)

Profiling 1.14 ms; cosine selection 17 µs → 380 µs from 4 → 10,000
adapters — sub-millisecond policy at 10k adapters.

## Generation quality (`experiments/generation_quality.py`, F31)

At the aligned-adapter level, the routed adapter produces the best
generation output (0.5932 vs 0.5887). Small margin — a stronger base model
is the remaining magnitude question.

## Complete evidence record

- `FINDINGS.md` — 42 numbered findings, each tied to its source script
- `experiments/lorouter_results.xlsx` — canonical tables + charts
  (15 sheets, 12 charts; rebuilt by `experiments/build_lora_workbook.py`)
- `REVIEW.md` — internal significance review vs the 2026 landscape

## Corpus

Brick 3 v3 (`corpus/moat_brick3.jsonl`): **3,010 examples, 6 domains
(finance, law, code, education, medicine, psychology), 220 boundary
examples**, Kenyan context, splits 1673/807/530. User-built 2026-08-06;
bricks 1–2 and the pre-v3 brick 3 live in git history. The 25%
calibration split resolved the p99 threshold degeneracy (F37–F41).
