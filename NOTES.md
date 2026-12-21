# NOTES — derivations and cross-checks

Working log for anything that has to be right before the numbers mean anything.
Each entry gets checked against the thesis / paper / Rosenbluth.jl source directly,
not from memory; log the outcome and the source when resolved.

## Open items

- [ ] **Binary-tree growth rules.** Exact legal-continuation definition for the toy model
      used in the paper (growth sites, atmosphere counting, termination). Source: thesis
      chapter on the binary-tree model + `Rosenbluth.jl` model definitions.
- [ ] **Rosenbluth weight recursion.** Confirm W = ∏ a(s_t) for uniform-among-continuations
      growth on this model, and how attrition (growth terminating at a(s) = 0 before the
      target size) enters the estimator. Hand-compute a tiny case in `tests/`.
- [ ] **Learned-proposal importance correction.** For sampling with π_θ(a|s) instead of the
      uniform kernel, the weight should be the Rosenbluth weight times the inverse
      per-step probability ratio ∏ (1/a(s_t)) / π_θ(a_t|s_t). Re-derive; do not trust this
      line as written. Record the final formula here once checked.
- [ ] **PERM settings.** Pruning/enrichment thresholds used for the baseline runs
      (take Rosenbluth.jl defaults unless there is a reason not to; note them either way).
- [ ] **Target distribution.** Pin down what "the answer" is for each system size:
      uniform over trees in a size class, flat over the enumerated space, or the
      Rosenbluth-attributed measure. Keep this explicit in `results.csv` rows.

## Cross-checks (two independent nets before any ML runs)

- [ ] Python enumerator vs Rosenbluth.jl on ≥ 2 sizes where both reach the full space:
      P(N) agrees within sampling error.
- [ ] Python growth sampler vs hand-computed weights on tiny trees (≤ ~8 nodes):
      exact match.

## Resolved

*(nothing yet)*
