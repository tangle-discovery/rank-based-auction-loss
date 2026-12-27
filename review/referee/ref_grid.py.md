# review/referee/ref_grid.py (the referee's own program, published as written)

```python
import itertools, math, time
from ref_test import Mech, others
t0 = time.time()
for N, G in ((3, 41), (4, 13), (5, 7)):
    M = Mech(N); pts = [i/(G-1) for i in range(G)]
    wf = 0; ws = (1e9, None); wn = 0; wir = 0
    for v in itertools.combinations_with_replacement(pts, N):   # mechanism is symmetric
        v = list(v)
        xs = [M.x(v[i], others(v, i)) for i in range(N)]
        ps = [M.pay(v[i], others(v, i)) for i in range(N)]
        wf = max(wf, abs(sum(xs) - 1)); wn = max(wn, -min(xs))
        wir = max(wir, max(p - a*b for p, a, b in zip(ps, v, xs)), max(-p for p in ps))
        vb = sum(v)/N; sl = sum(ps) - (vb - M.eps*(1 - vb))
        if sl < ws[0]: ws = (sl, v)
    print(f"N={N} grid {G}^N (sorted profiles): worst|sum x-1|={wf:.2e} worst neg x={wn:.2e} worst IR/neg-pay viol={wir:.2e} min rev slack={ws[0]:.3e} at {ws[1]}  [{time.time()-t0:.1f}s]")
```
