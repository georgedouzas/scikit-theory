# Tasks

## 1. Uniform convergence bounds

- [ ] 1.1 Implement `compute_finite_class_bound` with validation and clamping, with a doctest and its source in the
  docstring. Verify the realisable-value scenario, the agnostic formula and the `delta=1` rejection
- [ ] 1.2 Implement `compute_vc_bound`, with a doctest. Verify the known-point, tiny-sample and fewer-samples scenarios
- [ ] 1.3 Implement `compute_rademacher_bound` with both forms, with a doctest. Verify the empirical-is-looser scenario
  and both formulas against hand-computed values

## 2. Model selection

- [ ] 2.1 Implement `StructuralRiskSelection` and `select_structural_risk` for VC and finite capacities, with a
  doctest. Verify the richer-class scenario, the tie rule and that `bounds` has one entry per class

## 3. Test-set bounds

- [ ] 3.1 Implement `compute_hoeffding_bound` and `compute_clopper_pearson_bound`, with doctests. Verify the value,
  zero-error and tighter-than-Hoeffding scenarios, and monotonicity of Clopper-Pearson in `n_errors` for
  `n_samples=1000`

## 4. Surface and documentation

- [ ] 4.1 Write `sktheory/bounds/__init__.py` with its `__all__`. Verify `tests/test_layout.py` passes
- [ ] 4.2 Add `docs/examples/generalization_bounds.py`, which prints each bound for a range of sample sizes as a table,
  and add a bibliography to the user guide. Verify `nox -s docs -- build` runs it
- [ ] 4.3 Verify the full gate passes: `nox -s formatting`, `nox -s checks`, `nox -s docs -- build`, `nox -s tests`
