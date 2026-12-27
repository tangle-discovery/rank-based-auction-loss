# review/referee/ref_check2.py (the referee's own program, published as written)

```python
import math, random, warnings
warnings.simplefilter('ignore')
from ref_test import Mech, H, others
import numpy as np
from scipy.integrate import quad
rng = random.Random(7)
# (1) sanity: is quad check non-vacuous? compare closed vs quad vs crude midpoint Riemann sum
worst = 0; worst_r = 0
for N in (3,4,5):
    M = Mech(N)
    for _ in range(300):
        u = [rng.random() for _ in range(N-1)]
        if rng.random() < 0.3: u[0] = u[1]
        if rng.random() < 0.2: u[0] = 1.0
        t = rng.random() if rng.random() < 0.8 else 1.0
        a = M.int_closed(t, u); b = M.int_quad(t, u)
        n = 200000; s = (np.arange(n)+0.5)*t/n
        c = sum(M.x(float(q), u) for q in s[::200])*t/(n/200)  # crude 1000-pt midpoint
        worst = max(worst, abs(a-b)); worst_r = max(worst_r, abs(a-c))
print("closed vs quad worst:", worst, " closed vs crude 1000-pt midpoint worst:", worst_r)

# (2) Lemma 2 accounting identities, checked directly from definitions of m and b (b by quad of m)
for N in (3,4,5,6):
    M = Mech(N); w1 = w2 = 0
    for _ in range(400):
        base = [rng.random() for _ in range(3)] + [0.0, 1.0]
        v = [rng.choice(base) for _ in range(N)] if rng.random() < 0.7 else [rng.random() for _ in range(N)]
        vs = max(v); ks = v.count(vs)
        ms = [M.m(v[i], others(v,i)) for i in range(N)]
        w1 = max(w1, abs(sum(ms) - (1 - (1.0/N if ks == 1 else 0))))
        bs = []
        for i in range(N):
            u = others(v,i); bp = sorted(set([0.0, v[i]] + [q for q in u if q < v[i]]))
            I = sum(quad(lambda q: M.m(q,u), lo, hi)[0] for lo,hi in zip(bp[:-1],bp[1:]))
            bs.append(v[i]*ms[i] - I)
        w2 = max(w2, abs(sum(bs) - (sum(v)/N - (vs/N if ks == 1 else 0))))
    print(f"N={N} Lemma2 worst |sum m - claim|={w1:.2e}, |sum b - claim|={w2:.2e}")

# (3) tau bounds Lemma 1(i)
bad = 0
for N in range(3, 12):
    M = Mech(N)
    for a in range(0, N):
        for r in range(1, N - a):
            tv = M.tau(a, r)
            if tv < -1e-15 or tv > (H(a+r)-H(a))/N + 1e-15: bad += 1
print("tau bound violations:", bad)

# (4) feasibility/revenue for larger N (6, 8, 10) cheap search
for N in (6, 8, 10):
    M = Mech(N); wf = 0; ws = 1e9; wp = None
    for _ in range(4000):
        k = rng.randrange(4)
        if k == 0: v = [rng.random() for _ in range(N)]
        elif k == 1:
            base = [rng.random() for _ in range(2)] + [0.0, 1.0]; v = [rng.choice(base) for _ in range(N)]
        elif k == 2:
            z = rng.random(); v = [1.0] + [z]*(N-1)
        else:
            z = rng.random(); v = [z + (1-z)*rng.random()] + [z*rng.choice([1, 1, rng.random()]) for _ in range(N-1)]
        xs = [M.x(v[i], others(v,i)) for i in range(N)]
        R = sum(M.pay(v[i], others(v,i)) for i in range(N)); vb = sum(v)/N
        wf = max(wf, abs(sum(xs)-1)); sl = R - (vb - M.eps*(1-vb))
        if sl < ws: ws, wp = sl, v
    print(f"N={N}: worst |sum x - 1|={wf:.2e}; min revenue slack={ws:.3e}")

# (5) constants
for N in (3, 4, 5, 10):
    e = math.exp(1 + H(N-1) - N)/(N-1); d = math.exp(-N)
    EF = d*(1 + math.log(1/d)); exact = (EF - (1 - (1-d)**N))/(1 - EF); simp = d/(1 - (N+1)*d)
    print(f"N={N}: eps_N={e:.10g}  e^(2-N)={math.exp(2-N):.6g}  e^-N={d:.6g}  LB simplified={simp:.10g}  LB exact at delta=e^-N={exact:.10g}  ratio UB/LBsimp={e/simp:.4f}  e^N*eps_N={e/d:.4f}")
from scipy.optimize import minimize_scalar
for N in (3, 10):
    f = lambda d: -((d*(1-math.log(d)) - (1-(1-d)**N))/(1 - d*(1-math.log(d))))
    r = minimize_scalar(f, bounds=(1e-9, 0.9), method='bounded', options={'xatol':1e-12})
    print(f"N={N}: best delta={r.x:.6g}, best LB={-r.fun:.6g}")
print("max ratio UB/LBsimp over N=3..400:", max((math.exp(1+H(N-1)-N)/(N-1))/(math.exp(-N)/(1-(N+1)*math.exp(-N))) for N in range(3, 401)))
print("e^(1+gammaE) =", math.exp(1+0.5772156649015329))

# (6) Part B checks: mean of F_delta, Lemma B2 identity with random monotone y, SPA and M_N revenue under product law
for N in (3, 4):
    d = math.exp(-N)
    mean_num = d*1.0 + quad(lambda s: s*d/s**2, d, 1)[0]
    print(f"N={N}: E_F[v] numeric={mean_num:.10f} formula={d*(1+math.log(1/d)):.10f}; total mass={d + quad(lambda s: d/s**2, d, 1)[0]:.10f}")
    # B2 with a step+smooth monotone y
    for y in (lambda r: r**2, lambda r: 0.2 + 0.5*(r > 0.3) + 0.3*(r >= 1.0), lambda r: min(1.0, 3*r)):
        lhs = d*(1*y(1.0) - quad(y, 0, 1, points=[0.3, 1/3])[0]) + quad(lambda s: (d/s**2)*(s*y(s) - quad(y, 0, s, points=[q for q in (0.3,1/3) if q < s] or None)[0]), d, 1, points=[0.3, 1/3], limit=200)[0]
        rhs = d*y(1.0) - quad(y, 0, d)[0]
        print(f"   B2: lhs={lhs:.10f} rhs={rhs:.10f}")
    # Monte Carlo: SPA and M_N under product F_delta; compare with 1-(1-d)^N
    M = Mech(N); n = 20000; rs = np.random.default_rng(1)
    U = rs.random((n, N)); V = np.minimum(1.0, d/np.maximum(U, 1e-300))  # P(v>=s)=min(1,d/s): v = min(1, d/U)
    spa = np.sort(V, axis=1)[:, -2].mean()
    RM = np.array([sum(M.pay(float(v[i]), [float(q) for q in np.delete(v, i)]) for i in range(N)) for v in V])
    print(f"   product law: bound 1-(1-d)^N={1-(1-d)**N:.5f}; SPA MC={spa:.5f}; M_N MC={RM.mean():.5f} (se {RM.std()/math.sqrt(n):.5f}); benchmark E_F v - eps_N E_F(1-v)={d*(1+N) - M.eps*(1-d*(1+N)):.5f}; MC mean of v={V.mean():.5f}")
```
