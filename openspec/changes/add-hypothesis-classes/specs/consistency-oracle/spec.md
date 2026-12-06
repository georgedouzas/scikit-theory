# Spec Delta

## Purpose

Decides whether a labelled sample can be fitted with zero training error by an estimator's hypothesis class, exactly
for exact-ERM estimators and on a best-effort basis for any other scikit-learn classifier.

## ADDED Requirements

### Requirement: Return a consistent fitted estimator
`sktheory.hypotheses.find_consistent(estimator, X, y)` SHALL fit a clone of `estimator` on `(X, y)` and return it when
its training error is zero. The estimator passed in SHALL NOT be modified.

#### Scenario: Realisable sample
- **WHEN** `find_consistent(IntervalClassifier(), X, y)` is called with `y` positive exactly on an interval of `X`
- **THEN** it returns a fitted `IntervalClassifier` whose predictions on `X` equal `y`

#### Scenario: Input estimator untouched
- **WHEN** `find_consistent` is called with an unfitted estimator
- **THEN** that estimator is still unfitted afterwards

### Requirement: Report a non-realisable sample
When the fitted clone has a non-zero training error, `find_consistent` SHALL raise `NoConsistentHypothesisError`. The
message SHALL say that no consistent hypothesis exists when the estimator is an `ExactERMMixin`, and that the estimator
did not find one otherwise.

#### Scenario: Exact class
- **WHEN** `find_consistent(ThresholdClassifier(), X, y)` is called with labels `[1, 0]` on `X = [[0], [1]]`
- **THEN** `NoConsistentHypothesisError` is raised and its message says no consistent hypothesis exists

#### Scenario: Best-effort estimator
- **WHEN** `find_consistent` is called with a scikit-learn `LogisticRegression` on a sample it fails to fit exactly
- **THEN** `NoConsistentHypothesisError` is raised and its message says the estimator did not find one

### Requirement: Single-label samples
When `y` holds one label only, `find_consistent` SHALL return a fitted estimator that predicts that label, without
calling the estimator's `fit` when the estimator cannot fit a single class.

#### Scenario: All positive
- **WHEN** `find_consistent(HalfspaceClassifier(), X, y)` is called with every label equal to `1`
- **THEN** the returned estimator predicts `1` on every row of `X`
