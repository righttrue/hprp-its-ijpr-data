# Computational resource policy

Policy ID: `hprp-its-compute-resource-policy-v1`  
Effective date: 25 August 2026

All paper-facing performance experiments use the same per-run computational
resource allocation. A MILP run uses one process and Gurobi `Threads=1`. An LNS
run uses one process and one CPU thread. Independent runs within one homogeneous
stage are executed with at most 20 parallel workers, matching the workstation's
20 physical cores. BLAS/OpenMP-related environment variables are capped at one
thread inside every worker.

MILP and LNS stages are never executed concurrently. HPRP and TPDR MILP stages
are also kept separate when their runtimes are compared. This separates
parallel throughput from per-run resource allocation and prevents nested
parallelism or CPU oversubscription.

Runtime comparisons are admissible only for records produced on the designated
workstation under this policy. Objective values and certified bounds from a
different explicitly documented policy may be retained as historical evidence,
but they must not be mixed into a policy-v1 runtime table.

Existing records are reusable only if their protocol explicitly records the
matching run-level process/thread allocation and parallel worker count.
Automatic Gurobi thread selection (`Threads=0` or an unset parameter), an
unspecified LNS process allocation, or a different concurrent-load policy makes
the record ineligible for the policy-v1 performance dataset.
