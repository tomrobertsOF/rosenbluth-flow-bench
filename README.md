# rosenbluth-flow-bench

Benchmarking learned proposal distributions against Rosenbluth-family Monte Carlo growth samplers, on lattice tree models where the exact answer is known.

## Why this exists

Growth samplers such as Rosenbluth sampling and PERM build a configuration one step at a time, weighting each sample to correct for the growth process. For branched polymers they have a quiet failure mode: samples look healthy while the distribution drifts towards degenerate, extreme configurations. My doctoral work diagnosed that mechanism, exposed it exactly on a simplified binary-tree model, and designed a correction ([Roberts & Prellberg, *J. Phys. A* **57**, 185002 (2024)](https://doi.org/10.1088/1751-8121/ad38ec)).

The natural next question is what happens when the growth proposal itself is learned. A small neural network that proposes growth steps can extend the reachable regime, but it can also inherit bias from its training data and hide it more thoroughly than any hand-designed sampler, because the model is trained on its own blind spots. This repository builds the instrument for measuring that, at a scale where exact enumeration provides ground truth and nothing has to be taken on trust.

## Status

Initial prototyping in progress.

## Plan

Four samplers on the same toy models (rooted binary trees on the square lattice, sized so the configuration space can be enumerated exactly on a CPU):

| Method | Source |
|---|---|
| Exact enumeration | this repository |
| Plain Rosenbluth growth (with attrition) | this repository |
| Pruning/enrichment | [Rosenbluth.jl](https://github.com/tomrobertsOF/Rosenbluth.jl) |
| Learned proposal: a small autoregressive PyTorch policy over growth steps | this repository |

The learned proposal gets trained two ways, and the difference between the two is the point of the whole exercise:

1. **On exact data** (enumerated or uniform-sampled). Expected outcome: near-unbiased sampling, and a regime where it beats plain Rosenbluth — deep growth, where plain growth dies of attrition and the learned proposal keeps generating.
2. **On Rosenbluth-generated data**, which is size-biased for this model class. Expected outcome: the learned sampler inherits the bias. Mean size with error bars, autocorrelation and weight histograms all look healthy; the tail mass is measurably wrong against the enumerated reference. That silent failure, and the diagnostic that catches it, is what this repo exists to show.

Metrics recorded per method, per system size, per seed, into one machine-readable `results.csv`:

- effective sample size, per sample and per second (training amortised)
- relative error on mean tree size ⟨N⟩, with bootstrap confidence intervals
- tail-mass error P(N ≥ n₀)
- KS or TV distance against the enumerated distribution, where enumeration is available

The headline output is a single figure with two panels: a regime where the learned proposal wins, and a regime where it silently under-samples while passing every headline check. Both panels are honest results; the second one is the more useful.


## References

- T. Roberts and T. Prellberg, *Improving convergence of generalised Rosenbluth sampling for branched polymer models by uniform sampling*, [J. Phys. A: Math. Theor. **57**(18), 185002 (2024)](https://doi.org/10.1088/1751-8121/ad38ec)
- T. Roberts, *Stochastic Growth Sampling of Branched Polymer Models*, PhD thesis, Queen Mary University of London, 2025 ([dataset](https://doi.org/10.17636/10196117))
- [Rosenbluth.jl](https://github.com/tomrobertsOF/Rosenbluth.jl) — Julia package for Rosenbluth-family growth samplers

## Licence

MIT — see [LICENSE](LICENSE).
