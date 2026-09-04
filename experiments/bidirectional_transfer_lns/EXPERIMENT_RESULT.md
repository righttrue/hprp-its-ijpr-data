# Bidirectional transfer-node LNS: paired experiment result

Status: **COMPLETE; AUDIT PASS**.

The experimental variant adds an independently sampled transfer-node
deactivation move with probability 0.15 while preserving the selected
activation probability (0.15), transfer-ownership relocation probability
(0.10), repair noise (0.10), five search seeds, and 60-second wall-clock
budget. The frozen release solver was not modified.

## Completion and integrity

- Sequential suite: 35 instances, five seeds, 175/175 valid variant records.
- Uchoa coordinate-derived suite: 25 instances, five seeds, 125/125 valid
  variant records.
- All 300 records have one protocol hash and match an existing valid baseline
  record by instance hash, search seed, and 60-second budget.
- The best variant solutions do not contradict any of the six Uchoa MILP
  optima. The variant reaches the proven optimum, within numerical tolerance,
  for `X-n101-k25` at 5 and 7 customers.

Positive improvement means that the bidirectional variant returned a lower
makespan.

## Main results

| Suite | Runs: bidirectional lower | Runs: equal | Runs: baseline lower | Instance medians: bidirectional lower | Instance medians: equal | Instance medians: baseline lower | Mean instance-median improvement | Median instance-median improvement | Exact sign-test p |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Sequential 35 | 100 | 56 | 19 | 20 | 10 | 5 | 1.1022% | 0.1033% | 0.00408 |
| Uchoa 25 | 118 | 0 | 7 | 23 | 0 | 2 | 8.8469% | 5.5707% | 0.0000194 |

The best-of-five bidirectional value is lower on 22 of 35 sequential instances,
equal on 11, and higher on two, with a mean improvement of 1.4829%. It is lower
on 23 of 25 Uchoa instances and higher on two, with a mean improvement of
8.5140%.

## Effect by customer count

The table reports the mean change in each instance's five-seed median.

| Customers | Sequential | Uchoa |
|---:|---:|---:|
| 5 | 1.6418% | 18.5473% |
| 7 | 0.6809% | 12.7261% |
| 10 | 0.7064% | 6.8629% |
| 20 | 0.7057% | 3.3922% |
| 30 | 2.3566% | 2.7057% |
| 40 | 0.2478% | -- |
| 50 | 1.3763% | -- |

In the sequential suite, all five C=30 instance medians are lower. In Uchoa,
all five instance medians are lower at C=5, C=7, and C=10;
four of five improve at C=20 and C=30.

## Mechanism observed

- Mean final active-D count changes from 4.806 to 4.446 in the sequential
  suite and from 2.992 to 2.760 in Uchoa.
- The final best solution uses fewer transfer nodes in 23/175 sequential runs
  and 29/125 Uchoa runs; no run ends with more active nodes than its baseline.
- At Uchoa C=10, C=20, and C=30, the final active-D mean remains 3.0 even
  though objectives improve. Thus, temporary deactivation also acts as a
  ruin-and-rebuild bridge to new assignments and route orders, rather than
  helping only through a smaller final transfer set.
- Across all runs, 3,117,252 deactivation attempts were sampled, 2,986,034
  changed the structure, 62,656 were accepted, and 113 directly accompanied a
  new global best.

## Interpretation limit

This is a matched wall-clock comparison against completed baseline records,
not a matched-work comparison. The variant completes a median 2.428 times as
many iterations in the sequential suite and 1.249 times as many in Uchoa.
Changes in active graph size, search trajectory, and execution conditions can
affect throughput. The reported values therefore estimate the practical
60-second effect of adding the operator to the full algorithm. A causal claim
about the operator per iteration requires a contemporaneous alternating-run or
fixed-work confirmation.

Detailed paired records and audit artifacts are under
`../../results/bidirectional_transfer_lns_v1/`.
