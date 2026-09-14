# Data behind the current manuscript (14 September 2026)

This is the entry point for the single-file manuscript `05.Final_Study/manuscript/main.tex`
as inspected on 14 September 2026. It separates current evidence from older
experiments retained elsewhere in this repository. Paths below are relative to
this public data repository.

| Manuscript result | Inputs | Protocol and raw records | Analysis and table |
|---|---|---|---|
| Valid inequalities, 25 random instances and 50 paired MILP runs | `data/instances/vi_confirmation_r1_1_0_fac7e8362336/` | `experiments/vi_r1_1_0_confirm_f0ac2b1f32cb/PROTOCOL.json`; `results/vi_r1_1_0_confirm_f0ac2b1f32cb/records/` | `validation/analysis/vi_section51_audit.json`; `paper_artifacts/tables/valid_inequalities_comparison.tex` |
| Fixed-facility comparison, 30 random candidate inputs and 12 selected pairs in the current table | `data/instances/gate2a_optimality/` | `results/gate2a_optimality/`; `results/tpdr_gate2a_30_dc71a8da5544/` | `validation/analysis/architecture_section52_audit.json`; `paper_artifacts/tables/architecture_optimal_pairs.tex` |
| Augerat-coordinate-derived spatial and method comparison, 250 inputs and 8,350 runs | `data/instances/augerat_coordinate_derived_v1/manifest.json` and 250 instance JSON files | `experiments/augerat_spatial/PROTOCOL.json`; `results/augerat_spatial_v1/records/E1/` through `E5/`; `results/augerat_spatial_v1/AUDIT.json` | `validation/analysis/augerat_spatial_v1/`; `paper_artifacts/tables/augerat_milp_instances.tex`, `augerat_equal_time_instances.tex`, `augerat_equal_work_instances.tex`, `augerat_ablation_instances.tex` |
| Amazon/Ng scale and processing-condition comparison, 195 inputs and 390 runs | `data/amazon_ng_case/manifest.json`, `protocol.json`, and `instances/` | `results/amazon_ng_common_milp3600_lns60_v5_w8/PROTOCOL.json`, `STATUS.json`, and `records/` | `validation/analysis/amazon_v5_final_20260907/`; `paper_artifacts/tables/amazon_data_fusion.tex`, `amazon_scalability_summary.tex`, `amazon_temperature_summary.tex`, `amazon_method_instance_detail.tex`, `amazon_temperature_instance_detail.tex` |

The Augerat protocol labels `E1`--`E5` are stages of this spatial experiment;
they are not the separate IJPR revision E1--E4 experiments. The latter are not
added by this update because their current numerical results are not used in
the inspected manuscript section.

The Amazon result directory is the audited final v5 cohort. It contains 192
validated records migrated from earlier runs and 198 current-v5 records, for
390 unique runs. Do not add predecessor workspaces to these totals.

The Augerat audit confirms stage counts of 250, 100, 2,500, 2,500, and 3,000,
respectively. `validation/analysis/augerat_spatial_v1/RECORD_HASHES.json`
binds the 8,350 raw records to the current analysis. The four appendix tables
cover 250 input instances each; 350 MILP and 8,000 heuristic runs contribute
to those tables. Do not interpret the 250 nested inputs as independent source
instances: they derive from 27 Set A and 23 Set B benchmarks.

The Amazon inputs retain direction-specific source travel times in minutes.
The 13 example routes are not a random sample of all Amazon routes, and the
production times come from Ng et al.'s laboratory specimen table rather than
observed Amazon manufacturing orders. See `data/amazon_ng_case/README.md`.

Source code and third-party original `.vrp` and Amazon route/matrix files are
not included. Source URLs, terms, and hashes are in `docs/THIRD_PARTY_DATA.md`
and the two input manifests. The repository's general CC BY 4.0 licence does
not override the Amazon source's CC BY-NC 4.0 terms.

## Manuscript consistency flag

The current fixed-facility table and its surrounding Section 5 text report
12 selected random-instance pairs, but the conclusion says 18 selected
comparisons. The data repository preserves the 12-row table and audit as-is;
the manuscript wording should be reconciled before submission.
