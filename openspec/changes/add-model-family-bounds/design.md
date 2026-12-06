# Design

## Context

`sktheory.analysis` exists after `add-estimator-diagnostics`. `sktheory.bounds` has the generic formulas. The
`model-family-bounds` spec fixes the formulas and the supported families. This design records the sources, how each
family is recognised, and the caveats.

## Goals / Non-Goals

**Goals:**

- Each bound tied to one stated theorem, read from public fitted attributes only.
- Clear errors for unsupported families, rather than wrong numbers.

**Non-Goals:**

- Multiclass margin bounds and regression.
- Ensembles such as random forests and boosting. They can follow in a later change.
- Data-dependent corrections, such as union bounds over the weight norm or the leaf count. The docstrings state the
  caveat instead.

## Decisions

### Sources

| Function | Source |
| --- | --- |
| `compute_compression_bound` | Shalev-Shwartz and Ben-David (2014), Theorem 30.2 |
| `compute_margin_bound` | Mohri, Rostamizadeh and Talwalkar (2018), Corollary 5.11, for a margin fixed in advance |
| `compute_vc_dimension_bound` for linear models | The VC dimension of halfspaces in `d` dimensions, `d + 1` with bias |
| `compute_vc_dimension_bound` for trees | A growth-function count, stated below |

### Recognising families

- Compression: `isinstance(estimator, (SVC, NuSVC))`. Refitting an SVM on its support vectors alone gives the same
  dual solution, since the other rows have zero dual coefficients. A test checks this on a soft-margin SVM. The check
  `X.shape[0] > max(support_)` catches a caller who passes the wrong data.
- Margin: a fitted estimator with `coef_` of shape `(1, d)` and `decision_function`, or a binary `SVC`.
  For a kernel `SVC`, `Lambda^2 = a K a^T` with `a = dual_coef_` and `K` the kernel on `support_vectors_`, computed with
  `sklearn.metrics.pairwise.pairwise_kernels` and the fitted kernel parameters. `r^2` is the largest `K(x, x)` over `X`.
- Linear VC dimension: an instance of `sklearn.linear_model._base.LinearClassifierMixin` would need a private import, so
  the check is structural instead: a binary classifier with `coef_` of shape `(1, d)`. The intercept counts when
  `get_params().get("fit_intercept", True)` is true.
- Trees: `isinstance(estimator, DecisionTreeClassifier)`, with `L = get_n_leaves()` and `d = n_features_in_`.

### Tree VC bound

A binary tree with `L` leaves has `L - 1` internal nodes and one of `Catalan(L - 1)` shapes. On `m` points each
internal node chooses one of `d` features and one of at most `m + 1` threshold positions, and each leaf one of two
labels. The number of labellings is at most `Catalan(L - 1) * (d (m + 1))^(L - 1) * 2^L`. The function searches upward
for the first `m` where this count falls below `2^m`, working in log space, and returns the previous `m`. The count
covers trees with fewer leaves too, since a leaf can repeat its sibling's label. The docstring states the derivation.

Alternative considered: a closed-form asymptotic bound from the literature. Rejected, because its constants are
unspecified, while this count gives a concrete integer a reader can verify.

### Shared guards

A private helper checks fitted state with `check_is_fitted` and raises `UnsupportedEstimatorError` with the list of
supported classes. Labels are mapped to `{-1, +1}` with `classes_[1]` positive. Every upper bound is clamped at one,
as in `sktheory.bounds`.

## Risks / Trade-offs

- [The margin bound uses the fitted norm, which depends on the data] → the docstring states that the bound holds for a
  norm fixed in advance, and that using the fitted norm is a common heuristic.
- [A tree's leaf count is chosen from data] → the same caveat, and the docstring points to `select_structural_risk`
  for a version that pays for the choice.
- [Kernel matrices over many support vectors are large] → the cost is quadratic in the number of support vectors, and
  the docstring states it.
