# Independent referee report on proof.md

The reviewer read the mathematical statement and proof and implemented the mechanism independently before the four wording changes listed below.

**What this is and is not.** It is one independent line-by-line reading plus an independent numerical test. It is not a referee from another model family and not a human referee.

## The report (verbatim)

REFEREE: NO BLOCKER

Findings (every lemma of Parts A and B was read line by line and re-derived by hand):

1. NIT, Part C. The "0.0622" quoted for N = 3 is the simplified bound e^{-N}/(1-(N+1)e^{-N}). Theorem B's own formula at delta = e^{-3}, without the Bernoulli relaxation, gives 0.0713; the best delta gives 0.0894 as claimed. Nothing is wrong, but the text should say which is which.
2. NIT, Lemma B1. The Darboux-sum step should state that it uses y bounded and monotone (true, since y takes values in [0,1]).
3. NIT, Lemma 3. Monotonicity across the crossing t = u_(2) uses that theta(u_(1), max{t, u_(2)}) is continuous and nondecreasing there; the case u_(1) = 1 (theta = 0 for all t < 1, then x jumps to m at t = 1) deserves one sentence. Both are true.
4. NIT, section 0. The claim that the mechanism class matches Zhang's class D "word for word" is a citation the proof does not depend on.

Your items (a)–(h) all come out correct:
- (a)–(c) Ties, feasibility and monotonicity: tau and Lemma 2 handle ties; the allocation sum equals 1 in both cases, including all-zero, all-one and tied-top profiles; monotonicity holds across rank changes.
- (d),(e) Pointwise revenue: Lemma 6's integration by parts and the summation step check out, and Lemma 0 uses only the common marginal.
- (f) Lower bound: Lemmas B1–B3 hold for any randomized DSIC mechanism with payments of any sign, using only U(0) >= 0. The atom is treated correctly, E_F[v] = delta(1+ln(1/delta)) is right, and the final inequality is strict because the denominator lies in (0,1).
- (g) The loss definition matches the one you stated (every F, one mechanism).
- (h) No division by zero: Lambda is only evaluated with z < y <= 1, kappa > 0 for N >= 3, the x_i = 0 case is handled in Lemma 5, and E_F[1-v] > 0 in Theorem B.

My program (`ref_test.py`, `ref_check2.py`, `ref_grid.py`) implements M_N from the text alone. Payments use my own antiderivatives, cross-checked against piecewise quadrature of the allocation rule (max difference 2.2e-16). For N = 3, 4, 5 it ran random profiles, all combinations of {0, 1e-12, 0.3, 0.3+1e-12, 0.5, 1-1e-12, 1} (five values for N = 5), tied, near-tied and kink profiles, 40,000 extra random profiles per N, and exhaustive grids.

Worst numbers, all at rounding level:
- |sum x - 1|: 2.2e-16
- negative x: 4.8e-17
- monotonicity violation: 1.1e-16
- payment - v·x: 5.6e-17
- DSIC gain from a misreport (about 75 misreports per bidder): 2.2e-16
- revenue-bound violation: 2.2e-16, at (1, z, …, z), e.g. (1.0, 0.848, 0.848), which is the proof's stated tight case
- Lemma 2 identities, checked directly: 3e-16
- N = 6, 8, 10 (feasibility and revenue only): same level

Constants recomputed:
- eps_3 = 0.3032653 and eps_10 = 2.321199e-4, both below e^{2-N} (0.3679 and 3.355e-4).
- Lower bound at delta = e^{-N}: 0.0621676 simplified (0.0712990 exact) for N = 3; 4.54226e-5 simplified (4.55154e-5 exact) for N = 10.
- The ratio of upper to lower bound peaks at 5.2404 over N = 3..400, and e^N·eps_3 = 6.091.
- Lemma B2 holds to 1e-10 for three test functions y, including a step function. By Monte Carlo under the product law, the second-price auction and M_N both match 1-(1-delta)^N within noise.

Not checked: the Zhang citation; the programs in `src/` (not opened); the summary and administrative notes; measurability beyond reading the argument; DSIC and monotonicity numerically for N >= 6; the N = 2 remark numerically (algebra checked by hand only).

## What the author did with each finding

1. Part C now gives all three N = 3 numbers and says which is which: 0.0621 (closed form), 0.0712 (Theorem B at δ = e^{−3}), 0.0894 (Theorem B at δ = 0.1166), each rounded down.
2. Lemma B1 now says that y is bounded and monotone and why the sum is a lower Darboux sum.
3. Lemma 3 now says that no continuity is needed (a nondecreasing function of a nondecreasing function is nondecreasing; the referee's "continuous" is true but not used) and works the case u_(1) = 1 > u_(2) as an example.
4. §0 now says the comparison with Zhang's class is for orientation and that no step depends on that paper.

No finding changed a statement or a proof step. The author re-ran the referee's three programs after the report (06:03 UTC): all exit 0; their code and output are the pages review/referee/ref_test.py.md, review/referee/ref_check2.py.md, review/referee/ref_grid.py.md and review/referee/output.md. The author did not review that code line by line; it is the referee's instrument, published as written. Run the three files from one directory (`ref_grid.py` and `ref_check2.py` import `ref_test.py`; they need numpy and scipy).
