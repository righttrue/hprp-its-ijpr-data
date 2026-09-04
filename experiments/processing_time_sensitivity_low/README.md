# Low processing-time sensitivity experiment

Status: complete. All 70 MILP runs and 350 LNS runs are present, and the
post-run audit passes.

This experiment extends the paired 35-instance processing-time sensitivity
design to target means 5 and 10. The same mean-25 source instances are used;
their main- and sub-stage processing times are multiplied by 0.2 and 0.4,
respectively. Coordinates, customer and transfer-node sets, fleets, capacities,
and data seeds remain fixed, while the safe big-M value is recomputed.

MILP uses 3,600 seconds, one Gurobi thread, and the data seed. LNS uses 60
seconds, one CPU thread, and search seeds 0--4. The common resource policy is
used, MILP and LNS stages do not overlap, no warm start is used, and a stored
run is reused only when all instance and protocol hashes agree.

The post-run audit retains every raw MILP and LNS record and derives run-level
makespan, runtime, iterations, main/sub route time, main/sub processing work,
main/sub/total processing--travel overlap in minutes and as processing shares,
travel concurrent with production, utilisation, active transfer nodes, waiting
proxies, seed dispersion, and paired changes from the mean-25 baseline.

The canonical status is `STATUS.json`; validated analysis is under
`../../analysis/sequential_35_processing_time_sensitivity_low_v1/`. The merged
mean-5/10/25/50/100 access tables are under
`../../analysis/processing_time_sensitivity_all_v1/`. Runtime controller logs
are retained under `../../results/processing_time_sensitivity_low_pipeline/`
and are not part of the Git-tracked evidence.

Run from `05.Final_Study` with the `groubi` environment:

```powershell
python experiments/processing_time_sensitivity_low/run_low_processing_time_sensitivity.py --stage prepare
python experiments/processing_time_sensitivity_low/run_low_processing_time_sensitivity.py --stage milp
python experiments/processing_time_sensitivity_low/run_low_processing_time_sensitivity.py --stage lns
python experiments/processing_time_sensitivity_low/run_low_processing_time_sensitivity.py --stage summarize
```
