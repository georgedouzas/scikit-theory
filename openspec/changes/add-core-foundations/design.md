# Design

## Context

The repository is the copier-modern-python template: `src/sktheory/__init__.py` has an empty `__all__`,
`tests/test_sktheory.py` holds an empty test, and `pyproject.toml` declares no runtime dependencies. The constitution
requires a `core` subpackage for the shared leaves, a single errors module, and downward imports. scikit-ai, the
sibling package, already solved the same problems and is the precedent here.

## Goals / Non-Goals

**Goals:**

- One place for exceptions, result types, type aliases and the exact-ERM marker.
- A reusable test harness so each later change gets the scikit-learn checks for free.

**Non-Goals:**

- No estimators and no learning-theory code. Those arrive in the later changes.
- No optional extras. PyTorch arrives with Release 2.

## Decisions

### Layout of `sktheory.core`

- `_errors.py` holds every named exception. The first set is `NoConsistentHypothesisError(ValueError)`,
  `EmptyVersionSpaceError(ValueError)` and `UnsupportedEstimatorError(TypeError)`. Later changes add to this module
  only.
- `_results.py` holds `RiskBound` and `Estimate` as frozen, slotted dataclasses.
- `_types.py` holds the aliases `FloatArray`, `IntArray`, `Labels` and `Hypothesis`, where `Hypothesis` is a callable
  from a feature matrix to an array of 0/1 values, with `1` standing for the positive label `classes_[1]`. Hypotheses
  then work with any two labels, including the labels scikit-learn's estimator checks generate.
- `_mixins.py` holds `ExactERMMixin`.
- `_base.py` holds `BaseBinaryClassifier`, a scikit-learn classifier base that encodes `y` to `{0, 1}` with `classes_`,
  raises a `ValueError` naming the labels when there are more than two, decodes predictions, and sets the tag
  `classifier_tags.multi_class = False` so the estimator checks skip multiclass data. A single label is kept, so
  subclasses can fit a constant hypothesis. It is re-exported, because `sktheory.hypotheses`, `sktheory.online` and
  users all subclass it.
- `__init__.py` re-exports these with an explicit `__all__`.

Alternative considered: a top-level `sktheory.errors`. Rejected, because the constitution puts shared leaves in `core`.

### Exact ERM as a mixin, not a tag

scikit-learn tags are a fixed dataclass since 1.6, so a package cannot add its own tag. A ClassVar flag read with
`getattr` would be an ad-hoc check. A mixin works with `isinstance`, is visible in the class hierarchy and in the
documentation, and lets users mark their own estimators. The mixin carries no methods.

### Parameter validation

Estimators declare `_parameter_constraints` and call `self._validate_params()` in `fit`. Functions that are not
estimators use scikit-learn's `validate_params` decorator. Both come from `sklearn.utils._param_validation`, which is
a private module. The Project Profile names this as the one allowed private import, as scikit-ai already does, because
it is the mechanism scikit-learn documents for third-party estimators.

### Test harness

`tests/conftest.py` gains a typed fixture list, and `tests/core/test_estimator_checks.py` uses
`sklearn.utils.estimator_checks.parametrize_with_checks` over a registry of public estimators. Each later change adds
its estimators to the registry. The registry is a module constant in the test tree, not in the source.

## Risks / Trade-offs

- [scikit-learn changes `_param_validation`] → pin a lower bound of `scikit-learn>=1.6` and cover the import in tests,
  so a break fails CI rather than users.
- [Python 3.15 wheels for scipy or scikit-learn lag behind] → the `checks` and `tests` sessions show it at once. If a
  wheel is missing at release time, narrow `requires-python` in the Project Profile and the manifest together.
