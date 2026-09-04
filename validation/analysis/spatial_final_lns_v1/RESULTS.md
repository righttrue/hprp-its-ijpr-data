# Spatial distribution under the final LNS: exploratory results

30 frozen instances (5, 7, 10 customers; data seeds 700--704; uniform/clustered), five search seeds (0--4), 60 seconds per run. Final manuscript configuration, 20 workers, one thread per run. No additional MILP solves. All 150 final schedules validated.

This compares HPRP across spatial distributions, not HPRP against fixed-facility production. It does not isolate clustering from changes in travel distances and transfer-node coordinates.

## Quality and operational summary

Makespan: average of within-instance five-run medians. Other measures: first average over five search runs per instance, then over five data instances. Time values use the instance's model units, not solver CPU seconds.

| Customers | Distribution | Makespan | CV (%) | Bound gap (%) | Travel | Stopped | Stationary idle | Travel-production overlap (%) | Active transfer nodes |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 5 | uniform | 203.626 | 0.362 | 0.807 | 352.585 | 200.949 | 86.274 | 54.042 | 2.000 |
| 5 | clustered | 190.934 | 0.000 | 0.001 | 299.255 | 229.721 | 65.048 | 34.083 | 2.000 |
| 7 | uniform | 259.790 | 0.159 | 19.203 | 498.461 | 222.005 | 112.563 | 69.127 | 2.600 |
| 7 | clustered | 234.625 | 0.267 | 25.841 | 367.780 | 305.395 | 81.880 | 36.757 | 2.160 |
| 10 | uniform | 315.878 | 0.425 | 21.124 | 571.128 | 327.066 | 124.326 | 59.891 | 3.000 |
| 10 | clustered | 306.019 | 0.170 | 18.619 | 405.413 | 483.274 | 151.719 | 34.355 | 2.720 |

Bound gap is 100*(LNS median - MILP lower bound)/LNS median. For time-limited MILP results it is a bound on suboptimality, not actual LNS error. A low run-to-run CV does not imply optimality.

## All paired makespans

Negative change means a smaller clustered makespan. These are different geometries, not a system-versus-baseline improvement rate.

| Customers | Data seed | Uniform median | Clustered median | Clustered change (%) |
|---:|---:|---:|---:|---:|
| 5 | 700 | 193.817 | 192.815 | -0.517 |
| 5 | 701 | 195.262 | 200.404 | 2.634 |
| 5 | 702 | 232.632 | 188.655 | -18.904 |
| 5 | 703 | 186.406 | 197.620 | 6.016 |
| 5 | 704 | 210.015 | 175.178 | -16.588 |
| 7 | 700 | 268.477 | 236.590 | -11.877 |
| 7 | 701 | 237.381 | 217.359 | -8.434 |
| 7 | 702 | 261.967 | 225.414 | -13.953 |
| 7 | 703 | 270.944 | 252.056 | -6.971 |
| 7 | 704 | 260.184 | 241.706 | -7.102 |
| 10 | 700 | 331.160 | 299.320 | -9.615 |
| 10 | 701 | 310.031 | 300.320 | -3.133 |
| 10 | 702 | 303.816 | 307.986 | 1.372 |
| 10 | 703 | 316.440 | 315.941 | -0.158 |
| 10 | 704 | 317.944 | 306.530 | -3.590 |

## Instance-level search stability

| Customers | Data seed | Distribution | Best | Median | Worst | CV (%) | Bound gap (%) |
|---:|---:|---|---:|---:|---:|---:|---:|
| 5 | 700 | clustered | 192.815 | 192.815 | 192.815 | 0.000 | 0.000 |
| 5 | 700 | uniform | 193.817 | 193.817 | 193.817 | 0.000 | 0.004 |
| 5 | 701 | clustered | 200.404 | 200.404 | 200.404 | 0.000 | -0.000 |
| 5 | 701 | uniform | 195.262 | 195.262 | 195.262 | 0.000 | 0.000 |
| 5 | 702 | clustered | 188.655 | 188.655 | 188.655 | 0.000 | 0.000 |
| 5 | 702 | uniform | 231.710 | 232.632 | 232.632 | 0.177 | 0.396 |
| 5 | 703 | clustered | 197.620 | 197.620 | 197.620 | 0.000 | 0.005 |
| 5 | 703 | uniform | 186.406 | 186.406 | 186.406 | 0.000 | 0.000 |
| 5 | 704 | clustered | 175.178 | 175.178 | 175.178 | 0.000 | 0.000 |
| 5 | 704 | uniform | 202.400 | 210.015 | 210.015 | 1.633 | 3.634 |
| 7 | 700 | clustered | 236.590 | 236.590 | 238.590 | 0.377 | 28.568 |
| 7 | 700 | uniform | 268.477 | 268.477 | 268.477 | 0.000 | 0.007 |
| 7 | 701 | clustered | 215.723 | 217.359 | 217.359 | 0.337 | 21.788 |
| 7 | 701 | uniform | 237.381 | 237.381 | 237.381 | 0.000 | 28.385 |
| 7 | 702 | clustered | 225.414 | 225.414 | 225.414 | 0.000 | 25.027 |
| 7 | 702 | uniform | 261.967 | 261.967 | 261.967 | 0.000 | 12.247 |
| 7 | 703 | clustered | 251.275 | 252.056 | 252.056 | 0.170 | 25.810 |
| 7 | 703 | uniform | 270.944 | 270.944 | 270.944 | 0.000 | 22.250 |
| 7 | 704 | clustered | 241.706 | 241.706 | 243.706 | 0.452 | 28.012 |
| 7 | 704 | uniform | 260.184 | 260.184 | 264.315 | 0.796 | 33.124 |
| 10 | 700 | clustered | 299.320 | 299.320 | 299.320 | 0.000 | 16.477 |
| 10 | 700 | uniform | 331.160 | 331.160 | 333.211 | 0.338 | 24.508 |
| 10 | 701 | clustered | 300.320 | 300.320 | 300.320 | 0.000 | 17.754 |
| 10 | 701 | uniform | 310.031 | 310.031 | 310.031 | 0.000 | 20.331 |
| 10 | 702 | clustered | 307.986 | 307.986 | 311.986 | 0.579 | 20.776 |
| 10 | 702 | uniform | 303.816 | 303.816 | 311.500 | 1.099 | 19.688 |
| 10 | 703 | clustered | 315.941 | 315.941 | 315.941 | 0.000 | 18.339 |
| 10 | 703 | uniform | 316.440 | 316.440 | 316.440 | 0.000 | 18.468 |
| 10 | 704 | clustered | 305.530 | 306.530 | 307.530 | 0.273 | 19.747 |
| 10 | 704 | uniform | 317.944 | 317.944 | 322.861 | 0.690 | 22.628 |

## Interpretation limits

- Stopped time includes production performed while stationary. It is not pure waiting loss.
- Stationary idle excludes stationary production, but cannot all be attributed to vehicle synchronisation.
- Overlap is an observed schedule fraction, not a causal estimate of makespan savings.
- Operational measures describe the returned schedules; equal-makespan alternatives may differ.
- Search seeds measure algorithm variability, not independent spatial replications.
- These 5--10 customer instances do not establish large-instance scalability.
- Raw instances, solver versions, configuration and run hashes are preserved in PROTOCOL.json and RUN_AUDIT.json.
