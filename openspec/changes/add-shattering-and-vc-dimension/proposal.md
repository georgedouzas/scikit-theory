# Proposal

## Why

Shattering, the growth function and the VC dimension are the central capacity notions of learning theory, and the
easiest way to understand them is to compute them on small point sets. The same brute-force procedure, applied to a
fitted scikit-learn estimator, gives an empirical capacity check for models whose VC dimension has no closed form.

## What Changes

- Add the `sktheory.capacity` subpackage with three functions that take any classifier and use the consistency oracle:
  - `count_labelings(estimator, X)`: the number of labellings of `X` the estimator realises, the growth function
    evaluated on one sample.
  - `is_shattered(estimator, X)`: whether every labelling of `X` is realised.
  - `find_vc_dimension(estimator, X_pool, max_dimension=None)`: the size of the largest subset of `X_pool` that is
    shattered.
- Each result is exact for an `ExactERMMixin` estimator. For any other estimator, a realised labelling is certain and a
  missed labelling is inconclusive, so the answers are lower bounds. The docstrings state this.

## Capabilities

### New Capabilities

- `shattering`: counting realised labellings, testing shattering and finding the VC dimension restricted to a pool.

### Modified Capabilities

None.

## Impact

- New subpackage `src/sktheory/capacity`, which imports `sktheory.core` and `sktheory.hypotheses`.
- Depends on `add-hypothesis-classes`. The known VC dimensions of those classes become integration tests.
