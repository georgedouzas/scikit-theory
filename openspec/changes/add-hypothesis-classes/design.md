# Design

## Context

`sktheory.core` provides `ExactERMMixin`, the named exceptions and the estimator-checks harness. This change adds the
first estimators. See the specs for the required behaviour.

## Goals / Non-Goals

**Goals:**

- Exact ERM for every class on the small samples used in teaching and in brute-force capacity computations.
- One shared label-encoding path, so all five classes treat labels the same way.

**Non-Goals:**

- Scaling to large samples. The cost of exact ERM is documented per class, and no class caps it.
- Multiclass hypothesis classes and real-valued losses.

## Decisions

### Shared base

Every class subclasses `BaseBinaryClassifier` and `ExactERMMixin` from `sktheory.core`. The base owns label encoding
and the two-label check, so each class implements only its search and its decision rule.

### ERM algorithms and their cost

| Class | Algorithm | Cost |
| --- | --- | --- |
| Threshold | Sort and sweep candidate thresholds at midpoints and at both ends | `O(n log n)` |
| Interval | Maximum-sum segment over sorted points weighted `+1` for positives and `-1` for negatives | `O(n log n)` |
| Rectangle | Enumerate boxes whose faces lie at sample coordinates, with the empty box as a candidate | `O(n^(2d+1))` |
| Halfspace | LP feasibility, else enumeration of hyperplanes through `d`-point subsets | `O(n^(d+1))` LPs |
| Finite | Evaluate every hypothesis | `O(k n)` |

The halfspace search first solves a feasibility LP with `scipy.optimize.linprog`. When the sample is not separable,
it enumerates the hyperplanes through every `d`-point subset with both orientations.

Threshold boundaries sit at midpoints between adjacent distinct values, so a learned threshold never touches a sample.
The two ends use `-inf` and `+inf`, so the all-positive and all-negative labellings are members of the class.

Alternative considered for halfspaces: a perceptron or an SVM. Rejected, because neither is exact ERM when the sample
is not separable, and the brute-force capacity code relies on exactness.

### Tie-breaking rule

Among minimisers, each class picks the one with the smallest parameters in lexicographic order: the smallest threshold,
the leftmost interval, the box with the smallest lower corner, the first enumerated hyperplane, and the first finite
hypothesis. The rule is stated in each class docstring.

### Single-label samples

The five classes fit a single label as a constant hypothesis, which is in each class. For a scikit-learn classifier that
refuses one class, `find_consistent` returns a fitted `DummyClassifier(strategy="constant")`. This keeps shattering
code free of special cases, since the all-equal labellings are always tested.

### Oracle placement

`find_consistent` lives in `sktheory.hypotheses` beside the classes it is exact for. `sktheory.capacity` imports it
from there, which keeps imports downward.

## Risks / Trade-offs

- [Halfspace ERM is exact only for points in general position] → state it in the docstring, and add a test with
  collinear points that checks the result is still consistent when the sample is separable.
- [Rectangle enumeration grows fast with `d`] → state the cost in the docstring. Tests stay at `d <= 2`.
- [Callables in `hypotheses` break `clone` when they are not deep-copyable] → scikit-learn's `clone` deep-copies
  non-estimator parameters, and plain functions and lambdas copy by reference. Test that `clone` keeps the callables.
