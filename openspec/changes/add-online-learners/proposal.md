# Proposal

## Why

Online learning states its guarantees as mistake bounds and regret against the best expert in hindsight. scikit-learn
has `partial_fit` but tracks neither quantity, so a user cannot watch a mistake bound hold or a regret curve flatten
without writing the bookkeeping by hand.

## What Changes

- Add the `sktheory.online` subpackage with four binary classifiers that support `fit` and `partial_fit` and record
  their losses as they learn:
  - `HalvingClassifier`: predicts with the majority of the hypotheses still consistent with the stream.
  - `WeightedMajorityClassifier`: the deterministic Weighted Majority algorithm with penalty factor `beta`.
  - `HedgeClassifier`: exponential weights with `learning_rate`, which predicts by sampling a hypothesis.
  - `OnlinePerceptron`: the perceptron with a mistake count, named apart from scikit-learn's `Perceptron`.
- Add `trace_regret(estimator, X, y, comparators)`, which runs any classifier with `partial_fit` over a stream in
  predict-then-update order, and returns the cumulative loss of the learner and of each comparator at every step.
- `HalvingClassifier` raises `EmptyVersionSpaceError` from `sktheory.core` when no hypothesis labels the stream
  correctly.

## Capabilities

### New Capabilities

- `online-learners`: the four online classifiers, their update rules and the losses they record.
- `regret-tracking`: step-by-step regret of any `partial_fit` classifier against a set of fixed comparators.

### Modified Capabilities

None.

## Impact

- New subpackage `src/sktheory/online`, depending on `sktheory.core`.
- The estimator-checks registry gains four estimators.
- Depends on `add-core-foundations`. It does not need `add-hypothesis-classes`, though the examples use both.
