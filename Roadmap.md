# Roadmap

Status as of 2026-08-06 (from `possibility.md` §7 and `FINDINGS.md`).
Evidence tiers: **proven** / **bounded** / **designed** / **open**.

## Completed

- ~~Semantic embeddings for the text arm~~ — DONE (F28/F29): profile
  routing 98.2%, beats centroid; the F12 lexical artifact gone.
- ~~Unseen task WITH aligned adapters~~ — DONE at the aligned level
  (F13/F31: routing 14/14, best generation output); the 1000+-adapter
  REAL pool remains open (stand-in scaling: F32–F36).
- ~~Latency measurement~~ — DONE (F30: sub-millisecond policy at 10k
  adapters); the vLLM/LoRAX integration hook itself remains open.
- ~~Generation-quality evaluation~~ — DONE at 135M (F31); a stronger base
  model is the remaining magnitude question.
- ~~Six-domain scale-up~~ — DONE (F42): 95.7% routing, 6/6 diagonal at
  ~300 QA pairs/domain; the differentiation bound was data volume.

## Open

1. **Serving-stack integration** (designed): a policy hook for
   vLLM/LoRAX that turns a request into a top-k adapter selection before
   the serving layer batches it. The selection mechanism is proven; the
   hook, latency budget, and concurrency behavior are not built.
2. **Semantic-profiler real-LoRA run** (open): real-LoRA experiments use
   the lexical profiler; the semantic path (98.2%) has not been combined
   with real LoRA adapters.
3. **Human-reviewed corpus brick; Swahili/sheng coverage** (open): the
   corpus is synthetic-template English with no human review pass.
4. **1000+-adapter real pool** (open): scaling was tested with stand-in
   variants grounded in real profile shapes (F32–F36), not a real pool of
   that size.

## Honest limits (consolidated)

- Real-LoRA experiments use small models (135M/360M), synthetic QA pairs,
  10 epochs, rank 8 — a **mechanism test, not an adapter-quality claim**.
  Generation-quality margin is small at this scale (F31).
- No inference integration (vLLM/LoRAX) exists; the policy's standalone
  latency is measured (F30) but not inside a serving stack.
- ~135 clean calibration examples per domain (v3 brick 3: 807 calibration
  examples across 6 domains); p99/p95 threshold sensitivity is documented
  in the parent suite's calibration trial.
- Unseen-task quality is verified at the **aligned-adapter** level
  (F13/F31); without an aligned adapter the case sits at the noise floor.
- Adapter diversity bounds profile separation: near-duplicate adapters
  yield near-identical profiles and routing becomes profiler-dominated
  (F16/F17).

## Engineering practice (from `possibility.md` §5)

- **Profile minting discipline**: profiles must measure answer behavior,
  not question text (F9). Calibration needs held-out splits never reused
  as training data, and boundary-dense calibration sets.
- **Adapter lifecycle**: calibrate → version → route → audit.
- **Percentile practice**: p99 over-tightens at small calibration n; p95
  preserves recall while boundary-inclusive thresholds still kill
  false-capture (F20/F21). Choose and document the percentile per
  deployment; monitor drift.
- **Pool design**: diversify adapters (data, answers, ranks) or accept
  profiler-dominated routing knowingly.
- **Monitoring**: flip rate after swaps (F4/F18), margin distribution,
  per-adapter claim drift, calibration health (F23).
