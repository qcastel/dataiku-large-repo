# Nested Git library size diagnostics

Import `fixtures` as a Git project library on a DSS instance with a 1 MiB soft limit and a 3 MiB hard limit. Leave the exclusion patterns empty on the first attempt.

The report is wider than its display budget. Expand `group-12`, `run-12`, `exports`, `model`, `v2`, and `artifacts` to find the 4 MiB `weights.payload`. Exclude that file and retry. The sibling `keep.txt` and the other small files should still be imported.
