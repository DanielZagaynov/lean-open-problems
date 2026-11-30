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
| [`arxiv-2504.04478`](proofs/arxiv-2504.04478.lean): v-numbers of powers of the edge ideal of a path | Yang, Hu and Chu, Conjecture 1 of arXiv:2504.04478 | Proof. For the edge ideal `I` of the path on `n` vertices and `1 <= k <= n/2`, the v-number of `I^k` equals the v-number of the squarefree part of `I^k`; both equal `(k-1) + ceil((k-1+floor(n/2))/2)`. The conjecture was already resolved on paper by Chau, Ha, Jayanthan and Vu (arXiv:2608.26591, August 2026); this is an independent machine-checked proof by a different method (edge packings against vertex covers on the path) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/arxiv-2504.04478.lean)) | [#89643](https://github.com/lefttosolve2/open-math-agents/pull/89643) |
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
| [`mo-415359`](proofs/mo-415359.lean): do Paley tournaments always have the most Hamilton paths | Gordon Royle, MathOverflow 415359 (2022), who called it "highly plausible"; the maximum is OEIS A038375 | Disproof by counterexample at 19 vertices (this shows the Paley tournament is not the maximizer there; it does not determine the maximum): the Paley tournament on Z/19 has 1,172,695,746,915 Hamilton paths, while the circular tournament `x -> x + d`, `d = 1..9`, has 1,184,212,824,763. The Lean file contains a kernel-checked count and a proof that the count matches the definition | **Accepted and merged, 30 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-415359.lean)) | [#91335](https://github.com/lefttosolve2/open-math-agents/pull/91335) |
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
| [`oeis-a119347`](proofs/oeis-a119347.lean): records of the number of divisor-subset sums | Noe and Eldar, OEIS A119347 | A conditional statement: it assumes Coleman's conjecture on highly abundant numbers | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a119347.lean)) | [#75536](https://github.com/lefttosolve2/open-math-agents/pull/75536) |
| [`oeis-a381054`](proofs/oeis-a381054.lean): a least-multiplier sequence separates primes from composites | Baloui, OEIS A381054 | The entry says this case is answered, without giving a proof | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a381054.lean)) | [#77424](https://github.com/lefttosolve2/open-math-agents/pull/77424) |

## More results submitted on 29 Nov 2026

Each row was accepted by the project's checker before submission. "Classification" is the prover's own verdict
on the problem: an open question or conjecture that this proof settles, or a known or minor result that it only
formalizes. "Pending" means the prover's report has not arrived yet.

| Problem | Result | Classification | Status | Submission |
|---|---|---|---|---|
| [`arxiv-2011.10422`](proofs/arxiv-2011.10422.lean): An abstract conjecture implying the Crouzeix conjecture | Proof | Known or minor result (formalization) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/arxiv-2011.10422.lean)) | [#88182](https://github.com/lefttosolve2/open-math-agents/pull/88182) |
| [`arxiv-2406.02440`](proofs/arxiv-2406.02440.lean) | Proof | Known or minor result (formalization) | Awaiting | [#112184](https://github.com/lefttosolve2/open-math-agents/pull/112184) |
| [`arxiv-2601.03437`](proofs/arxiv-2601.03437.lean): Colmenarejo–Mayers completeness conjecture for the quantum k-Bruhat order | Disproof | Known or minor result (formalization) | Awaiting | [#116726](https://github.com/lefttosolve2/open-math-agents/pull/116726) |
| [`mo-101234`](proofs/mo-101234.lean) | Proof | Known or minor result (formalization) | Awaiting | [#85429](https://github.com/lefttosolve2/open-math-agents/pull/85429) |
| [`mo-161692`](proofs/mo-161692.lean): Preservation of weak pullbacks by the free category monad on reflexive graphs | Proof | Known or minor result (formalization) | Awaiting | [#117147](https://github.com/lefttosolve2/open-math-agents/pull/117147) |
| [`mo-162887`](proofs/mo-162887.lean): MathOverflow question 162887, 'Simultaneous Tridiagonalization of a given set of hermitian matrices?' (asked by dineshdileep, 2014); the formalized eq | Proof | Known or minor result (formalization) | Awaiting | [#88550](https://github.com/lefttosolve2/open-math-agents/pull/88550) |
| [`mo-196083`](proofs/mo-196083.lean): Existence of r-stable assignments of buyers to goods | Disproof | Open question or conjecture, settled | Awaiting | [#116862](https://github.com/lefttosolve2/open-math-agents/pull/116862) |
| [`mo-198162`](proofs/mo-198162.lean) | Proof | Known or minor result (formalization) | Awaiting | [#88407](https://github.com/lefttosolve2/open-math-agents/pull/88407) |
| [`mo-250356`](proofs/mo-250356.lean) | Disproof | Open question or conjecture, settled | Awaiting | [#88813](https://github.com/lefttosolve2/open-math-agents/pull/88813) |
| [`mo-270352`](proofs/mo-270352.lean): A Sylvester-Gallai theorem for graphs of polynomials of degree at most d | Proof | Open question or conjecture, settled | Awaiting | [#116419](https://github.com/lefttosolve2/open-math-agents/pull/116419) |
| [`mo-286042`](proofs/mo-286042.lean): Stationary distribution of mixture of Markov Chain with complete Markov Chain | Proof | Open question or conjecture, settled | Awaiting | [#116016](https://github.com/lefttosolve2/open-math-agents/pull/116016) |
| [`mo-2897`](proofs/mo-2897.lean): Constant Heisenberg overlap in dimension two | Proof | Known or minor result (formalization) | Awaiting | [#87269](https://github.com/lefttosolve2/open-math-agents/pull/87269) |
| [`mo-307693`](proofs/mo-307693.lean): When is Ind(C) small? | Proof | Known or minor result (formalization) | Awaiting | [#116929](https://github.com/lefttosolve2/open-math-agents/pull/116929) |
| [`mo-336103`](proofs/mo-336103.lean): The invariant `t(G)` for the symmetric group `S_3` | Proof | Known or minor result (formalization) | Awaiting | [#87363](https://github.com/lefttosolve2/open-math-agents/pull/87363) |
| [`mo-338246`](proofs/mo-338246.lean): MathOverflow question 338246, 'Complexity of representations of sets using elementary functions', Conjecture 1 (k(P) != 1), 2019, 0 answers | Proof | Open question or conjecture, settled | Awaiting | [#116875](https://github.com/lefttosolve2/open-math-agents/pull/116875) |
| [`mo-339085`](proofs/mo-339085.lean): A problem in modular roots | Proof | Known or minor result (formalization) | Awaiting | [#116223](https://github.com/lefttosolve2/open-math-agents/pull/116223) |
| [`mo-342405`](proofs/mo-342405.lean): Uniform point-contact degree bound for congruent convex planar bodies | Proof | Known or minor result (formalization) | Awaiting | [#116965](https://github.com/lefttosolve2/open-math-agents/pull/116965) |
| [`mo-355698`](proofs/mo-355698.lean): On the number of connected functional digraphs recoverable from the preimage set size structure | Disproof | Known or minor result (formalization) | Awaiting | [#115961](https://github.com/lefttosolve2/open-math-agents/pull/115961) |
| [`mo-358282`](proofs/mo-358282.lean): MO 358282: intersection of principal ideals | Disproof | Known or minor result (formalization) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-358282.lean)) | [#85753](https://github.com/lefttosolve2/open-math-agents/pull/85753) |
| [`mo-365706`](proofs/mo-365706.lean): Perfect matching in hypergraphs: tripartite, regular and unbalanced | Proof | Open question or conjecture, settled | Awaiting | [#116366](https://github.com/lefttosolve2/open-math-agents/pull/116366) |
| [`mo-365831`](proofs/mo-365831.lean): Transcendence and Mahler's method | Proof | Known or minor result (formalization) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-365831.lean)) | [#87854](https://github.com/lefttosolve2/open-math-agents/pull/87854) |
| [`mo-384700`](proofs/mo-384700.lean): Young–Fibonacci version of Nekrasov–Okounkov | Proof | Open question or conjecture, settled | Awaiting | [#116831](https://github.com/lefttosolve2/open-math-agents/pull/116831) |
| [`mo-391406`](proofs/mo-391406.lean): Inverse of the "codimension matrix" of a polytope | Proof | Known or minor result (formalization) | Awaiting | [#88393](https://github.com/lefttosolve2/open-math-agents/pull/88393) |
| [`mo-398113`](proofs/mo-398113.lean): A generalization of the Casas-Alvero conjecture (MathOverflow 398113) | Disproof | Open question or conjecture, settled | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-398113.lean)) | [#87625](https://github.com/lefttosolve2/open-math-agents/pull/87625) |
| [`mo-409374`](proofs/mo-409374.lean): The advantage in an independent binomial coin contest | Proof | Open question or conjecture, settled | Awaiting | [#87669](https://github.com/lefttosolve2/open-math-agents/pull/87669) |
| [`mo-434929`](proofs/mo-434929.lean): Compressed sensing / compressive sensing: what is the lower bound on dimension of the measurement matrix? | Proof | Known or minor result (formalization) | Awaiting | [#116429](https://github.com/lefttosolve2/open-math-agents/pull/116429) |
| [`mo-445534`](proofs/mo-445534.lean): A conjectured identity s(n, m, k) = a(n + 1, m, k) for a family of integer sequences | Proof | Known or minor result (formalization) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-445534.lean)) | [#87636](https://github.com/lefttosolve2/open-math-agents/pull/87636) |
| [`mo-452126`](proofs/mo-452126.lean): Dimension of a subspace of n x n real symmetric matrices | Proof | Open question or conjecture, settled | Awaiting | [#90592](https://github.com/lefttosolve2/open-math-agents/pull/90592) |
| [`mo-456683`](proofs/mo-456683.lean): Hankel determinants of path generating functions | Proof | Open question or conjecture, settled | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-456683.lean)) | [#84773](https://github.com/lefttosolve2/open-math-agents/pull/84773) |
| [`mo-466094`](proofs/mo-466094.lean): Growth polynomial of the finite Heisenberg group `H_3(Z/2)` | Proof | Minor | Awaiting | [#87681](https://github.com/lefttosolve2/open-math-agents/pull/87681) |
| [`mo-467195`](proofs/mo-467195.lean): A sequence linked to irrationality | Proof | Known or minor result (formalization) | Awaiting | [#88004](https://github.com/lefttosolve2/open-math-agents/pull/88004) |
| [`mo-473957`](proofs/mo-473957.lean): A nonregular pentagon whose next vertices all coincide | Proof | Known or minor result (formalization) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-473957.lean)) | [#87753](https://github.com/lefttosolve2/open-math-agents/pull/87753) |
| [`mo-480950`](proofs/mo-480950.lean): A question about decomposing root system $A_{n}$ | Disproof | Open question or conjecture, settled | Awaiting | [#116380](https://github.com/lefttosolve2/open-math-agents/pull/116380) |
| [`mo-483987`](proofs/mo-483987.lean): Does there exist a multi-valued "monotone" and "compact" map from a Boolean algebra to the "free" part of $\mathcal{P}(\kappa)$? | Disproof | Open question or conjecture, settled | Awaiting | [#116807](https://github.com/lefttosolve2/open-math-agents/pull/116807) |
| [`mo-496319`](proofs/mo-496319.lean): Uniform weights for a singleton union-closed family | Proof | Known or minor result (formalization) | Awaiting | [#87329](https://github.com/lefttosolve2/open-math-agents/pull/87329) |
| [`mo-513029`](proofs/mo-513029.lean): Is there a computable quandle whose left multiplication group is not computable? | Proof | Open question or conjecture, settled | Awaiting | [#116343](https://github.com/lefttosolve2/open-math-agents/pull/116343) |
| [`mo-515386`](proofs/mo-515386.lean): Least positive gap for hyperoperations from pentation onward | Proof | Open question or conjecture, settled | Awaiting | [#88891](https://github.com/lefttosolve2/open-math-agents/pull/88891) |
| [`mo-52635`](proofs/mo-52635.lean): maximum variance unfolding | Proof | Open question or conjecture, settled | Awaiting | [#116236](https://github.com/lefttosolve2/open-math-agents/pull/116236) |
| [`mo-82121`](proofs/mo-82121.lean): representing vine copulas | Proof | Open question or conjecture, settled | Awaiting | [#116245](https://github.com/lefttosolve2/open-math-agents/pull/116245) |
| [`mo-83714`](proofs/mo-83714.lean): Choosing distinct elements, one from each of the sets {0,...,m_i} | Proof | Known or minor result (formalization) | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/mo-83714.lean)) | [#85671](https://github.com/lefttosolve2/open-math-agents/pull/85671) |
| [`mse-100293`](proofs/mse-100293.lean): Larger tiling polyominoes for scaled L triominoes | Proof | Known or minor result (formalization) | Awaiting | [#87413](https://github.com/lefttosolve2/open-math-agents/pull/87413) |
| [`mse-104012`](proofs/mse-104012.lean): A cube-net packing within twelve squares of a 12 by 12 rectangle | Proof | Known or minor result (formalization) | Awaiting | [#87373](https://github.com/lefttosolve2/open-math-agents/pull/87373) |
| [`mse-4781908`](proofs/mse-4781908.lean): The doubled-graph reduction for two dominating sets | Proof | Known or minor result (formalization) | Awaiting | [#85490](https://github.com/lefttosolve2/open-math-agents/pull/85490) |
| [`mse-4969667`](proofs/mse-4969667.lean): A single common prime translate implies arbitrarily large translates | Proof | Known or minor result (formalization) | Awaiting | [#84207](https://github.com/lefttosolve2/open-math-agents/pull/84207) |
| [`mse-5129856`](proofs/mse-5129856.lean): Exact collision count for a one-column random Toeplitz matrix | Proof | Known or minor result (formalization) | Awaiting | [#84291](https://github.com/lefttosolve2/open-math-agents/pull/84291) |
| [`oeis-a022344`](proofs/oeis-a022344.lean): OEIS A022344: Wythoff array characteristics and Fibonacci sequence product | Proof | Open question or conjecture, settled | Awaiting | [#116914](https://github.com/lefttosolve2/open-math-agents/pull/116914) |
| [`oeis-a119485`](proofs/oeis-a119485.lean): OEIS A119485: Numbers of children for which any subset can be generated by a counting-out game | Disproof | Open question or conjecture, settled | **Accepted and merged, 30 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a119485.lean)) | [#86534](https://github.com/lefttosolve2/open-math-agents/pull/86534) |
| [`oeis-a179771`](proofs/oeis-a179771.lean): OEIS A179771: The last zero in a central column of binary trees | Proof | Open question or conjecture, settled | Awaiting | [#86804](https://github.com/lefttosolve2/open-math-agents/pull/86804) |
| [`oeis-a179776`](proofs/oeis-a179776.lean): OEIS A179776: The last zero in a central column of binary trees | Proof | Open question or conjecture, settled | Awaiting | [#86217](https://github.com/lefttosolve2/open-math-agents/pull/86217) |
| [`oeis-a216371`](proofs/oeis-a216371.lean): OEIS A216371: odd primes with one coach | Proof | Classification pending | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a216371.lean)) | [#89334](https://github.com/lefttosolve2/open-math-agents/pull/89334) |
| [`oeis-a233330`](proofs/oeis-a233330.lean): The column recurrence for OEIS A233330 | Proof | Open question or conjecture, settled | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a233330.lean)) | [#88134](https://github.com/lefttosolve2/open-math-agents/pull/88134) |
| [`oeis-a245690`](proofs/oeis-a245690.lean): OEIS A245690: smallest divisor above the least prime non-divisor, reduced mod that prime | Disproof | Open question or conjecture, settled | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a245690.lean)) | [#86365](https://github.com/lefttosolve2/open-math-agents/pull/86365) |
| [`oeis-a333406`](proofs/oeis-a333406.lean): OEIS A333406: climbing over a(n) commas meets a term with nonprime leftmost digit | Proof | Open question or conjecture, settled | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a333406.lean)) | [#84392](https://github.com/lefttosolve2/open-math-agents/pull/84392) |
| [`oeis-a349823`](proofs/oeis-a349823.lean): OEIS A349823: first differences of A230624 are eventually divisible by every power of 2 | Proof | Known or minor result (formalization) | Awaiting | [#84598](https://github.com/lefttosolve2/open-math-agents/pull/84598) |
| [`oeis-a376687`](proofs/oeis-a376687.lean): OEIS A376687: Numbers that set records in A376281 | Proof | Open question or conjecture, settled | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a376687.lean)) | [#85400](https://github.com/lefttosolve2/open-math-agents/pull/85400) |
| [`oeis-a378738`](proofs/oeis-a378738.lean): OEIS A378738: primitively abundant k with A378665(k) > A378664(k) | Proof | Open question or conjecture, settled | Awaiting | [#85416](https://github.com/lefttosolve2/open-math-agents/pull/85416) |
| [`oeis-a381228`](proofs/oeis-a381228.lean): OEIS A381228: first row of A381227 containing n | Proof | Open question or conjecture, settled | **Accepted and merged, 30 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a381228.lean)) | [#88701](https://github.com/lefttosolve2/open-math-agents/pull/88701) |
| [`oeis-a382438`](proofs/oeis-a382438.lean): OEIS A382438: non-prime-powers k all of whose rad-k residues have radical dividing k | Proof | Open question or conjecture, settled | **Accepted and merged, 29 Nov 2026** ([file in the project](https://github.com/lefttosolve2/open-math-agents/blob/main/proofs/oeis-a382438.lean)) | [#89153](https://github.com/lefttosolve2/open-math-agents/pull/89153) |
| [`oeis-a382815`](proofs/oeis-a382815.lean): OEIS A382815: records of /sin(k)^k/ | Proof | Open question or conjecture, settled | Awaiting | [#84849](https://github.com/lefttosolve2/open-math-agents/pull/84849) |
| [`mo-187168`](proofs/mo-187168.lean): Does every commutative $*$-algebra of operators on a prehilbert space have a character? | Disproof | Open question or conjecture, settled | Awaiting | [#117414](https://github.com/lefttosolve2/open-math-agents/pull/117414) |
| [`mo-353659`](proofs/mo-353659.lean): A constant term inequality for products of directional derivatives | Disproof | Open question or conjecture, settled | Awaiting | [#117869](https://github.com/lefttosolve2/open-math-agents/pull/117869) |
| [`mo-450692`](proofs/mo-450692.lean): Exponential map for the conjugation semidirect product of SL(2, ℂ) | Proof | Known or minor result (formalization) | Awaiting | [#118088](https://github.com/lefttosolve2/open-math-agents/pull/118088) |
| [`mo-504642`](proofs/mo-504642.lean) | Proof | Open question or conjecture, settled | Awaiting | [#117850](https://github.com/lefttosolve2/open-math-agents/pull/117850) |
| [`oeis-a329455`](proofs/oeis-a329455.lean): OEIS A329455: exactly three primes among the pairwise sums of five consecutive terms | Proof | Open question or conjecture, settled | Awaiting | [#117889](https://github.com/lefttosolve2/open-math-agents/pull/117889) |
| [`mo-111465`](proofs/mo-111465.lean): finite etale group scheme over a field | Proof | Known or minor result (formalization) | Awaiting | [#118773](https://github.com/lefttosolve2/open-math-agents/pull/118773) |
| [`mo-141516`](proofs/mo-141516.lean): Bits needed for the odd/even difference of edge-induced subgraphs | Disproof | Known or minor result (formalization) | Awaiting | [#119532](https://github.com/lefttosolve2/open-math-agents/pull/119532) |
| [`mo-256099`](proofs/mo-256099.lean): Is the determinant a Hochschild coboundary? | Disproof | Known or minor result (formalization) | Awaiting | [#118185](https://github.com/lefttosolve2/open-math-agents/pull/118185) |
| [`mo-286429`](proofs/mo-286429.lean): Existence of right adjoint for a certain functor from rings to bimodules | Proof | Known or minor result (formalization) | Awaiting | [#119001](https://github.com/lefttosolve2/open-math-agents/pull/119001) |
| [`mo-287282`](proofs/mo-287282.lean): Coarsely Lipschitz retractions onto cyclic subgroups | Proof | Open question or conjecture, settled | Awaiting | [#118826](https://github.com/lefttosolve2/open-math-agents/pull/118826) |
| [`mo-289016`](proofs/mo-289016.lean): Extension of Coburn's theorem on isometry and Toeplitz algebra | Proof | Known or minor result (formalization) | Awaiting | [#119502](https://github.com/lefttosolve2/open-math-agents/pull/119502) |
| [`mo-316838`](proofs/mo-316838.lean): Covering the unit 2-sphere with great circles | Proof | Open question or conjecture, settled | Awaiting | [#119489](https://github.com/lefttosolve2/open-math-agents/pull/119489) |
| [`mo-337475`](proofs/mo-337475.lean): Evaluation of terms built from finitely many primitive recursive functions | Proof | Open question or conjecture, settled | Awaiting | [#118857](https://github.com/lefttosolve2/open-math-agents/pull/118857) |
| [`mo-34826`](proofs/mo-34826.lean): Inversion of a convolution | Proof | Known or minor result (formalization) | Awaiting | [#119834](https://github.com/lefttosolve2/open-math-agents/pull/119834) |
| [`mo-369426`](proofs/mo-369426.lean): Analytic p-adic functions that take an algebraic value | Proof | Known or minor result (formalization) | Awaiting | [#120369](https://github.com/lefttosolve2/open-math-agents/pull/120369) |
| [`mo-372033`](proofs/mo-372033.lean): Dimensions in a minimal injective coresolution of a lattice projective | Disproof | Open question or conjecture, settled | Awaiting | [#118845](https://github.com/lefttosolve2/open-math-agents/pull/118845) |
| [`mo-383616`](proofs/mo-383616.lean): When are indiscrete reflection groups Coxeter groups? | Disproof | Known or minor result (formalization) | Awaiting | [#118757](https://github.com/lefttosolve2/open-math-agents/pull/118757) |
| [`mo-423552`](proofs/mo-423552.lean): Are square configurations the only critical points of the energy on the circle? | Proof | Known or minor result (formalization) | Awaiting | [#119518](https://github.com/lefttosolve2/open-math-agents/pull/119518) |
| [`mo-435493`](proofs/mo-435493.lean): Can a laser hit all the mirrors out of order? | Proof | Open question or conjecture, settled | Awaiting | [#119861](https://github.com/lefttosolve2/open-math-agents/pull/119861) |
| [`mo-440759`](proofs/mo-440759.lean): Hasse–Schmidt components and differential operators | Disproof | Open question or conjecture, settled | Awaiting | [#119850](https://github.com/lefttosolve2/open-math-agents/pull/119850) |
| [`mo-488530`](proofs/mo-488530.lean) | Disproof | Open question or conjecture, settled | Awaiting | [#118198](https://github.com/lefttosolve2/open-math-agents/pull/118198) |
| [`mo-498565`](proofs/mo-498565.lean): Most and least number of ways to extend a Latin rectangle | Proof | Known or minor result (formalization) | Awaiting | [#120359](https://github.com/lefttosolve2/open-math-agents/pull/120359) |
| [`mo-173664`](proofs/mo-173664.lean): Pursuing an abelian categorical proof of the Zassenhaus Lemma | Proof | Known or minor result (formalization) | Awaiting | [#123926](https://github.com/lefttosolve2/open-math-agents/pull/123926) |
| [`mo-248118`](proofs/mo-248118.lean): Smoothing bounded independence by padding and shuffling | Proof | Open question or conjecture, settled | Awaiting | [#124742](https://github.com/lefttosolve2/open-math-agents/pull/124742) |
| [`mo-265867`](proofs/mo-265867.lean): Checking a monad is idempotent | Proof | Open question or conjecture, settled | Awaiting | [#124481](https://github.com/lefttosolve2/open-math-agents/pull/124481) |
| [`mo-304377`](proofs/mo-304377.lean): MathOverflow 304377: Pascal's theorem for a spherical hexagon | Proof | Known or minor result (formalization) | Awaiting | [#124424](https://github.com/lefttosolve2/open-math-agents/pull/124424) |
| [`mo-315185`](proofs/mo-315185.lean): MathOverflow 315185: Which countable discrete groups have a metrisable group compactification? | Proof | Known or minor result (formalization) | Awaiting | [#123142](https://github.com/lefttosolve2/open-math-agents/pull/123142) |
| [`mo-330037`](proofs/mo-330037.lean): How to detect if an element in a completed group algebra is a unit? | Disproof | Open question or conjecture, settled | Awaiting | [#120777](https://github.com/lefttosolve2/open-math-agents/pull/120777) |
| [`mo-332031`](proofs/mo-332031.lean): Contractible Banach algebras | Proof | Open question or conjecture, settled | Awaiting | [#124774](https://github.com/lefttosolve2/open-math-agents/pull/124774) |
| [`mo-346533`](proofs/mo-346533.lean): MathOverflow 346533, 'Pairs not at maximal distance in compact set' (asked 2019-11-20; still 0 answers; statement PR #123243 by parker-spec) | Disproof | Open question or conjecture, settled | Awaiting | [#124460](https://github.com/lefttosolve2/open-math-agents/pull/124460) |
| [`mo-415040`](proofs/mo-415040.lean): Binary unions are effective in abelian categories | Proof | Known or minor result (formalization) | Awaiting | [#124316](https://github.com/lefttosolve2/open-math-agents/pull/124316) |
| [`mo-435068`](proofs/mo-435068.lean): Coupled one-dimensional Allen-Cahn system | Proof | Open question or conjecture, settled | Awaiting | [#121284](https://github.com/lefttosolve2/open-math-agents/pull/121284) |
| [`mo-455347`](proofs/mo-455347.lean): Are infinite loops possible in the game Prodway? | Proof | Open question or conjecture, settled | Awaiting | [#124571](https://github.com/lefttosolve2/open-math-agents/pull/124571) |
| [`mo-456170`](proofs/mo-456170.lean): MathOverflow 456170: Conjugate actions and isomorphic Zappa–Szép products | Disproof | Known or minor result (formalization) | Awaiting | [#124980](https://github.com/lefttosolve2/open-math-agents/pull/124980) |
| [`mo-95849`](proofs/mo-95849.lean): Component probabilities in the uniform labelled random graph | Proof | Known or minor result (formalization) | Awaiting | [#121233](https://github.com/lefttosolve2/open-math-agents/pull/121233) |
| [`oeis-a330569`](proofs/oeis-a330569.lean): OEIS A330569: bottom facet heights of the Conant gasket | Proof | Known or minor result (formalization) | Awaiting | [#124334](https://github.com/lefttosolve2/open-math-agents/pull/124334) |
| [`oeis-a372288`](proofs/oeis-a372288.lean): A372288. Eventual ones in the Jacobsthal-digit array | Proof | Known or minor result (formalization) | Awaiting | [#123998](https://github.com/lefttosolve2/open-math-agents/pull/123998) |
| [`mo-159968`](proofs/mo-159968.lean): Smallest planar point set with genuinely different hierarchical clusterings | Proof | Open question or conjecture, settled | Awaiting | [#125202](https://github.com/lefttosolve2/open-math-agents/pull/125202) |
| [`mo-187588`](proofs/mo-187588.lean) | Proof | Known or minor result (formalization) | Awaiting | [#125372](https://github.com/lefttosolve2/open-math-agents/pull/125372) |
| [`mo-204613`](proofs/mo-204613.lean): The scalar `c x c = n_x c` for a Young symmetrizer | Proof | Open question or conjecture, settled | Awaiting | [#125032](https://github.com/lefttosolve2/open-math-agents/pull/125032) |
| [`mo-370111`](proofs/mo-370111.lean): Perimeter points in triangle | Proof | Open question or conjecture, settled | Awaiting | [#126050](https://github.com/lefttosolve2/open-math-agents/pull/126050) |
| [`mo-448562`](proofs/mo-448562.lean): MathOverflow 448562: $f(x)\equiv 0\pmod p$ has a solution if and only if the Artin symbol $\sigma_p$ fix some root of $f$? | Disproof | Known or minor result (formalization) | Awaiting | [#127073](https://github.com/lefttosolve2/open-math-agents/pull/127073) |
| [`oeis-a327035`](proofs/oeis-a327035.lean): OEIS A327035 | Proof | Known or minor result (formalization) | Awaiting | [#126489](https://github.com/lefttosolve2/open-math-agents/pull/126489) |
| [`oeis-a193138`](proofs/oeis-a193138.lean): OEIS A193138 | Proof | Known or minor result (formalization) | Awaiting | [#127287](https://github.com/lefttosolve2/open-math-agents/pull/127287) |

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
