# Design

## Context

`sktheory.bounds` computes the test-set formulas, `sktheory.core` provides `RiskBound`, `Estimate` and
`ExactERMMixin`, and `sktheory.hypotheses` provides exact classes to test against. The
`estimator-diagnostics` spec fixes the behaviour. This design records the estimators' internals and the PyTorch test
setup.

## Goals / Non-Goals

**Goals:**

- Functions that need only `clone`, `fit` and `predict`, so any scikit-learn classifier works.
- Results that say whether they are bounds or estimates, through their types and docstrings.

**Non-Goals:**

- Regression and real-valued losses. Release 1 covers binary and multiclass 0-1 loss only, and Rademacher complexity
  binary only.
- Parallel refits. A later change can add `n_jobs` once the serial behaviour is pinned down by tests.
- Fine-tuning or loading PyTorch models. That is Release 2.

## Decisions

### Test-set bound

`compute_test_set_bound` checks the estimator is fitted with `sklearn.utils.validation.check_is_fitted`, counts errors
with `predict`, and calls `compute_clopper_pearson_bound` or `compute_hoeffding_bound`. The `method` parameter is a
`StrOptions` constraint over `"clopper-pearson"` and `"hoeffding"`.

### Rademacher estimate

Sign vectors come from `rng.choice([-1, 1], size=(n_draws, n_samples))` with `rng = check_random_state(random_state)`,
and the docstring states this order so the result can be reproduced. Each draw fits a clone on `(X, sigma)`. Predictions
already lie in `{-1, +1}`, since the labels are the signs. The standard error is the sample standard deviation over
draws divided by `sqrt(n_draws)`. Minimising 0-1 error on `sigma` maximises the correlation, so for an exact-ERM
estimator each draw is exact and only the Monte Carlo error remains.

A single-sign draw scores `1`, the value a constant hypothesis attains. This assumes the class holds both constants,
which is true of every class in `sktheory.hypotheses` and of common scikit-learn classifiers. The docstring states it.

### Random-label test and stability

Both return frozen dataclasses defined in `sktheory.analysis`: `RandomLabelResult` and `StabilityResult`. They are not
`Estimate`s, because they report several quantities rather than one mean with an error.

Stability uses removal rather than replacement, so it needs no extra data. Indices are sampled without replacement and
capped at `n_samples`. Disagreement is measured on the full `X`, which gives the hypothesis stability of Bousquet and
Elisseeff (2002) under 0-1 loss.

### PyTorch through skorch

A new dependency group `torch` holds `torch` and `skorch`. `tests/analysis/test_skorch.py` uses
`pytest.importorskip("skorch")`, so the default test run skips it. A CI job on one operating system and one Python
version syncs the group and runs it. The documentation build does not sync the group, so the user guide names skorch as
supported and points to the test rather than carrying a PyTorch example.

Alternative considered: an optional extra `torch` in `[project.optional-dependencies]`. Rejected, because `sktheory`
imports neither package, so users have nothing to install through the extra.

## Risks / Trade-offs

- [Refitting `n_draws` times is slow for large models] → the docstring states the cost as `n_draws` fits, and the
  examples use small data.
- [PyTorch wheels lag new Python versions] → the `torch` CI job pins one supported Python version.
- [`deptry` flags `torch` and `skorch` as unused] → they are imported only in tests and docs, which the dependency
  group covers. Configure `deptry` to know the group if it reports them.
