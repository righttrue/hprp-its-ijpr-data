# Uchoa X-set coordinate-derived benchmark: technical correction required

Status: all 160 registered runs completed, but the independent post-run audit
is `FAIL_REQUIRES_CORRECTION`. No aggregate HPRP--TPDR or MILP--LNS claim from
this experiment may enter the manuscript until the affected HPRP records are
rerun and the full audit passes.

## Audit finding

Four HPRP MILP incumbents contain a customer--transfer-node two-cycle that is
disconnected from the depot path:

- `uchoa_x-n106-k14_c5_d3_m1_s2`;
- `uchoa_x-n110-k13_c5_d3_m1_s2`;
- `uchoa_x-n115-k10_c5_d3_m1_s2`;
- `uchoa_x-n115-k10_c7_d3_m1_s2`.

In every case, a transfer centroid was displaced only 0.001 coordinate units
from a customer. The selected HPRP arcs contain both directions of that
near-zero-distance pair. The original solver reported these incumbents as
feasible, but the independently reconstructed depot route does not reach the
customer. The previous aggregate audit did not include this connectivity
check and its PASS label has therefore been withdrawn.

Canonical correction evidence is stored in
`../../results/uchoa_xset_benchmark/tables/hprp_connectivity_audit.csv` and
`../../results/uchoa_xset_benchmark/AUDIT.json`.

## What can still be learned about the small-instance LNS gap

The extreme reported gaps are partly a comparison artifact: three of the five
reported `n=5` MILP optima are among the invalid records. They cannot be used
as optimal references.

The valid records also expose two genuine LNS restrictions:

1. Initial construction commonly activates all three transfer nodes. The
   implemented search can activate an unused node but has no inverse operator
   that removes an active node. For the valid `X-n101-k25, n=5` case, the MILP
   optimum uses two transfer nodes whereas every retained LNS solution uses
   three; the additional visits and synchronisation contribute to the gap.
2. Regret repair changes customer-to-transfer assignments while preserving the
   current routes. Route-order local search is invoked initially and only when
   a candidate has already improved the incumbent best. In the small cases it
   was called only one to five times despite roughly 100,000 LNS iterations,
   and the best solution was generally found very early. More runtime alone is
   therefore unlikely to remove the structural gap.

These findings diagnose the current behaviour but are not corrected
performance results.

## Required correction

1. Rerun the affected HPRP instances with explicit route-order/subtour
   elimination and independent canonical schedule validation.
2. Extend the same connectivity validation to all 25 HPRP records.
3. Reuse TPDR and LNS records only under a versioned correction protocol that
   confirms unchanged instances, budgets, seeds, and solver hashes; they must
   not be used as warm starts.
4. Regenerate all aggregate CSV/JSON and LaTeX tables only after the corrected
   audit passes.

