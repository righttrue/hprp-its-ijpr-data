# Gate 2-B Compact100 screening result

Status: **PASS**.

## Completion and integrity

- MILP: 96/96 completed with one Gurobi thread per run.
- LNS: 288/288 completed and structurally valid.
- MILP statuses: 22 optimal, 48 time-limit feasible, 26 time-limit without an incumbent.
- MILP records with an incumbent: 70/96.
- LNS configuration: Gate 1-selected C03 in all 288 records.
- Data-seed, time-limit, solver-hash, protocol-hash, and selected-config checks: no mismatch.
- Contradictions in which LNS is below a proven optimum beyond tolerance: 0.

The stages were separate and each used 20 physical-core workers. Runtime is
descriptive under this fixed parallel load and is not used for a direct solver
speed claim.

## Solution-quality evidence by size

The three comparison counts use only cells where the MILP returned an
incumbent. Negative mean differences mean that the best of three LNS runs has
a smaller makespan.

| Customers | Instances | MILP optimal | MILP feasible | No incumbent | LNS lower | Equal | MILP lower | Mean LNS-incumbent difference | Median certified gap | Median LNS CV |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 6  | 24 | 22 | 2  | 0  | 0  | 12 | 12 | 0.211% | 0.000% | 0.000% |
| 10 | 24 | 0  | 24 | 0  | 10 | 0  | 14 | -1.341% | 27.619% | 0.000% |
| 20 | 24 | 0  | 16 | 8  | 15 | 0  | 1  | -18.610% | 44.420% | 0.176% |
| 30 | 24 | 0  | 6  | 18 | 6  | 0  | 0  | -28.183% | 48.496% | 0.372% |

For 20 and 30 customers, LNS usually improves the available MILP incumbent,
but the large certified gaps prohibit a near-optimality claim. MILP returned no
incumbent in 8 of the 20-customer and 18 of the 30-customer cells; the valid LNS
solutions provide feasible upper bounds for those cells.

## Exploratory factor screening

The response is the standardized log of the best available feasible makespan,
using the MILP incumbent and three LNS runs. Predictors are standardized. The
design matrix is full rank (11/11), has condition number 1.341, and descriptive
R-squared 0.755. The thresholds are 0.10 for main effects and 0.05 for
interactions.

| Term | Standardized coefficient | Carry forward |
|---|---:|:---:|
| log customers | 0.056 | no |
| main-vehicle ratio | -0.113 | yes |
| sub-vehicle ratio | -0.219 | yes |
| transfer ratio | -0.317 | yes |
| log production scale | 0.738 | yes |
| customers x main ratio | -0.056 | yes |
| customers x sub ratio | -0.015 | no |
| customers x production scale | 0.030 | no |
| main ratio x sub ratio | -0.083 | yes |
| transfer ratio x production scale | -0.153 | yes |

The strongest screened association is the increase in makespan with production
scale. Higher transfer-node density and larger specialised fleets are associated
with smaller makespan. The transfer-density effect is more negative at higher
production scale. These statements are exploratory: transfer ratio and data seed
are cycled through the fractional design, and no coefficient is labelled
confirmatory. Gate 2-C uses independent seeds and a full low/high grid.

## Artifact hashes

- Canonical protocol hash: `02ac12218112d0e677fda0e08acacd47f399d12c506a916b2f89220e7eef3eb6`
- `PROTOCOL.json`: `f20083e9670f00be35088456871c1a1eb89a09c750d5cd4d59835a9ad0a5a3a1`
- `prepare_instances.py`: `1e32e5c56ccfc57e3d247c288f083af59062d4ca0ee1411942e02917fb2ad076`
- `run_gate2b.py`: `fa540d9d08bea4c4ebe2f4f0666a0a10f5dd7dd4f903b25fe472ee2b62df783d`
- `analyze_gate2b.py`: `fd3b8651c29289aad1aba1ffda24f038e3dd875928b1d9ac7237582ff849f0a8`
- instance manifest: `57fd0cbfda0578d4d46bfa1a0bad41124400d33dd0f804707dcfb17fee653055`
- `gate2b_summary.json`: `5471a095bbfcf11fe6c732505730cc4a36b9876112db8b409b1abc3d1bdc5fde`
- `gate2b_screening_analysis.json`: `f4e1b6bb3f5c4c1b106e0cebd59d2813e79db739a90f117afff464265832495f`

Raw records are archived under `results/gate2b_screening/` and are checked by
the release reproducibility audit.
