The `BASBL` options allow the user to control termination tolerances, branching and node selection strategies, heuristic for upper bounding procedure, and output (log) options as detailed in this section.

#### Options Style

All options by default are specified as `option-name` and `option-value` pairs. e.g. `--basbl_iter_limit 100` sets the option-name `--basbl_iter_limit` to a value of `100`. The option-names are __case insensitive__. So '--bnb_time_limit 200', '--BNB_time_limit 200', '--bnb_TIME_LIMIT 200' are all equivalent. Option values on the other hand, are case sensitive. So '--nlp_engine IPOPT', is different from '--nlp_engine ipopt'.