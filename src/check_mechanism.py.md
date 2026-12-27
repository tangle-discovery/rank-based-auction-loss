# src/check_mechanism.py

```python
# Numerical check of the mechanism M_N of proof.md, Part A (evidence, not proof).
# M_N is implemented from the DEFINITIONS in A.2-A.3 only. Payments are computed as
# p = t*x(t) - int_0^t x(s) ds by numerical quadrature of the allocation rule, never from
# the formulas derived in the proof.  Run: python3 check_mechanism.py   (needs scipy)
import math, random, sys
from scipy.integrate import quad

def H(n): return sum(1.0 / i for i in range(1, n + 1))

def make(N, broken=None):
    Ms = H(N - 1) / N; kap = 1 - 1.0 / N - Ms; gam = math.exp(-N * kap)
    def tau(a, r):
        if a == 0: return 1.0 / N
        return (1 - (a / (r + 1)) * sum(1.0 / i for i in range(a, a + r + 1))) / N
    def m(t, u):
        a = sum(1 for z in u if z > t); r = sum(1 for z in u if z == t)
        return (H(N - 1) - H(a + r)) / N + (tau(a, r) if r >= 1 else 0.0)
    def Lam(y, z):
        if y <= z: return 0.0
        return max(0.0, math.log((y - z) / (gam * (1 - z)))) / N
    def x(t, u):
        us = sorted(u, reverse=True); u1, u2 = us[0], us[1]
        if t < u1:
            theta = 1.0 if broken == "no_theta" else 1 - Lam(u1, max(t, u2)) / kap
            return theta * m(t, u)
        if t == u1: return m(t, u)
        return Ms + 1.0 / N + Lam(t, u1)
    def pay(t, u):
        us = sorted(u, reverse=True); u1, u2 = us[0], us[1]
        kinks = [z for z in u] + [u1 + gam * (1 - u1), (u1 - gam) / (1 - gam)]   # jumps of m, kinks of Lambda
        pts = sorted(set([0.0, t] + [z for z in kinks if 0.0 < z < t]))
        I = 0.0
        for lo, hi in zip(pts[:-1], pts[1:]):
            I += quad(lambda s: x(s, u), lo, hi, epsabs=1e-13, epsrel=1e-13, limit=200)[0]
        return t * x(t, u) - I
    return x, pay, gam, kap

def profile(N, rnd):
    mode = rnd.random()
    if mode < 0.25: return [rnd.random() for _ in range(N)]
    if mode < 0.50: return [rnd.choice([0.0, 0.25, 0.5, 0.75, 1.0]) for _ in range(N)]            # many ties, boundary
    if mode < 0.70:
        base = rnd.random(); return [min(1.0, base + rnd.choice([0, 0, 10 ** rnd.uniform(-9, 0) * (1 - base)])) for _ in range(N)]  # near ties
    if mode < 0.85:
        v = [1 - 10 ** rnd.uniform(-8, 0) for _ in range(N)]
        if rnd.random() < 0.5: v[1] = v[0]
        return v
    z = rnd.random(); v = [z * rnd.choice([1.0, 1.0, rnd.random()]) for _ in range(N)]             # one bidder near t_0 above the rest
    return v

def run(N, trials, seed, broken=None, gam_factor=1.0):
    x, pay, gam, kap = make(N, broken)
    rnd = random.Random(seed); TOL = 1e-9
    res = dict(feas=0.0, mono=0.0, ir=0.0, dsic=0.0, rev=float("inf"), ratio=0.0, exact=0.0)
    epsN = gam_factor * gam / (N - 1)
    for trial in range(trials):
        v = profile(N, rnd)
        if trial % 7 == 0:   # put the top bidder exactly at / just around t_0 = v2 + gam(1-v2)
            s = sorted(v, reverse=True); i = v.index(s[0]); t0 = s[1] + gam * (1 - s[1])
            v[i] = min(1.0, t0 + rnd.choice([0.0, 1e-9, -1e-9, 1e-3, 0.3 * (1 - t0)]))
        xs = [x(v[i], v[:i] + v[i + 1:]) for i in range(N)]
        ps = [pay(v[i], v[:i] + v[i + 1:]) for i in range(N)]
        res["feas"] = max(res["feas"], abs(sum(xs) - 1))
        for i in range(N): res["ir"] = max(res["ir"], ps[i] - v[i] * xs[i], -ps[i], -xs[i], xs[i] - 1)
        vb = sum(v) / N; s = sorted(v, reverse=True); R = sum(ps)
        slack = R - (vb - gam_factor * gam * (1 - s[1]) / N) if s[0] > s[1] else R - vb
        res["rev"] = min(res["rev"], slack, R - (vb - epsN * (1 - vb)))
        if vb < 1: res["ratio"] = max(res["ratio"], (vb - R) / (1 - vb))
        # monotonicity and DSIC for bidder 0 against the others' bids
        u = v[1:]; t = v[0]
        grid = sorted(set([0.0, 1.0, t] + u + [min(1.0, z + 1e-9) for z in u] + [max(0.0, z - 1e-9) for z in u] + [rnd.random() for _ in range(6)]))
        xg = [x(g, u) for g in grid]
        res["mono"] = max(res["mono"], max([xg[k] - xg[k + 1] for k in range(len(grid) - 1)] + [0.0]))
        if trial % 4 == 0:
            ut = t * xs[0] - ps[0]
            for g, xv in zip(grid, xg): res["dsic"] = max(res["dsic"], (t * xv - pay(g, u)) - ut)
    for z in [0.0, 0.3, 0.9, 0.999999]:   # exactness remark: R = vbar - eps_N (1 - vbar) at (1, z, ..., z)
        v = [1.0] + [z] * (N - 1); vb = sum(v) / N
        R = sum(pay(v[i], v[:i] + v[i + 1:]) for i in range(N))
        res["exact"] = max(res["exact"], abs(R - (vb - epsN * (1 - vb))))
    ok = res["feas"] < TOL and res["mono"] < TOL and res["ir"] < TOL and res["dsic"] < TOL and res["rev"] > -TOL and res["exact"] < TOL
    return ok, res, gam, epsN

if __name__ == "__main__":
    print("M_N checks. Columns: max|sum x - 1| ; max monotonicity violation ; max IR violation ; max DSIC gain from deviating ;")
    print("min slack of R - (bound of Lemma 6) ; max of (vbar - R)/(1 - vbar) ; eps_N = gamma/(N-1) ; max |R - (vbar - eps_N(1-vbar))| at (1,z,..,z)")
    allok = True
    for N, trials in [(3, 1200), (4, 1200), (5, 1000), (6, 800), (8, 600), (10, 400), (12, 300)]:
        ok, r, gam, epsN = run(N, trials, seed=100 + N)
        allok = allok and ok
        print("N=%2d trials=%4d  feas %.1e  mono %.1e  ir %.1e  dsic %.1e  min slack %+.2e  max loss ratio %.12f  eps_N %.12f  exact %.1e  %s"
              % (N, trials, r["feas"], r["mono"], r["ir"], r["dsic"], r["rev"], r["ratio"], epsN, r["exact"], "OK" if ok else "FAIL"))
        sys.stdout.flush()
    print("\nSelf-test of the checker (both variants must FAIL):")
    ok1, r1, _, _ = run(4, 200, seed=1, broken="no_theta")
    print(" variant 'lower bidders not scaled by theta': feas %.2e -> %s" % (r1["feas"], "FAIL (as it must)" if not ok1 else "PASSED (checker is blind!)"))
    ok2, r2, _, _ = run(4, 200, seed=1, gam_factor=0.5)
    print(" variant 'claimed loss gamma/2 instead of gamma': min slack %+.2e, exact %.2e -> %s" % (r2["rev"], r2["exact"], "FAIL (as it must)" if not ok2 else "PASSED (checker is blind!)"))
    if allok and not ok1 and not ok2:
        print("ALL CHECKS PASSED")
    else:
        print("CHECK FAILED"); sys.exit(1)
```
