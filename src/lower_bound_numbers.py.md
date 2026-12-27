# src/lower_bound_numbers.py

```python
# Numbers for Part B (lower bound) and the table of both bounds.
# Run: python3 lower_bound_numbers.py      (needs scipy)
# Evidence and arithmetic only; the proof is in proof.md.
import math, random
from scipy.integrate import quad

def H(n): return sum(1.0 / i for i in range(1, n + 1))

# ---- 1. Lemma B2: E[v*y(v) - int_0^v y] = delta*y(1) - int_0^delta y  under the equal-revenue law F_delta
def lhs(y, delta, breaks):
    pts = sorted(set([0.0, delta, 1.0] + [b for b in breaks if 0 < b < 1]))
    def Y(s):  # int_0^s y
        tot = 0.0
        for lo, hi in zip(pts[:-1], pts[1:]):
            if lo >= s: break
            tot += quad(y, lo, min(hi, s), epsabs=1e-13, epsrel=1e-13)[0]
        return tot
    atom = delta * (y(1.0) - Y(1.0))
    dens = 0.0
    for lo, hi in zip(pts[:-1], pts[1:]):
        if hi <= delta: continue
        dens += quad(lambda s: (delta / s**2) * (s * y(s) - Y(s)), max(lo, delta), hi, epsabs=1e-12, epsrel=1e-12, limit=200)[0]
    return atom + dens, delta * y(1.0) - Y(delta)

random.seed(7)
worst = 0.0
tests = 0
for delta in [0.5, 0.1, math.exp(-3), math.exp(-6)]:
    for trial in range(6):
        cs = sorted(random.random() for _ in range(3)); hs = sorted(random.random() for _ in range(4))
        k = random.choice([0.5, 1, 2, 5])
        def y(s, cs=cs, hs=hs, k=k):   # nondecreasing: a step function times a power, with a jump at 1
            base = hs[sum(1 for c in cs if s >= c)]
            return 0.5 * base + 0.3 * s**k + (0.2 if s >= 1.0 else 0.0)
        a, b = lhs(y, delta, cs)
        worst = max(worst, abs(a - b)); tests += 1
print("Lemma B2 identity: %d random nondecreasing y, max |LHS - RHS| = %.2e" % (tests, worst))
assert worst < 1e-8, "Lemma B2 identity FAILED"

# ---- 2. Proposition B3 on known mechanisms under the product law F_delta^N
def spa_revenue(N, delta):   # E[second highest] for iid F_delta
    def tail(s):
        G = 1.0 - delta / s
        return 1.0 - G**N - N * G**(N - 1) * (1.0 - G)
    return delta + quad(tail, delta, 1.0, epsabs=1e-14, epsrel=1e-12, limit=400)[0]
print("\nProp B3 under iid F_delta, delta = e^-N:   bound = P(max v = 1) = 1-(1-delta)^N")
print(" N   E_F[v]        second-price rev  price-1 lottery rev  bound         bound - SPA")
for N in [2, 3, 4, 6, 8, 12]:
    d = math.exp(-N)
    Ev = d * (1 + math.log(1 / d)); spa = spa_revenue(N, d); bound = 1 - (1 - d)**N
    post1 = bound      # sell at price 1 to a uniformly chosen bidder with value 1: revenue = P(max v = 1)
    assert spa <= bound + 1e-12, "Prop B3 violated by second-price"
    print("%2d   %.6e  %.6e      %.6e         %.6e  %.3e" % (N, Ev, spa, post1, bound, bound - spa))

# ---- 3. The two proved bounds
def lower(N, d=None):
    d = math.exp(-N) if d is None else d
    Ev = d * (1 + math.log(1 / d))
    pmax = -math.expm1(N * math.log1p(-d))      # P(max v = 1) = 1-(1-d)^N, computed without cancellation
    return (Ev - pmax) / (1 - Ev)
def lower_best(N):   # best delta for the same argument: grid on ln(delta), then two refinements
    lo, hi = -N - 4.0, -1e-3
    for _ in range(3):
        ts = [lo + (hi - lo) * j / 4000 for j in range(4001)]
        j = max(range(4001), key=lambda j: lower(N, math.exp(ts[j])))
        lo, hi = ts[max(j - 1, 0)], ts[min(j + 1, 4000)]
    t = ts[j]
    return lower(N, math.exp(t)), math.exp(t)
def upper(N): return math.exp(1 + H(N - 1) - N) / (N - 1)
print("\n(e^-N < L_N strictly in exact arithmetic; in floating point they coincide for N >= 40.)")
print("\nBounds:  L_N = e^-N/(1-(N+1)e^-N)  <=  eps*_N  <=  U_N = e^(1+H_{N-1}-N)/(N-1)   (U_N for N >= 3)")
print("  N   e^-N         L_N          L_N(best delta) (delta)      U_N          e^(2-N)      U_N/L_N   ln(1/L_N)/N  ln(1/U_N)/N")
for N in list(range(2, 21)) + [30, 50, 100, 200]:
    L = math.exp(-N) / (1 - (N + 1) * math.exp(-N)); Lb, db = lower_best(N)
    assert lower(N) >= L * (1 - 1e-9) and Lb >= lower(N) * (1 - 1e-9), "lower-bound arithmetic FAILED"
    if N >= 3:
        U = upper(N)
        assert math.exp(-N) <= L <= Lb * (1 + 1e-9) and Lb < U <= math.exp(2 - N) * (1 + 1e-12), "bound ordering FAILED"
        print("%3d   %.4e   %.4e   %.4e (d=%.3e)   %.4e   %.4e   %7.4f   %.5f      %.5f" % (N, math.exp(-N), L, Lb, db, U, math.exp(2 - N), U / L, math.log(1 / L) / N, math.log(1 / U) / N))
    else:
        print("%3d   %.4e   %.4e   %.4e (d=%.3e)   (n/a: M_N needs N >= 3; second-price has loss 1)" % (N, math.exp(-N), L, Lb, db))
print("\nlimit of U_N * e^N = e^(1+Euler gamma) = %.5f" % math.exp(1 + 0.5772156649015329))
print("ALL CHECKS PASSED")
```
