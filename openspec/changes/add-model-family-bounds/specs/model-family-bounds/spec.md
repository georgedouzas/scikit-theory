# Spec Delta

## Purpose

Computes generalisation bounds and capacities from the fitted attributes of support vector machines, linear classifiers
and decision trees, so a user gets a family-specific bound from a fitted scikit-learn model.

## ADDED Requirements

### Requirement: Functions are importable from the analysis subpackage
`compute_compression_bound`, `compute_margin_bound` and `compute_vc_dimension_bound` SHALL be importable from
`sktheory.analysis`.

#### Scenario: Import the functions
- **WHEN** a user imports the three functions from `sktheory.analysis`
- **THEN** every import succeeds

### Requirement: Unsupported families are rejected
Each function SHALL raise `UnsupportedEstimatorError` naming the estimator's class and the supported families when it
is given an estimator outside them, and scikit-learn's `NotFittedError` when the estimator is not fitted.

#### Scenario: Compression bound for a tree
- **WHEN** `compute_compression_bound` is called with a fitted `DecisionTreeClassifier`
- **THEN** `UnsupportedEstimatorError` is raised and its message names `DecisionTreeClassifier`, `SVC` and `NuSVC`

### Requirement: Sample compression bound for SVMs
`compute_compression_bound(estimator, X, y, delta)` SHALL take a fitted `SVC` or `NuSVC` and its training data, use
the `k` support vectors as the compression set, and return a `RiskBound` whose `empirical_risk` is the 0-1 error on the
`m - k` other training rows and whose `upper_bound` is `L + sqrt(L * 4k ln(m / delta) / m) + 8k ln(m / delta) / m`.

#### Scenario: Few support vectors give a useful bound
- **WHEN** it is called with a linear `SVC` fitted on `5000` rows of two well-separated clusters and `delta=0.05`
- **THEN** `upper_bound` is below `0.2`

#### Scenario: Training data mismatch
- **WHEN** it is called with `X` whose row count is smaller than the estimator's largest support index
- **THEN** a `ValueError` is raised that says `X` is not the training data

### Requirement: Margin bound for linear and kernel classifiers
`compute_margin_bound(estimator, X, y, margin, delta)` SHALL take a fitted binary classifier with a linear `coef_` or
a fitted binary `SVC`, and return a `RiskBound` whose `empirical_risk` is the fraction of rows with
`y_signed * decision_function(X) < margin` and whose `upper_bound` is that fraction plus
`2 sqrt(r^2 Lambda^2 / (margin^2 m)) + sqrt(ln(1 / delta) / (2m))`.

#### Scenario: Linear model
- **WHEN** it is called with a fitted `LogisticRegression` on two features
- **THEN** `Lambda` is the norm of `coef_` and `r` is the largest row norm of `X`, as the docstring states

#### Scenario: Kernel SVM
- **WHEN** it is called with an `SVC(kernel="rbf")`
- **THEN** `Lambda^2` is `dual_coef_ K dual_coef_^T` over the support vectors and `r^2` is `1`, the largest value of
  the RBF kernel on the diagonal

#### Scenario: Larger margin trades empirical risk for complexity
- **WHEN** it is called twice on the same model with margins `0.1` and `1.0`
- **THEN** the empirical risk at `1.0` is at least the empirical risk at `0.1`

### Requirement: VC dimension of linear models
`compute_vc_dimension_bound(estimator)` SHALL return `n_features_in_ + 1` for a fitted binary linear classifier with an
intercept, and `n_features_in_` without one.

#### Scenario: Logistic regression on five features
- **WHEN** it is called with `LogisticRegression` fitted on five features
- **THEN** it returns `6`

### Requirement: VC dimension of decision trees
For a fitted `DecisionTreeClassifier` with `L` leaves on `d` features, `compute_vc_dimension_bound` SHALL return the
largest `m` for which the number of labellings of `m` points realisable by trees with at most `L` leaves, as bounded in
the docstring, is at least `2^m`.

#### Scenario: A stump
- **WHEN** it is called with a tree of two leaves fitted on one feature
- **THEN** it returns a value at least `2`, the VC dimension of one-feature stumps with both orientations

#### Scenario: Grows with the leaves
- **WHEN** it is called on trees with `4`, `8` and `16` leaves on the same features
- **THEN** the returned values increase strictly
