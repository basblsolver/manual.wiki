#### Contents
 - [Output Fields](#output-fields)
 - [Termination messages](#termination-messages)

The `BASBL` log output below is obtained for the bilevel model [mb_1_1_08](https://github.com/basblsolver/test-problems/wiki/mb_1_1_08) using the outer tolerance 1e-3 and the inner tolerance 1e-5.

```
================================================================================
2015-12-18        Branch-And-Sandwich BiLevel solver: BASBL v0.1        00:27:35
================================================================================
mb_1_1_05: Obj. val. and solution |   No of solved subp. | No of el.|  Time(s) |
--------------------------------------------------------------------------------
Iter    Fopt    fopt  (Xopt, Yopt)   ILB IUB  LB  UB  OVF   L  Li    GAMS  BASBL
--------------------------------------------------------------------------------
   0    7.96   -0.50        (1,-1)     1   1   1   1    1   1   0    0.50   0.50
   1    7.96   -0.50        (1,-1)     3   3   3   2    3   2   0    1.15   1.18
   2    0.00    0.00         (0,0)     5   5   5   4    7   2   1    1.89   1.98
   3    0.00    0.00         (0,0)     7   7   7   5    9   2   0    2.46   2.63
   4    0.00    0.00         (0,0)     9   9   9   5    9   1   2    2.92   3.18
   5    0.00    0.00         (0,0)    11  11  11   5    9   0   0    3.35   3.71
--------------------------------------------------------------------------------
 BASBL Status: 		 *** Successful termination! ***
   Solution: F = 0.000, f = 0.000 at (x, y) = (0.000, 0.000)
================================================================================
```

### Output Fields

   __Field__      | __Description__ | 
----------------- | ---------------- |
    Iter          | The number of the current iteration
    Fopt          | The outer objective value
    fopt          | The inner objective value
 (Xopt, Yopt)     | incumbent solution point
    ILB           | Total number of solved Inner Lower Bounding subproblems
    IUB           | Total number of solved Inner Upper Bounding subproblems
     LB           | Total number of solved (outer) Lower Bounding subproblems
     UB           | Total number of solved (outer) Upper Bounding subproblems
    OVF           | Total number of solved Optimal Value Function subproblems
     L            | Total number of open nodes in the Branch-and-Sandwich tree
   Lin            | Total number of inner open nodes in the Branch-and-Sandwich tree
   GAMS           | CPU time reported by GAMS solvers'
   BASBL          | the total sum spent on GAMS and running the main BASBL program

### Termination Messages

`BASBL` will issue one of the following statements:

```
*** Successful termination! ***
```
This is the most desirable termination status. The bilevel problem has been solved within tolerances in this case.

```
*** Exceeded maximum number of iterations ***
```

The global optimality is not guaranteed in this case. `BASBL` will terminate with this message when the `--basbl_iter_limit` criterion set by the user was reached.

```
*** Failed ***
```

`BASBL` failed to find feasible/global solution. 