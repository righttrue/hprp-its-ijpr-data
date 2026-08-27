# Gate 2-D architecture tested-grid results

Status: **PASS**. All 1,215 registered 300-second runs completed and were valid:
135 integrated-vehicle runs and 1,080 specialised-fleet runs. The protocol hash
is `10ce8b00ab2daeae384cf6379f58ade873cf6637ab10283b8559bae72ca337f5`.

## Primary same-chassis comparison

Four integrated vehicles are compared with two main plus two sub vehicles. The
specialised architecture has a larger geometric mean makespan in every tested
setup/handover cell:

| Integrated setup | Handover | Specialised change | Cluster-bootstrap 95% CI |
|---:|---:|---:|---:|
| 0 | 0 | +63.807% | [61.925%, 65.233%] |
| 0 | 25 | +71.225% | [69.278%, 72.767%] |
| 25 | 0 | +37.121% | [35.606%, 38.382%] |
| 25 | 25 | +43.331% | [41.922%, 44.655%] |
| 50 | 0 | +17.673% | [16.484%, 18.832%] |
| 50 | 25 | +23.001% | [21.890%, 24.068%] |

Negative change would favour specialisation. Thus no specialised advantage is
observed under the fixed four-chassis budget on the tested grid.

## Supplementary same-stage-capacity comparison

Four integrated vehicles are compared with four main plus four sub vehicles.
The specialised system therefore uses eight chassis, so gains cannot be
attributed to specialisation alone.

| Integrated setup | Handover | Specialised change | Cluster-bootstrap 95% CI |
|---:|---:|---:|---:|
| 0 | 0 | +18.095% | [16.893%, 19.123%] |
| 0 | 25 | +25.058% | [23.610%, 26.241%] |
| 25 | 0 | -1.144% | [-2.013%, -0.325%] |
| 25 | 25 | +4.685% | [3.649%, 5.601%] |
| 50 | 0 | -15.165% | [-15.835%, -14.499%] |
| 50 | 25 | -10.163% | [-10.934%, -9.406%] |

These are best-known heuristic tested-grid crossovers. They are not continuous
economic break-even thresholds and are not optimality claims. Five independent
data-seed clusters are used, so no confirmatory p-values are reported.
