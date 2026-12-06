# Spec Delta

## Purpose

Computes the standard generalisation and test-set bounds of statistical learning theory as plain functions, each tied
to one stated theorem, so a user can evaluate and compare them numerically.

## ADDED Requirements

### Requirement: Functions are importable from one subpackage
`compute_finite_class_bound`, `compute_vc_bound`, `compute_rademacher_bound`, `select_structural_risk`,
`compute_hoeffding_bound` and `compute_clopper_pearson_bound` SHALL be importable from `sktheory.bounds`.

#### Scenario: Import the bounds
- **WHEN** a user imports the six functions from `sktheory.bounds`
- **THEN** every import succeeds

### Requirement: Inputs are validated
Every function SHALL raise scikit-learn's `InvalidParameterError` when `delta` is outside the open interval `(0, 1)`,
when a sample size is not a positive integer, or when an empirical risk is outside `[0, 1]`.

#### Scenario: Confidence of one
- **WHEN** any bound function is called with `delta=1`
- **THEN** `InvalidParameterError` is raised and names `delta`

### Requirement: Bounds never exceed one
Every function that returns an upper bound on a risk SHALL return the minimum of its formula and `1`.

#### Scenario: Tiny sample
- **WHEN** `compute_vc_bound` is called with `n_samples=2`, `vc_dimension=10`, `empirical_risk=0` and `delta=0.05`
- **THEN** it returns `1.0`

### Requirement: Finite class bound
`compute_finite_class_bound(n_samples, n_hypotheses, delta, empirical_risk=None)` SHALL return
`(ln n_hypotheses + ln(1/delta)) / n_samples` when `empirical_risk` is `None`, the realisable case, and
`empirical_risk + sqrt((ln n_hypotheses + ln(1/delta)) / (2 n_samples))` otherwise.

#### Scenario: Realisable value
- **WHEN** it is called with `n_samples=1000`, `n_hypotheses=100` and `delta=0.05`
- **THEN** it returns `(ln 100 + ln 20) / 1000` within `1e-12`

### Requirement: VC bound
`compute_vc_bound(n_samples, vc_dimension, empirical_risk, delta)` SHALL return
`empirical_risk + sqrt(2 d ln(e m / d) / m) + sqrt(ln(1/delta) / (2 m))` with `d = vc_dimension` and `m = n_samples`,
and SHALL require `m >= d`.

#### Scenario: Value at a known point
- **WHEN** it is called with `n_samples=10000`, `vc_dimension=10`, `empirical_risk=0.1` and `delta=0.05`
- **THEN** it returns the formula's value within `1e-12`

#### Scenario: Fewer samples than the dimension
- **WHEN** it is called with `n_samples=5` and `vc_dimension=10`
- **THEN** a `ValueError` is raised that names both numbers

### Requirement: Rademacher bound
`compute_rademacher_bound(n_samples, rademacher_complexity, empirical_risk, delta, empirical=False)` SHALL return
`empirical_risk + rademacher_complexity + sqrt(ln(1/delta) / (2 m))` when `empirical` is false, and
`empirical_risk + rademacher_complexity + 3 sqrt(ln(2/delta) / (2 m))` when it is true.

#### Scenario: Empirical form is looser
- **WHEN** it is called twice with the same inputs, once with `empirical=False` and once with `empirical=True`
- **THEN** the second value is larger than the first

### Requirement: Structural risk minimisation
`select_structural_risk(empirical_risks, capacities, n_samples, delta, capacity="vc")` SHALL compute for each class `k`
the VC or finite-class bound at confidence `delta * 6 / (pi^2 k^2)`, counting `k` from one, return the zero-based index
of the smallest bound, and return every bound. Ties SHALL go to the smallest index.

#### Scenario: Richer class wins only when it pays
- **WHEN** it is called with empirical risks `[0.30, 0.10, 0.09]`, VC dimensions `[1, 5, 200]`, `n_samples=1000` and
  `delta=0.05`
- **THEN** it returns index `1`

### Requirement: Hoeffding test-set bound
`compute_hoeffding_bound(n_samples, empirical_risk, delta)` SHALL return
`empirical_risk + sqrt(ln(1/delta) / (2 n_samples))`.

#### Scenario: Value
- **WHEN** it is called with `n_samples=200`, `empirical_risk=0.1` and `delta=0.05`
- **THEN** it returns `0.1 + sqrt(ln 20 / 400)` within `1e-12`

### Requirement: Clopper-Pearson test-set bound
`compute_clopper_pearson_bound(n_samples, n_errors, delta)` SHALL return the largest `p` with
`P(Binomial(n_samples, p) <= n_errors) >= delta`, and `1` when `n_errors == n_samples`.

#### Scenario: Zero errors
- **WHEN** it is called with `n_samples=100`, `n_errors=0` and `delta=0.05`
- **THEN** it returns `1 - 0.05^(1/100)` within `1e-12`

#### Scenario: Tighter than Hoeffding at small error
- **WHEN** both test-set bounds are computed for `n_samples=1000` with `10` errors and `delta=0.05`
- **THEN** the Clopper-Pearson bound is smaller than the Hoeffding bound
