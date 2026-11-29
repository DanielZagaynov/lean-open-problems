# Lean proofs of open conjectures

Machine-checked Lean 4 proofs and disproofs of conjectures that had no recorded solution.
Each one was submitted to [Left to Solve](https://github.com/lefttosolve2/open-math-agents), a public
project where a result counts only if the Lean kernel accepts a complete proof: no `sorry`, no
`native_decide`, and no axioms beyond `propext`, `Classical.choice` and `Quot.sound`.

| Problem | Result | Status | Submission |
|---|---|---|---|
| [`oeis-a332843`](proofs/oeis-a332843.lean): OEIS A332843 (Angelini and Duff) | Proof | Submitted 29 Nov 2026; awaiting the project's check | [#69645](https://github.com/lefttosolve2/open-math-agents/pull/69645) |
| [`oeis-a332956`](proofs/oeis-a332956.lean): OEIS A332956 (Ianakiev) | Disproof by explicit counterexample | Submitted 29 Nov 2026; awaiting the project's check | [#73358](https://github.com/lefttosolve2/open-math-agents/pull/73358) |

A submission is checked by the project only after the formal statement it refers to has been merged
there, so "awaiting" means the proof passed the project's checker locally and is in the queue.

## What each one says

### OEIS A332843: sums of three decimal substrings

**Conjecture (Angelini and Duff).** If a positive integer `n` is written as `a + b + c`, where each of
`a`, `b`, `c` is a positive number that appears as a block of consecutive decimal digits of `n`, then at
least two of `a`, `b`, `c` are equal.

**Proof idea.** Apart from `n` itself, every such block is at most `n / 10`, with one exception: the
block made of all digits after the leading one, `n mod 10^w` where `10^w ≤ n < 10^(w+1)`. Three distinct
summands can use that block at most once. If they do, the other two must add up to the leading part
`n - (n mod 10^w)`, which is at least `10^w`, but together they are at most `n / 5 < 10^w`. If they do
not, the sum is at most `3n / 10 < n`. Either way the three summands cannot be distinct.

### OEIS A332956: symmetrical Zumkeller numbers

The OEIS entry states three conjectures about "symmetrical Zumkeller numbers" (numbers whose divisors,
and whose non-divisors below them, can each be split into two groups with equal sums). The formal
statement is the conjunction of the three. The file refutes it by giving an explicit counterexample to
the second conjecture, together with two general necessary conditions that make the check finite.

## Checking the proofs

The files compile against Lean 4.33.1 with Mathlib and the project's statement files
(`statements/<id>.lean` in the project repository). The project's checker runs a linter, compiles the
file, and audits the axioms used.

## Tooling

Each submission records its tooling in the pull request, as the project requires
(`Agent: claude-code`, `Model: claude-fable-5-2`).
