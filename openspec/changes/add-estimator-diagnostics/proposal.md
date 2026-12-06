# Proposal

## Why

A user with a fitted scikit-learn model wants to know how far its test error can be trusted and how much its capacity
lets it memorise. The tools for this, test-set bounds, empirical Rademacher complexity, the random-label test and
algorithmic stability, need only `clone`, `fit` and `predict`, yet each user rewrites them. One set of functions that
take any classifier puts them behind a single interface, from the toy classes to small neural networks.

## What Changes

- Add the `sktheory.analysis` subpackage with four functions that take any scikit-learn classifier:
  - `compute_test_set_bound(estimator, X_test, y_test, delta, method="clopper-pearson")`: a `RiskBound` on the true risk
    of a fitted classifier from its error on held-out data.
  - `estimate_rademacher_complexity(estimator, X, n_draws, random_state)`: an `Estimate` of the empirical Rademacher
    complexity by refitting on random sign labels.
  - `run_random_label_test(estimator, X, y, n_permutations, random_state)`: the training accuracy on the true labels and
    on permuted labels, the memorisation test of Zhang et al. (2017).
  - `estimate_stability(estimator, X, y, n_removals, random_state)`: the leave-one-out change in loss, an empirical
    measure of algorithmic stability.
- Verify that small PyTorch models wrapped by skorch work with these functions, without a runtime dependency on either.

## Capabilities

### New Capabilities

- `estimator-diagnostics`: generalisation and capacity diagnostics for any scikit-learn classifier, given data.

### Modified Capabilities

None.

## Impact

- New subpackage `src/sktheory/analysis`, which imports `sktheory.core` and `sktheory.bounds`.
- A new dependency group `torch` with `torch` and `skorch` for one test module and its CI job. The default install
  and the default `dev` group stay free of PyTorch.
- Depends on `add-hypothesis-classes` and `add-generalization-bounds`.
