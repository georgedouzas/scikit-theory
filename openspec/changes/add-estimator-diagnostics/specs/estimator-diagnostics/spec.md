# Spec Delta

## Purpose

Evaluates the generalisation and capacity of any scikit-learn classifier from data, with bounds on its true risk and
estimates of how much it can memorise, each labelled as a bound or as an estimate.

## ADDED Requirements

### Requirement: Diagnostics are importable from one subpackage
`compute_test_set_bound`, `estimate_rademacher_complexity`, `run_random_label_test` and `estimate_stability` SHALL be
importable from `sktheory.analysis`, and none of them SHALL modify the estimator passed in.

#### Scenario: Import and input untouched
- **WHEN** a user imports the four functions and calls each with an unfitted estimator where one is accepted
- **THEN** every import succeeds and the estimator is still unfitted afterwards

### Requirement: Test-set bound for a fitted classifier
`compute_test_set_bound(estimator, X_test, y_test, delta, method="clopper-pearson")` SHALL return a `RiskBound` whose
`empirical_risk` is the 0-1 error of the fitted estimator on the test data and whose `upper_bound` is the
Clopper-Pearson or Hoeffding bound at `delta`.

#### Scenario: Clopper-Pearson by default
- **WHEN** it is called with a fitted classifier that makes `5` errors on `200` test rows and `delta=0.05`
- **THEN** it returns a `RiskBound` with `empirical_risk=0.025`, `n_samples=200`, `method="clopper-pearson"`, and the
  `upper_bound` of the Clopper-Pearson formula for those numbers

#### Scenario: Unfitted estimator
- **WHEN** it is called with an unfitted estimator
- **THEN** scikit-learn's `NotFittedError` is raised

### Requirement: Empirical Rademacher complexity
`estimate_rademacher_complexity(estimator, X, n_draws=100, random_state=None)` SHALL draw `n_draws` sign vectors, fit a
clone on each with the signs as labels, average `mean(sigma * h(X))` with predictions mapped to `{-1, +1}`, and return
an `Estimate`. A draw with a single sign SHALL score `1`.

#### Scenario: Thresholds on a line
- **WHEN** it is called with `ThresholdClassifier` on `50` distinct points, `n_draws=500` and `random_state=0`
- **THEN** its `value` equals, within `1e-12`, the mean over the same sign draws of the best correlation found by
  exhaustive search over thresholds

#### Scenario: Richer class scores higher
- **WHEN** it is called with the same draws for `ThresholdClassifier` and `IntervalClassifier` on the same points
- **THEN** the interval estimate is at least the threshold estimate

### Requirement: Estimates are lower bounds for best-effort learners
For an estimator that is not an `ExactERMMixin`, the docstring SHALL state that the fitted model may not maximise the
correlation, so the result estimates a lower bound on the empirical Rademacher complexity.

#### Scenario: Docstring states the caveat
- **WHEN** a user reads the docstring of `estimate_rademacher_complexity`
- **THEN** it states the lower-bound caveat for estimators that are not exact ERM

### Requirement: Random-label test
`run_random_label_test(estimator, X, y, n_permutations=10, random_state=None)` SHALL return a frozen
`RandomLabelResult` with the training accuracy on `y`, the training accuracy for each permutation of `y`, and the
chance accuracy, the frequency of the most common label.

#### Scenario: A memorising model
- **WHEN** it is called with an unrestricted `DecisionTreeClassifier` on `100` rows with distinct features
- **THEN** every permuted-label training accuracy equals `1`

#### Scenario: A low-capacity model
- **WHEN** it is called with `ThresholdClassifier` on `100` distinct points labelled positive above their median
- **THEN** the true-label training accuracy is `1` and the mean permuted-label training accuracy is below `0.9`

### Requirement: Leave-one-out stability
`estimate_stability(estimator, X, y, n_removals=20, random_state=None)` SHALL fit a clone on all rows and on the rows
without index `i` for `n_removals` sampled indices, and SHALL return a frozen `StabilityResult` with the mean and the
maximum, over removals, of the fraction of rows of `X` on which the two fitted models disagree, and the number of
removals made.

#### Scenario: Constant model is stable
- **WHEN** it is called with `DummyClassifier(strategy="most_frequent")` on a sample with a clear majority label
- **THEN** both the mean and the maximum are `0`

#### Scenario: Removals capped at the sample size
- **WHEN** it is called with `n_removals` larger than the number of rows
- **THEN** each row is removed once and the result reports that number of removals

### Requirement: skorch models
The four functions SHALL accept a skorch `NeuralNetClassifier` that wraps a PyTorch module, with no import of `torch`
or `skorch` inside `sktheory`.

#### Scenario: Test-set bound for a small network
- **WHEN** `compute_test_set_bound` is called with a fitted skorch classifier on a two-class dataset
- **THEN** it returns a `RiskBound` with `upper_bound` at least `empirical_risk`
