# src/verify_exact.py

```python
"""Exact (rational-arithmetic) check of the combinatorial core of Part A of proof.md.

Everything here uses fractions.Fraction, so each check is an exact identity or inequality,
not a floating-point comparison.  Checked, for N = 3..9 and EVERY tie pattern of N bids
(every composition of N into level multiplicities), with random rational level values:

  Lemma 1(i)   0 <= tau(a, r) <= (H_{a+r} - H_a)/N        for all a >= 0, r >= 1, a + r <= N - 1
  Lemma 1(ii)  m(.; u) is nondecreasing (tested at every bid level, between levels, at 0 and 1)
               and m(t; u) = M* for t above all other bids
  Lemma 1'     b(t; u) = (1/N) sum_{k: u_(k) < t} u_(k)/k + [r >= 1] t tau(a, r),
               with b computed from its DEFINITION t*m(t) - integral_0^t m(s) ds
               (m is piecewise constant, so the integral is an exact finite sum)
  Lemma 2      sum_i m_i = 1 - [k* = 1]/N   and   sum_i b_i = vbar - [k* = 1] v*/N
  Lemma 4      (unique top bid) m_top = M* and sum of the lower bidders' m_j = kappa; with these
               two identities sum_i x_i = M* + 1/N + Lambda + (1 - Lambda/kappa) kappa = 1
               for every value of Lambda, so no logarithm is needed for feasibility
  Remark       at (1, z, ..., z): b_j = z m_j for the lower bidders

The function m below is written from the definition in A.2 (counts a and r), independently
of src/check_mechanism.py.  Run: python3 verify_exact.py   (standard library only)
"""
from fractions import Fraction as Fr
import random, sys

def H(n):
    return sum(Fr(1, i) for i in range(1, n + 1))

def tau(a, r, N):
    if a == 0:
        return Fr(1, N)
    return Fr(1, N) * (1 - Fr(a, r + 1) * sum(Fr(1, i) for i in range(a, a + r + 1)))

def m(t, u, N):
    a = sum(1 for w in u if w > t)
    r = sum(1 for w in u if w == t)
    val = Fr(1, N) * (H(N - 1) - H(a + r))
    if r >= 1:
        val += tau(a, r, N)
    return val

def b_def(t, u, N):
    """b from its definition; the integral of the step function m(.; u) over [0, t] is exact."""
    pts = sorted(set([Fr(0), t] + [w for w in u if w < t]))
    integral = Fr(0)
    for lo, hi in zip(pts, pts[1:]):
        integral += (hi - lo) * m((lo + hi) / 2, u, N)   # m is constant on (lo, hi)
    return t * m(t, u, N) - integral

def b_formula(t, u, N):
    us = sorted(u, reverse=True)
    a = sum(1 for w in u if w > t)
    r = sum(1 for w in u if w == t)
    val = Fr(1, N) * sum(us[k - 1] / k for k in range(1, N) if us[k - 1] < t)
    if r >= 1:
        val += t * tau(a, r, N)
    return val

def compositions(n):
    if n == 0:
        yield []
        return
    for first in range(1, n + 1):
        for rest in compositions(n - first):
            yield [first] + rest

def main():
    rng = random.Random(20261215)
    total = 0
    for N in range(3, 10):
        Mstar = H(N - 1) / N
        kappa = 1 - Fr(1, N) - Mstar
        assert kappa > 0
        # Lemma 1(i)
        for a in range(0, N):
            for r in range(1, N - a):
                t_ = tau(a, r, N)
                assert 0 <= t_ <= (H(a + r) - H(a)) / N, (N, a, r)
                total += 1
        patterns = 0
        for comp in compositions(N):
            for rep in range(3):
                q = len(comp)
                # distinct rational levels in [0,1]; rep 0 forces top level 1, rep 1 forces bottom level 0
                levels = set()
                while len(levels) < q:
                    levels.add(Fr(rng.randint(0, 1000), 1000))
                levels = sorted(levels, reverse=True)
                if rep == 0:
                    levels[0] = Fr(1)
                if rep == 1 and (q == 1 or levels[-2] > 0):
                    levels[-1] = Fr(0)
                v = [L for L, k in zip(levels, comp) for _ in range(k)]
                rng.shuffle(v)
                vstar = max(v); kstar = v.count(vstar); vbar = sum(v) / N
                ms, bs = [], []
                for i in range(N):
                    u = v[:i] + v[i + 1:]
                    mi = m(v[i], u, N); bi = b_def(v[i], u, N)
                    assert bi == b_formula(v[i], u, N), ("Lemma 1'", N, v, i)
                    assert 0 <= bi <= v[i] * mi
                    ms.append(mi); bs.append(bi)
                    # Lemma 1(ii): monotone on a test grid containing every level and every midpoint
                    grid = sorted(set([Fr(0), Fr(1)] + u + [(x + y) / 2 for x in u + [Fr(0), Fr(1)] for y in u + [Fr(0), Fr(1)]]))
                    vals = [m(t, u, N) for t in grid]
                    assert all(x <= y for x, y in zip(vals, vals[1:])), ("monotone", N, v, i)
                    assert all(0 <= x <= Mstar for x in vals)
                    assert all(m(t, u, N) == Mstar for t in grid if t > max(u))
                one = 1 if kstar == 1 else 0
                assert sum(ms) == 1 - Fr(one, N), ("Lemma 2 m", N, v)
                assert sum(bs) == vbar - one * vstar / N, ("Lemma 2 b", N, v)
                if kstar == 1:
                    itop = v.index(vstar)
                    assert ms[itop] == Mstar
                    assert sum(ms) - ms[itop] == kappa, ("Lemma 4", N, v)
                patterns += 1; total += 1
        # exactness remark: (1, z, ..., z)
        for z in (Fr(0), Fr(1, 3), Fr(999, 1000)):
            v = [Fr(1)] + [z] * (N - 1)
            for j in range(1, N):
                u = v[:j] + v[j + 1:]
                assert b_def(z, u, N) == z * m(z, u, N)
        print("N=%d: %d profiles over all %d tie patterns: Lemma 1, 1', 2, 4-identities hold exactly" % (N, patterns, 2 ** (N - 1)))
    # self-test: a wrong tie weight must be caught
    N = 4
    def m_bad(t, u):
        a = sum(1 for w in u if w > t); r = sum(1 for w in u if w == t)
        return Fr(1, N) * (H(N - 1) - H(a + r)) + (Fr(1, N) if r >= 1 else 0)   # tau replaced by 1/N
    v = [Fr(1), Fr(1, 2), Fr(1, 2), Fr(1, 4)]
    s_bad = sum(m_bad(v[i], v[:i] + v[i + 1:]) for i in range(N))
    assert s_bad != 1 - Fr(1, N)
    print("self-test: replacing tau(a, r) by 1/N breaks Lemma 2 at (1, 1/2, 1/2, 1/4): sum m = %s, not %s  (as it must)" % (s_bad, 1 - Fr(1, N)))
    print("ALL EXACT CHECKS PASSED (%d checks)" % total)

if __name__ == "__main__":
    main()
```
