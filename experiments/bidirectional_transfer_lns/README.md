# Historical bidirectional transfer-node LNS pilot

Status: retained development evidence, not the paper's canonical comparison.
The promoted algorithm and contemporaneous paired protocols are maintained in
`../bit_lns_paper/`. This pilot compared the variant with previously completed
baseline records and therefore remains useful only for development provenance.

This experiment leaves the frozen release solver unchanged and adds one
experimental structural move: with probability 0.15, one active transfer node
is removed when at least two are active. Customers assigned to that node are
returned to the existing regret-2 repair. The existing activation probability
remains 0.15.

The historical comparison reused completed baseline records and ran only the
new variant:

- sequential 35-instance suite: 35 instances × 5 seeds × 60 seconds;
- Uchoa coordinate-derived suite: 25 instances × 5 seeds × 60 seconds.

Run and analyse from the repository root:

```powershell
python 05.Final_Study/experiments/bidirectional_transfer_lns/run_experiment.py --suite all
python 05.Final_Study/experiments/bidirectional_transfer_lns/analyze_results.py
```

The runner is repeat-safe and writes records below
`05.Final_Study/results/bidirectional_transfer_lns_v1`.
