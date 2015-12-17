`BASBL` is capable of solving nonlinear bilevel programming (__NLBP__) models.

### `BASBL` solver's prerequisites

In order to achieve convergence to global optimality:
* Explicit bounds must be known for all variables
* All the functions involved in (NLBP) must be bounded from below and/or above and continuous on __X__ x __Y__.
* A constraint qualifications holds for the inner problem for all __x__ values.