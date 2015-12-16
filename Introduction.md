**B**ranch-**A**nd-**S**andwich **B**i**L**evel solver `BASBL` is a `MINOTAUR` toolkit solver for nonlinear bilevel problems (NLBP).

This work is devoted to algorithmic extensions of the Branch-and-Sandwich algorithm and embedding within the open-source MINOTAUR toolkit [12, 13, 14] as nonconvex bilevel solver–BASBL.

While traditional NLP and MINLP algorithms are guaranteed to converge only under certain convexity assumptions, BARON implements deterministic global optimization algorithms of the branch-and-bound type that are guaranteed to provide global optima under fairly general assumptions. These include the existence of finite lower and upper bounds on nonlinear expressions in the NLP or MINLP to be solved.

BARON implements algorithms of the branch-and-bound type enhanced with a variety of constraint propagation, interval analysis, and duality techniques for reducing ranges of variables in the course of the algorithm. Rigorous relaxations are constructed by enlarging the feasible region and/or underestimating the objective function.

The algorithms implemented in the software, the theory behind them, and some related applications are (partly) described in [15, 6, 16, 22, 9, 13, 8, 32, 24, 33, 19, 7, 17, 25, 26, 27, 30, 31, 21, 18, 23, 1, 28, 20, 29, 5, 2, 14, 3, 10, 11, 34, 35, 12, 36, 4] .