# Manuscript data — 21 September 2026

Data supporting the latest largeformat manuscript: **372 inputs and 4,081 unique
computational records**, including parameter selection. The current experiments
use random instances and Amazon/Ng-derived scenarios. Historical Augerat and
other development studies remain archived but are outside this manuscript.

## Find the evidence

| Manuscript item | Reported cohort | Evidence |
|---|---|---|
| Table 2 | 30 random inputs; 30 MILP + 150 LNS runs | `validation/analysis/random_full_milp_lns_20260915/` |
| Table 3 | 22 MILP-optimal small inputs; 22 MILP + 110 LNS runs | `validation/analysis/random_small_milp_lns_20260915/`; optimal rows only |
| Table 4 | 25 inputs; 50 MILP runs with/without valid inequalities | `validation/analysis/section52_revision_20260915/vi/` |
| Table 5; Figure 4 | 40 mobile/fixed pairs; 80 MILP runs | `validation/analysis/fixed_mobile_mean25_20260914/` and `fixed_mobile_mean50_20260915/`; 5/7-customer rows |
| Figure 5 | 20 layouts × 3 fleet allocations × 5 runs | [Fleet diagnostics](FLEET_RUN_DIAGNOSTICS.json), [summary](FLEET_EVIDENCE.json) |
| Figure 6; Table 6 | 195 Amazon inputs; 1,950 LNS + 195 MILP runs | [Processing summary](AMAZON_PROCESSING_SUMMARY.csv), [65 paired comparisons](AMAZON_PROCESSING_PAIRS.csv) |
| Figure 7 | r01, 25 customers, 30°C, LNS seed 0 | [Saved solution](SELECTED_SOLUTION.json) |
| Appendix A | Base-LNS calibration: 30 inputs × 9 settings × 5 runs | `validation/analysis/parameter_selection_20260914/` |

Paths in the table are relative to the repository root. Table 3 shares six inputs
with Table 2; other reuse is retained explicitly rather than counted as new runs.

- [Input inventory](INPUT_INVENTORY.csv): exact input files and checksums.
- [Run inventory](RUN_INVENTORY.csv): 4,237 paper-item memberships of 4,081 records.
- [Paper labels](PAPER_LABEL_TO_INSTANCE.csv): display labels to instance identifiers.
- [Figure/table index](PAPER_ARTIFACTS.csv): six current tables and seven PNG figures.
- [Data preparation](DATA_PREPARATION.md): customer, travel, transfer and production rules.
- [Snapshot checks](SNAPSHOT.json) and [SHA256SUMS](SHA256SUMS): release identity.

## Scope and interpretation

The 2,360 distinct final-LNS records use activation 0.15, contraction 0.15,
reassignment 0.10 and repair noise 0.10; see [configuration audit](FINAL_LNS_CONFIG_AUDIT.json).
Appendix A evaluates the earlier base LNS and does not tune contraction. The former
Table A1 has been replaced by prose in the latest manuscript; its calibration data remain included.
This release starts no new optimization runs. It verifies retained input/result
bytes and recalculates the current Amazon paired-processing summaries.

The 99-customer Amazon MILP runs have no incumbent after memory-limit termination;
they are discussed in text and are not boxplot observations. Table 6 first averages
ten LNS runs per input, then 13 routes. Its 40°C condition is a separate support-setting
reference. Visit waiting includes stationary production and is not machine idle time.
Saved validation receipts are retained; file checks are not new optimality proofs.

Figure 7 uses OpenStreetMap via openrouteservice Maps and Natural Earth; see
[map sources](MAP_SOURCES.json). Links show visit sequences, not reconstructed road
paths. Source rights and Amazon's CC BY-NC 4.0 terms remain in force.

This is a data-only release. Full manuscript files, source code, private working
notes, original article PDFs, cached map tiles and proprietary binaries are excluded.
