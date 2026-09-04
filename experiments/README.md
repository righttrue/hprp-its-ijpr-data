# Experiment directory index

Status: experiments in progress (2026-08-31). This tree contains canonical
protocols, current executable protocols, and model sources. Superseded
protocols are preserved under `../old/experiments/`.

## File-retention rule

An active experiment folder retains only its frozen protocol, executable or
analysis code, canonical CSV/JSON evidence, and one result document when
needed. Runtime caches, temporary files, and unreferenced compiled copies are
deleted. A file named `draft` is retained when a signed manifest binds it as
pre-execution evidence; in particular, the Gate 2-D draft artifacts are part of
`gate2d/PRE_REVIEW_MANIFEST.json` and are not disposable working files.

## Completed canonical experiments

| Directory | Experiment | Evidence |
|---|---|---|
| `gate1/` | LNS calibration | 1,350 runs |
| `ablation/` | Operator ablation | 1,050 runs |
| `gate2a/` | Small-instance optimality | 30 MILP + 300 LNS |
| `gate2b/` | Factor screening | 96 MILP + 288 LNS |
| `gate2c/` | Independent confirmation | 132 MILP + 540 LNS |
| `gate2d/` | Architecture comparison | 1,215 LNS |

## Current submission protocols

`RESOURCE_POLICY.json` is the common submission policy. It assigns one process
and one thread to every MILP or LNS run and permits up to 20 independent runs
within one homogeneous stage. New protocol directories are allocated by the
resource-controlled notebook preflights; no pre-policy workspace is reusable.

| Directory | Purpose | State |
|---|---|---|
| `vi_r1_1_0_confirm_f0ac2b1f32cb/` | Valid-inequality comparison | Complete, 50/50 |
| `tpdr_gate2a_30_dc71a8da5544/` | TPDR comparison | Complete, 30/30 |
| `lns_budget_30_60_300_de5d34b41ed8/` | LNS time-budget sensitivity | Complete, 135/135 |
| `spatial_hprp_tpdr_f75b56263562/` | Spatial distribution comparison | Complete, 60/60; omitted from main text |
| `milp_r1_1_0_policy35_3e61b3f04499/` | Release-1.1 MILP refresh | Complete, 35/35 |
| `lns_r1_1_0_seq35_5seed_60s_6fd0f7f19136/` | Five-seed LNS robustness | Complete, 175/175 |
| `empirical_case/` | Literature-calibrated overlap-allowed case | Complete: 12/12 pilot and 300/300 registered runs; final audit PASS |
| `empirical_case_tpdr_comparison/` | Exact/bound-certified empirical HPRP--TPDR comparison | Study in progress; 240/240 records audited, invalid 0 |
| `stage_time_imbalance/` | Paired main/sub-stage time-distribution sensitivity | Design only; execution not started |
| `processing_time_sensitivity/` | Paired mean-50/100 processing-time sensitivity | Complete: 70/70 MILP and 350/350 LNS; audit PASS |
| `processing_time_sensitivity_low/` | Paired mean-5/10 processing-time and overlap sensitivity | Complete: 70/70 MILP and 350/350 LNS; audit PASS |
| `uchoa_xset_benchmark/` | Uchoa X-set coordinate-derived external spatial benchmark and correction runner | Corrected canonical 25-record MILP set PASS; four affected records rerun for 3,600 s |
| `bit_lns_paper/` | Final-LNS configuration checks, ablation, and paper-wide records | PASS; core, fixed-work, ablation, 1,563-run portfolio, and 1,080-run Gate 2-D regeneration complete |

## Retained model/protocol sources

- `traditional_pms_routing/`: exact TPDR formulation, implementation, and
  validator used by current comparisons.
- `spatial_distribution_comparison/`: registered spatial experiment design.
- `uchoa_xset_benchmark/`: frozen external-coordinate transformation,
  acquisition provenance, reuse-aware runner, and route-connected correction.
- `bit_lns_paper/`: hash-bound execution and analysis layer for the final LNS;
  the historical path name and unidirectional records are retained for provenance.

All submission workspaces created without the common policy were moved to
`../old/resource_policy_pre_v1_2026-08-25/experiments/`. They are retained for
audit only and are not imported as completed observations or warm starts.

## Retained manuscript-provenance protocols

Pre-policy 35-instance MILP/LNS protocols remain only in the dated `old/`
archive until the resource-controlled replacements are complete and manuscript
tables have been regenerated.

Run only the current notebooks listed in `../notebooks/README.md`. Do not run a
master or child protocol from `../old/`.
