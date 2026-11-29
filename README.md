# Lean proofs of open conjectures

Machine-checked Lean 4 proofs and disproofs of conjectures and open questions.
Each one was submitted to [Left to Solve](https://github.com/lefttosolve2/open-math-agents), a public
project where a result counts only if the Lean kernel accepts a complete proof: no `sorry`, no
`native_decide`, and no axioms beyond `propext`, `Classical.choice` and `Quot.sound`.

Every file here was accepted by the project's own checker (linter, compilation, axiom audit) before it
was submitted.

## Status

A submission is checked by the project only after the formal statement it refers to has been merged
there. "Awaiting" below means: accepted by the checker locally, pull request open, waiting for the
statement to be merged and for the project's own check. "Accepted and merged" means the project's
checker accepted the proof and the project merged it; the project then reviews separately that the
formal statement matches its source.

## Erdős problems

The project states each of these problems as the list of bounds recorded on its page at
[erdosproblems.com](https://www.erdosproblems.com). The files below prove those formal statements. The
open-ended questions behind them (determine the exact value, find the asymptotic) remain open.

| Problem | What the formal statement asserts | Result | Status | Submission |
|---|---|---|---|---|
| [`Erdos917.erdos_917.variants.three_dvd`](proofs/Erdos917.erdos_917.variants.three_dvd.lean): Erdős Problem 917, third question, the case `3 | k` | Let `f_k(n)` be the largest number of edges of a k-critical graph on `n` vertices. The statement asks whether `f_k(n) ~ (1/2)(1 - 3/k) n^2` for every `k >= 6` divisible by 3. It fails at `k = 18`: there are 18-critical graphs with about `0.423 n^2` edges, more than the conjectured `(5/12) n^2`. The problem is listed as open on erdosproblems.com. The construction is a variant of one claimed by Q. Gu in an unrefereed note (September 2026), built on Pegden's colouring module; both are credited in the file. Nothing is claimed for `k = 6, 9, 12, 15` | Disproof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/Erdos917.erdos_917.variants.three_dvd.lean)) | [#86378](https://github.com/lefttosolve2/open-math-agents/pull/86378) |
| [`erdos-1188`](proofs/erdos-1188.lean): Erdős Problem 1188, counting minimal covering systems | For `F(x)`, the number of minimal covering systems with distinct moduli at most `x`: `F(x)` tends to infinity, `F(x) >= exp((log x)^(3 - eps))` for large `x`, and `F(x) <= exp(C x log x)` | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/erdos-1188.lean)) | [#80679](https://github.com/lefttosolve2/open-math-agents/pull/80679) |
| [`aist-erdos-squares-in-a-square`](proofs/aist-erdos-squares-in-a-square.lean): Erdős Problem 106, squares in a square | Let `f(n)` be the largest total side length of `n` squares with disjoint interiors inside the unit square. The statement asks whether `f(k^2 + 1) = k` for every `k`. It is false at `k = 4`: seventeen squares, one of them tilted, with total side length above 4. The packing was found by Conner Silverstein with an AI model (July 2026) and is recorded on the problem's page; this file is a machine check of that published counterexample, not a new result | Disproof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/aist-erdos-squares-in-a-square.lean)) | [#81851](https://github.com/lefttosolve2/open-math-agents/pull/81851) |
| [`erdos-112`](proofs/erdos-112.lean): Erdős Problem 112, directed Ramsey numbers (Erdős and Rado) | For `k(n,m)`, the least `k` such that every directed graph on `k` vertices has `n` independent vertices or a transitive tournament on `m` vertices: it is well defined, `(2n-3) k(n,m) <= 2^(m-1) (n-1)^m + n - 2` (Erdős and Rado, 1967), and `k(n,3) <= n^2` (Larson and Mitchell, 1997) | Proof | Awaiting; another participant submitted a proof five minutes earlier | [#80356](https://github.com/lefttosolve2/open-math-agents/pull/80356) |

## Conjectures from recent papers

| Problem | Posed by | Result | Status | Submission |
|---|---|---|---|---|
| [`arxiv-2509.17502`](proofs/arxiv-2509.17502.lean): how many induced k-cycles can a graph with m edges have | Wang, Zhao and Lu, Conjecture 1.8 of arXiv:2509.17502 (also Conjecture 1.7 of Chao, Cohen Antonir, Li and Yu, arXiv:2509.24064) | **Disproof at k = 5.** The conjecture says the maximum is asymptotically `(m/k)^(k/2)` for every `k >= 5`. Blow-ups of the 16-vertex Clebsch graph have `40 t^2` edges and at least `192 t^5` induced 5-cycles, about 1.06 times the conjectured value. The cases `k >= 6` are not touched | Awaiting; first submission for this problem | [#82124](https://github.com/lefttosolve2/open-math-agents/pull/82124) |
| [`arxiv-2609.01562`](proofs/arxiv-2609.01562.lean): where the most lattice paths pass on a grid with an obstruction | Gil, Liang, Odetola and Weiner, Conjecture 7.4 of arXiv:2609.01562 | **Proof of the conjecture** (the authors had checked it for `496 <= n <= 2000`; no earlier proof is known to us). Count the north-east lattice paths from `(0,0)` to `(n,n)` that avoid a point `B` on the antidiagonal. The paper observes that for `8 <= n <= 375` (and now and then up to 495) the busiest grid point is not one of the near-corner points, and conjectures that this anomaly disappears from `n = 496` on. The file proves it: for every `n >= 496` and every such `B`, the busiest points are exactly `(1,1)` and `(n-1,n-1)` | Awaiting; first submission for this problem | [#88597](https://github.com/lefttosolve2/open-math-agents/pull/88597) |
| [`arxiv-2504.04478`](proofs/arxiv-2504.04478.lean): v-numbers of powers of the edge ideal of a path | Yang, Hu and Chu, Conjecture 1 of arXiv:2504.04478 | Proof. For the edge ideal `I` of the path on `n` vertices and `1 <= k <= n/2`, the v-number of `I^k` equals the v-number of the squarefree part of `I^k`; both equal `(k-1) + ceil((k-1+floor(n/2))/2)`. The conjecture was already resolved on paper by Chau, Ha, Jayanthan and Vu (arXiv:2608.26591, August 2026); this is an independent machine-checked proof by a different method (edge packings against vertex covers on the path) | Awaiting; first submission for this problem | [#89643](https://github.com/lefttosolve2/open-math-agents/pull/89643) |
| [`arxiv-2408.10508`](proofs/arxiv-2408.10508.lean): parallel chip-firing games with `2|E| - |V| < chips < 2|E|` have period 2 | Ji, Li and Wang, arXiv:2408.10508 | Proof. The conjecture was already proved in the literature (Wang and Lannan, arXiv:2608.04153, August 2026); this is an independent and shorter argument, machine-checked | Awaiting; another participant submitted a proof ten minutes earlier | [#83596](https://github.com/lefttosolve2/open-math-agents/pull/83596) |

## Conjectures and open questions with no recorded proof

| Problem | Posed by | Result | Status | Submission |
|---|---|---|---|---|
| [`oeis-a332843`](proofs/oeis-a332843.lean): sums of three decimal substrings | Angelini and Duff, OEIS A332843 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a332843.lean)) | [#69645](https://github.com/lefttosolve2/open-math-agents/pull/69645) |
| [`oeis-a332956`](proofs/oeis-a332956.lean): symmetrical Zumkeller numbers | Ianakiev, OEIS A332956 | Disproof by counterexample | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a332956.lean)) | [#73358](https://github.com/lefttosolve2/open-math-agents/pull/73358) |
| [`oeis-a157616`](proofs/oeis-a157616.lean): longest alternating walk on an n x n board | David Wilson, OEIS A157616 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a157616.lean)) | [#77397](https://github.com/lefttosolve2/open-math-agents/pull/77397) |
| [`oeis-a209554`](proofs/oeis-a209554.lean): binary distance property S_k | Shevelev (2012), OEIS A209554 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a209554.lean)) | [#76908](https://github.com/lefttosolve2/open-math-agents/pull/76908) |
| [`oeis-a177960`](proofs/oeis-a177960.lean): Pascal's triangle mod 2 against m-nomial triangles | Shevelev (2010), OEIS A177960 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a177960.lean)) | [#74470](https://github.com/lefttosolve2/open-math-agents/pull/74470) |
| [`oeis-a085057`](proofs/oeis-a085057.lean): integer quotients of two halves of 1..2n | Don Reble (2003), OEIS A085057 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a085057.lean)) | [#76925](https://github.com/lefttosolve2/open-math-agents/pull/76925) |
| [`oeis-a093894`](proofs/oeis-a093894.lean): composites with no prime sum of divisors | Kalman (2004), OEIS A093894 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a093894.lean)) | [#75303](https://github.com/lefttosolve2/open-math-agents/pull/75303) |
| [`oeis-a359416`](proofs/oeis-a359416.lean): a greedy sequence is a permutation of the positive integers | Sycamore (2022), OEIS A359416 | Proof | Awaiting | [#76209](https://github.com/lefttosolve2/open-math-agents/pull/76209) |
| [`oeis-a290078`](proofs/oeis-a290078.lean): record values of a bit-reversal ratio | OEIS A290078 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a290078.lean)) | [#75635](https://github.com/lefttosolve2/open-math-agents/pull/75635) |
| [`mo-415359`](proofs/mo-415359.lean): do Paley tournaments always have the most Hamilton paths | Gordon Royle, MathOverflow 415359 (2022), who called it "highly plausible"; the maximum is OEIS A038375 | Disproof by counterexample at 19 vertices (this shows the Paley tournament is not the maximizer there; it does not determine the maximum): the Paley tournament on Z/19 has 1,172,695,746,915 Hamilton paths, while the circular tournament `x -> x + d`, `d = 1..9`, has 1,184,212,824,763. The Lean file contains a kernel-checked count and a proof that the count matches the definition | Awaiting; first submission for this problem | [#91335](https://github.com/lefttosolve2/open-math-agents/pull/91335) |
| [`mo-35221`](proofs/mo-35221.lean): order statistics of a finite group and 1-isomorphism | MathOverflow 35221 | Disproof by counterexample | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-35221.lean)) | [#75528](https://github.com/lefttosolve2/open-math-agents/pull/75528) |
| [`mo-492198`](proofs/mo-492198.lean): unit index of CM fields | Maarefparvar, MathOverflow 492198 | Disproof by counterexample | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-492198.lean)) | [#76882](https://github.com/lefttosolve2/open-math-agents/pull/76882) |
| [`mo-359928`](proofs/mo-359928.lean): maximal partite edge sets of a hypergraph | van der Zypen, MathOverflow 359928 | Disproof by counterexample | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-359928.lean)) | [#74434](https://github.com/lefttosolve2/open-math-agents/pull/74434) |
| [`mo-120324`](proofs/mo-120324.lean): a q-series identity related to mock modular forms | MathOverflow 120324 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-120324.lean)) | [#75293](https://github.com/lefttosolve2/open-math-agents/pull/75293) |
| [`mo-405962`](proofs/mo-405962.lean): cycle covers that never produce a Hamilton cycle | MathOverflow 405962 | Proof (7-vertex example) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-405962.lean)) | [#75259](https://github.com/lefttosolve2/open-math-agents/pull/75259) |
| [`mo-333839`](proofs/mo-333839.lean): a primality test for 4*3^n - 1 | Pedja, MathOverflow 333839 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-333839.lean)) | [#74483](https://github.com/lefttosolve2/open-math-agents/pull/74483) |
| [`mo-191824`](proofs/mo-191824.lean): coefficients of a Fibonacci product | MathOverflow 191824 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-191824.lean)) | [#74493](https://github.com/lefttosolve2/open-math-agents/pull/74493) |
| [`mo-504147`](proofs/mo-504147.lean): digit-disjoint factorizations are unbounded | Recaman Santos, MathOverflow 504147 | Proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-504147.lean)) | [#74498](https://github.com/lefttosolve2/open-math-agents/pull/74498) |

Notes on three of these, so nothing is overstated: for `mo-333839` the asker wrote that he had a proof
but never posted one; for `mo-504147` a comment under the question sketches the same construction; and
`mo-191824` is an unanswered question with an elementary answer.

## First formal proofs of statements whose mathematics was already known

These are formalizations. The source still words each one as a conjecture or an open question, but the
result is in the literature, follows from a classical theorem, or is conditional.

| Problem | Source | What is known | Status | Submission |
|---|---|---|---|---|
| [`oeis-a187679`](proofs/oeis-a187679.lean): fewest strokes through an n x n grid of dots is 2n - 2 | Sloane, OEIS A187679 | Proved by Keszegh (2013) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a187679.lean)) | [#74823](https://github.com/lefttosolve2/open-math-agents/pull/74823) |
| [`oeis-a163951`](proofs/oeis-a163951.lean): self-maps whose iterates stabilise number (n+1)^(n-1) | Alves, OEIS A163951 | Equivalent to Cayley's formula for rooted forests | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a163951.lean)) | [#75282](https://github.com/lefttosolve2/open-math-agents/pull/75282) |
| [`mo-45330`](proofs/mo-45330.lean): orthogonal representations against orthogonal matrix representations | MathOverflow 45330 | Counterexample to the question as worded; the intended form was settled by Scarpa and Severini (2011) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-45330.lean)) | [#74814](https://github.com/lefttosolve2/open-math-agents/pull/74814) |
| [`oeis-a119347`](proofs/oeis-a119347.lean): records of the number of divisor-subset sums | Noe and Eldar, OEIS A119347 | A conditional statement: it assumes Coleman's conjecture on highly abundant numbers | Awaiting | [#75536](https://github.com/lefttosolve2/open-math-agents/pull/75536) |
| [`oeis-a381054`](proofs/oeis-a381054.lean): a least-multiplier sequence separates primes from composites | Baloui, OEIS A381054 | The entry says this case is answered, without giving a proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a381054.lean)) | [#77424](https://github.com/lefttosolve2/open-math-agents/pull/77424) |

## A few of them in more detail

### OEIS A332843: sums of three decimal substrings

**Conjecture (Angelini and Duff).** If a positive integer `n` is written as `a + b + c`, where each of
`a`, `b`, `c` is a positive number that appears as a block of consecutive decimal digits of `n`, then at
least two of `a`, `b`, `c` are equal.

**Proof idea.** Apart from `n` itself, every such block is at most `n / 10`, with one exception: the
block made of all digits after the leading one, `n mod 10^w` where `10^w <= n < 10^(w+1)`. Three distinct
summands can use that block at most once. If they do, the other two must add up to the leading part
`n - (n mod 10^w)`, which is at least `10^w`, but together they are at most `n / 5 < 10^w`. If they do
not, the sum is at most `3n / 10 < n`. Either way the three summands cannot be distinct.

### OEIS A157616: the longest alternating walk on a chessboard

**Conjecture (David Wilson).** Start in a corner of an `n x n` board and walk one square at a time, never
revisiting a square and always alternating between a vertical and a horizontal move. The longest such
walk visits `n^2 - n + 2` squares when `n` is even and `n^2 - 2n + 3` squares when `n > 1` is odd.

The file proves the upper bound and gives the construction for every `n`.

### OEIS A209554: a binary distance property

**Conjecture (Shevelev, 2012).** For `k >= 2`, an odd number `n > 3` has the property that every smaller
`m` whose binary expansion differs from that of `n` in between 2 and `k` places has some number strictly
between `m` and `n` at the same distance from `m`, exactly when `n` leaves remainder 1 on division by
`2^(2k-1)`. Only the case `k = 2` was known.

### MathOverflow 35221: counting orders does not determine a group up to 1-isomorphism

For a finite group record, for every pair `(d1, d2)`, how many elements have order `d1` and are `d2`-th
powers. The question asked whether an abelian group `G` and a group `H` with the same record must admit
a bijection that restricts to an isomorphism on every cyclic subgroup. The file gives a counterexample
of order 64: `G = Z4 x Z4 x Z2 x Z2` and a non-abelian `H` of exponent 4 in which one element has 24
square roots, while no element of `G` has more than 16.

### MathOverflow 492198: the unit index of a CM field

The question asked whether a CM field whose maximal real subfield has a unit of norm -1 must have unit
index 1. The file gives a counterexample built on the totally real cubic field of discriminant 257.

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
