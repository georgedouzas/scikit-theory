# Design

## Context

`sktheory.core` provides `BaseBinaryClassifier`, `EmptyVersionSpaceError` and the `Hypothesis` type. The specs fix the
update rules and the bounds the tests check. This design records how the learners share code and how regret is traced.

## Goals / Non-Goals

**Goals:**

- One expert-learner base, so the three expert algorithms differ only in their update and prediction rules.
- Regret tracing that works for any scikit-learn classifier with `partial_fit`, including the learners here.

**Non-Goals:**

- Bandit feedback, adversarial label generation, and losses other than 0-1.
- Kernel perceptrons and second-order methods.

## Decisions

### Expert-learner base

A private `_experts.py` holds a base on top of `BaseBinaryClassifier` that evaluates every hypothesis on a row, updates
`expert_losses_`, `weights_` and `n_mistakes_`, and calls two abstract methods: one that predicts from the weights and
one that updates them. `HalvingClassifier`, `WeightedMajorityClassifier` and `HedgeClassifier` implement those two
methods. The base stays in `sktheory.online` and is not re-exported, since no other package subclasses it.

Hypotheses are evaluated on all rows of a `partial_fit` call at once, then the loop over rows applies the updates. This
keeps the per-row loop free of user callables.

### Weights in log space

Weighted Majority and Hedge keep log-weights and normalise with `scipy.special.logsumexp`, so long streams do not
underflow. `weights_` is exposed as normalised probabilities.

### Hedge randomness

`HedgeClassifier` draws its predictions from a generator created from `random_state` in `fit` or in the first
`partial_fit`, and keeps it across later calls. `cumulative_loss_` is the expected loss, which is deterministic, while
`n_mistakes_` counts the realised sampled mistakes.

The default `learning_rate=None` uses the anytime schedule `sqrt(8 ln k / t)` from Cesa-Bianchi and Lugosi (2006),
Theorem 2.3. A schedule tuned to a known horizon was rejected, because `partial_fit` does not know the horizon and
`fit` would then disagree with `partial_fit`.

### Perceptron

`OnlinePerceptron(fit_intercept=True)` updates `coef_` and `intercept_` on each mistake with a unit step. With
`fit_intercept=True` the mistake bound applies to the inputs extended by a constant feature. The docstring states both
forms.

### Regret tracing

`trace_regret` clones the estimator and, for each row, records the prediction, then calls `partial_fit` on that row. The
first row has no fitted model, so it counts as a mistake. The comparators are evaluated on all rows at once, and their
cumulative losses come from a cumulative sum. `RegretTrace` is a frozen dataclass in `sktheory.online` with the two
loss arrays as fields and `regret` as a property, since regret is derived from them.

Alternative considered: accept an `ExactERMMixin` estimator as the comparator and fit it on the whole stream to get the
best hypothesis in hindsight. Deferred, since a user can pass `fitted.predict` as a comparator today.

## Risks / Trade-offs

- [Counting the first row as a mistake inflates regret by one] → state it in the docstring and the spec. The effect
  vanishes in regret per round.
- [Row-by-row `partial_fit` on scikit-learn learners is slow] → the docstring states the cost, and the examples use
  streams of a few hundred rows.
