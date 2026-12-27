# Output of the referee's three programs (re-run by the author, 06:03 UTC)

## python3 ref_test.py

```text
ref_test.py:42: IntegrationWarning: Extremely bad integrand behavior occurs at some points of the
  integration interval.
  v, _ = quad(lambda q: s.x(q, u), lo, hi, epsabs=1e-14, epsrel=1e-13, limit=200)
=== N=3  M*=0.500000 kappa=0.166667 gamma=0.606531 eps_N=0.30326533
  worst sum_x_minus_1          =  0.000e+00  at (0.23433096104669637, 0.9956448355104628, 0.47026350752244794)
  worst abs_sum_x_minus_1      =  1.110e-16  at (0.23796462709189137, 0.5442292252959519, 0.36995516654807925)
  worst neg_x                  =  3.701e-17  at ((0.0, 0.0, 1.0), 0)
  worst x_gt_1                 =  0.000e+00  at ((0.23796462709189137, 0.5442292252959519, 0.36995516654807925), 0)
  worst pay_minus_v_x          =  4.626e-17  at ((0.3, 0.30000000000099997, 0.999999999999), 1)
  worst neg_pay                =  5.058e-17  at ((0.0, 0.8667911794880315, 1.0), 1)
  worst rev_bound_violation    =  2.220e-16  at (1.0, 0.8480127521152622, 0.8480127521152622)
  worst lemma6_violation       =  2.220e-16  at (0.9542254608364823, 0.8836642793309215, 0.8836642793309215)
  worst closed_vs_quad         =  2.220e-16  at ((0.22992465859280575, 0.9672487542685885, 0.2200816262569537), 1)
  worst monotone_violation     =  1.110e-16  at ((0.10447933622683092, 0.10447933622683092, 1.0), 0, 0.10447933622783093, 0.10448033622683092)
  worst dsic_gain              =  1.665e-16  at ((0.18916848828349028, 0.8373449904960316, 0.8373449904960316), 1, 0.8373449904970316)
  min slack R - (vbar - eps(1-vbar)) in cheap search = -2.220e-16 at (1.0, 0.8480127521152622, 0.8480127521152622)
  exactness z=0.0: R - (vbar - eps(1-vbar)) = 1.110e-16
  exactness z=0.4: R - (vbar - eps(1-vbar)) = -5.551e-17
  exactness z=0.9: R - (vbar - eps(1-vbar)) = 2.220e-16
  [elapsed 2.9s]
=== N=4  M*=0.458333 kappa=0.291667 gamma=0.311403 eps_N=0.10380107
  worst sum_x_minus_1          =  0.000e+00  at (0.7651626025054384, 0.22192817569031764, 0.5366800081748135, 0.2766826434414502)
  worst abs_sum_x_minus_1      =  2.220e-16  at (0.8925638392837991, 0.7779189353159625, 0.1487270438969135, 0.23834946058004247)
  worst neg_x                  = -0.000e+00  at (0.23604808973743452, 0.1031660342307158, 0.396058242610681, 0.15497227080241027)
  worst x_gt_1                 =  0.000e+00  at ((0.23604808973743452, 0.1031660342307158, 0.396058242610681, 0.15497227080241027), 0)
  worst pay_minus_v_x          =  3.635e-17  at ((0.0, 0.8828349981232051, 0.0, 1.0), 0, 0.8828349981242051)
  worst neg_pay                =  2.891e-17  at ((0.8638786648464449, 0.9652458182034318, 0.8638786648464449, 1.0), 1)
  worst rev_bound_violation    =  1.110e-16  at (0.4901170187664744, 0.4901170187664744, 1.0, 0.4901170187664744)
  worst lemma6_violation       =  2.220e-16  at (0.5, 0.999999999999, 0.999999999999, 0.999999999999)
  worst closed_vs_quad         =  2.220e-16  at ((0.07385604318283556, 0.07385604318283556, 0.07385604318283556, 1.0), 3)
  worst monotone_violation     =  4.626e-17  at ((0.0, 0.30000000000099997, 1e-12, 0.999999999999), 1, 1e-06, 1.000001e-06)
  worst dsic_gain              =  2.220e-16  at ((0.999999999999, 0.30000000000099997, 0.3, 0.30000000000099997), 0, 1.0)
  min slack R - (vbar - eps(1-vbar)) in cheap search = -1.110e-16 at (0.7472499002919799, 0.7472499002919799, 0.7472499002919799, 1.0)
  exactness z=0.0: R - (vbar - eps(1-vbar)) = 5.551e-17
  exactness z=0.4: R - (vbar - eps(1-vbar)) = 0.000e+00
  exactness z=0.9: R - (vbar - eps(1-vbar)) = 0.000e+00
  [elapsed 6.4s]
=== N=5  M*=0.416667 kappa=0.383333 gamma=0.147096 eps_N=0.03677412
  worst sum_x_minus_1          =  2.220e-16  at (0.7657254516291417, 0.15960421235803823, 0.7971469914312045, 0.13876741839890316, 0.6174525204661166)
  worst abs_sum_x_minus_1      =  2.220e-16  at (0.7657254516291417, 0.15960421235803823, 0.7971469914312045, 0.13876741839890316, 0.6174525204661166)
  worst neg_x                  =  4.811e-17  at ((0.0, 0.0, 0.30000000000099997, 0.3, 1.0), 0)
  worst x_gt_1                 =  0.000e+00  at ((0.6229016948897019, 0.7417869892607294, 0.7951935655656966, 0.9424502837770503, 0.7398985747399307), 0)
  worst pay_minus_v_x          =  5.551e-17  at ((0.2381298828335343, 0.7691147079399082, 0.0, 1.0, 1.0), 3)
  worst neg_pay                =  9.551e-17  at ((0.3270332245732013, 0.9852506888194011, 1.0, 0.0, 0.3270332245732013), 1)
  worst rev_bound_violation    =  2.220e-16  at (0.8890998153999695, 1.0, 0.8890998153999695, 0.8890998153999695, 0.8890998153999695)
  worst lemma6_violation       =  2.220e-16  at (0.8917792911709702, 0.8917792911709702, 0.9076981752384844, 0.8917792911709702, 0.8917792911709702)
  worst closed_vs_quad         =  2.220e-16  at ((0.03047885111846438, 1.0, 0.03047885111846438, 0.03047885111846438, 0.03047885111846438), 1)
  worst monotone_violation     =  4.811e-17  at ((0.0, 0.0, 0.30000000000099997, 0.3, 1.0), 0, 0.4666666666666667, 0.48333333333333334)
  worst dsic_gain              =  1.110e-16  at ((0.34074053550422223, 0.6108275380926242, 0.9180871855333121, 0.3399595266258446, 0.9241976194277907), 4, 0.9180871855343121)
  min slack R - (vbar - eps(1-vbar)) in cheap search = -2.220e-16 at (0.8890998153999695, 1.0, 0.8890998153999695, 0.8890998153999695, 0.8890998153999695)
  exactness z=0.0: R - (vbar - eps(1-vbar)) = -8.327e-17
  exactness z=0.4: R - (vbar - eps(1-vbar)) = 0.000e+00
  exactness z=0.9: R - (vbar - eps(1-vbar)) = 1.110e-16
  [elapsed 10.3s]
```

