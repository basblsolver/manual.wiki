### Software requirements

In order to use `MINOTAUR/BASBL`, users will need to have a `MINOTAUR` installed (See [Minotaur_Download](https://wiki.mcs.anl.gov/minotaur/index.php/Minotaur_Download)). `MINOTAUR` is completely open-source and provides interfaces for `AMPL` and classical `branch-and-bound` algorithms.

### `BASBL` solver's prerequisites

`BASBL` is capable of solving nonlinear bilevel programming (__NLBP__) models.

In order to achieve convergence to global optimality:
* Explicit bounds must be known for all variables.
* All the functions involved in (NLBP) must be bounded from below and/or above and continuous on __X__ x __Y__.
* A constraint qualifications holds for the inner problem for all __x__ values.