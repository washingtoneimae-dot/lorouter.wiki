# Getting Started

## Prerequisites

- Python 3.10+
- `scikit-learn` and `numpy` (the benchmark is CPU-only)

## Clone

```
git clone https://github.com/washingtoneimae-dot/lorouter.git
cd lorouter
```

## Run the verified benchmark

```
python3 experiments/benchmark.py
```

~1 minute on CPU. Deterministic seeds; the numbers in [[Home]] and
[[Experiments]] are the canonical run:

- profile 96.4% = learned router 96.4% (zero learned router parameters)
- centroid 97.9%, random floor 19.3%
- swap isolation: 0 flips

## Reproduce the evidence record

Each experiment is a standalone script in `experiments/`:

| Script | Verifies |
|---|---|
| `benchmark.py` | stand-in benchmark, 5 seeds, swap isolation (F1–F4) |
| `real_lora_integration.py` | SmolLM2-135M LoRA routing 96.4% (F5–F9) |
| `real_lora_multiseed.py` | seed stability 42/7/2026 (F26) |
| `real_lora_360m.py` | model-size check, 360M (F27) |
| `unseen_task_generalization.py` | education held out (F10–F14) |
| `lora_exemplar_routing.py` | LORAUTER-style exemplar embeddings + aligned control |
| `eight_adapter_space.py` | 8-adapter pool (F15–F18) |
| `semantic_embeddings.py` | bge-small arm, 98.2% (F28–F29) |
| `latency_spike.py` | selection latency 4 → 10k adapters (F30) |
| `generation_quality.py` | aligned-adapter generation scoring (F31) |
| `adapter_pool_scaling.py` | pool scaling to 1024 (F32–F36) |
| `build_lora_workbook.py` | regenerates `lorouter_results.xlsx` |

Parent-suite scripts (swap isolation, calibration, data-moat proofs) live
in `scripts/` and are documented in `TECHNICAL.md`.

## Use the router package

```python
from lorouter import ProfileRouter

router = ProfileRouter(adapters=..., profiler=...)
adapter_ids = router.route(query_text, top_k=1)
```

- `lorouter/router.py` — `Adapter` (calibrated competence vectors),
  `ProfileRouter` (profiler + cosine top-k), swap operation
- `lorouter/corpus.py` — moat-corpus loader with split discipline

## Corpus

The calibration foundation is `corpus/moat_brick3.jsonl` (v3: 3,010
examples, 6 domains, 220 boundary examples). Bricks 1–2 and the pre-v3
brick 3 are in git history; `scripts/build_moat_corpus.py` is the seeded
generator.

## Documentation map

- `README.md` — status, results, limits, full file map
- `LOROUTER.md` — technical documentation of the capability
- `FINDINGS.md` — numbered evidence record
- `possibility.md` — vision, use cases, products, engineering practice
- `REVIEW.md` — significance review
- `TECHNICAL.md` — parent-suite technical document (inherited from v2)
