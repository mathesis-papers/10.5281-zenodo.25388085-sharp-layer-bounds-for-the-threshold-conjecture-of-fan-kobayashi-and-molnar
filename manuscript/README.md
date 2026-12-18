# Sharp layer bounds for the threshold conjecture of Fan, Kobayashi and Molnar

Build with `tectonic note.tex` (Tectonic 0.17.0), or run `pdflatex note.tex` twice. The bibliography is in `note.tex`. There are no figures or external data files.

For every real κ > 1 and ε > 0, the thresholds satisfy xₐ < (a x₁)^(1/a) for a > 1, with optimal asymptotic factor. For fixed κ the eventual lower bound xₐ > x₁^(1/a) holds uniformly for real a ≥ 2 above the explicit threshold in the note. The lower bound can fail at smaller x₁, as the exact example at κ = 3/2 shows.

The pinned Lean declarations cover the following statements.

- `lemma415_core`, `lemma415_F`, and `lemma415` cover the power inequality, the first-two-layer function comparison and the square-root bound for threshold-equation solutions. [Lean source](https://github.com/the-omega-institute/trureturing/blob/3dc0dad82555258d2335e6cf018a3272a48b76da/D5/S3/Arith/Robin/Analytic/LcmPowerLemmaFifteen.lean)
- `powerDifference_curvature` and `logPowerDifference_concavity` cover the curvature identity and strict log-concavity on the positive half-line, concavity up to zero, and the zero value. [Lean source](https://github.com/the-omega-institute/trureturing/blob/3dc0dad82555258d2335e6cf018a3272a48b76da/D5/S3/Arith/Robin/Analytic/LcmPowerLogConcavity.lean)
- `strictConcave_symmetric_sum` covers the comparison of two symmetric pairs under a strictly concave function. [Lean source](https://github.com/the-omega-institute/trureturing/blob/3dc0dad82555258d2335e6cf018a3272a48b76da/D5/S3/Analytic/Convexity/StrictConcaveSymmetricSum.lean)
- `layer_boundary_uniform` gives the eventual lower bound for all integer indices ℓ ≥ 2 and pairs satisfying the threshold equation. `layer_boundary_explicit` and `layer_boundary_xl` give its explicit bound and inverse implication. [Lean source](https://github.com/the-omega-institute/trureturing/blob/54600497c5a998de506a626581d30b0cd70681af/D5/S3/Arith/Robin/Analytic/LcmPowerLayerBoundary.lean)

The arbitrary real-index estimates and near-unit-parameter obstruction are established by the written proofs. The note cites Fan, Kobayashi and Molnar for inverse existence, uniqueness and asymptotics.

The source and note are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
