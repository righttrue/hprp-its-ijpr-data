# Augerat replacement experiment

> Public data-only release note: the 250 derived instance files, frozen
> protocol, 8,350 raw records, audits, and table artifacts are distributed.
> Referenced runner/analyser Python files and original `.vrp` benchmark files
> are not included. Their hashes and source provenance remain in the protocol
> and input manifest.

The user authorised the manuscript data replacement and execution of the
registered plan on 12 September 2026. This folder owns the Augerat suite;
historical Uchoa inputs and results are preserved.

- Inputs: 250 (27 A and 23 B sources, each at 5/7/10/20/30 customers).
- Technical verification: `../../results/augerat_spatial_smoke/AUDIT.json`
  records 40 completed checks. Thirty-eight runs produced independently
  validated schedules; two 10-second MILPs ended without an incumbent.
- Full protocol: `PROTOCOL.json`, 8,350 runs, 20 workers, one thread per run.
- Runtime state: `../../results/augerat_spatial_v1/progress.json`.
- Console logs: `runner.stdout.log` and `runner.stderr.log` in that result folder.
- Individual MILP logs: `logs/E1/` and `logs/E2/` in that result folder.
- All incumbents are independently replayed. HPRP selected arcs are checked
  for depot connectivity. Production/travel overlap is measured separately
  for main and sub vehicles, with both denominators recorded.

Stages run in order: E1 HPRP MILP, E2 fixed-facility MILP, E3 equal-time
configuration comparison, E4 equal-iteration comparison, E5 2x2 ablation.
Gurobi uses the registered user's local licence and a 2 GB soft memory limit
per model. No GitHub or Overleaf operations are performed.

After all stages, the runner calls `analyze_results.py`, which checks the
complete record inventory, replays saved solutions, checks cross-method bounds,
and creates `../../reports/AUGERAT_EXPERIMENT_RESULTS_KO.md` with detailed CSV
files under `../../analysis/augerat_spatial_v1/`. `ANALYSIS_COMPLETED.json`
is written only after this succeeds. A run-stage PASS alone does not imply
the final analysis has completed.

The working manuscript already describes Augerat. Superseded Uchoa numerical
claims and the Uchoa Gantt example have been removed from the working draft;
validated random results remain. A visible draft note marks Augerat results
as underway. Before-edit manuscript files are in
`../../revisions/augerat_data_20260912/`.

## Resume and failure handling

Do not start another copy while the PID in `RUNNING.json` is alive. On a clean
restart, rerun the exact command registered in `PROTOCOL.json` under the
Gurobi-licensed account. Completed compatible serial blocks are reused;
incompatible records, incomplete blocks and recorded errors require inspection.
Do not delete them or silently mix a revised protocol into this experiment.
The runner writes `STOPPED.json` if it exits with an error and stops before
the next stage if any run failed. Time- or memory-limit termination without
an incumbent remains a reported solver outcome rather than a missing record.

Two unsuccessful technical attempts were preserved separately: an unlicensed
sandbox-account attempt and an attempt interrupted by a transient Dropbox
file lock. Neither is part of the 40 passing checks or the full experiment.
