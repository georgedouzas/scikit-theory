# Tasks

## 1. Enumeration

- [ ] 1.1 Add `src/sktheory/capacity/_labelings.py` with the private labelling generator. Verify with a test that it
  yields `2^n` distinct arrays in bit order

## 2. Public functions

- [ ] 2.1 Implement `count_labelings`, with a doctest. Verify the thresholds and intervals scenarios and that the input
  estimator stays unfitted
- [ ] 2.2 Implement `is_shattered` with early stopping, with a doctest. Verify the two-point, three-point and empty
  scenarios, and that it calls the oracle fewer than `2^n` times on a non-shattered sample
- [ ] 2.3 Implement `find_vc_dimension` with the upward search and `max_dimension`, with a doctest. Verify the known
  dimensions scenario for all four classes and the capped search scenario
- [ ] 2.4 Add the regularised logistic regression test for the lower-bound behaviour, and state exactness in each
  docstring. Verify the test passes and `pydoclint` is clean

## 3. Surface and documentation

- [ ] 3.1 Write `sktheory/capacity/__init__.py` with its `__all__`. Verify `tests/test_layout.py` passes, including the
  downward-import check
- [ ] 3.2 Add `docs/examples/shattering.py`, which computes the VC dimension of each hypothesis class and checks Sauer's
  lemma on one sample, and extend the user guide. Verify `nox -s docs -- build` runs it
- [ ] 3.3 Verify the full gate passes: `nox -s formatting`, `nox -s checks`, `nox -s docs -- build`, `nox -s tests`
