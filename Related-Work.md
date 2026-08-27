# Related Work

## The serving layer (solved — out of scope)

Multi-LoRA serving systems batch and load adapters efficiently, but every
one requires the request to **name its adapter**:

- **Punica** (arXiv:2310.18547) — multi-tenant LoRA serving, SGMV kernel
- **S-LoRA** (arXiv:2311.03285) — thousands of adapters, unified paging
- **dLoRA** (Wu et al., OSDI 2024) — dynamic request/adapter orchestration
- **LoRAX** (Predibase) — dynamic just-in-time adapter loading
- **vLLM / SGLang** — batched multi-adapter inference in production stacks

lorouter is the **selection layer** these systems do not provide: deciding
which adapter a query needs, from query content.

## Adapter routing (the closest published work)

- **LORAUTER** (arXiv:2601.21795) — task-representation adapter routing;
  the closest published approach. It uses **learned task embeddings**
  derived from validation sets at 1500+-adapter scale. lorouter's profile
  routing is the zero-learned-parameter counterpart: calibration replaces
  learning, and every decision reduces to a score. The paper's settings
  (task-level embeddings, unseen tasks with aligned adapters) are the
  benchmark this project is building toward.
- **MoLE line** (Muqeeth et al. 2024; ICML 2025; HotMoE, AAAI 2026) —
  learned routers over LoRA experts: the coupling profile routing removes.

## How lorouter differs

| | learned routers / LORAUTER | lorouter |
|---|---|---|
| Router parameters | learned | **zero** — calibrated profiles |
| Adapter entry | training operation | **calibration operation** (swap) |
| Decision record | opaque / embedding | **score on a domain** — auditable |
| Swap collateral | not characterized | **0.00%, structural** (F4, F18) |

## Position

Serving is the economically viable multi-tenant pattern for fine-tuned
models (2026 practice); adapter *selection* is the unaddressed layer.
lorouter's thesis: raw embedding similarity is the obvious baseline, but
calibrated competence profiles against a boundary-dense calibration
foundation outperform it (98.2% vs 96.4% with semantic features) and
provide isolation properties that selection-by-retrieval does not
characterize.

*All related-work references above are cited with verified sources in
`README.md` and `LOROUTER.md`.*
