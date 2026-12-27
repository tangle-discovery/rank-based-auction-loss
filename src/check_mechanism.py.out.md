# Output of `python3 check_mechanism.py` (stdout and stderr, copied by script; scipy printed one IntegrationWarning, shown in place)

```text
M_N checks. Columns: max|sum x - 1| ; max monotonicity violation ; max IR violation ; max DSIC gain from deviating ;
min slack of R - (bound of Lemma 6) ; max of (vbar - R)/(1 - vbar) ; eps_N = gamma/(N-1) ; max |R - (vbar - eps_N(1-vbar))| at (1,z,..,z)
N= 3 trials=1200  feas 1.1e-16  mono 1.1e-16  ir 6.9e-18  dsic 1.1e-16  min slack -2.22e-16  max loss ratio 0.303265329856  eps_N 0.303265329856  exact 2.2e-16  OK
check_mechanism.py:34: IntegrationWarning: Extremely bad integrand behavior occurs at some points of the
  integration interval.
  I += quad(lambda s: x(s, u), lo, hi, epsabs=1e-13, epsrel=1e-13, limit=200)[0]
N= 4 trials=1200  feas 2.2e-16  mono 0.0e+00  ir 6.9e-18  dsic 1.1e-16  min slack -2.22e-16  max loss ratio 0.103801074638  eps_N 0.103801074638  exact 5.6e-17  OK
N= 5 trials=1000  feas 2.2e-16  mono 4.8e-17  ir 2.1e-18  dsic 5.6e-17  min slack -1.11e-16  max loss ratio 0.036774116848  eps_N 0.036774116848  exact 1.1e-16  OK
N= 6 trials= 800  feas 2.2e-16  mono 0.0e+00  ir 0.0e+00  dsic 5.6e-17  min slack -2.22e-16  max loss ratio 0.013019672924  eps_N 0.013218940664  exact 1.7e-16  OK
N= 8 trials= 600  feas 2.2e-16  mono 0.0e+00  ir 0.0e+00  dsic 2.8e-17  min slack -2.22e-16  max loss ratio 0.001740778175  eps_N 0.001741422439  exact 5.6e-17  OK
N=10 trials= 400  feas 2.2e-16  mono 0.0e+00  ir 1.7e-18  dsic 5.6e-17  min slack -1.11e-16  max loss ratio 0.000218041587  eps_N 0.000232119943  exact 1.1e-16  OK
N=12 trials= 300  feas 4.4e-16  mono 0.0e+00  ir 1.7e-18  dsic 5.6e-17  min slack -2.22e-16  max loss ratio 0.000030072567  eps_N 0.000031108859  exact 1.7e-16  OK

Self-test of the checker (both variants must FAIL):
 variant 'lower bidders not scaled by theta': feas 2.92e-01 -> FAIL (as it must)
 variant 'claimed loss gamma/2 instead of gamma': min slack -3.02e-02, exact 3.89e-02 -> FAIL (as it must)
ALL CHECKS PASSED
```
