# Tasks

## 1. Manifest and template cleanup

- [ ] 1.1 Add `numpy`, `scipy` and `scikit-learn>=1.6` to `[project] dependencies`, run `uv sync`, and verify
  `uv run python -c "import sklearn, scipy, numpy"` succeeds
- [ ] 1.2 Replace the classifiers `Topic :: Documentation`, `Topic :: Software Development` and `Topic :: Utilities`
  with `Topic :: Scientific/Engineering :: Artificial Intelligence` and `Topic :: Scientific/Engineering ::
  Mathematics`, and set `Development Status :: 3 - Alpha`. Verify with `uv build` and `twine check dist/*`
- [ ] 1.3 Remove `tests/test_sktheory.py` and create `tests/core/` that mirrors `src/sktheory/core/`. Verify with
  `nox -s tests` collecting the new tree

## 2. Core subpackage

- [ ] 2.1 Add `src/sktheory/core/_errors.py` with the three named exceptions and their one-line docstrings. Verify
  with a test that each one is in `sktheory.core.__all__` and subclasses the built-in named in the design
- [ ] 2.2 Add `_results.py` with frozen `RiskBound` and `Estimate`, each with a doctest example. Verify with tests for
  the fields and for `FrozenInstanceError` on assignment
- [ ] 2.3 Add `_types.py` and `_mixins.py` with `ExactERMMixin`. Verify with a test that a user subclass is an instance
  of the mixin
- [ ] 2.4 Add `_base.py` with `BaseBinaryClassifier`. Verify with tests on a minimal subclass for string labels, three
  labels and a single label
- [ ] 2.5 Write `sktheory/core/__init__.py` with its docstring and an explicit `__all__`. Verify `nox -s checks` passes
  with `mypy`, `interrogate`, `pydoclint` and `vulture` clean

## 3. Layout and harness

- [ ] 3.1 Write the package front page in `src/sktheory/__init__.py`. Verify with a test on `sktheory.__doc__` and an
  empty `sktheory.__all__`
- [ ] 3.2 Add `tests/test_layout.py` that checks no name repeats across subpackage `__all__` lists, and that importing
  `sktheory.core` in a subprocess loads no sibling subpackage. Verify it passes
- [ ] 3.3 Add the `parametrize_with_checks` harness with an empty estimator registry. Verify `nox -s tests` passes
  with the harness collecting zero estimators

## 4. Documentation

- [ ] 4.1 Rewrite `docs/examples/basic_usage.py` to build a `RiskBound` and an `Estimate` and print them, and update
  `docs/overview/user_guide.md` with the subpackage map. Verify `nox -s docs -- build` runs the example
- [ ] 4.2 Record the change in a `feat(core):` commit message, since `nox -s changelog` builds `CHANGELOG.md` from
  Angular commits. Verify `nox -s changelog` lists the entry
