# Design

## Context

`find_consistent` in `sktheory.hypotheses` decides realisability for one labelling. This change enumerates labellings
and subsets around it. See the `shattering` spec for the required behaviour.

## Goals / Non-Goals

**Goals:**

- One enumeration routine shared by the three public functions.
- A search for the VC dimension that stops as soon as it can.

**Non-Goals:**

- The growth function as a maximum over all samples of size `m`. Only its value on a given sample is computed. A user
  can take the maximum over samples they choose.
- Parallel execution. The sizes are small by design.

## Decisions

### Labellings as integers

A labelling of `n` points is the bit pattern of an integer in `[0, 2^n)`. The private helper yields label arrays in
that order, so the all-negative labelling comes first and results are reproducible.

### Upward search for the VC dimension

The search tries `k = 1, 2, ...` and stops at the first `k` for which no `k`-subset of the pool is shattered. Every
subset of a shattered set is shattered, so no larger subset can be shattered once a size fails. A size passes as soon
as one subset is shattered, so most subsets are never tested. The answer is the VC dimension restricted to the pool,
which is a lower bound on the VC dimension of the class. The docstring says so.

Alternative considered: a downward search from `len(X_pool)`. Rejected, because it tests the largest and most expensive
subsets first.

### Reuse of the oracle

All three functions call `find_consistent` and catch `NoConsistentHypothesisError` only. Any other error propagates,
so a broken estimator is not counted as a missed labelling.

## Risks / Trade-offs

- [The cost is `C(N, k) 2^k` fits per size] → the docstring states it and the examples keep pools at ten points.
- [Catching `NoConsistentHypothesisError` in a loop could hide a bug in an estimator] → the oracle raises it only
  after a successful fit with non-zero training error, so fit failures still propagate.
