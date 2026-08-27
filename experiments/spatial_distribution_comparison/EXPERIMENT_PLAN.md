# Customer spatial distribution: HPRP-ITS versus traditional production

## Research question

Does the makespan advantage of HPRP-ITS over traditional production and direct
routing (TPDR) change when customers are spatially clustered rather than
non-clustered?

The traditional comparator must never use a transfer node. This is enforced in
`traditional_pms_routing/tpdr_milp.py`: its loader retains only `o`, `op`, and
customer coordinates. Candidate `d` nodes are therefore absent from every
TPDR route graph, while the paired HPRP instance retains them.

## Why the existing generator is not sufficient

The release generator samples customer and transfer-node coordinates from
independent uniform distributions. Reusing it without modification would not
create a clustered treatment, and independently sampling `d` locations would
confound customer clustering with transfer-node luck.

The additional experiment therefore uses a separate spatial-generation layer.
The frozen release generator, HPRP solver, valid inequalities, LNS, and TPDR
solver are not modified.

## Confirmatory controlled design

| Factor | Levels / rule |
|---|---|
| Customer distribution | uniform; two-cluster Gaussian |
| Customers `C` | 5, 7, 10 |
| Data seeds | 700, 701, 702, 703, 704 |
| Main / sub resources | 1 / 2 (`sub > main`, as required by the final experiment policy) |
| Candidate transfer nodes `D` | 3 |
| Depot | fixed at (50, 50) |
| Processing time | base Normal(100, 10), scaled by 0.25; target mean 25 and SD 2.5 |
| `d` placement | deterministic farthest-first k-means centroids of customer coordinates |
| HPRP MILP | release 1.1.0, valid inequalities on, 1 Gurobi thread, 3,600 s |
| TPDR MILP | TPDR 1.0.0, 1 Gurobi thread, 3,600 s, no `d` nodes |

There are 15 paired spatial cells and 30 source instances. Each source instance
is solved by HPRP and TPDR, for 60 one-thread MILP runs and a worst-case serial
budget of 60 hours. Execution is sequential and restart-safe.

Within each `(C, seed)` block, uniform and clustered instances have identical
processing times, fleets, depot, and `d`-placement algorithm. The algorithm is
the same across distributions, but the resulting `d` coordinates appropriately
follow each customer geometry. Mean nearest-neighbour distance is recorded as a
manipulation check; its clustered median must be below the uniform median before
performance runs are enabled.

## Outcomes and interpretation

Primary outcome: makespan difference

`advantage = TPDR makespan - HPRP makespan`.

A positive value favours HPRP-ITS. The percentage form divides this value by
the TPDR makespan. For a time-limited pair, incumbent-to-incumbent differences
are descriptive and must not be labelled optimal. The following bound-based
claims remain valid:

- `HPRP incumbent < TPDR lower bound`: certified HPRP dominance;
- `TPDR incumbent < HPRP lower bound`: certified TPDR dominance;
- otherwise: unresolved by the time limit.

The distribution interaction is the paired difference between clustered and
uniform HPRP advantages within the same `(C, seed)` block. With only five seed
blocks, report all block-level values, medians, and a seed-cluster bootstrap
interval. Do not rely on asymptotic instance-level p-values or treat the 30
instances as independent replications.

## Solomon benchmark review

Solomon's original data are vehicle-routing problems with time windows (VRPTW),
and the standard evaluation uses a hierarchical vehicle-count/distance
objective. HPRP-ITS and TPDR instead include two production stages and minimise
makespan, while the present models do not use Solomon demand, capacity, service
time, or time-window constraints. Consequently, a direct claim against Solomon
best-known solutions would be invalid.

Solomon files may be used only as an external **coordinate profile** robustness
check:

1. Use representative `C`, `R`, and `RC` files from the official distribution.
2. Import coordinates only and label every output
   `Solomon-coordinate-derived`; retain source file names and checksums.
3. Generate processing times and `d` candidates with the controlled rules above.
4. Run the same HPRP/TPDR comparison, but report it as supplementary evidence,
   not a Solomon benchmark score.
5. Do not mix these rows into the confirmatory synthetic estimate.

The experiment module includes a parser and audit function. The notebook keeps
this optional audit disabled until official source files have been placed
locally; no unverified download or silent benchmark transformation occurs.

Authoritative references:

- Solomon, M. M. (1987), *Algorithms for the Vehicle Routing and Scheduling
  Problems with Time Window Constraints*, Operations Research 35(2), 254–265:
  https://pubsonline.informs.org/doi/10.1287/opre.35.2.254
- SINTEF, Solomon benchmark and 100-customer results:
  https://www.sintef.no/projectweb/top/vrptw/solomon-benchmark/
  and https://www.sintef.no/projectweb/top/vrptw/100-customers/

## Reproducibility gates

Before a long run, the notebook verifies:

- exactly 30 valid, immutable source instances and 15 complete spatial pairs;
- clustered median nearest-neighbour distance below the uniform median;
- identical processing times within every uniform/clustered pair;
- fixed `(M,S,D)=(1,2,3)`, `sub > main`, and centred depot;
- TPDR's loaded node set contains no `d` node;
- hashes of both solvers, the release manifest, generator, and spatial module;
- one-thread, sequential, 3,600-second protocol settings;
- atomic record validation and automatic configuration-derived experiment ID.

Re-running with unchanged settings resumes valid records. Changing any bound
setting, data hash, or code hash selects a new experiment workspace instead of
raising an experiment-ID mismatch or overwriting prior evidence.
