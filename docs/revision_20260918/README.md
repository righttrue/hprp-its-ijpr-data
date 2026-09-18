# Current manuscript evidence: 18 September 2026

This revision supersedes the 14 September manuscript index. Historical files remain
available for provenance; they must not be pooled with the current cohorts.
The paper uses synthetic random instances and Amazon/Ng-derived scenarios.
Augerat and search-component ablation results are not part of the current manuscript.

| Paper item | Cohort and results | Supporting files |
|---|---|---|
| Table 2 | 30 random instances; 30 MILP and 150 LNS runs | `validation/analysis/random_full_milp_lns_20260915/` |
| Table 3 | 22 small instances with MILP OPTIMAL status; 22 MILP and 110 LNS runs; six instances shared with Table 2 | `validation/analysis/random_small_milp_lns_20260915/`; select `gurobi_status=optimal` |
| Table 4 | 25 instances, 50 MILP runs with/without valid inequalities | `validation/analysis/section52_revision_20260915/vi/` |
| Table 5; Figure 4 | 20 layouts with 5 or 7 customers at each mean 25/50: 40 pairs, 80 MILP runs | `validation/analysis/fixed_mobile_mean25_20260914/` and `fixed_mobile_mean50_20260915/`; exclude 10-customer rows |
| Figure 5 | 20 layouts, three fleet ratios, five LNS runs: 300 runs | `validation/analysis/random_fleet_ratio_20260915/`; `docs/revision_20260918/FLEET_EVIDENCE.json` |
| Figure 6; Table 6 | 195 Amazon scenarios: 1,950 LNS and 195 MILP records | `validation/analysis/ijpr_core_results_20260914/amazon_all195_mean60s.csv` and `docs/revision_20260918/AMAZON_TEMPERATURE_AUDIT.json` |
| Figure 7 | 25 customers, first route, 30-degree condition, LNS seed 0 | `docs/revision_20260918/SELECTED_SOLUTION.json` |
| Table A1 | Base LNS before contraction; 30 instances, nine configurations, five seeds: 1,350 runs | `validation/analysis/parameter_selection_20260914/` |

The inventories contain 4,081 unique raw records and 372 unique input files.
Repeated use of a record is explicit in `RUN_INVENTORY.csv` (4,237 memberships).
`PAPER_LABEL_TO_INSTANCE.csv` maps display labels to exact identifiers within each
table; filenames retain data seeds for traceability. Identical display labels in
different experiments do not imply identical inputs. `INPUT_INVENTORY.csv` gives
the exact inputs and normalized checksums. Inventories use paths relative to the
repository root. `SHA256SUMS` records the files in this revision's evidence set.

## Interpretation and verification

All selected record and input bytes were checked against retained audit manifests.
The 2,360 distinct final-LNS records use contraction probability 0.15, activation
0.15, reassignment 0.10 and repair noise 0.10. Table A1 concerns the earlier base
LNS and does not tune contraction. This update performs no new optimization runs.
The existing schedule-validation receipts remain available; checksum verification
does not constitute a new proof of optimality or independent schedule replay.

The paper reports reconstructed feasible objectives where indicated. A solver
OPTIMAL status is interpreted within its tolerances. The VI records retain the
solver values and do not contain saved schedules. Time limits are displayed as
60 or 3600 seconds in the paper; raw records retain measured runtimes.
For Amazon, Figure 6 displays 5/10/25/50 customers. The 99-customer MILP records
have memory-limit termination without an incumbent and are discussed in text.
Table 6 averages ten LNS runs per scenario, then 13 routes; the 40-degree condition
uses a different support setting and is not a controlled temperature comparison.

## Generation and scope

Random input files retain their generation settings, seeds, coordinates, processing
times and fleets. The shared-layout inventory and configuration plan are in
`experiments/shared_data_reuse_20260914/`; extension inputs are listed in
`experiments/random_milp_lns_extension_20260914/`. The fixed/mobile manifests are in
the corresponding `experiments/fixed_mobile_mean*` directories. Fleet-ratio inputs
reuse the same layout and processing times across ratios. The calibration protocol
and selected base configuration are in `experiments/gate1/`. Amazon generation is
specified in `data/amazon_ng_case/protocol.json`, with source attribution already
in `docs/THIRD_PARTY_DATA.md`. Supplementary summary directories may retain excluded
cases; the revision inventories define the exact reported subsets.

Current PNG figures and table fragments are in `paper_artifacts/revision_20260918/`.
Figure 7 credits OpenStreetMap contributors (https://www.openstreetmap.org/copyright),
the openrouteservice Maps viewer (https://maps.openrouteservice.org/), and Natural
Earth (https://www.naturalearthdata.com/). The map is a background for straight
connections showing visit order, not an ORS-computed road route. Source URLs and
tile checksums are recorded in MAP_SOURCES.json; standalone cached tiles are not
included in this update. These third-party rights are not replaced by the repository
license. Amazon-derived material remains subject to CC BY-NC 4.0.

This data-only release excludes solver/analysis source code, the full manuscript,
third-party printable geometries, credentials and proprietary binaries. It supports
inspection and reanalysis of saved results; it is not a complete executable package.
