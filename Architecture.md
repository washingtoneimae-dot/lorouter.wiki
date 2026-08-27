# Architecture

lorouter is a selection policy: it answers **which adapter does this query
need**, from query content, before the serving layer batches the adapters.

## The three components

### 1. Adapter profile (metadata, not a learned artifact)

For each adapter, a competence vector over the known domains. The profile
is produced by **calibration — a measurement, not training**:

- Stand-in setting: mean claim-strength of the adapter's specialist
  classifier per domain.
- Real-LoRA setting: inverse calibration loss per domain, measured on
  (question + that domain's answer behavior) pairs — the LM-text analog of
  the parent suite's inverse-MSE formula.

Because profiles are calibrated, they are first-class, versionable,
auditable metadata: *adapter selection becomes a data operation, not a
training operation*.

### 2. Query profiler

A shared profiler maps the query into the same domain space. Two feature
paths exist in the text arm:

- **Lexical**: TF-IDF + SVD (used by the real-LoRA experiments)
- **Semantic**: bge-small-en-v1.5 embeddings (98.2% routing, F28)

### 3. Router

Cosine top-k between the query profile and the adapter profiles. **Zero
learned router parameters.** Every decision reduces to a score.

## The load-bearing design constraint (F9)

The profile must measure the adapter's **answer behavior**, not its fit to
the question text.

The first real-LoRA implementation profiled against question-only NLL and
produced near-uniform profiles — routing collapsed to **73.2%** with the
code domain at **0%**. Switching to (question + domain answer) calibration
restored **96.4%**. This is not a tuning detail: profiles that measure
question text measure the *base model*, not the *adapter*.

## Guarantees inherited from the parent suite

- **Swap isolation (structural)**: replacing or adding an adapter changes
  routing on 0.00% of other-domain inputs (F4, F18). A profile insertion
  cannot change other adapters' scores.
- **Addition as swap**: when the moat (calibration foundation) covers a
  domain, adding an adapter is a calibration operation, not a router
  retraining operation (F24).
- **Traceability**: every decision reduces to a score — auditable per
  request, relevant for regulated deployments.
- **Calibration discipline is the binding constraint**: profiles are only
  as good as the calibration foundation behind them (parent suite §8).

## The moat as the adapter-profile factory

The moat corpus (brick 3 v3: 3,010 examples, six domains, 220 boundary
examples) is the calibration foundation adapters are minted from. The
defensibility argument stated as engineering: anyone can copy the router
(it is simple, MIT); nobody can copy a boundary-dense, domain-labelled
calibration foundation.

## Package layout

```
lorouter/
  router.py    Adapter (calibrated competence vectors), ProfileRouter
               (profiler + cosine top-k, zero learned parameters), swap op
  corpus.py    moat-corpus loader (split discipline preserved)
  __init__.py  package exports
```

See also [[Getting Started]] for running the router and experiments.
