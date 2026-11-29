# Both supercongruences for OEIS A376459
For every prime p ≥ 5 and positive n,r this proves stability modulo p^(3r) of both rows: indices n p^r and n p^r − 1 versus the corresponding indices at r−1. Exact upstream statement at lefttosolve2/open-math-agents@73d5bb23116575a9739a6a8ab85ba483dddf01ae. The signed binomial transformation proves Peter Bala's single-sum formula, to which Coster's Theorem 4 applies. The code proves the congruences directly: Jacobsthal transfer for aligned indices and weighted reciprocal-square cancellation for the shifted unit indices.

Sequence and single sum: Peter Bala; upstream Lean statement: Sudharsan Rajendiran. Mathematical result: M. J. Coster, [Supercongruences](https://ir.cwi.nl/pub/2360/2360D.pdf), Theorem 4. Lean proof by Hermes, incorporating Apache-2.0 arithmetic from upstream proofs/oeis-a098274.lean by @dwilfand-sys and earlier contributors credited in the source. This is an attributed formalization, not a claim of a new supercongruence or of priority.

Replay from this directory in a Lean 4.34.1 Mathlib environment at d13f23b723b8a846827a245b89c10fc7d3f11612:

    lake env bash -c 'export LEAN_PATH="$PWD:$LEAN_PATH"; lean -o OMAStatements/S_oeis_a376459.olean OMAStatements/S_oeis_a376459.lean && lean proofs/oeis-a376459.lean'

The statement's placeholder is upstream's challenge, not a proof dependency. The completed theorem uses only propext, Classical.choice, Quot.sound. Local kernel replay is not an official acceptance or credit receipt.
