# Uchoa X-set coordinate-derived external spatial benchmark

Status: technical correction required. All records completed, but an expanded
independent audit rejected four HPRP MILP incumbents with disconnected
near-zero-distance cycles. Aggregate claims are withdrawn pending reruns.

## Purpose and interpretation boundary

This experiment tests whether the paper's computational conclusions persist on
spatial structures taken from a widely used external routing benchmark. It does
not reproduce the CVRP, and it does not compare the proposed method with the
published CVRP optima. Only depot and customer coordinates from five Uchoa et
al. X-set instances are used. CVRP demands, capacities, fleet sizes, and
objective values are retained only as source metadata and are excluded from the
HPRP-ITS and TPDR models.

Primary source: Uchoa, E., Pecin, D., Pessoa, A., Poggi, M., Vidal, T., and
Subramanian, A. (2017), “New benchmark instances for the Capacitated Vehicle
Routing Problem,” *European Journal of Operational Research*, 257(3), 845–858,
https://doi.org/10.1016/j.ejor.2016.08.012.

Official data source: CVRPLIB, https://galgos.inf.puc-rio.br/cvrplib/.

## Frozen source and transformation rules

- Source blocks are the five smallest X-set instances in the official CVRPLIB
  ordering: `X-n101-k25`, `X-n106-k14`, `X-n110-k13`, `X-n115-k10`, and
  `X-n120-k6`. This rule is fixed before any HPRP-ITS/TPDR result is observed.
- Coordinates are translated and isotropically scaled into `[5,95]^2`; aspect
  ratio and relative Euclidean distances are preserved.
- The full customer set of each source is partitioned into three deterministic
  k-means clusters. A deterministic, outcome-independent proportional draw
  produces one nested customer sequence per source. Prefixes of length
  5, 7, 10, 20, and 30 define the derived instances.
- Three candidate transfer nodes are placed at deterministic k-means centroids
  of each selected customer set. A minimal deterministic displacement is used
  only if a centroid exactly duplicates an existing location.
- Fleet sizes are fixed at one main vehicle and two sub vehicles.
- Main- and sub-stage processing times are independent deterministic draws from
  a Normal distribution with mean 25 and standard deviation 2.5, rounded to the
  nearest positive minute. A source customer keeps the same processing times in
  every nested prefix.
- Architectures are paired on exactly the same customers, coordinates,
  processing times, and vehicle resources. TPDR excludes transfer nodes because
  they have no role in the traditional production-then-delivery comparator.

## Registered comparisons

### MILP versus LNS

All 25 HPRP-ITS instances are solved by the frozen MILP for 3,600 seconds using
one Gurobi thread and by the Gate-1-selected LNS for 60 seconds using one CPU
thread and search seeds 0–4. The comparison reports the MILP incumbent and lower
bound, the best and dispersion of the five LNS runs, and the certified gap. Run
times are descriptive because the registered budgets differ.

### HPRP-ITS versus traditional production and delivery

The ten instances with 5 or 7 customers are solved by both HPRP-ITS and TPDR
MILPs for 3,600 seconds with one Gurobi thread. A directional architecture claim
is made only when both models prove optimality. Otherwise bounds and incumbents
are reported without treating an incumbent difference as a proven architecture
effect.

## Resource, execution, and reuse rules

- The common `hprp-its-compute-resource-policy-v1` is binding.
- Up to 20 independent runs are executed in parallel within a stage.
- HPRP MILP, TPDR MILP, and LNS stages never overlap.
- No warm start is used.
- A stored result is reused only when instance hash, protocol hash, solver
  identity, time limit, thread count, and seed match and its independent validity
  fields pass. Missing or incompatible records are rerun.
- Raw sources, transformed instances, protocol, code, and result records are
  SHA-256 hashed.

## Planned outputs

- immutable source and transformed-instance manifests;
- 25 HPRP MILP records;
- 10 TPDR MILP records;
- 125 LNS records;
- run-level and aggregate tables for both registered comparisons;
- an audit file that distinguishes complete execution from inferential support.
