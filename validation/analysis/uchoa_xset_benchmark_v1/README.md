# Uchoa X-set benchmark analysis

Status: invalidated pending technical correction. The expanded independent
connectivity audit rejected four HPRP MILP incumbents. Generated aggregate
tables are suppressed until corrected records pass.

This directory is the concise access layer for the coordinate-derived Uchoa
benchmark. Run `build_summary.py` after the experiment audit to regenerate:

- `SUMMARY.json`: completion, architecture, algorithm, and interpretation
  summary;
- `algorithm_by_size.csv`: five-row MILP--LNS size summary;
- `architecture_exact_pairs.csv`: the six pairs with two proven optima;
- `../../manuscript/tables/uchoa_algorithm_by_size.tex` and
  `../../manuscript/tables/uchoa_architecture_exact.tex`: manuscript-ready but
  not yet included tables.

The raw 160 records remain under `../../results/uchoa_xset_benchmark/`. The
analysis never imports CVRP demands, capacities, or published CVRP objective
values.
