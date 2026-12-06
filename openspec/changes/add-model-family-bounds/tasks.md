# Tasks

## 1. Shared guards

- [ ] 1.1 Add the private helper for fitted-state checks, family checks and label signs. Verify with tests for
  `NotFittedError` and the `UnsupportedEstimatorError` message

## 2. SVM bounds

- [ ] 2.1 Implement `compute_compression_bound`, with a doctest. Verify the well-separated-clusters and data-mismatch
  scenarios, and that refitting a soft-margin `SVC` on its support vectors reproduces its predictions
- [ ] 2.2 Implement `compute_margin_bound` for linear coefficients and kernel `SVC`, with a doctest. Verify the
  linear, kernel and margin-trade-off scenarios against hand-computed `Lambda` and `r`

## 3. VC dimensions

- [ ] 3.1 Implement the linear branch of `compute_vc_dimension_bound`, with a doctest. Verify the logistic regression
  scenario and the no-intercept case with `LinearSVC(fit_intercept=False)`
- [ ] 3.2 Implement the tree branch with the log-space growth-function search. Verify the stump and grows-with-leaves
  scenarios, and that the result for the stump agrees with `find_vc_dimension` on a pool of points as an upper bound

## 4. Surface and documentation

- [ ] 4.1 Add the three functions to `sktheory/analysis/__init__.py`. Verify `tests/test_layout.py` passes
- [ ] 4.2 Add `docs/examples/model_family_bounds.py`, which compares the compression, margin, VC and test-set bounds
  for one SVM and one tree, and extend the user guide with the sources. Verify `nox -s docs -- build` runs it
- [ ] 4.3 Verify the full gate passes: `nox -s formatting`, `nox -s checks`, `nox -s docs -- build`, `nox -s tests`
