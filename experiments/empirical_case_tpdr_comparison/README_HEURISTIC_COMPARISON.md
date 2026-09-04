# Proposed heuristic versus existing public-data MILP results

This experiment adds heuristic runs to all 120 registered public-data-derived
microcases. It does not rerun MILP, change the frozen solver, tune parameters,
use MILP warm starts, or include Uchoa cases.

## Design

- 5 and 7 customers, nested within each source/assignment block.
- Parent routing datasets: 25, 50, and 99 customers.
- Five part-assignment blocks and four stage-2 scenarios per source/size.
- Five independent search seeds per instance, 60 seconds per run: 600 runs.
- 20 worker processes, one CPU thread per run, following RESOURCE_POLICY.json.
- The published explicit travel-time matrices are used by both methods.
- Existing HPRP MILP records have a 3,600-second limit and one solver thread.
- Four two-second technical checks are stored separately and excluded from results.

The source datasets combine published routing data, slicer-derived processing
times, and literature-based stage-2 scenarios. They are not field observations
of a working mobile-production system. The five blocks are not five independent
geographic regions.

## Execution and resumption

From the project root, using the existing Python environment:

```powershell
& 'C:/Users/korea/anaconda3/envs/groubi/python.exe' 05.Final_Study/experiments/empirical_case_tpdr_comparison/run_heuristic_comparison.py --prepare
& 'C:/Users/korea/anaconda3/envs/groubi/python.exe' 05.Final_Study/experiments/empirical_case_tpdr_comparison/run_heuristic_comparison.py --run
```

The second command resumes valid, protocol-matching records. Do not start a
second runner while the first is active. Do not modify code or input files after
registration: their hashes are frozen in PROTOCOL.json.

## Outputs and verification

Results are stored under `05.Final_Study/results/empirical_microcase_heuristic_60s_v1/`:

- `PROTOCOL.json`: full input, MILP-record, solver, and configuration hashes.
- `PREFLIGHT.json` and `technical_tests/`: input checks and excluded technical runs.
- `progress.json`: actual completion count and runner status.
- `records/`: the 600 performance records, each with its solution and independent validation.
- `errors/`: retained diagnostics if a run fails; never silently excluded.

After completion:

```powershell
& 'C:/Users/korea/anaconda3/envs/groubi/python.exe' 05.Final_Study/analysis/build_section54_comparison.py
```

This audits all inputs and schedules again and generates the full 120-instance
report, grouped summaries, and an uninserted LaTeX table. It refuses to publish
partial public-data results. The heuristic's best-of-five uses 300 seconds in
total; it must not be described as one 60-second run. Bound gaps use the MILP
lower bound, not an assumed optimum. Better/tied/worse counts use a
0.005-minute comparison tolerance.

The existing random-35 table is preserved. Its MILP values originate from an
archived solver-default-thread experiment, not the current one-thread records.
The analysis retains this provenance distinction for later manuscript review;
it does not automatically overwrite or insert that table into main.tex.
