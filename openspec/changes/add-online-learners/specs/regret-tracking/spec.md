# Spec Delta

## Purpose

Measures the regret of any scikit-learn classifier with `partial_fit` against a set of fixed hypotheses, step by step
over a stream, so regret curves can be compared across learners.

## ADDED Requirements

### Requirement: Trace regret over a stream
`sktheory.online.trace_regret(estimator, X, y, comparators, classes=None)` SHALL feed a clone of `estimator` one row at
a time, predicting each row before calling `partial_fit` on it, and SHALL return a frozen `RegretTrace`. The input
estimator SHALL NOT be modified.

#### Scenario: Works with a scikit-learn learner
- **WHEN** `trace_regret` is called with a scikit-learn `SGDClassifier`, a stream of 100 rows and three comparators
- **THEN** it returns a `RegretTrace` whose arrays have 100 steps

### Requirement: Trace contents
A `RegretTrace` SHALL hold `learner_losses`, the cumulative 0-1 loss of the learner after each step, and
`comparator_losses`, the cumulative 0-1 loss of each comparator after each step. Its `regret` property SHALL equal
`learner_losses` minus the column-wise minimum of `comparator_losses` at each step.

#### Scenario: Regret against the best in hindsight
- **WHEN** the trace of a learner is computed with comparators whose final losses are `10`, `4` and `7`
- **THEN** the last entry of `regret` equals the learner's final loss minus `4`

### Requirement: Classes for the first update
`trace_regret` SHALL pass `classes` to the first `partial_fit` call, and SHALL use the sorted unique labels of `y` when
`classes` is `None`.

#### Scenario: Labels inferred
- **WHEN** `trace_regret` is called without `classes` on a stream whose first row is positive
- **THEN** the first `partial_fit` call receives both labels

### Requirement: First prediction
Before the first update, the learner has not been fitted, so `trace_regret` SHALL count the first row as a mistake.

#### Scenario: First step loss
- **WHEN** `trace_regret` returns a trace
- **THEN** `learner_losses[0]` equals `1`
