# Spec Delta

## Purpose

States the contract that every estimator, result type and error in `sktheory` follows, so the package plugs into
scikit-learn and every answer says whether it is exact, a bound, or an estimate.

## ADDED Requirements

### Requirement: Estimators follow the scikit-learn API
Every public estimator SHALL pass scikit-learn's estimator checks, store its constructor parameters unmodified, validate
them when `fit` is called, and expose learned state only under names ending in an underscore.

#### Scenario: Estimator checks pass
- **WHEN** the shared harness runs scikit-learn's estimator checks on a public estimator
- **THEN** every check passes, or the estimator declares the failing check as an expected failure with a reason

#### Scenario: Invalid parameter rejected at fit
- **WHEN** an estimator is constructed with a parameter outside its declared constraints and `fit` is called
- **THEN** scikit-learn's `InvalidParameterError` is raised and names the parameter

### Requirement: Randomness is explicit
Every estimator or function that draws random numbers SHALL take a `random_state` parameter, and two calls with the same
integer `random_state` and the same inputs SHALL return equal results.

#### Scenario: Reproducible draw
- **WHEN** a randomised function is called twice with `random_state=0` and the same inputs
- **THEN** both calls return equal results

### Requirement: Risk bounds carry their inputs
A function that returns an upper bound on the true risk of a fitted model SHALL return a frozen `RiskBound` holding the
empirical risk, the upper bound, the confidence parameter `delta`, the sample size and the name of the method.

#### Scenario: Bound fields
- **WHEN** a user receives a `RiskBound`
- **THEN** it exposes `empirical_risk`, `upper_bound`, `delta`, `n_samples` and `method`, and assigning to a field
  raises `dataclasses.FrozenInstanceError`

### Requirement: Estimates carry their uncertainty
A function that returns a Monte Carlo estimate SHALL return a frozen `Estimate` holding the mean value, its standard
error and the number of draws.

#### Scenario: Estimate fields
- **WHEN** a user receives an `Estimate` from `n_draws` draws
- **THEN** it exposes `value`, `standard_error` and `n_draws`, and `n_draws` equals the number requested

### Requirement: Exact ERM is declared
An estimator whose `fit` returns an exact empirical risk minimiser over its hypothesis class SHALL inherit from
`ExactERMMixin`, and an estimator that does not SHALL NOT inherit from it.

#### Scenario: Client marks its own estimator
- **WHEN** a user subclasses `ExactERMMixin` together with scikit-learn's `ClassifierMixin` and `BaseEstimator`
- **THEN** `isinstance(estimator, ExactERMMixin)` is true for an instance of that class

### Requirement: Named exceptions
Every exception the package raises on purpose, other than scikit-learn's parameter and fit errors, SHALL be a named
class importable from `sktheory.core`, and each SHALL subclass the built-in exception closest to its meaning.

#### Scenario: Catch a package error
- **WHEN** a package function raises one of its own errors
- **THEN** the error's class is listed in `sktheory.core.__all__`
