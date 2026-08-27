# FAQ

## What is lorouter?

A selection layer for multi-LoRA serving: it decides **which adapter a
query needs** from the query itself. Serving systems (Punica, S-LoRA,
dLoRA, LoRAX, vLLM) batch and load adapters, but all of them require the
request to name its adapter — lorouter is the missing decision layer.

## Does the router need training?

**No.** The router has zero learned parameters. Adapter profiles are
produced by *calibration* (measurement against a domain-labelled corpus),
and selection is cosine similarity between the query profile and adapter
profiles. Adding an adapter is a calibration operation, not a training
operation.

## How is an adapter profile made?

For each adapter, its competence per domain is measured on
(question + domain answer) pairs — inverse calibration loss per domain.
The load-bearing rule (F9): the profile must measure the adapter's
**answer behavior**, not its fit to the question text. Question-only
calibration collapses routing to 73.2%; answer-conditional calibration
restores 96.4%.

## Why do the numbers say both 96.4% and 95.7%?

Different runs, different setups:

- **96.4%** — the canonical stand-in benchmark (5 seeds, brick 2) and the
  real-LoRA integration on SmolLM2-135M/360M, QA pairs from brick 2.
- **95.7%** — the six-domain real-LoRA scale-up on the v3 corpus (F42),
  with full 6/6 diagonal dominance at ~300 QA pairs/domain.
- **98.2%** — the semantic embeddings arm (bge-small-en-v1.5), which beats
  embedding-centroid routing.

Each number is tied to its script; see [[Experiments]].

## What models were tested?

SmolLM2-135M-Instruct and SmolLM2-360M-Instruct, rank-8 LoRA (alpha 16,
dropout 0.05, 10 epochs) on synthetic QA pairs. This is a mechanism test,
**not an adapter-quality claim** — generation-quality margins at this
scale are small (F31).

## What is "the moat"?

The calibration foundation: a boundary-dense, domain-labelled corpus
(currently brick 3 v3 — 3,010 examples, 6 domains, 220 boundary examples).
It is what makes adapter profiles cheap, auditable, and swap-safe. The
defensibility argument: anyone can copy the router (it is simple, MIT);
nobody can copy a boundary-dense calibration foundation.

## What is swap isolation?

Replacing or adding an adapter changes routing on **0.00%** of
other-domain inputs (F4, F18) — structural, not tuned. A profile
insertion cannot change other adapters' scores.

## How do I add a new adapter or domain?

Calibrate the new adapter against the moat, version its profile, and add
it to the pool — it enters the router as a swap, with no router
retraining. If the domain isn't covered by the calibration foundation,
extend the foundation first (coverage is the real constraint, F13).

## How do I reproduce the results?

```
git clone https://github.com/washingtoneimae-dot/lorouter.git
cd lorouter
python3 experiments/benchmark.py   # ~1 min, CPU-only
```

Each experiment has its own script; see [[Getting Started]].

## How is this different from LORAUTER?

LORAUTER (arXiv:2601.21795) learns task embeddings from validation sets
at 1500+-adapter scale. lorouter uses **calibrated profiles with zero
learned parameters**, so every decision reduces to an auditable score and
swaps have zero collateral. LORAUTER's settings are the benchmark this
project builds toward. See [[Related Work]].

## Is it production-ready?

No — research prototype. Honest limits: small models, synthetic QA
corpus, no serving-stack integration yet, lexical profiler in the
real-LoRA runs, unseen-task quality verified at the aligned-adapter level.
See [[Roadmap]].

## License

MIT.
