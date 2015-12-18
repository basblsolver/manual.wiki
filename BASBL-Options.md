The `BASBL` options allow the user to control termination tolerances, branching and node selection strategies, heuristic for upper bounding procedure, and output (log) options as detailed in this section.

#### Options Style

In `MINOTAUR` toolkit options (see [Minotaur_Options](https://wiki.mcs.anl.gov/minotaur/index.php/Minotaur_Options)) by default are specified as `option-name` and `option-value` pairs. e.g. `--basbl_iter_limit 100` sets the option-name `--basbl_iter_limit` to a value of `100`. The option-names are __case insensitive__. So `--basbl_iter_limit 100`, `--BASBL_iter_limit 100`, `--basbl_ITER_LIMIT 100` are __all equivalent__. Option values on the other hand, are case sensitive. So `--basbl_global_solver BARON`, is different from `--basbl_global_solver baron`.

#### `BASBL` Options

  __Option__               |  __Description__                                 | __Default__  |
-------------------------- | ---------------------------------                | ------------ |
`--basbl_outer_tol`        | Outer optimality tolerance                       | 1e-3
`--basbl_inner_tol`        | Inner optimality tolerance                       | 1e-5
`--basbl_global_solver`    | Global NLP solver                                | GAMS/BARON
`--basbl_local_solver`     | Global NLP solver                                | GAMS/MINOS
`--basbl_branching_rule`   | Branching variable selection strategy            | YX
`--basbl_selection_rule`   | Node selection rule                              | Best Fl-lf
`--basbl_iter_limit`       | Maximum number of Branch-and-Sandwich iterations | 100
`--basbl_ub_heuristics`    |  heuristic local search options true/false       | true
`--basbl_log_level`        | Verbosity of Branch-and-Sandwich: 0-6            | 2