VERDICT: PROVED

**Result.** g(N) = N: ln(1/ε*_N) = N − O(1) = (1 + o(1))·N, and ε*_N = Θ(e^{−N}).

**The two bounds as proved (proof.md).** For every N ≥ 3, with H_n = 1 + 1/2 + … + 1/n:

  e^{−N}  <  e^{−N}/(1 − (N+1)e^{−N})  ≤  ε*_N  ≤  e^{1+H_{N−1}−N}/(N−1)  ≤  e^{2−N}.

So N − 2 ≤ ln(1/ε*_N) < N for every N ≥ 3.

- **Upper bound** (proof.md Part A, Theorem A). An explicit mechanism M_N, the same for every marginal F, proved DSIC and ex-post IR, whose revenue satisfies R(v) ≥ v̄ − ε_N·(1 − v̄) at every bid profile v ∈ [0,1]^N (v̄ = average bid), with ε_N = e^{1+H_{N−1}−N}/(N−1). Taking expectations, its guarantee is at least E_F[v] − ε_N·E_F[1 − v] for every marginal F and every joint law with marginals F. M_N is not standard: bidders below the top win with positive probability. In it, each bidder holds each lower bid as a price with probability 1/(N·k), k being that bid's rank among the others, which sells every non-top bid at its own value with total probability 1/N; the top bidder also gets probability 1/N at the second-highest bid z and buys the rest along a price schedule in which his probability grows like (1/N)·ln(bid − z).
- **Lower bound** (proof.md Part B, Theorem B). For every N ≥ 2 and every DSIC, ex-post IR mechanism, including one designed knowing F: let F be the equal-revenue law on [e^{−N}, 1] (P(v ≥ s) = e^{−N}/s, atom e^{−N} at 1) and let the values be independent. Then expected revenue is at most P(max value = 1) ≤ N·e^{−N}, while E_F[v] = (N+1)·e^{−N}; so a loss ε needs ε ≥ e^{−N}/(1 − (N+1)e^{−N}) > e^{−N}.

**Sharper statements: what is proved and what is not.**
- Proved: ln(1/ε*_N) = N − c_N with 0 < c_N ≤ 1 + H_{N−1} − ln(N−1) ≤ 2 and limsup c_N ≤ 1 + γ_E ≈ 1.577 (γ_E Euler's constant). The term after N is a bounded constant: there is no ln N term. Equivalently 1 < ε*_N·e^N ≤ e^{1+H_{N−1}}/(N−1), which decreases from about 6.09 at N = 3 to its limit, about 4.841.
- Proved: the loss of M_N is exactly ε_N, and the second-price auction's loss is exactly 1/(N−1). For N = 2, ε*_2 = 1.
- Not proved (unknown): whether ε*_N·e^N converges and to what value in [1, 4.841]; the optimal mechanism for any N ≥ 3.

**Sizes.** N = 3: 0.0894 ≤ ε*_3 ≤ 0.3033 (lower bound from Theorem B at δ = 0.1166; the closed form e^{−N}/(1 − (N+1)e^{−N}) gives 0.0621). N = 10: 4.54e−5 ≤ ε*_10 ≤ 2.33e−4, against 1/9 for the second-price auction.

**How far this is checked.** The author read both proofs line by line three times; one independent fresh-context referee re-derived every lemma and tested its own implementation of M_N, and reported no blocker (page review/referee.md). All of these are the same model family; no human and no other model has refereed the proof. The programs are finite tests and prove nothing for general N.

**Where to look.** proof.md has every definition, lemma and proof; it cites no outside result. The programs (pages src/verify_exact.py.md, src/check_mechanism.py.md, src/lower_bound_numbers.py.md, each with its output page) are evidence only. The separate check is documented in review/referee.md.

ANSWER: SETTLED
