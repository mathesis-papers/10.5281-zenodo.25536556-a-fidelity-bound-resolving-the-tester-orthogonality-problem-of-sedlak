# A fidelity bound resolving the tester orthogonality problem of Sedlák, Reitzner, Chiribella and Ziman

**Authors:** Haobo Ma, Wenlin Zhang

We answer the open problem in § V.C of Sedlák, Reitzner, Chiribella and Ziman (arXiv:1511.00976v2, p. 10) by proving that positive fidelity between the normalization states keeps the robustness of two finite one-step testers strictly below one half. We align square roots of the states and construct a joint tester whose marginals dominate scaled copies of the original effects. The bound is unchanged by proportional splitting of outcomes.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25536557](https://doi.org/10.5281/zenodo.25536557)
- Concept DOI: [https://doi.org/10.5281/zenodo.25536556](https://doi.org/10.5281/zenodo.25536556)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [sedlak-reitzner-chiribella-ziman-2016-maximal-tester-orthogonality](https://mathesis-omega-research.apps.chrono-ai.fun/papers/sedlak-reitzner-chiribella-ziman-2016-maximal-tester-orthogonality?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A fidelity bound resolving the tester orthogonality problem of Sedlák, Reitzner, Chiribella and Ziman. Mathesis, version 1. https://doi.org/10.5281/zenodo.25536557

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee3136ea14512eb56a1e169b81bde36d0604d782/D5/S3/Quantum/QuantumChannels/SedlakMaximalTesterOrthogonality.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
