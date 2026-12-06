# Tasks

## 1. One-dimensional classes

- [ ] 1.1 Implement `ThresholdClassifier` on `BaseBinaryClassifier` and `ExactERMMixin` with the sweep search and the
  midpoint tie rule, with a doctest. Verify the threshold-at-midpoint scenario, a string-label test, and a brute-force
  comparison test on random samples of up to eight points
- [ ] 1.2 Implement `IntervalClassifier` with the maximum-sum segment search, with a doctest. Verify the brute-force
  comparison test and the two-feature rejection test

## 2. Multi-dimensional and finite classes

- [ ] 2.1 Implement `RectangleClassifier` with box enumeration, with a doctest. Verify the brute-force comparison test
  for `d` in `{1, 2}`
- [ ] 2.2 Implement `HalfspaceClassifier` with the LP feasibility step and the enumeration fallback, with a doctest.
  Verify the brute-force comparison on samples in general position, and consistency on a separable collinear sample
- [ ] 2.3 Implement `FiniteHypothesisClassifier`, with a doctest. Verify the pick-the-best scenario and that `clone`
  keeps the callables
- [ ] 2.4 Add a test parametrised over the five classes for three labels and for refit with tied minimisers. Verify
  it passes

## 3. Consistency oracle

- [ ] 3.1 Implement `find_consistent` with the two error messages and the single-label path. Verify each scenario in
  the `consistency-oracle` spec, including the untouched-input and `LogisticRegression` cases

## 4. Surface, checks and documentation

- [ ] 4.1 Write `sktheory/hypotheses/__init__.py` with its `__all__` and add the five classes to the estimator-checks
  registry. Verify `nox -s tests` passes the scikit-learn checks and `tests/test_layout.py`
- [ ] 4.2 Add `docs/examples/hypothesis_classes.py`, which fits each class on a small sample and prints the learned
  parameters, and describe the classes in `docs/overview/user_guide.md`. Verify `nox -s docs -- build` runs it
- [ ] 4.3 Verify the full gate passes: `nox -s formatting`, `nox -s checks`, `nox -s docs -- build`, `nox -s tests`
