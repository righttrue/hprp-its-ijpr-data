# Current manuscript: 21 September 2026

Use [the current index](revision_20260921/README.md) and [figure/table inventory](revision_20260921/PAPER_ARTIFACTS.csv). The material below is historical.

# Paper-to-artifact map

This map links the manuscript's computational claims to public evidence. Paths
are relative to the repository root.

For the 14 September 2026 manuscript, use
[`CURRENT_MANUSCRIPT_DATA_20260914.md`](CURRENT_MANUSCRIPT_DATA_20260914.md).
The historical entries below remain for provenance only.

## Revision update: 4 September 2026

The manuscript's experimental section is being revised. The legacy map below
is retained for provenance; it is not a claim that every archived experiment
is still included in the current main text.

- The current valid-inequality comparison uses
  `paper_artifacts/tables/valid_inequalities_comparison.tex` and
  `validation/analysis/vi_section51_audit.json`.
- The selected fixed-facility comparison uses
  `paper_artifacts/tables/architecture_optimal_pairs.tex` and
  `validation/analysis/architecture_section52_audit.json`.
- The new public-data heuristic comparison contains all 120 derived
  five-/seven-customer instances and 600 independently validated 60-second
  runs under `results/empirical_microcase_heuristic_60s_v1/`. Existing HPRP
  MILP records are under `results/empirical_exact_tpdr_comparison/`; inputs
  are under `data/empirical_case/exact_microcases/`. The complete paired
  report is `validation/analysis/section54_comparison_v1/public120_results.md`.
  The best-of-five heuristic result is better in 0 cases, tied in 72, and
  worse in 48 (0.005-minute comparison tolerance). This experiment is
  released for review and has not yet been inserted into Section 5.4.
- `validation/analysis/section54_comparison_v1/random35.json` documents
  a provenance distinction: the preserved 35-instance paper table uses
  archived solver-default-thread MILP results, not the newer one-thread
  refresh. Its diagnostic comparisons must not be treated as a reconciled
  publication table.

## Legacy evidence map

| Manuscript evidence | Primary aggregate | Raw records | Inputs and protocol | Paper artifact |
|---|---|---|---|---|
| Valid inequalities: 25 paired MILP comparisons | `results/vi_r1_1_0_confirm_f0ac2b1f32cb/paired_summary.csv` and `summary.json` | same directory, `records/` | `experiments/vi_r1_1_0_confirm_f0ac2b1f32cb/PROTOCOL.json`; `data/instances/vi_confirmation_r1_1_0_fac7e8362336/` | `paper_artifacts/tables/milp_bound_ablation_35_results.tex` |
| 35-instance MILP refresh | `results/milp_r1_1_0_policy35_3e61b3f04499/summary.json` | same directory, `records/` | matching experiment protocol; `data/instances/sequential_c5_50_dceil5_subgtmain_v2/` | `paper_artifacts/tables/computational_summary.tex` |
| Five-seed 60-second LNS robustness | `results/lns_r1_1_0_seq35_5seed_60s_6fd0f7f19136/instance_summary.csv` | same directory, `records/` | matching protocol and 35-instance suite | `paper_artifacts/tables/lns_robustness_summary.tex` |
| 30/60/300-second LNS budget | `results/lns_budget_30_60_300_de5d34b41ed8/budget_by_instance.csv` | same directory, `records/` | matching protocol | `paper_artifacts/tables/lns_budget_summary.tex` |
| Operator ablation | `experiments/ablation/ablation_inference.json` and `.csv` | `results/lns_ablation/` | `experiments/ablation/PROTOCOL.json`; `data/instances/lns_ablation/` | `paper_artifacts/figures/ablation_effects.png` |
| LNS calibration | `experiments/gate1/calibration_summary.json` | `results/gate1_calibration/` | `experiments/gate1/PROTOCOL.json`; `data/instances/gate1_calibration/` | selected configuration in `experiments/gate1/SELECTED_CONFIG.json` |
| Operating-factor confirmation | `experiments/gate2c/gate2c_confirmation_analysis.json` and `gate2c_confirmation_contrasts.csv` | `results/gate2c_confirmation/` | `experiments/gate2c/PROTOCOL.json`; `data/instances/gate2c_confirmation/` | `paper_artifacts/tables/managerial_factor_contrasts.tex` |
| Fixed-facility TPDR comparison | `results/tpdr_gate2a_30_dc71a8da5544/comparison.csv` and `summary.json` | same directory, `records/` | matching protocol and comparator input/configuration records | `paper_artifacts/tables/architecture_summary.tex` and `tpdr_hprp_comparison_results.tex` |
| Specialised versus integrated architecture | `experiments/gate2d/gate2d_summary.json` and aggregate CSVs | `results/gate2d_architecture/` | `experiments/gate2d/PROTOCOL.json`; `data/instances/gate2d_architecture/` | `paper_artifacts/tables/architecture_summary.tex`; `paper_artifacts/figures/gate2d_architecture_grid.png` |
| Spatial comparison omitted from main text | `results/spatial_hprp_tpdr_f75b56263562/summary.json` | same directory, `records/` | matching protocol | `paper_artifacts/tables/spatial_distribution_summary.tex` |
| Literature-calibrated case | `results/empirical_case_overlap_allowed/FINAL_RESULT_VERIFICATION.json`; `tables/summary.json` | same directory, `records/` | `experiments/empirical_case/PROTOCOL.json`; `data/empirical_case/instances/`; provenance under `data/empirical_case/` | `paper_artifacts/tables/empirical_case_summary.tex`; figures retained in the result directory |

All solution comparisons must match `instance_hash`. Protocol-bound submission
experiments additionally record the exact `protocol_hash`, resource policy,
solver hash, time limit, data seed, and search seed. Solver and analysis source
files are intentionally excluded from this data-only release.
