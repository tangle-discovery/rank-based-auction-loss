# review/referee/ref_test.py (the referee's own program, published as written)

```python
# Independent referee test: mechanism M_N implemented from the text of proof.md only.
import math, itertools, random, sys, time
import numpy as np
from scipy.integrate import quad

def H(n): return sum(1.0/i for i in range(1, n+1))

class Mech:
    def __init__(s, N):
        s.N = N; s.Ms = H(N-1)/N; s.kap = 1 - 1.0/N - s.Ms
        s.gam = math.exp(-N*s.kap); s.eps = s.gam/(N-1)
    def tau(s, a, r):
        if a == 0: return 1.0/s.N
        return (1.0/s.N)*(1 - (a/(r+1.0))*sum(1.0/i for i in range(a, a+r+1)))
    def m(s, t, u):
        a = sum(1 for w in u if w > t); r = sum(1 for w in u if w == t)
        val = (H(s.N-1) - H(a+r))/s.N
        if r >= 1: val += s.tau(a, r)
        return val
    def Lam(s, y, z):
        if y <= z: return 0.0
        return max(0.0, math.log((y-z)/(s.gam*(1-z))))/s.N
    def theta(s, y, z): return 1 - s.Lam(y, z)/s.kap
    def x(s, t, u):
        us = sorted(u, reverse=True); u1, u2 = us[0], us[1]
        if t < u1: return s.theta(u1, max(t, u2))*s.m(t, u)
        if t == u1: return s.m(t, u)
        return s.Ms + 1.0/s.N + s.Lam(t, u1)
    def breaks(s, t, u):
        us = sorted(u, reverse=True); u1, u2 = us[0], us[1]
        pts = set(w for w in u)
        if u1 < 1: pts.add(u1 + s.gam*(1-u1))
        pts.add((u1 - s.gam)/(1 - s.gam))
        return sorted(p for p in pts if 0 < p < t)
    def int_quad(s, t, u):
        # direct numerical integration of x(.;u) on [0,t], split at breakpoints
        if t <= 0: return 0.0
        bp = [0.0] + s.breaks(t, u) + [t]
        tot = 0.0
        for lo, hi in zip(bp[:-1], bp[1:]):
            if hi - lo < 1e-300: continue
            v, _ = quad(lambda q: s.x(q, u), lo, hi, epsabs=1e-14, epsrel=1e-13, limit=200)
            tot += v
        return tot
    def int_closed(s, t, u):
        # my own antiderivatives (referee-derived), piecewise
        N = s.N
        us = sorted(u, reverse=True); u1, u2 = us[0], us[1]
        tot = 0.0
        # region s < min(t, u2): theta const = theta(u1,u2), m piecewise const
        th = s.theta(u1, u2)
        lim = min(t, u2)
        # m(s) for s not equal to any u: (1/N) sum_{k: u_(k) < s} 1/k
        for k, w in enumerate(us, start=1):
            if w < lim: tot += th*(lim - w)/(k*N)
        # region u2 < s < min(t,u1): m = (H_{N-1}-1)/N, theta(u1,s)
        if t > u2 and u1 > u2:
            hi = min(t, u1); lo = u2
            m1 = (H(N-1) - 1.0)/N
            s0 = (u1 - s.gam)/(1 - s.gam)
            def G(q):
                a = (u1-q); b = (1-q)
                va = -a*math.log(a) if a > 0 else 0.0
                vb = b*math.log(b) if b > 0 else 0.0
                return va + vb - q*math.log(s.gam)
            lamint = 0.0
            top = min(hi, s0)
            if top > lo: lamint = (G(top) - G(lo))/N
            tot += m1*((hi - lo) - lamint/s.kap)
        if t > u1:
            tot += (t - u1)*(s.Ms + 1.0/N)
            c = s.gam*(1-u1); t0 = u1 + c
            if t > t0:
                d = t - u1
                tot += (d*(math.log(d/c) - 1) + c)/N
        return tot
    def pay(s, t, u, closed=True):
        I = s.int_closed(t, u) if closed else s.int_quad(t, u)
        return t*s.x(t, u) - I

def others(v, i): return v[:i] + v[i+1:]

def check_profile(M, v, worst, dsic_grid=None, quadcheck=False):
    N = M.N
    xs = [M.x(v[i], others(v, i)) for i in range(N)]
    ps = [M.pay(v[i], others(v, i)) for i in range(N)]
    def upd(key, val, info):
        if val > worst[key][0]: worst[key] = (val, info)
    upd('sum_x_minus_1', sum(xs) - 1, tuple(v))
    upd('abs_sum_x_minus_1', abs(sum(xs) - 1), tuple(v))
    upd('neg_x', -min(xs), tuple(v))
    for i in range(N):
        upd('pay_minus_v_x', ps[i] - v[i]*xs[i], (tuple(v), i))
        upd('neg_pay', -ps[i], (tuple(v), i))
    vb = sum(v)/N; R = sum(ps)
    upd('rev_bound_violation', (vb - M.eps*(1-vb)) - R, tuple(v))
    # Lemma 6 finer bound
    sv = sorted(v, reverse=True)
    if sv[0] == sv[1]: upd('lemma6_violation', vb - R, tuple(v))
    else: upd('lemma6_violation', vb - M.gam*(1-sv[1])/N - R, tuple(v))
    if quadcheck:
        for i in range(N):
            pq = M.pay(v[i], others(v, i), closed=False)
            upd('closed_vs_quad', abs(pq - ps[i]), (tuple(v), i))
    if dsic_grid is not None:
        for i in range(N):
            u = others(v, i)
            g = set(dsic_grid)
            for w in u:
                for d in (0, 1e-12, -1e-12, 1e-6, -1e-6):
                    if 0 <= w + d <= 1: g.add(w + d)
            us = sorted(u, reverse=True)
            for kink in (us[0] + M.gam*(1-us[0]), (us[0]-M.gam)/(1-M.gam)):
                for d in (0, 1e-9, -1e-9):
                    if 0 <= kink + d <= 1: g.add(kink + d)
            g = sorted(g)
            xg = [M.x(t, u) for t in g]
            for j in range(1, len(g)):
                upd('monotone_violation', xg[j-1] - xg[j], (tuple(v), i, g[j-1], g[j]))
            upd('x_gt_1', max(xg) - 1, (tuple(v), i)); upd('neg_x', -min(xg), (tuple(v), i))
            Ut = v[i]*xs[i] - ps[i]
            for t2, x2 in zip(g, xg):
                p2 = M.pay(t2, u)
                upd('dsic_gain', (v[i]*x2 - p2) - Ut, (tuple(v), i, t2))
                upd('pay_minus_v_x', p2 - t2*x2, (tuple(v), i, t2))
    return R

def run(N, seed=0):
    rng = random.Random(seed + N)
    M = Mech(N)
    keys = ['sum_x_minus_1','abs_sum_x_minus_1','neg_x','x_gt_1','pay_minus_v_x','neg_pay','rev_bound_violation',
            'lemma6_violation','closed_vs_quad','monotone_violation','dsic_gain']
    worst = {k: (-1e9, None) for k in keys}
    grid = [i/60 for i in range(61)]
    # random profiles with full checks
    nfull = {3: 250, 4: 150, 5: 100}[N]
    for _ in range(nfull):
        v = [rng.random() for _ in range(N)]
        check_profile(M, v, worst, dsic_grid=grid, quadcheck=True)
    # adversarial: all combos of special values
    spec = [0.0, 1e-12, 0.3, 0.3 + 1e-12, 0.5, 1 - 1e-12, 1.0]
    if N == 5: spec = [0.0, 0.3, 0.3 + 1e-12, 1 - 1e-12, 1.0]
    cnt = 0
    for v in itertools.product(spec, repeat=N):
        v = list(v); cnt += 1
        full = (cnt % (7 if N == 3 else 40 if N == 4 else 60) == 0)
        check_profile(M, v, worst, dsic_grid=grid if full else None, quadcheck=full)
    # ties / near-ties / kink profiles, random
    for _ in range({3: 300, 4: 200, 5: 120}[N]):
        z = rng.random(); kind = rng.randrange(6)
        if kind == 0: v = [1.0] + [z]*(N-1)
        elif kind == 1: v = [z + M.gam*(1-z) + rng.choice([0, 1e-10, -1e-10])] + [z]*(N-1)
        elif kind == 2: v = [z, z] + [rng.random()*z for _ in range(N-2)]
        elif kind == 3: v = [min(1.0, z + 1e-9*rng.random())] + [z] + [rng.choice([0.0, z, z*rng.random()]) for _ in range(N-2)]
        elif kind == 4: v = [rng.choice([0.0, 1.0, z]) for _ in range(N)]
        else:
            w = rng.random(); v = [rng.choice([z, w, 1.0, 0.0]) for _ in range(N)]
        rng.shuffle(v)
        check_profile(M, v, worst, dsic_grid=grid, quadcheck=True)
    # large cheap random search for revenue bound / feasibility
    minslack = (1e9, None)
    for _ in range(40000):
        kind = rng.randrange(4)
        if kind == 0: v = [rng.random() for _ in range(N)]
        elif kind == 1: v = [rng.random()**4 for _ in range(N)]
        elif kind == 2: v = [1 - rng.random()**4 for _ in range(N)]
        else:
            base = [rng.random() for _ in range(rng.randrange(1, 3))]
            v = [rng.choice(base + [0.0, 1.0]) for _ in range(N)]
        R = check_profile(M, v, worst)
        vb = sum(v)/N; sl = R - (vb - M.eps*(1-vb))
        if sl < minslack[0]: minslack = (sl, tuple(v))
    print(f"=== N={N}  M*={M.Ms:.6f} kappa={M.kap:.6f} gamma={M.gam:.6f} eps_N={M.eps:.8f}")
    for k in keys: print(f"  worst {k:22s} = {worst[k][0]: .3e}  at {worst[k][1]}")
    print(f"  min slack R - (vbar - eps(1-vbar)) in cheap search = {minslack[0]:.3e} at {minslack[1]}")
    # exactness remark: (1,z,..,z)
    for z in (0.0, 0.4, 0.9):
        v = [1.0] + [z]*(N-1); R = sum(M.pay(v[i], others(v, i)) for i in range(N)); vb = sum(v)/N
        print(f"  exactness z={z}: R - (vbar - eps(1-vbar)) = {R - (vb - M.eps*(1-vb)):.3e}")

if __name__ == '__main__':
    t0 = time.time()
    for N in (3, 4, 5):
        run(N); print(f"  [elapsed {time.time()-t0:.1f}s]"); sys.stdout.flush()
```
