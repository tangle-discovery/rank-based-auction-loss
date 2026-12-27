# Proof: e^{−N} < ε*_N ≤ e^{1+H_{N−1}−N}/(N−1), hence ln(1/ε*_N) = N − O(1)

Everything below is proved in this page; no step is cited to another paper. The programs listed in §4 are evidence and arithmetic only; no step of a proof depends on them.

Notation: H_n = 1 + 1/2 + … + 1/n, H_0 = 0. ln is the natural logarithm. For a profile v ∈ [0,1]^N, v̄ = (1/N)·Σ_i v_i and v_{−i} is v without coordinate i. x^+ = max{x, 0}.

## 0. Setting and statement

**Mechanisms.** N bidders, values v = (v_1,…,v_N) ∈ [0,1]^N. A (direct, possibly randomized) mechanism is a pair of Borel maps

- x = (x_1,…,x_N): [0,1]^N → [0,1]^N with Σ_i x_i(v) ≤ 1 (x_i(v) is the probability that bidder i gets the object),
- p = (p_1,…,p_N): [0,1]^N → R^N (p_i(v) is bidder i's expected payment; any sign is allowed).

It is **DSIC** if v_i·x_i(v) − p_i(v) ≥ v_i·x_i(v_i', v_{−i}) − p_i(v_i', v_{−i}) for all i, v, v_i', and **ex-post IR** if v_i·x_i(v) − p_i(v) ≥ 0 for all i, v. This is the class of direct mechanisms of Zhang (arXiv:2105.04697, §2.4: q: V → [0,1]^N, t: V → R^N, Σ_i q_i ≤ 1 and the same two inequalities), as read from that paper's text in this run; the comparison is for orientation only, and no step below depends on that paper. By the revelation principle for dominant strategies it covers indirect mechanisms as well.

**Guarantee and loss.** Revenue R(v) = Σ_i p_i(v). For a probability law F on [0,1], Π(F) is the set of laws π on [0,1]^N all of whose N one-dimensional marginals equal F. The guarantee of a mechanism M at F is G(M,F) = inf_{π∈Π(F)} E_π[R(v)]. M has loss ε ≥ 0 if G(M,F) ≥ E_F[v] − ε·E_F[1 − v] for every F. ε*_N is the infimum of the losses of all DSIC, ex-post IR mechanisms for N bidders.

**Theorem.** For every N ≥ 3,

  e^{−N}  <  e^{−N}/(1 − (N+1)e^{−N})  ≤  ε*_N  ≤  e^{1+H_{N−1}−N}/(N−1)  ≤  e^{2−N}.

Consequently N − 2 ≤ ln(1/ε*_N) < N for all N ≥ 3, so ln(1/ε*_N) = N − O(1) = (1 + o(1))·N: **g(N) = N**, and ε*_N = Θ(e^{−N}).

- Upper bound (Part A, Theorem A): one explicit mechanism M_N that does not use F, with R(v) ≥ v̄ − ε_N(1 − v̄) at every profile v, ε_N = e^{1+H_{N−1}−N}/(N−1).
- Lower bound (Part B, Theorem B): one explicit marginal F and one explicit joint law in Π(F) at which every DSIC, ex-post IR mechanism, even one designed knowing F and that joint law, earns too little. The lower bound holds for every N ≥ 2.

Two readings of the problem are covered at once. If "a mechanism" must be one mechanism for all F (the definition above), M_N is such a mechanism. If the designer may choose a different mechanism for each known F, the upper bound still holds (use M_N for every F) and the lower bound still holds (it is proved at a single F against all mechanisms). Likewise for individual rationality: M_N can be run so that no bidder ever pays more than his value in any realization (Lemma 5), and the lower bound only uses IR in expectation over the mechanism's randomness, the weaker requirement.

## Part A. Upper bound

### A.1 A pointwise criterion

**Lemma 0.** If a mechanism satisfies R(v) ≥ v̄ − ε(1 − v̄) for every v ∈ [0,1]^N, it has loss ε.

Proof. Let F be a law on [0,1] and π ∈ Π(F). Each v_i has law F under π, so E_π[v̄] = E_F[v]. Taking expectations, E_π[R] ≥ E_π[v̄] − ε(1 − E_π[v̄]) = E_F[v] − ε·E_F[1 − v]. This holds for every π ∈ Π(F), hence for the infimum. ∎

### A.2 The rank rule

Fix one bidder, his bid t ∈ [0,1], and the others' bids u ∈ [0,1]^{N−1}, sorted u_(1) ≥ u_(2) ≥ … ≥ u_(N−1). Put

  a = a(t) = #{k : u_k > t},  r = r(t) = #{k : u_k = t}  (so a + r ≤ N − 1).

For integers a ≥ 0, r ≥ 1 define

  τ(0, r) = 1/N,  τ(a, r) = (1/N)·[1 − (a/(r+1))·Σ_{i=a}^{a+r} 1/i]  (a ≥ 1),

and the **rank mass**

  m(t; u) = (1/N)·(H_{N−1} − H_{a+r}) + 1[r ≥ 1]·τ(a, r).

In words: sort the others' bids; a bidder holds the k-th highest of the others' bids as a price with probability 1/(Nk) if that bid is strictly below his own, and he holds his own bid as a price with probability τ(a, r) if he is tied with r others while a others are strictly above. A bid that is the n-th highest of all N bids (n ≥ 2, no ties) is then held by the n − 1 bidders above it, each with probability 1/(N(n−1)): it is sold with total probability 1/N at exactly its own value.

**Lemma 1.** (i) For a ≥ 0, r ≥ 1: 0 ≤ τ(a, r) ≤ (H_{a+r} − H_a)/N.
(ii) For every u: (1/N)(H_{N−1} − H_{a(t)+r(t)}) ≤ m(t; u) ≤ (1/N)(H_{N−1} − H_{a(t)}); m(·; u) is nondecreasing on [0,1]; 0 ≤ m ≤ M* := H_{N−1}/N; and m(t; u) = M* whenever t > u_(1).

Proof. (i) a = 0: τ = 1/N and H_r ≥ 1. a ≥ 1: each of the r + 1 terms of Σ_{i=a}^{a+r} 1/i is at most 1/a, so the sum is at most (r+1)/a and τ ≥ 0. Let S = H_{a+r} − H_a = Σ_{i=a+1}^{a+r} 1/i, so Σ_{i=a}^{a+r} 1/i = S + 1/a and N·τ = 1 − (a/(r+1))(S + 1/a) = r/(r+1) − a·S/(r+1). Then N·τ ≤ S ⇔ r/(r+1) ≤ S·(a+r+1)/(r+1) ⇔ S ≥ r/(a+r+1), which holds because each of the r terms of S is at least 1/(a+r).
(ii) The two-sided bound is (i) when r ≥ 1 and an equality on the left when r = 0 (then also H_{a+r} = H_a). If t < t', every other bid that is ≥ t' is > t, so a(t') + r(t') ≤ a(t) and m(t'; u) ≥ (1/N)(H_{N−1} − H_{a(t')+r(t')}) ≥ (1/N)(H_{N−1} − H_{a(t)}) ≥ m(t; u). The bounds 0 ≤ m ≤ H_{N−1}/N follow from a + r ≤ N − 1 and a ≥ 0. If t > u_(1) then a = r = 0 and m = H_{N−1}/N. ∎

**Base payment.** b(t; u) := t·m(t; u) − ∫_0^t m(s; u) ds.

**Lemma 1'.** b(t; u) = (1/N)·Σ_{k: u_(k) < t} u_(k)/k + 1[r(t) ≥ 1]·t·τ(a(t), r(t)), and 0 ≤ b(t; u) ≤ t·m(t; u).

Proof. For s different from every u_k, r(s) = 0 and the positions k with u_(k) < s are exactly k = a(s)+1, …, N−1, so m(s; u) = (1/N)(H_{N−1} − H_{a(s)}) = (1/N)Σ_{k: u_(k) < s} 1/k. This holds for all but finitely many s, so ∫_0^t m(s; u) ds = (1/N)Σ_{k: u_(k) < t} (t − u_(k))/k. Also t·m(t; u) = (t/N)Σ_{k: u_(k) < t} 1/k + 1[r ≥ 1]·t·τ(a, r), because the positions with u_(k) < t are k = a+r+1, …, N−1. Subtract. b ≥ 0 because every term is ≥ 0 (Lemma 1(i)), and b ≤ t·m because m ≥ 0. ∎

**Lemma 2 (accounting).** For a profile v let v* = max_i v_i and k* = #{i : v_i = v*}. Write m_i = m(v_i; v_{−i}), b_i = b(v_i; v_{−i}). Then

  Σ_i m_i = 1 − 1[k* = 1]/N  and  Σ_i b_i = v̄ − 1[k* = 1]·v*/N.

Proof. Let L_1 > L_2 > … > L_q be the distinct values in v, with multiplicities k_1, …, k_q, and K_s = k_1 + … + k_s (K_0 = 0, K_q = N). A bidder at level s has a = K_{s−1} and r = k_s − 1, so a + r = K_s − 1. Consider a level s' > s (lower value). Among the other N − 1 bids seen by our bidder, K_{s'−1} − 1 are strictly above L_{s'}, so the bids at level s' occupy the sorted positions k = K_{s'−1}, …, K_{s'} − 1. Put g(s') = (1/N)·Σ_{k=K_{s'−1}}^{K_{s'}−1} 1/k = (1/N)(H_{K_{s'}−1} − H_{K_{s'−1}−1}) (defined for s' ≥ 2, where K_{s'−1} ≥ 1). Then, by the definition of m and Lemma 1', for a bidder at level s:

  m_i = Σ_{s' > s} g(s') + 1[k_s ≥ 2]·τ(K_{s−1}, k_s − 1),  b_i = Σ_{s' > s} L_{s'}·g(s') + 1[k_s ≥ 2]·L_s·τ(K_{s−1}, k_s − 1)

(the first sum telescopes to (1/N)(H_{N−1} − H_{K_s − 1})). Now sum over all bidders and collect the weight that falls on each level s'. A level s' ≥ 2 gets K_{s'−1}·g(s') from the K_{s'−1} bidders above it, plus k_{s'}·τ(K_{s'−1}, k_{s'} − 1) from its own bidders if k_{s'} ≥ 2.
- If k_{s'} ≥ 2: by the definition of τ with a = K_{s'−1} ≥ 1 and r + 1 = k_{s'}, k_{s'}·τ = (1/N)[k_{s'} − K_{s'−1}·Σ_{i=K_{s'−1}}^{K_{s'}−1} 1/i] = k_{s'}/N − K_{s'−1}·g(s'). Total weight: k_{s'}/N.
- If k_{s'} = 1: g(s') = 1/(N·K_{s'−1}), so the weight is K_{s'−1}·g(s') = 1/N = k_{s'}/N.

Level 1 gets k_1·τ(0, k_1 − 1) = k_1/N if k_1 ≥ 2, and 0 if k_1 = 1. Hence Σ_i m_i = (1/N)Σ_{s'≥2} k_{s'} + 1[k_1 ≥ 2]·k_1/N = 1 − 1[k_1 = 1]/N, and Σ_i b_i = (1/N)Σ_{s'≥2} k_{s'}L_{s'} + 1[k_1 ≥ 2]·k_1L_1/N = v̄ − 1[k_1 = 1]·L_1/N. Here k_1 = k* and L_1 = v*. ∎

So the rank rule alone sells with total probability 1 − 1/N and collects exactly v̄ − v*/N when the top bid is unique: it misses only the top bidder's own share. The mechanism below gives the missing 1/N to the top bidder at the second-highest bid, and adds a logarithmic price schedule above it.

### A.3 The mechanism M_N (N ≥ 3)

Constants: M* = H_{N−1}/N, κ = 1 − 1/N − M* = (N − 1 − H_{N−1})/N, γ = e^{−Nκ} = e^{1+H_{N−1}−N}. For N ≥ 3, H_{N−1} < N − 1, so κ > 0 and 0 < γ < 1.

For 0 ≤ z < y ≤ 1 let Λ(y, z) = (1/N)·max{0, ln((y − z)/(γ(1 − z)))}, and Λ(y, z) = 0 for y ≤ z. Let θ(y, z) = 1 − Λ(y, z)/κ.

**Lemma 2'.** (i) 0 ≤ Λ ≤ κ, so θ ∈ [0, 1]. (ii) For fixed z, Λ(y, z) is nondecreasing in y. (iii) For fixed y, Λ(y, z) is nonincreasing in z ∈ [0, 1], so θ(y, z) is nondecreasing in z. (iv) Λ(y, z) = 0 iff y ≤ z + γ(1 − z).

Proof. For z < y ≤ 1 we have 0 < (y − z)/(1 − z) ≤ 1, so ln((y − z)/(γ(1 − z))) ≤ ln(1/γ) = Nκ: (i). (ii) is clear. (iii): for z < y, d/dz[(y − z)/(1 − z)] = (y − 1)/(1 − z)^2 ≤ 0, and Λ = 0 ≤ Λ(y, z') for z ≥ y > z'. (iv): the logarithm is ≤ 0 iff y − z ≤ γ(1 − z). ∎

**Allocation.** A bidder with bid t facing the others' bids u, whose two highest are u_(1) ≥ u_(2), gets the object with probability

- x(t; u) = θ(u_(1), max{t, u_(2)})·m(t; u)  if t < u_(1),
- x(t; u) = m(t; u)  if t = u_(1),
- x(t; u) = M* + 1/N + Λ(t, u_(1))  if t > u_(1).

**Payment.** p(t; u) = t·x(t; u) − ∫_0^t x(s; u) ds.

M_N is x_i(v) = x(v_i; v_{−i}), p_i(v) = p(v_i; v_{−i}). It is symmetric and does not use F. x is a Borel function of (t, u) (it is built from order statistics, counting functions, max and ln on Borel pieces), and so is p (Tonelli, x being bounded and Borel).

In words: a unique highest bidder with bid t above the second-highest bid z gets the base probability M* + 1/N at price z, plus extra probability Λ(t, z), which grows like (1/N)·ln(t − z) and reaches the total 1 exactly at t = 1. Whatever extra probability the top bidder takes is removed proportionally (factor θ) from the lower bidders' rank masses.

**Lemma 3.** For every u, x(·; u) is nondecreasing on [0,1] with values in [0,1].

Proof. On {t < u_(1)}: max{t, u_(2)} is nondecreasing in t, so θ(u_(1), max{t, u_(2)}) is nondecreasing in t (Lemma 2'(iii): a nondecreasing function of a nondecreasing function; no continuity is needed, and the crossing t = u_(2) needs no separate case) with values in [0,1]; m(·; u) is nondecreasing with values in [0, M*] (Lemma 1); a product of two nonnegative nondecreasing functions is nondecreasing. At t = u_(1): x = m(u_(1); u) ≥ m(s; u) ≥ x(s; u) for every s < u_(1). On {t > u_(1)}: x = M* + 1/N + Λ(t, u_(1)) ≥ M* ≥ m(u_(1); u), it is nondecreasing in t (Lemma 2'(ii)), and it is at most M* + 1/N + κ = 1. (Example of the boundary case u_(1) = 1 > u_(2): for t < 1, Λ(1, z) = κ for every z < 1, so θ = 0 and x(t; u) = 0, and x(1; u) = m(1; u) ≥ 0; the argument above covers it.) ∎

**Lemma 4 (feasibility).** Σ_i x_i(v) = 1 for every v ∈ [0,1]^N.

Proof. Case B (k* ≥ 2: the top bid is tied). A top bidder has t = u_(1), so x_i = m_i. A lower bidder has t < u_(1) = u_(2) = v*, so max{t, u_(2)} = u_(1), Λ(u_(1), u_(1)) = 0, θ = 1 and x_i = m_i. By Lemma 2, Σ_i x_i = Σ_i m_i = 1.
Case A (k* = 1). Name the bidders so that v_1 > v_2 ≥ v_j for all j ≥ 3. Bidder 1 has t = v_1 > u_(1) = v_2: x_1 = M* + 1/N + Λ(v_1, v_2). A bidder j ≥ 2 sees u_(1) = v_1 > v_j and max{v_j, u_(2)} = v_2 (if v_j = v_2 then u_(2) ≤ v_2 = v_j; otherwise u_(2) = v_2 > v_j). So x_j = θ·m_j with θ = θ(v_1, v_2) = 1 − Λ(v_1, v_2)/κ. By Lemma 2, Σ_i m_i = 1 − 1/N, and m_1 = M* (Lemma 1(ii)), so Σ_{j≥2} m_j = κ. Hence Σ_i x_i = M* + 1/N + Λ + (1 − Λ/κ)·κ = M* + 1/N + κ = 1. ∎

**Lemma 5.** M_N is DSIC and ex-post IR, and 0 ≤ p_i(v) ≤ v_i·x_i(v). It can be implemented so that in every realization the winner pays at most his bid and the losers pay nothing.

Proof. Fix i and v_{−i} = u, and write x(·) = x(·; u), nondecreasing by Lemma 3. A bidder with value t who bids t' gets expected utility t·x(t') − p(t'; u) = (t − t')·x(t') + ∫_0^{t'} x(s) ds. If t' ≤ t this is ≤ ∫_0^{t'} x + ∫_{t'}^{t} x = ∫_0^t x, because x(s) ≥ x(t') on [t', t]. If t' > t it is ∫_0^t x + ∫_t^{t'} x − (t' − t)·x(t') ≤ ∫_0^t x, because x(s) ≤ x(t') on [t, t']. Bidding t gives exactly ∫_0^t x(s) ds ≥ 0. So truth-telling is a dominant strategy and utility is nonnegative. p = t·x(t) − ∫_0^t x ≥ 0 because x(s) ≤ x(t) on [0, t], and p ≤ t·x(t) because x ≥ 0. Implementation: draw the winner with probabilities x_i(v) (they sum to 1), charge the winner p_i(v)/x_i(v) ≤ v_i (when x_i(v) > 0; p_i(v) = 0 when x_i(v) = 0), and charge losers nothing; expected payments are p_i(v). ∎

### A.4 Revenue at every profile

**Lemma 6.** For every v ∈ [0,1]^N: in Case B (tied top bid), R(v) ≥ v̄; in Case A (unique top bid, v_(2) the second-highest bid), R(v) ≥ v̄ − γ(1 − v_(2))/N.

Proof. Step 0 (a comparison). Let i be a bidder, u = v_{−i}, c ∈ [0, 1]. Suppose x(s; u) ≤ c·m(s; u) for all s < v_i and x(v_i; u) = c·m_i. Then

  p_i(v) = v_i·x(v_i; u) − ∫_0^{v_i} x(s; u) ds ≥ c·[v_i·m_i − ∫_0^{v_i} m(s; u) ds] = c·b_i.  (★)

Case B. For a lower bidder (v_i < v*): for every s ≤ v_i we have s < u_(1) = u_(2), so θ(u_(1), max{s, u_(2)}) = θ(u_(1), u_(1)) = 1 and x(s; u) = m(s; u). For a top bidder (v_i = v* = u_(1)): x(s; u) = θ·m(s; u) ≤ m(s; u) for s < v_i, and x(v_i; u) = m_i. So (★) applies with c = 1 to every bidder, and by Lemma 2 (k* ≥ 2), R = Σ_i p_i ≥ Σ_i b_i = v̄.

Case A. Name the bidders so that v_1 > v_2 ≥ v_j (j ≥ 3). Put Λ = Λ(v_1, v_2), θ = 1 − Λ/κ, t_0 = v_2 + γ(1 − v_2). Note v_2 < v_1 ≤ 1.

Lower bidders j ≥ 2. Bidder j sees u_(1) = v_1. For s ≤ v_j: s < u_(1) and max{s, u_(2)} ≤ max{v_j, u_(2)} = v_2 (shown in Lemma 4), so by Lemma 2'(iii) θ(v_1, max{s, u_(2)}) ≤ θ(v_1, v_2) = θ, with equality at s = v_j. Thus x(s; u) ≤ θ·m(s; u) for s < v_j and x(v_j; u) = θ·m_j: by (★), p_j ≥ θ·b_j.

Top bidder 1. He sees u = v_{−1} with u_(1) = v_2. For s < v_2: x(s; u) = θ(·)·m(s; u) ≤ m(s; u). For v_2 < s ≤ v_1: x(s; u) = M* + 1/N + Λ(s, v_2). Since m(s; u) = M* for s > v_2 (Lemma 1(ii)), b_1 = v_1M* − ∫_0^{v_2} m(s; u) ds − (v_1 − v_2)M*, i.e. ∫_0^{v_2} m(s; u) ds = v_2M* − b_1. Therefore

  p_1 = v_1(M* + 1/N + Λ) − ∫_0^{v_2} x(s; u) ds − ∫_{v_2}^{v_1} (M* + 1/N + Λ(s, v_2)) ds
    ≥ v_1(M* + 1/N + Λ) − (v_2M* − b_1) − (v_1 − v_2)(M* + 1/N) − ∫_{v_2}^{v_1} Λ(s, v_2) ds
    = b_1 + v_2/N + v_1Λ − ∫_{v_2}^{v_1} Λ(s, v_2) ds.

Claim: v_1Λ − ∫_{v_2}^{v_1} Λ(s, v_2) ds = v_2Λ + (v_1 − t_0)^+/N. If v_1 ≤ t_0, then Λ(s, v_2) = 0 for all s ≤ v_1 (Lemma 2'(iv)), Λ = 0 and both sides are 0. If v_1 > t_0, then on [t_0, v_1] Λ(s, v_2) = (1/N)·ln((s − v_2)/(γ(1 − v_2))) is continuously differentiable with derivative 1/(N(s − v_2)), it vanishes at s = t_0 and on [v_2, t_0], and integration by parts gives

  ∫_{t_0}^{v_1} Λ(s, v_2) ds = v_1Λ − ∫_{t_0}^{v_1} s/(N(s − v_2)) ds = v_1Λ − (v_1 − t_0)/N − (v_2/N)·ln((v_1 − v_2)/(t_0 − v_2)) = v_1Λ − (v_1 − t_0)/N − v_2Λ,

using s/(s − v_2) = 1 + v_2/(s − v_2) and t_0 − v_2 = γ(1 − v_2). This proves the claim, so

  p_1 ≥ b_1 + v_2/N + v_2Λ + (v_1 − t_0)^+/N.

Sum. Let B = Σ_{j≥2} b_j. By Lemma 2 (k* = 1), B = v̄ − v_1/N − b_1. By Lemma 1', b_j ≤ v_j·m_j ≤ v_2·m_j, and Σ_{j≥2} m_j = κ (Lemma 4), so B ≤ v_2κ and θ·B = B − (Λ/κ)·B ≥ B − v_2Λ. Hence

  R = p_1 + Σ_{j≥2} p_j ≥ b_1 + v_2/N + v_2Λ + (v_1 − t_0)^+/N + B − v_2Λ = v̄ − [(v_1 − v_2) − (v_1 − t_0)^+]/N.

If v_1 ≥ t_0 the bracket equals t_0 − v_2 = γ(1 − v_2); if v_1 < t_0 it equals v_1 − v_2 < γ(1 − v_2). So R ≥ v̄ − γ(1 − v_2)/N. ∎

**Theorem A.** For N ≥ 3, M_N is DSIC and ex-post IR, and R(v) ≥ v̄ − ε_N·(1 − v̄) for every v ∈ [0,1]^N, where

  ε_N = γ/(N − 1) = e^{1+H_{N−1}−N}/(N − 1) ≤ e^{2−N}.

Hence M_N has loss ε_N for every marginal F and every joint law with marginals F, and ε*_N ≤ ε_N.

Proof. DSIC and IR: Lemma 5. Case B: R ≥ v̄ ≥ v̄ − ε_N(1 − v̄). Case A: all bidders but the top one bid at most v_(2), and the top one at most 1, so 1 − v̄ = (1/N)Σ_i (1 − v_i) ≥ (N − 1)(1 − v_(2))/N, i.e. γ(1 − v_(2))/N ≤ (γ/(N − 1))(1 − v̄); apply Lemma 6. Lemma 0 turns the pointwise bound into loss ε_N. Finally H_{N−1} ≤ 1 + ln(N − 1), so e^{1+H_{N−1}−N}/(N − 1) ≤ e^{2−N}. ∎

Remark (the bound for M_N is exact). At v = (1, z, …, z) with z < 1 every inequality in Lemma 6 is an equality (b_j = z·m_j, v_1 = 1 > t_0), so R(v) = v̄ − γ(1 − z)/N = v̄ − ε_N(1 − v̄). The uniform law on the N cyclic shifts of this profile has marginal F = (1/N)·δ_1 + ((N−1)/N)·δ_z and gives M_N (symmetric) expected revenue E_F[v] − ε_N·E_F[1 − v]. So the loss of M_N is exactly ε_N; improving the upper bound needs a different mechanism.

Remark (second price). The second-price auction has R(v) = v_(2) ≥ v̄ − (1 − v_(2))/N ≥ v̄ − (1 − v̄)/(N − 1), and the same cyclic law shows its loss is exactly 1/(N − 1). M_N replaces 1/(N − 1) by e^{1+H_{N−1}−N}/(N − 1); it is not standard (lower bidders win with positive probability).

## Part B. Lower bound for every DSIC, ex-post IR mechanism (N ≥ 2)

Fix δ ∈ (0, 1). Let F_δ be the equal-revenue law on [δ, 1]: P(v ≥ s) = min{1, δ/s} for s ∈ (0, 1]. It has density δ/s² on [δ, 1) (total mass 1 − δ) and an atom of mass δ at 1. Its mean is E_{F_δ}[v] = ∫_0^1 P(v ≥ s) ds = δ + ∫_δ^1 (δ/s) ds = δ(1 + ln(1/δ)). The joint law is the product π_δ = F_δ^{⊗N} (independent values). Its marginals are F_δ, so π_δ ∈ Π(F_δ).

**Lemma B1 (envelope inequality).** Let (x, p) be DSIC and ex-post IR. Fix i and v_{−i} and let y(s) = x_i(s, v_{−i}). Then y is nondecreasing on [0,1] and, for every s ∈ [0,1],

  p_i(s, v_{−i}) ≤ s·y(s) − ∫_0^s y(r) dr.

Proof. Let U(s) = s·y(s) − p_i(s, v_{−i}). DSIC for value s against the report s' says U(s) ≥ s·y(s') − p_i(s', v_{−i}) = U(s') + (s − s')·y(s'). Adding this to the same inequality with s and s' exchanged gives (s − s')(y(s) − y(s')) ≥ 0: y is nondecreasing and takes values in [0,1], so it is bounded and monotone, hence Riemann integrable, and its lower Darboux sums converge to its integral. For a partition 0 = s_0 < s_1 < … < s_n = s, summing U(s_k) − U(s_{k−1}) ≥ (s_k − s_{k−1})·y(s_{k−1}) gives U(s) − U(0) ≥ Σ_k (s_k − s_{k−1})·y(s_{k−1}), a lower Darboux sum of y (y(s_{k−1}) is the infimum of y on [s_{k−1}, s_k] because y is nondecreasing), which tends to ∫_0^s y as the mesh tends to 0. Ex-post IR at value 0 gives U(0) ≥ 0. So U(s) ≥ ∫_0^s y, which is the claim. ∎

**Lemma B2 (equal-revenue identity).** Let y: [0,1] → [0,1] be Borel and let v have law F_δ. Then

  E[v·y(v) − ∫_0^v y(r) dr] = δ·y(1) − ∫_0^δ y(r) dr ≤ δ·y(1).

Proof. E[v·y(v)] = δ·y(1) + ∫_δ^1 (δ/s²)·s·y(s) ds = δ·y(1) + δ∫_δ^1 y(s)/s ds. By Tonelli, ∫_δ^1 (δ/s²)·∫_0^s y(r) dr ds = ∫_0^1 y(r)·[∫_{max{r,δ}}^1 δ/s² ds] dr = ∫_0^1 y(r)·δ(1/max{r, δ} − 1) dr = (1 − δ)∫_0^δ y + δ∫_δ^1 y(r)/r dr − δ∫_δ^1 y. Adding the atom's part δ∫_0^1 y: E[∫_0^v y] = δ∫_0^1 y + (1 − δ)∫_0^δ y + δ∫_δ^1 y(r)/r dr − δ∫_δ^1 y = ∫_0^δ y + δ∫_δ^1 y(r)/r dr. Subtract. ∎

**Proposition B3.** For every DSIC, ex-post IR mechanism, E_{π_δ}[R(v)] ≤ P_{π_δ}(max_i v_i = 1) = 1 − (1 − δ)^N ≤ Nδ.

Proof. By IR, p_i(v) ≤ v_i·x_i(v) ≤ 1, so each E[p_i] is well defined in [−∞, 1] and Tonelli/Fubini applies to 1 − p_i ≥ 0. Fix i and v_{−i}, and y(s) = x_i(s, v_{−i}) (Borel, nondecreasing). Integrating Lemma B1 over s with law F_δ and using Lemma B2,

  ∫ p_i(s, v_{−i}) dF_δ(s) ≤ δ·y(1) = δ·x_i(1, v_{−i}).

Under π_δ, v_i is independent of v_{−i} and P(v_i = 1) = δ, so integrating over v_{−i}: E[p_i(v)] ≤ δ·E[x_i(1, v_{−i})] = E[x_i(v)·1{v_i = 1}]. Summing over i, E[R] ≤ E[Σ_i x_i(v)·1{v_i = 1}] ≤ E[1{max_i v_i = 1}·Σ_i x_i(v)] ≤ P(max_i v_i = 1) = 1 − (1 − δ)^N, and (1 − δ)^N ≥ 1 − Nδ (Bernoulli). ∎

(This is Myerson's bound for independent values, written out: the virtual value of F_δ is 0 below 1 and 1 at the atom. The second-price auction attains it; see the program output.)

**Theorem B.** Let N ≥ 2 and let M be any DSIC, ex-post IR mechanism with loss ε. Then for every δ ∈ (0,1) with δ(1 + ln(1/δ)) < 1 (i.e. every δ ∈ (0,1)),

  ε ≥ [δ(1 + ln(1/δ)) − (1 − (1 − δ)^N)] / [1 − δ(1 + ln(1/δ))].

With δ = e^{−N}: ε ≥ e^{−N}/(1 − (N + 1)e^{−N}) > e^{−N}. Hence ε*_N ≥ e^{−N}/(1 − (N + 1)e^{−N}) > e^{−N}.

Proof. Loss ε at F = F_δ and Proposition B3 give E_F[v] − ε·E_F[1 − v] ≤ G(M, F_δ) ≤ E_{π_δ}[R] ≤ 1 − (1 − δ)^N. Here E_F[v] = δ(1 + ln(1/δ)) < 1 for δ < 1 (the function δ ↦ δ(1 − ln δ) is increasing on (0,1) with limit 1), so E_F[1 − v] > 0 and we can divide. For δ = e^{−N}: E_F[v] = (N + 1)e^{−N}, 1 − (1 − δ)^N ≤ Ne^{−N}, numerator ≥ e^{−N}, denominator 1 − (N + 1)e^{−N} ∈ (0, 1) (as (N+1)e^{−N} ≤ 3e^{−2} < 1 for N ≥ 2). The bound holds for every mechanism's loss, hence for the infimum. ∎

Remark (N = 2, a side result). For N = 2 let δ = 1 − η → 1: E_F[v] = 1 − η²/2 + O(η³), 1 − (1 − δ)² = 1 − η², so the right side of Theorem B tends to 1 and ε*_2 ≥ 1. The second-price auction has R = min{v_1, v_2} ≥ v_1 + v_2 − 1 = v̄ − (1 − v̄), loss 1. So ε*_2 = 1: with two bidders the loss constant does not improve on the second-price auction, and the exponential gain starts at N = 3.

## Part C. What is proved and what is not

Proved (N ≥ 3): e^{−N} < e^{−N}/(1 − (N+1)e^{−N}) ≤ ε*_N ≤ e^{1+H_{N−1}−N}/(N − 1) ≤ e^{2−N}. Therefore

- ln(1/ε*_N) = N − c_N with 0 < c_N ≤ 1 + H_{N−1} − ln(N − 1) ≤ 2, and limsup c_N ≤ 1 + γ_E ≈ 1.577 (γ_E = Euler's constant). First order: g(N) = N. The next term of ln(1/ε*_N) is a bounded constant, not a multiple of ln N or of any growing function.
- 1 < ε*_N·e^N ≤ e^{1+H_{N−1}}/(N − 1), and the right side decreases in N from 6.09 at N = 3 to its limit e^{1+γ_E} ≈ 4.841. (H_n − ln n is decreasing, because H_{n+1} − ln(n+1) − (H_n − ln n) = 1/(n+1) − ln(1 + 1/n) < 0, and its limit is γ_E by definition; with H_1 − ln 1 = 1 this also gives H_{N−1} ≤ 1 + ln(N − 1), used in Theorem A.)
- The ratio of the two proved bounds, U_N/L_N with U_N = e^{1+H_{N−1}−N}/(N − 1) and L_N = e^{−N}/(1 − (N+1)e^{−N}), is at most 5.25 for every N ≥ 3. It equals [e^{1+H_{N−1}}/(N − 1)]·(1 − (N+1)e^{−N}). For N = 3, …, 7 this is 4.879, 5.149, 5.238, 5.241, 5.212 (direct evaluation, rounded up; table in the program output). For N ≥ 8 it is below e^{1+H_{N−1}}/(N − 1) ≤ e^{1+H_7}/7 < 5.20 by the monotonicity just shown.
- For each fixed N, Theorem B holds for every δ, and a δ other than e^{−N} can give a larger lower bound: for N = 3 the formula of Theorem B gives ε*_3 ≥ 0.0712 at δ = e^{−3} and ε*_3 ≥ 0.0894 at δ = 0.1166, while the closed form e^{−N}/(1 − (N+1)e^{−N}) = 0.0621 is the weaker value obtained after relaxing 1 − (1 − δ)^N to Nδ (all three rounded down). Numerically the gain factor falls to 1 as N grows (table in the program output); that limit statement is an observation, not proved here, and nothing depends on it.

Not proved, stated as unknown:
- whether ε*_N·e^N converges, and its limit or limit points in [1, 4.841];
- the optimal mechanism for any N ≥ 3. M_N is not claimed optimal; its loss is exactly ε_N (remark after Theorem A), so closing the constant from above needs a different mechanism, and closing it from below needs a joint law other than the independent equal-revenue law (for that law the second-price auction already attains Proposition B3);
- anything about marginals with unbounded support, or about benchmarks other than E_F[v] − ε·E_F[1 − v].

## 4. Programs and outputs (evidence only)

- page `src/lower_bound_numbers.py.md` and its output page `src/lower_bound_numbers.py.out.md`: checks the identity of Lemma B2 numerically, compares Proposition B3 with the second-price auction under π_δ, and prints both bounds for N up to 200.
- page `src/check_mechanism.py.md` and its output page `src/check_mechanism.py.out.md`: implements M_N from the definitions of A.2–A.3 (payments by numerically integrating the allocation rule, not by the formulas of the proof) and tests feasibility (Lemma 4), monotonicity (Lemma 3), IR and DSIC on a deviation grid (Lemma 5), the revenue bound of Lemma 6 and the exactness remark, on random, tied, near-tied and boundary profiles; it also shows that two deliberately broken variants fail.

- page `src/verify_exact.py.md` and its output page `src/verify_exact.py.out.md`: exact rational arithmetic (Python `fractions`, standard library only). For N = 3, …, 9 and every tie pattern of the N bids it checks Lemma 1, Lemma 1' (with b computed from its definition as an exact integral of a step function), both identities of Lemma 2, and the two identities m_top = M*, Σ_{lower} m_j = κ from which Lemma 4 follows for every value of Λ. One deliberately wrong tie weight is shown to fail.

Run each with `python3 <file>` (Python 3; the first two need scipy, the third only the standard library). Each program exits with an error if a check fails. The checks are finite tests: they support the lemmas for the N and profiles tried and prove nothing for general N; the proofs above do that.
