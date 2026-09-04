# Result directory index

Status: core submission experiments indexed; extensions remain in progress
(2026-08-31). This file is the index for the active result tree. Superseded or failed workspaces are under
`../old/results/` and are excluded from paper analyses.

## 1. Completed canonical evidence

These directories are complete, hash-bound evidence and must not be rerun or
renamed.

| Directory | Role | State |
|---|---|---|
| `gate1_calibration/` | LNS parameter calibration | Complete, 1,350 runs |
| `lns_ablation/` | LNS operator ablation | Complete, 1,050 runs |
| `gate2a_optimality/` | Small-instance optimality | Complete, 330 runs |
| `gate2b_screening/` | Factor screening | Complete, 384 runs |
| `gate2c_confirmation/` | Independent confirmation | Complete, 672 runs |
| `gate2d_architecture/` | Architecture comparison | Complete, 1,215 runs |

## 2. Current submission workspaces

Only the reuse-aware master may coordinate current workspaces. The current
notebooks allocate new IDs after checking `experiments/RESOURCE_POLICY.json`.
Pre-policy results are not reusable and are stored under
`../old/resource_policy_pre_v1_2026-08-25/results/`.

| Directory | Role | Current state |
|---|---|---|
| `vi_r1_1_0_confirm_f0ac2b1f32cb/` | Valid-inequality comparison | Complete, 50/50 |
| `tpdr_gate2a_30_dc71a8da5544/` | TPDR comparison | Complete, 30/30 |
| `lns_budget_30_60_300_de5d34b41ed8/` | Time-budget sensitivity | Complete, 135/135 |
| `spatial_hprp_tpdr_f75b56263562/` | Spatial comparison | Complete, 60/60; omitted from main text |
| `milp_r1_1_0_policy35_3e61b3f04499/` | MILP refresh | Complete, 35/35 |
| `lns_r1_1_0_seq35_5seed_60s_6fd0f7f19136/` | Five-seed LNS robustness | Complete, 175/175 |
| `empirical_case_overlap_allowed/` | Literature-calibrated case | Complete, 300/300 |
| `milp_pt50_100_paired35_79bccdfbc5ba/` | Mean-50/100 MILP sensitivity | Complete, 70/70 |
| `lns_pt50_100_paired35_5seed_60s_f0ffe1e52078/` | Mean-50/100 LNS sensitivity | Complete, 350/350 |
| `milp_pt05_10_paired35_4630e096511b/` | Mean-5/10 MILP sensitivity | Complete, 70/70 |
| `lns_pt05_10_paired35_5seed_60s_2a5151ba79c8/` | Mean-5/10 LNS sensitivity | Complete, 350/350 |
| `empirical_exact_tpdr_comparison/` | Exact empirical architecture comparison | Study in progress; 120 pairs and 240 runs audited, invalid 0 |
| `uchoa_xset_benchmark_connected_v1/` | Route-connected Uchoa-derived MILP canonical set | PASS, 25/25; 21 validated reuses + four 3,600-s reruns |
| `bit_lns_paper_core_v1/` | Final-LNS configuration checks, fixed-work confirmation, and 2x2 transfer-state ablation | PASS; 600 core + 600 fixed-work + 720 ablation runs |
| `bit_lns_paper_portfolio_v1/` | Paper-wide final-LNS records | PASS; 1,563 standard-portfolio + 1,080 specialised Gate 2-D runs |

The five processing-time levels are exposed through the validated merged tables
in `../analysis/processing_time_sensitivity_all_v1/`. Raw records remain in
their protocol-specific directories and are not physically combined.

The Gate 2-D architecture experiment remains in its canonical directory listed
above; its generated analysis is under `../experiments/gate2d/`.

## 3. Retained manuscript provenance

Older manuscript-provenance results remain in the dated `old/` archive. They
may explain historical tables but must not be combined with the new
resource-controlled performance records.

## Rules

1. Do not treat prepared or partial folders as completed evidence.
2. Do not combine different protocol IDs even when instance names match.
3. Paper builders use validated JSON/CSV records, never solver log text.
4. Failed or superseded folders belong in `../old/results/`, not this tree.
5. When a current replacement completes, update this index and the source of
   truth before archiving its manuscript-provenance predecessor.
