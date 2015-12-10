Solving _nonlinear_ bilevel problems (see References below) to global optimality is a long-standing challenge in optimisation theory. In a recent two-part paper ([see References](References)), Xenia Kleniati and Claire Adjiman introduce the **Branch-and-Sandwich** algorithm, which is guaranteed to solve a broad class of bilevel problems to global optimality.  The work has recently been extended to mixed-integer problems and an even broader class of nonlinear problems.

`BASBL` solver is based on the Branch-and-Sandwich algorithm and embedded within the open-source [MINOTAUR](https://wiki.mcs.anl.gov/minotaur/index.php/MINOTAUR) toolkit. In `BASBL` Branch-and-Sandwich algorithm was extended to include heuristics for branching and node selection. Numerical comparisons revealed notable performance improvement is achieved. 

External links to bilevel programming (optimization):

1. https://en.wikipedia.org/wiki/Bilevel_optimization
2. [Slides: **An Introduction to Bilevel**
**Programming**, prepared by Chris Fricke](http://www.or.ms.unimelb.edu.au/handouts/Bilevel.pdf)