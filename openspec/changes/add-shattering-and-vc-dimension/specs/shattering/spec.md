# Spec Delta

## Purpose

Computes shattering, the number of realised labellings and the VC dimension of a classifier by brute force on small
point sets, exactly for exact-ERM estimators and as a lower bound for any other classifier.

## ADDED Requirements

### Requirement: Count realised labellings
`sktheory.capacity.count_labelings(estimator, X)` SHALL return the number of binary labellings of the rows of `X` for
which the consistency oracle returns a fitted estimator. The input estimator SHALL NOT be modified.

#### Scenario: Thresholds on three points
- **WHEN** `count_labelings(ThresholdClassifier(), X)` is called with three distinct points on the line
- **THEN** it returns `4`

#### Scenario: Intervals on three points
- **WHEN** `count_labelings(IntervalClassifier(), X)` is called with three distinct points on the line
- **THEN** it returns `7`

### Requirement: Test shattering
`sktheory.capacity.is_shattered(estimator, X)` SHALL return true when every one of the `2^n` labellings of the `n` rows
of `X` is realised, and SHALL stop at the first labelling that is not.

#### Scenario: Two points and intervals
- **WHEN** `is_shattered(IntervalClassifier(), [[0], [1]])` is called
- **THEN** it returns true

#### Scenario: Three points and intervals
- **WHEN** `is_shattered(IntervalClassifier(), [[0], [1], [2]])` is called
- **THEN** it returns false

#### Scenario: Empty sample
- **WHEN** `is_shattered` is called with `X` of zero rows
- **THEN** it returns true

### Requirement: Find the VC dimension within a pool
`sktheory.capacity.find_vc_dimension(estimator, X_pool, max_dimension=None)` SHALL return the largest `k` such that some
`k`-row subset of `X_pool` is shattered, stopping at `max_dimension` when it is given.

#### Scenario: Known dimensions
- **WHEN** it is called with `ThresholdClassifier` and `IntervalClassifier` on ten distinct points on the line, and
  with `RectangleClassifier` and `HalfspaceClassifier` on ten points in the plane in general position that include
  four points in a diamond
- **THEN** it returns `1`, `2`, `4` and `3` in turn

#### Scenario: Capped search
- **WHEN** it is called with `max_dimension=2` on an estimator that shatters some three-row subset of the pool
- **THEN** it returns `2`

### Requirement: Exactness is stated
For an estimator that is not an `ExactERMMixin`, the results of `count_labelings`, `is_shattered` and
`find_vc_dimension` SHALL be lower bounds on the true values for the estimator's hypothesis class, and the docstrings
SHALL say so.

#### Scenario: Best-effort estimator undercounts
- **WHEN** `count_labelings` is called on three non-collinear points in the plane with `HalfspaceClassifier` and with a
  scikit-learn `LogisticRegression(C=1e-6)`
- **THEN** the first call returns `8` and the second returns fewer than `8`
