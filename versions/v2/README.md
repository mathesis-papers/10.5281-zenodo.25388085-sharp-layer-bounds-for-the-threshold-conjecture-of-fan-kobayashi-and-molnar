# Sharp layer bounds for the threshold conjecture of Fan, Kobayashi and Molnar

**Authors:** Haobo Ma, Wenlin Zhang

We prove the conjecture in Remark 4.16 (p. 29 of arXiv:2511.02106v1) of Fan, Kobayashi and Molnar by strict logarithmic concavity of (1+t)^κ−t^κ: their thresholds satisfy x₂<√(2x₁) for every real κ>1 and ε>0. More generally, xₐ<(a x₁)^(1/a) for every real a>1, with asymptotically optimal constant. The same normalization proves the eventual lower bound xₐ>x₁^(1/a) uniformly in real a≥2 for fixed κ>1, answering Remark 5.5. An example at κ=3/2 shows why the qualification eventual matters.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25388086](https://doi.org/10.5281/zenodo.25388086)
- Concept DOI: [https://doi.org/10.5281/zenodo.25388085](https://doi.org/10.5281/zenodo.25388085)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [fan-kobayashi-molnar-2026-remark-4-16](https://mathesis-omega-research.apps.chrono-ai.fun/papers/fan-kobayashi-molnar-2026-remark-4-16?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Sharp layer bounds for the threshold conjecture of Fan, Kobayashi and Molnar. Mathesis, version 2. https://doi.org/10.5281/zenodo.25388086

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3dc0dad82555258d2335e6cf018a3272a48b76da/D5/S3/Arith/Robin/Analytic/LcmPowerLemmaFifteen.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3dc0dad82555258d2335e6cf018a3272a48b76da/D5/S3/Arith/Robin/Analytic/LcmPowerLemmaFifteen.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3dc0dad82555258d2335e6cf018a3272a48b76da/D5/S3/Arith/Robin/Analytic/LcmPowerLemmaFifteen.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
