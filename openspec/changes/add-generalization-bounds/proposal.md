# Proposal

## Why

Generalisation bounds are usually met as formulas on a page, with constants that differ between textbooks. A user who
wants to compare a bound with an observed test error has to re-derive the formula, choose a version, and code it by
hand. One set of functions, each tied to one stated theorem, makes the bounds computable and comparable.

## What Changes

- Add the `sktheory.bounds` subpackage with pure functions that return a number and fit no model:
  - `compute_finite_class_bound`: realisable and agnostic bounds for a finite class.
  - `compute_vc_bound`: the agnostic bound in terms of the VC dimension.
  - `compute_rademacher_bound`: the bound in terms of the Rademacher complexity, in its expected and empirical forms.
  - `select_structural_risk`: structural risk minimisation over a nested sequence of classes, returning the chosen index
    and the penalised bounds.
  - `compute_hoeffding_bound` and `compute_clopper_pearson_bound`: upper bounds on the true risk from a held-out test
    error.
- Every function documents the theorem it implements, including the source and the form of its constants.

## Capabilities

### New Capabilities

- `bound-formulas`: closed-form generalisation and test-set bounds as functions of sample size, capacity, empirical
  risk and confidence.

### Modified Capabilities

None.

## Impact

- New subpackage `src/sktheory/bounds`, depending only on `sktheory.core`, `numpy` and `scipy`.
- `add-estimator-diagnostics` and `add-model-family-bounds` call these functions on fitted estimators.
- Depends on `add-core-foundations` only, so it can be built in parallel with `add-hypothesis-classes`.
