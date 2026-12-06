# Design

## Context

The `bound-formulas` spec fixes each formula. This design records which theorem each one comes from and how the
functions are shaped.

## Goals / Non-Goals

**Goals:**

- Every formula traceable to one stated theorem, so a reader can check it against the source.
- Pure functions of numbers, so they compose with anything that produces an empirical risk.

**Non-Goals:**

- Fitting models or estimating capacities. Those live in `sktheory.analysis` and `sktheory.capacity`.
- Offering every variant from the literature. One form per bound, chosen for being standard and easy to check.

## Decisions

### Sources

| Function | Source |
| --- | --- |
| `compute_finite_class_bound` | Shalev-Shwartz and Ben-David (2014), Corollary 2.3, and Hoeffding with a union bound |
| `compute_vc_bound` | Mohri, Rostamizadeh and Talwalkar (2018), Corollary 3.19 |
| `compute_rademacher_bound` | Mohri, Rostamizadeh and Talwalkar (2018), Theorem 3.5 |
| `select_structural_risk` | Shalev-Shwartz and Ben-David (2014), Theorem 7.4, with weights `6 / (pi^2 k^2)` |
| `compute_hoeffding_bound` | Hoeffding's inequality, one-sided |
| `compute_clopper_pearson_bound` | One-sided Clopper-Pearson, `scipy.stats.beta.ppf(1 - delta, k + 1, n - k)` |

Each docstring names its source with the theorem number. The references are added to the user guide with a short
bibliography.

### Return types

The formula functions return a `float`. They take numbers, not a fitted model, so a `RiskBound` would only echo the
caller's arguments. `select_structural_risk` returns a frozen `StructuralRiskSelection` holding
`selected_index` and `bounds`, defined in `sktheory.bounds`. The functions in `sktheory.analysis` that evaluate a fitted
estimator wrap these floats in a `RiskBound`.

### Validation

Each function uses scikit-learn's `validate_params` decorator with `Interval` constraints, as the Project Profile
allows. The cross-argument check `n_samples >= vc_dimension` is a guard clause that raises a `ValueError` with both
numbers.

### Clamping at one

The formulas can exceed one on small samples. Each function returns `min(value, 1.0)`, since a risk above one carries no
information. The docstrings say so.

## Risks / Trade-offs

- [Users expect a different constant from their textbook] → the source and the exact formula are in each docstring,
  and the user guide states that constants differ between sources.
- [`beta.ppf` loses precision near `p = 1`] → the `n_errors == n_samples` case returns `1` before calling it, and a
  test checks monotonicity in `n_errors` for `n_samples = 1000`.
