# Gate D0 implementation audit

Status: **PASS**.

- Integrated fixed-decision decoder/MILP: 20/20; maximum absolute objective
  difference `1.7053e-13`.
- Specialised handover-0 decoder versus frozen release 1.0.0: 20/20; maximum
  difference `0.0`.
- Positive-handover specialised decoder/MILP: 20/20; maximum difference
  `5.6843e-13`.
- Integrated setup semantics: the first job incurs no setup and every later job
  incurs exactly one registered setup duration.
- Free small exact comparisons: integrated 10/10 and specialised 10/10; all
  heuristics were valid and none was below the proven optimum. In this n=4
  audit sample, every short heuristic run matched the optimum within tolerance.
- Positive handovers occupy both assigned vehicles through handover completion,
  and sub-stage processing cannot begin before completion.

The detailed records and code hashes are stored in
`validation/gate_d0/gate_d0_summary.json`.
