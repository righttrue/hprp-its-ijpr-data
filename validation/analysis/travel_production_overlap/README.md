# Archived production--travel overlap audit

## Result

The 300 archived overlap-allowed empirical runs were re-analysed from their
stored, independently decoded event times. The audit reproduces the previously
stored sub-stage overlap values to within `1.14e-13` minutes and passes all
completeness and range checks.

Across the 300 runs, the median concurrent work was 93.05 main-stage minutes
and 238.17 sub-stage minutes, or 327.55 vehicle-minutes in total. The median
fractions of processing performed while the same vehicle was moving were:

| Measure | Median | Interquartile range | Work-weighted ratio |
|---|---:|---:|---:|
| Main-stage processing overlap | 2.96% | 2.64--3.50% | 2.97% |
| Sub-stage processing overlap | 8.60% | 7.03--10.46% | 8.17% |
| Total processing overlap | 5.55% | 4.89--6.11% | 5.43% |

Conversely, a median 62.29% of total travel vehicle-minutes occurred while the
same vehicle was processing an order. This percentage is high because travel
is shorter than the total production workload; it does not mean that 62.29% of
makespan was saved.

## Interpretation boundary

These values show how much concurrency the stored schedules *use*. They do not
identify the makespan advantage caused by concurrency. Some overlapping work
can occur away from the critical path, and a no-overlap system could change its
route, assignment, and production order. A causal makespan statement therefore
requires a paired counterfactual.

The proposed follow-up uses an exact fixed-decision scheduling MILP: for a
stored solution, all routes, assignments, transfer-node choices, and production
orders remain fixed, while travel and production on each vehicle are forced to
be non-overlapping. If its optimal makespan is \(T^{\mathrm{no}}(X)\) and the
archived decoder value is \(T^{\mathrm{ov}}(X)\), the conditional concurrency
gain is

\[
100\,\frac{T^{\mathrm{no}}(X)-T^{\mathrm{ov}}(X)}
{T^{\mathrm{no}}(X)}.
\]

This isolates the scheduling value of concurrency for the same operational
plan. It must be labelled a fixed-plan counterfactual, not the advantage over a
globally re-optimised no-overlap system.

## Files

- `run_level_overlap.csv`: all 300 run-level overlap measurements.
- `block_seed_medians_overlap.csv`: the registered first aggregation step,
  containing five-seed medians for all 60 data cells.
- `summary_by_size_and_configuration.csv`: 12 size--configuration summaries.
- `SUMMARY.json`: overall results and integrity checks.
- `analyze_existing_overlap.py`: reproducible calculation from archived JSON
  records.
