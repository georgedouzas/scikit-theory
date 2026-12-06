# Proposal

## Why

The package is still the copier template, with an empty `__init__`, a placeholder test and no runtime dependencies.
Every Release 1 change needs the same shared leaves: the named exceptions, the result types that bounds and estimates
return, the scikit-learn estimator conventions, and the package layout that keeps imports acyclic. Building these once,
first, stops each later change from inventing its own.

## What Changes

- Add the runtime dependencies `numpy`, `scipy` and `scikit-learn` to the project manifest.
- Add the `sktheory.core` subpackage with the named exceptions, the shared type aliases, and two frozen result types:
  `RiskBound` for an upper bound on the true risk and `Estimate` for a Monte Carlo estimate with its standard error.
- Add `ExactERMMixin`, a public base class that marks an estimator whose `fit` returns an exact empirical risk
  minimiser over its hypothesis class. Later changes use it to tell exact answers from best-effort ones.
- Add `BaseBinaryClassifier`, a public base class that encodes any two labels to `{0, 1}`, rejects a third label, and
  maps predictions back. The hypothesis classes and the online learners both build on it.
- Add a shared test harness that runs scikit-learn's estimator checks on every public estimator.
- Replace the template placeholders: the empty package docstring, `tests/test_sktheory.py` and
  `docs/examples/basic_usage.py`.
- Correct the PyPI classifiers in `pyproject.toml`, which describe a documentation utility.

## Capabilities

### New Capabilities

- `module-layout`: where public names live, the order imports run in, and what the top-level package exposes.
- `estimator-conventions`: the contract every estimator and result type in the package follows, including validation,
  randomness, the exact-ERM marker and the named exceptions.

### Modified Capabilities

None.

## Impact

- New code under `src/sktheory/core`. The top-level `sktheory/__init__.py` gains the package front page docstring.
- `pyproject.toml` gains three runtime dependencies and corrected classifiers. `deptry` must see each one used.
- Every later Release 1 change depends on this one.
