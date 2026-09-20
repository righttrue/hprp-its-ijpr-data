# HPRP-ITS research data

Data supporting *Integrated Planning of Two-Stage Mobile Production and Routing
with Synchronized Inter-Vehicle Transfers*.

## Current manuscript: 21 September 2026

**372 inputs · 4,081 unique computational records · 6 tables · 7 figures**

| Data | Contents |
|---|---|
| Random instances | MILP/LNS comparison, valid inequalities, fixed/mobile production, fleet allocation and parameter selection |
| Amazon-derived scenarios | 195 inputs combining 13 delivery networks, five customer sizes and three processing conditions |

Start with the [current data index](docs/revision_20260921/README.md).
It links each manuscript table/figure to exact inputs, raw results and checksums.
The [preparation guide](docs/revision_20260921/DATA_PREPARATION.md) explains how the
data were constructed; the [data dictionary](docs/DATA_DICTIONARY.md) defines fields.

## Files

| Directory | Contents |
|---|---|
| `data/` | Input instances and source provenance |
| `results/` | Saved computational records |
| `experiments/` | Protocols and configurations |
| `validation/` | Validation receipts and aggregate analysis data |
| `paper_artifacts/revision_20260921/` | Current table fragments, figures and captions |
| `docs/revision_20260921/` | Exact inventories, paper mapping and processing summaries |

This is a **data-only** repository; source code and the full manuscript are not
included. Historical cohorts, including Augerat, are retained for provenance but
are not part of the current manuscript. Use the current inventories rather than
pooling all files in the repository.

## Integrity and attribution

[MANIFEST.sha256](MANIFEST.sha256) inventories the repository files. Text checksums
normalize line endings to LF; the current revision also has its own SHA256SUMS.

Original contributions use [CC BY 4.0](LICENSE.md). Amazon-derived material retains
CC BY-NC 4.0 terms; other third-party rights remain applicable. See
[third-party sources](docs/THIRD_PARTY_DATA.md) and [CITATION.cff](CITATION.cff).
