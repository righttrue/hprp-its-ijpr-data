# Data dictionary

## Synthetic instance JSON

The current instance schema is version 4.

| Field | Meaning |
|---|---|
| `schema_version` | Instance schema version; expected value `4` |
| `generator_version` | Version of the deterministic instance generator |
| `problem` | Problem name and acronym (`HPRP-ITS`) |
| `instance_id` | Human-readable unique instance identifier |
| `family` | Experimental suite or profile |
| `seed`, `data_seed` | Deterministic data-generation seed |
| `sets.customers` | Customer identifiers |
| `sets.dcs` | Candidate transfer-node identifiers |
| `sets.main`, `sets.sub` | Main- and sub-vehicle identifiers |
| `coordinates` | Physical coordinates used for Euclidean travel instances |
| `travel_time` | Explicit travel-time matrix when the empirical mode is used |
| `processing_time_main` | First-stage processing time by order |
| `processing_time_sub` | Second-stage processing time by order |
| `big_m` | Conservative timing horizon used by the MILP |
| `distance_rule` | Travel-time construction rule |
| `generation` | Frozen factor levels and generator metadata |
| `instance_hash` | Canonical SHA-256 identity of the instance |

Each suite contains `manifest.json` and usually `manifest.csv`. The JSON
manifest is the authority for schema, file hashes, and suite construction.

## LNS result JSON

| Field | Meaning |
|---|---|
| `solver_file_sha256` | Wrapper/runner hash |
| `selected_solver_sha256` | Executable LNS hash used for the run |
| `protocol_id`, `protocol_hash` | Frozen experiment identity |
| `instance_id`, `instance_hash` | Input identity |
| `run_seed` | Stochastic search seed |
| `time_limit`, `elapsed` | Requested and observed run time in seconds |
| `objective` | Best decoded makespan |
| `valid`, `validation_reason` | Independent structural/temporal validation outcome |
| `iterations`, `best_iteration` | Search progress |
| `telemetry` | Operator and search counters |
| `solution_metrics` | Derived travel, waiting, utilisation, or overlap metrics |
| `best_solution` | Routes, transfer assignment, production order, and objective |
| `runtime_environment` | Python/platform execution metadata |

## MILP result JSON

| Field | Meaning |
|---|---|
| `solver_file_sha256` | MILP source identity |
| `status`, `gurobi_status` | Normalised and native termination status |
| `objective` | Feasible incumbent makespan, or null when absent |
| `best_bound` | Final Gurobi lower bound |
| `mip_gap_pct` | Solver-reported relative gap in percent |
| `runtime_seconds`, `time_limit_seconds` | Observed and requested solver time |
| `threads` | Gurobi thread count; registered runs use one |
| `node_count`, `solution_count` | Branch-and-bound diagnostics |
| `solution` | Selected arcs, routes, assignments, and production orders |
| `instance_hash`, `protocol_hash` | Input and protocol identities |

## Aggregate CSV/JSON

CSV files are UTF-8 and include a header row. Empty MILP objectives represent
instances without a feasible incumbent, not zero. A dash in a LaTeX table is a
presentation value and is not stored as a numeric observation. Search-seed runs
are algorithmic repetitions; they are not independent operational samples.

## Empirical-case provenance

`data/empirical_case/selection/selected_parts_manifest.json` records 100
selected Thingi10K meshes, including creator, original and normalised licence,
immutable download URL, geometry checks, byte size, and SHA-256. The STL files
are not included.

`data/empirical_case/slicing/slicing_manifest.json` and `slicing/records/`
record slicer version/profile hashes, dimensions, estimated time, material
quantities, and generated G-code hashes. `data/empirical_case/instances/`
contains the final transformed planning inputs used by the 300 runs.

