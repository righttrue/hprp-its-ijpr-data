# Traditional production and delivery-routing comparator

This directory contains the approved exact comparator for the HPRP-ITS
small-instance time comparison.

- `TRADITIONAL_PMS_ROUTING_MILP.tex`: mathematical formulation and reporting rules
- `tpdr_milp.py`: frozen 15 August comparator implementation retained for the legacy exact study
- `tpdr_milp_audited.py`: current submission wrapper; retains the legacy search settings and withdraws an optimality claim if canonical postsolve timing disagrees
- `tpdr_milp_strict.py`: diagnostic strict-tolerance wrapper retained for numerical cross-checks, not used for performance runs
- `tpdr_milp.py`: independent Gurobi implementation and solution validator
- `tpdr_visualization.py`: production Gantt and delivery-route plots
- `test_tpdr_milp.py`: analytical one-customer optimum and negative validation test
- `run_tpdr_experiment.py`: retained exact-case runner, updated to enforce the
  common resource-policy ceiling if the legacy study is redesigned

The earlier exact-case protocol, preflight, smoke output, notebook, and results
were moved to `../../old/resource_policy_pre_v1_2026-08-25/`. They depended on
pre-policy HPRP records and are not part of the current submission suite. The
active Gate-2A TPDR comparison uses `tpdr_milp_audited.py` through the current
submission notebook and does not import those legacy records.

The conservative mapping is fixed as stage-1 machines = HPRP main vehicles,
stage-2 machines = HPRP sub vehicles, and TPDR delivery vehicles = main plus sub
vehicles. TPDR routes use only the depot and customers. HPRP transfer candidates
`d` are excluded from the TPDR node and arc sets.

Any future reactivation requires a new protocol bound to the common resource
policy and policy-compatible HPRP source records.

The comparison is case-specific. Exact percentages are reported only when both
models are proven optimal; otherwise bound-based certificates or an unresolved
label are used. The source HPRP runtimes are not compared with TPDR runtimes,
and the experiment does not support a general or economic dominance claim.
