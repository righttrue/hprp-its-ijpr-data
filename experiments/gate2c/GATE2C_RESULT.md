# Gate 2-C independent confirmation result

Status: **PASS** (completed 2026-08-12).

## Protocol and completeness

- Protocol: `hprp-its-gate2c-independent-confirmation-v1`
- Canonical protocol hash: `ca60befd50fb5c270e661487696c975652ebc89ee5a7794d310b133704668bd0`
- Design: 180 full-factorial instances using independent data seeds 300--304.
- Factors: customer count 10/20/30, balanced/main-constrained/sub-constrained
  fleet, transfer ratio 0.10/0.50, and production scale 0.10/1.00.
- LNS: 540/540 completed and structurally valid (300 seconds, search seeds
  0--2, selected C03 configuration).
- MILP: 132/132 completed (3,600 seconds, one thread, solver seed equal to
  the data seed): 14 optimal, 93 time-limit feasible, and 25 time-limit
  without an incumbent.
- No LNS objective was below a proven MILP optimum beyond the registered
  numerical tolerance.

The primary response is the log of the within-instance median LNS makespan over
three search seeds. Effects are geometric percent changes. The 95% intervals
use 10,000 deterministic bootstrap resamples of the five independent data-seed
clusters. With only five clusters, no confirmatory p-values are claimed.

## Prespecified confirmation contrasts

| Contrast | Geometric change | Cluster-bootstrap 95% CI | Direction replicated? |
|---|---:|---:|:---:|
| Main-constrained minus balanced | 23.288% | [22.675%, 24.208%] | Yes |
| Sub-constrained minus balanced | 31.261% | [30.500%, 32.240%] | Yes |
| Balanced minus mean asymmetric fleets | -21.391% | [-21.939%, -20.999%] | Yes |
| Transfer 0.50 minus 0.10 | -24.008% | [-25.162%, -22.846%] | Yes |
| Production scale 1.00 minus 0.10 | 218.570% | [210.862%, 226.783%] | Yes |
| Main-constraint contrast at n=30 minus n=10 | -3.053% | [-3.564%, -2.549%] | **No** |
| Transfer high-low at scale 1.00 minus scale 0.10 | -16.517% | [-18.533%, -14.452%] | Yes |

Six of seven carried-forward terms replicate their registered directions. The
customer-count by main-constraint contrast is precisely estimated in the
opposite direction and is therefore reported as a failed directional
replication, not as a confirmed screening effect.

## MILP and LNS evidence by size

| Customers | Instances | MILP selected | MILP optimal | MILP incumbent | LNS lower | Equal | MILP lower | Mean difference | Median certified gap | Median LNS CV |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 60 | 60 | 14 | 60 | 14 | 7 | 39 | 1.060% | 16.038% | 0.000% |
| 20 | 60 | 60 | 0 | 44 | 41 | 0 | 3 | -9.801% | 32.301% | 0.108% |
| 30 | 60 | 12 | 0 | 3 | 3 | 0 | 0 | -27.591% | 54.046% | 0.443% |

The lower/equal comparison counts and mean differences use only cells with a
MILP incumbent; negative differences favour the best of three LNS runs. The large certified gaps at
20 and 30 customers preclude near-optimality claims.

## Canonical artifact hashes

| Artifact | SHA-256 |
|---|---|
| `PROTOCOL.json` | `df16f497aa5547724e6d771679e85fe7b306eec190d2a459a63d2d357c566bca` |
| `prepare_instances.py` | `fb7a77db0d4517ba9b3fd7689b71e893ef0384b021a080154c0715824feeb2a0` |
| `run_gate2c.py` | `71b03e10f23e7c09ab80ab9673f7519814f540bf18e6578e20c152bbae57970e` |
| `analyze_gate2c.py` | `8c528705bcd3548bb67103ef3a8309da41b3170d162a888a82155beb59a490de` |
| Instance manifest | `fe4b562b12b8d4e5638f5fa5a0108c77ca419089f17d8f75da5670d0ed346990` |
| `gate2c_summary.json` | `3b7731731fe1c6c985e8399be73b06404ae5c326995cb09fbc52155321d6c633` |
| `gate2c_instance_summary.csv` | `afebb60ea675da8943a824f6f8f40d07b5f5b15de018be6606b030e530ed94be` |
| `gate2c_by_size.csv` | `fd020588218846322b20956aba94fbdb4569c0db8720c7bad3bf00e5cbfac1d0` |
| `gate2c_confirmation_analysis.json` | `9e65b951333abdc53e1f99f98eb5297e53b4a33cc22e10a87c17a923904ef429` |
| `gate2c_confirmation_contrasts.csv` | `9e592ae5da452a34f78abc291ac330228883472027339766e0a40d2448a3640e` |

Raw restart-safe records are archived under `results/gate2c_confirmation/` and
checked by the release reproducibility audit. The aggregate files above remain
the canonical paper-facing evidence.