## python3 ref_check2.py

```text
closed vs quad worst: 2.220446049250313e-16  closed vs crude 1000-pt midpoint worst: 0.0008690024892504811
N=3 Lemma2 worst |sum m - claim|=1.11e-16, |sum b - claim|=2.22e-16
N=4 Lemma2 worst |sum m - claim|=0.00e+00, |sum b - claim|=1.11e-16
N=5 Lemma2 worst |sum m - claim|=2.22e-16, |sum b - claim|=3.33e-16
N=6 Lemma2 worst |sum m - claim|=2.22e-16, |sum b - claim|=2.22e-16
tau bound violations: 0
N=6: worst |sum x - 1|=2.22e-16; min revenue slack=-1.110e-16
N=8: worst |sum x - 1|=2.22e-16; min revenue slack=-1.110e-16
N=10: worst |sum x - 1|=2.22e-16; min revenue slack=-2.220e-16
N=3: eps_N=0.3032653299  e^(2-N)=0.367879  e^-N=0.0497871  LB simplified=0.06216764817  LB exact at delta=e^-N=0.07129898482  ratio UB/LBsimp=4.8782  e^N*eps_N=6.0912
N=4: eps_N=0.1038010746  e^(2-N)=0.135335  e^-N=0.0183156  LB simplified=0.02016204232  LB exact at delta=e^-N=0.02235079587  ratio UB/LBsimp=5.1483  e^N*eps_N=5.6673
N=5: eps_N=0.03677411685  e^(2-N)=0.0497871  e^-N=0.00673795  LB simplified=0.007021823027  LB exact at delta=e^-N=0.007491772564  ratio UB/LBsimp=5.2371  e^N*eps_N=5.4578
N=10: eps_N=0.0002321199432  e^(2-N)=0.000335463  e^-N=4.53999e-05  LB simplified=4.542261378e-05  LB exact at delta=e^-N=4.55154008e-05  ratio UB/LBsimp=5.1102  e^N*eps_N=5.1128
N=3: best delta=0.116586, best LB=0.0894014
N=10: best delta=4.56073e-05, best LB=4.55159e-05
max ratio UB/LBsimp over N=3..400: 5.240368698601411
e^(1+gammaE) = 4.841456788992367
N=3: E_F[v] numeric=0.1991482735 formula=0.1991482735; total mass=1.0000000000
   B2: lhs=0.0497459318 rhs=0.0497459318
   B2: lhs=0.0398296547 rhs=0.0398296547
   B2: lhs=0.0460689401 rhs=0.0460689401
   product law: bound 1-(1-d)^N=0.14205; SPA MC=0.14232; M_N MC=0.14247 (se 0.00092); benchmark E_F v - eps_N E_F(1-v)=-0.04372; MC mean of v=0.19953
N=4: E_F[v] numeric=0.0915781944 formula=0.0915781944; total mass=1.0000000000
   B2: lhs=0.0183135908 rhs=0.0183135908
   B2: lhs=0.0146525111 rhs=0.0146525111
   B2: lhs=0.0178124449 rhs=0.0178124449
   product law: bound 1-(1-d)^N=0.07127; SPA MC=0.07142; M_N MC=0.07102 (se 0.00061); benchmark E_F v - eps_N E_F(1-v)=-0.00272; MC mean of v=0.09142
```

## python3 ref_grid.py

```text
N=3 grid 41^N (sorted profiles): worst|sum x-1|=1.11e-16 worst neg x=3.70e-17 worst IR/neg-pay viol=2.50e-17 min rev slack=-1.110e-16 at [0.25, 0.25, 1.0]  [0.4s]
N=4 grid 13^N (sorted profiles): worst|sum x-1|=1.11e-16 worst neg x=0.00e+00 worst IR/neg-pay viol=2.31e-17 min rev slack=-1.110e-16 at [0.9166666666666666, 0.9166666666666666, 0.9166666666666666, 1.0]  [0.5s]
N=5 grid 7^N (sorted profiles): worst|sum x-1|=2.22e-16 worst neg x=0.00e+00 worst IR/neg-pay viol=2.41e-17 min rev slack=-1.110e-16 at [0.8333333333333334, 0.8333333333333334, 0.8333333333333334, 0.8333333333333334, 1.0]  [0.5s]
```

