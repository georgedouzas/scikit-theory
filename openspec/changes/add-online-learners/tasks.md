# Tasks

## 1. Expert learners

- [ ] 1.1 Add the private expert-learner base with vectorised hypothesis evaluation and log-space weights. Verify with
  a test on a minimal subclass that `expert_losses_` counts each hypothesis's mistakes
- [ ] 1.2 Implement `HalvingClassifier` with `EmptyVersionSpaceError`, with a doctest. Verify the mistake-bound and
  non-realisable scenarios
- [ ] 1.3 Implement `WeightedMajorityClassifier`, with a doctest. Verify the mistake bound on random adversarial-style
  streams with several values of `beta`
- [ ] 1.4 Implement `HedgeClassifier` with the anytime schedule and a stored generator, with a doctest. Verify both
  regret-bound scenarios and reproducibility with a fixed `random_state`

## 2. Perceptron

- [ ] 2.1 Implement `OnlinePerceptron`, with a doctest. Verify the mistake-bound scenario on a separable stream with a
  known margin

## 3. Shared behaviour

- [ ] 3.1 Add a test parametrised over the four learners for fit-equals-partial-fit and for `n_mistakes_`. Verify it
  passes
- [ ] 3.2 Add the four learners to the estimator-checks registry. Verify `nox -s tests` passes the scikit-learn checks

## 4. Regret tracing

- [ ] 4.1 Implement `RegretTrace` and `trace_regret`, with a doctest. Verify each scenario in the `regret-tracking`
  spec, including the `SGDClassifier` stream and the untouched input estimator

## 5. Surface and documentation

- [ ] 5.1 Write `sktheory/online/__init__.py` with its `__all__`. Verify `tests/test_layout.py` passes
- [ ] 5.2 Add `docs/examples/online_learning.py`, which compares the regret of Hedge, Weighted Majority and
  `SGDClassifier` on one stream and prints the final regrets, and extend the user guide. Verify
  `nox -s docs -- build` runs it
- [ ] 5.3 Verify the full gate passes: `nox -s formatting`, `nox -s checks`, `nox -s docs -- build`, `nox -s tests`
