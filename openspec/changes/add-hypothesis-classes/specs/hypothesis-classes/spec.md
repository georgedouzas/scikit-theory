# Spec Delta

## Purpose

Provides the classical hypothesis classes of statistical learning theory as scikit-learn classifiers whose `fit` returns
an exact empirical risk minimiser under 0-1 loss.

## ADDED Requirements

### Requirement: Classes are importable from one subpackage
`ThresholdClassifier`, `IntervalClassifier`, `RectangleClassifier`, `HalfspaceClassifier` and
`FiniteHypothesisClassifier` SHALL be importable from `sktheory.hypotheses`, and each SHALL be an `ExactERMMixin`.

#### Scenario: Import and marker
- **WHEN** a user imports the five classes from `sktheory.hypotheses`
- **THEN** every import succeeds and each class is a subclass of `ExactERMMixin`

### Requirement: Binary labels of any type
Each class SHALL accept two distinct labels of any type, store them in `classes_` in sorted order, treat `classes_[1]`
as the positive label, and raise an error that names the labels found when `y` holds more than two.

#### Scenario: String labels
- **WHEN** a classifier is fitted with `y` drawn from `{"no", "yes"}`
- **THEN** `classes_` equals `["no", "yes"]` and `predict` returns only those labels

#### Scenario: Three labels
- **WHEN** a classifier is fitted with three distinct labels
- **THEN** a `ValueError` is raised that lists the three labels

### Requirement: Exact ERM
`fit` SHALL return a hypothesis whose training 0-1 error equals the minimum over the class. For `HalfspaceClassifier`
this SHALL hold for samples in general position.

#### Scenario: Matches brute force
- **WHEN** a classifier is fitted on a random sample of at most eight points and its training error is compared with the
  minimum error over an exhaustive enumeration of the class on that sample
- **THEN** the two errors are equal

#### Scenario: Realisable sample
- **WHEN** a classifier is fitted on a sample labelled by a member of its class
- **THEN** its training error is zero

### Requirement: One-dimensional classes reject other shapes
`ThresholdClassifier` and `IntervalClassifier` SHALL accept `X` with exactly one feature and raise a `ValueError` naming
the feature count otherwise.

#### Scenario: Two features given
- **WHEN** `ThresholdClassifier().fit(X, y)` is called with `X` of shape `(10, 2)`
- **THEN** a `ValueError` is raised that names two features

### Requirement: Learned parameters are exposed
After `fit`, `ThresholdClassifier` SHALL expose `threshold_`, `IntervalClassifier` SHALL expose `lower_` and `upper_`,
`RectangleClassifier` SHALL expose `lower_` and `upper_` per feature, `HalfspaceClassifier` SHALL expose `coef_` and
`intercept_`, and `FiniteHypothesisClassifier` SHALL expose `hypothesis_index_`.

#### Scenario: Threshold at a midpoint
- **WHEN** `ThresholdClassifier` is fitted on `X = [[0], [1], [2], [3]]` with labels `[0, 0, 1, 1]`
- **THEN** `threshold_` equals `1.5`

### Requirement: Deterministic tie-breaking
When several hypotheses attain the minimum training error, `fit` SHALL choose one by a documented rule, so the same
sample always gives the same fitted parameters.

#### Scenario: Refit gives the same parameters
- **WHEN** a classifier is fitted twice on the same sample with tied minimisers
- **THEN** both fits expose equal learned parameters

### Requirement: Finite class from callables
`FiniteHypothesisClassifier` SHALL take a non-empty sequence `hypotheses` of callables that map a feature matrix to an
array of 0/1 values, where `1` stands for `classes_[1]`, and SHALL choose the first hypothesis with minimum training
error.

#### Scenario: Pick the best hypothesis
- **WHEN** it is fitted with three hypotheses whose training errors are `0.4`, `0.1` and `0.1`
- **THEN** `hypothesis_index_` equals `1`
