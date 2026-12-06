# Proposal

## Why

Some model families have bounds that read their capacity straight off the fitted model: the support vectors of an SVM
form a sample compression scheme, a linear classifier's weight norm and margin give a margin bound, and a linear
model's or a tree's structure gives a VC dimension. These bounds are often much tighter than generic ones, but a user
must find the right fitted attributes and the right theorem. Functions that take the fitted scikit-learn estimator do
both.

## What Changes

- Add three functions to `sktheory.analysis`:
  - `compute_compression_bound(estimator, X, y, delta)`: the sample compression bound for a fitted `SVC` or `NuSVC`,
    with the support vectors as the compression set.
  - `compute_margin_bound(estimator, X, y, margin, delta)`: the margin bound for a fitted binary linear classifier or
    kernel `SVC`, from the weight norm and the data radius in feature space.
  - `compute_vc_dimension_bound(estimator)`: an upper bound on the VC dimension of the class a fitted linear model or
    decision tree belongs to, for use with `compute_vc_bound`.
- Raise `UnsupportedEstimatorError` from `sktheory.core` when an estimator is outside the supported families.

## Capabilities

### New Capabilities

- `model-family-bounds`: bounds and capacities read from the fitted attributes of SVMs, linear classifiers and trees.

### Modified Capabilities

None.

## Impact

- New modules in `src/sktheory/analysis`. No new dependencies.
- Depends on `add-estimator-diagnostics` for the subpackage and on `add-generalization-bounds` for the formulas.
