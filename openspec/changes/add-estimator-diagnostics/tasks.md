# Tasks

## 1. Test-set bound

- [ ] 1.1 Implement `compute_test_set_bound` with both methods, with a doctest. Verify the Clopper-Pearson scenario, the
  Hoeffding method and the `NotFittedError` scenario

## 2. Capacity estimates

- [ ] 2.1 Implement `estimate_rademacher_complexity` with the documented draw order and the single-sign rule, with a
  doctest. Verify the thresholds exhaustive-search scenario, the richer-class scenario and the docstring caveat
- [ ] 2.2 Implement `RandomLabelResult` and `run_random_label_test`, with a doctest. Verify the memorising-tree and
  low-capacity scenarios
- [ ] 2.3 Implement `StabilityResult` and `estimate_stability`, with a doctest. Verify the constant-model and
  capped-removals scenarios
- [ ] 2.4 Add a test parametrised over the four functions that the input estimator stays unfitted and that a fixed
  `random_state` gives equal results. Verify it passes

## 3. PyTorch through skorch

- [ ] 3.1 Add the `torch` dependency group with `torch` and `skorch`, and a CI job that syncs it and runs
  `tests/analysis/test_skorch.py`. Verify `uv sync --group torch` succeeds locally
- [ ] 3.2 Add `tests/analysis/test_skorch.py` for the skorch scenario and the three other functions on a tiny network.
  Verify it passes with the group and is skipped without it

## 4. Surface and documentation

- [ ] 4.1 Write `sktheory/analysis/__init__.py` with its `__all__`. Verify `tests/test_layout.py` and
  `nox -s checks -- dependencies` pass
- [ ] 4.2 Add `docs/examples/estimator_diagnostics.py`, which runs the four diagnostics on a decision tree and a
  logistic regression, and extend the user guide with a note that skorch classifiers are supported. Verify
  `nox -s docs -- build` runs the example
- [ ] 4.3 Verify the full gate passes: `nox -s formatting`, `nox -s checks`, `nox -s docs -- build`, `nox -s tests`
