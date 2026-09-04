# Processing-time sensitivity experiment

Status: complete. All 70 MILP runs and 350 LNS runs are present, and the paired
transformation audit passes.

This experiment reuses the 35 mean-25 instances and changes only the two
customer processing-time vectors. The existing integer times are multiplied by
2 and 4 to create target-mean levels 50 and 100. Coordinates, customer and
transfer-node sets, fleets, and data seeds remain paired. The safe big-M value is
recomputed and every transformation is hash-audited.

Execution conditions reproduce the main comparison: MILP uses 3,600 seconds,
one Gurobi thread, and the data seed; LNS uses 60 seconds and search seeds 0--4.
The common 20-worker policy is used within a stage. MILP and LNS stages run
sequentially and records are reused only when their protocol and instance hashes
match.

Run from `05.Final_Study` with the `groubi` environment:

```powershell
python experiments/processing_time_sensitivity/run_processing_time_sensitivity.py --stage prepare
python experiments/processing_time_sensitivity/run_processing_time_sensitivity.py --stage milp
python experiments/processing_time_sensitivity/run_processing_time_sensitivity.py --stage lns
python experiments/processing_time_sensitivity/run_processing_time_sensitivity.py --stage summarize
```

The paired input manifest is stored under
`data/instances/sequential_35_processing_time_sensitivity_v1`. Experiment
protocols and raw records are registered in `WORKSPACES.json`; consolidated
results are written to
`analysis/sequential_35_processing_time_sensitivity_v1`.
The merged mean-5/10/25/50/100 access tables are under
`analysis/processing_time_sensitivity_all_v1`.
