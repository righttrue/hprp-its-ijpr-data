# MILP redundancy audit

This directory records the controlled comparison between the frozen MILP
release 1.0.0 and the independently implemented redundancy-reduced candidate.

## Scope

- 20 Gate 0 instances: LP relaxation and discrete-solution-fixed MILP
- 5 Gate 0 small instances: unrestricted MILP to proven optimality
- Gurobi threads: 1
- equality tolerance: `1e-6`
- free-MILP limit: 120 seconds per model

The reduced candidate removes the depot-balance rows implied by node flow,
per-vehicle degree caps dominated by global visit constraints, the per-`psi`
main-completion rows dominated by the assignment-aggregated condition, the
zero-cost direct depot arc, and redundant endpoint time variables/rows. The
five valid inequalities are retained.

## Result

- Audit status: **PASS**
- Variables over 20 models: 11,240 -> 10,920 (2.85% reduction)
- Constraints over 20 models: 27,860 -> 25,260 (9.33% reduction)
- Maximum LP-bound difference: `5.684341886080802e-14`
- Maximum fixed-objective difference: `0.0`
- All five free MILP pairs reached `OPTIMAL` with equal objectives
- Median fixed solve time: 0.00311 -> 0.00283 seconds
- Median free solve time: 21.97 -> 20.12 seconds

Runtime observations are descriptive because only five free instances and one
run per model were used; the audit establishes equivalence, not a general speed
dominance claim.

Machine-readable evidence is in `redundancy_audit.json`,
`fixed_and_lp_comparison.csv`, and `free_milp_comparison.csv`.
