# Spec Delta

## Purpose

Provides the classical online learning algorithms as scikit-learn classifiers that record their mistakes and losses, so
a user can check mistake bounds and regret bounds on a stream.

## ADDED Requirements

### Requirement: Learners are importable from one subpackage
`HalvingClassifier`, `WeightedMajorityClassifier`, `HedgeClassifier` and `OnlinePerceptron` SHALL be importable from
`sktheory.online`, and each SHALL support `fit` and `partial_fit`.

#### Scenario: Import the learners
- **WHEN** a user imports the four classes from `sktheory.online`
- **THEN** every import succeeds and each class has `fit` and `partial_fit` methods

### Requirement: Rows are processed in order
`partial_fit(X, y)` SHALL predict each row before it learns from that row, in the order of the rows. `fit(X, y)` SHALL
reset the learned state and then behave as one call to `partial_fit(X, y)`.

#### Scenario: Fit equals partial fit
- **WHEN** one learner is fitted with `fit(X, y)` and a fresh one with the same `random_state` is fitted with
  `partial_fit` on two halves of the same rows
- **THEN** both expose equal learned state

### Requirement: Mistakes are counted
Every learner SHALL expose `n_mistakes_`, the number of rows it predicted wrongly before learning from them.

#### Scenario: Perceptron mistake bound
- **WHEN** `OnlinePerceptron(fit_intercept=False)` is fitted on a stream separable through the origin with margin
  `gamma` and radius `R`
- **THEN** `n_mistakes_` is at most `(R / gamma)^2`

### Requirement: Expert learners record expert losses
`HalvingClassifier`, `WeightedMajorityClassifier` and `HedgeClassifier` SHALL take a non-empty sequence `hypotheses` of
callables that return 0/1 values, and SHALL expose `weights_` and `expert_losses_`, the cumulative 0-1 loss of each
hypothesis on the rows seen.

#### Scenario: Expert losses
- **WHEN** an expert learner is fitted on a stream
- **THEN** `expert_losses_[i]` equals the number of rows on which hypothesis `i` was wrong

### Requirement: Halving keeps the version space
`HalvingClassifier` SHALL set the weight of a hypothesis to zero after its first mistake, SHALL predict by majority of
the remaining hypotheses with ties to the positive label, and SHALL raise `EmptyVersionSpaceError` when no hypothesis
remains.

#### Scenario: Halving mistake bound
- **WHEN** `HalvingClassifier` with `k` hypotheses is fitted on a stream labelled by one of them
- **THEN** `n_mistakes_` is at most `floor(log2 k)`

#### Scenario: Non-realisable stream
- **WHEN** `HalvingClassifier` is fitted on a stream that no hypothesis labels correctly
- **THEN** `EmptyVersionSpaceError` is raised and names the row at which the version space became empty

### Requirement: Weighted Majority bound
`WeightedMajorityClassifier(hypotheses, beta=0.5)` SHALL multiply the weight of each wrong hypothesis by `beta` after
each row, with `beta` in the open interval `(0, 1)`.

#### Scenario: Mistake bound holds
- **WHEN** it is fitted on any stream of `T` rows
- **THEN** `n_mistakes_` is at most `(ln k + m ln(1 / beta)) / ln(2 / (1 + beta))`, where `m` is the smallest entry of
  `expert_losses_`

### Requirement: Hedge records expected loss
`HedgeClassifier(hypotheses, learning_rate=None, random_state=None)` SHALL update weights by `exp(-eta_t * loss)` and
SHALL expose `cumulative_loss_` as the sum over rows of the weighted fraction of wrong hypotheses. `eta_t` SHALL equal
`learning_rate` when it is given, and `sqrt(8 ln k / t)` at row `t` when it is `None`.

#### Scenario: Fixed rate regret bound
- **WHEN** `HedgeClassifier` with `learning_rate=eta` is fitted on `T` rows
- **THEN** `cumulative_loss_ - min(expert_losses_)` is at most `ln k / eta + eta T / 8`

#### Scenario: Anytime regret bound
- **WHEN** `HedgeClassifier` with `learning_rate=None` is fitted on `T` rows
- **THEN** `cumulative_loss_ - min(expert_losses_)` is at most `2 sqrt(T ln k / 2) + sqrt(ln k / 8)`
