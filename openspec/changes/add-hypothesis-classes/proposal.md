# Proposal

## Why

The textbook hypothesis classes are the objects every learning-theory result is stated on, but no library offers them
as estimators with exact empirical risk minimisation. Without them, shattering, VC dimension and the bounds have nothing
concrete to run on, and a user cannot check a theorem on a small sample.

## What Changes

- Add the `sktheory.hypotheses` subpackage with five binary classifiers whose `fit` is exact ERM under 0-1 loss:
  - `ThresholdClassifier`: `h(x) = positive if x >= threshold` on one feature.
  - `IntervalClassifier`: `h(x) = positive if lower <= x <= upper` on one feature.
  - `RectangleClassifier`: axis-aligned boxes in `d` features.
  - `HalfspaceClassifier`: `h(x) = positive if w·x + b >= 0` in `d` features.
  - `FiniteHypothesisClassifier`: a user-given finite list of hypotheses.
- Add `find_consistent`, the consistency oracle: it returns a fitted estimator with zero training error, or raises
  `NoConsistentHypothesisError`. For an exact-ERM estimator the error means no consistent hypothesis exists. For any
  other scikit-learn classifier it means the estimator did not find one.

## Capabilities

### New Capabilities

- `hypothesis-classes`: the five classical classes, their parameters, learned state and exact ERM behaviour.
- `consistency-oracle`: deciding whether a labelled sample is realisable by an estimator's hypothesis class.

### Modified Capabilities

None.

## Impact

- New subpackage `src/sktheory/hypotheses`, depending only on `sktheory.core`.
- The estimator-checks registry gains five estimators.
- Depends on `add-core-foundations`. `add-shattering-and-vc-dimension` and `add-online-learners` build on it.
