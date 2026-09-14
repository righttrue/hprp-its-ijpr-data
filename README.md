# HPRP-ITS research data

This repository contains the research data supporting the manuscript
"Integrated Planning of Two-Stage Mobile Production and Routing with
Synchronised Inter-Vehicle Transfers" submitted to the *International Journal
of Production Research*.

## Current manuscript evidence (14 September 2026)

The current manuscript uses 25 random instances for the valid-inequality
comparison, 30 random instances for the fixed-facility comparison, 250
Augerat-coordinate-derived instances, and 195 Amazon/Ng-derived scenarios.
The newly added raw records comprise 8,350 Augerat experiment runs and 390
Amazon experiment runs. See
[`docs/CURRENT_MANUSCRIPT_DATA_20260914.md`](docs/CURRENT_MANUSCRIPT_DATA_20260914.md)
for exact inputs, protocols, raw records, summaries, and manuscript tables.
Older evidence remains in the repository for provenance and should not be
pooled with the current experiment cohorts.

## Public release scope

The repository provides:

- generated synthetic and literature-calibrated instances;
- registered experiment protocols and immutable identifiers;
- raw computational records and aggregate summaries;
- validation evidence;
- table and figure artifacts used in the manuscript; and
- provenance, licences, source URLs, and checksums for third-party inputs.

Source code, solver implementations, analysis programs, notebooks, executable
binaries, and proprietary software are intentionally **not included** in this
data-only release. Code may be released separately after author approval.

## Repository layout

| Path | Contents |
|---|---|
| `data/` | Instances, empirical-case inputs, provenance, and selection metadata |
| `experiments/` | Registered protocols, configuration records, and experiment-level summaries |
| `results/` | Raw computational records, aggregates, logs, and validation summaries |
| `validation/` | Read-only validation evidence; executable audit programs are excluded |
| `paper_artifacts/` | Tables and figures corresponding to the manuscript |
| `docs/` | Data dictionary, provenance notes, availability statement, and artifact map |
| `MANIFEST.sha256` | SHA-256 inventory of the public release |

See [`docs/PAPER_TO_ARTIFACT_MAP.md`](docs/PAPER_TO_ARTIFACT_MAP.md) to trace
manuscript claims to their supporting data and
[`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) for field definitions.

## Integrity

`MANIFEST.sha256` records a SHA-256 checksum for every released file other than
the manifest itself. Text-file hashes use LF-normalised content so that they are
stable across Windows and Linux checkouts.

## Third-party material

Third-party printable geometries and proprietary software binaries are not
redistributed. Item-level source URLs, attribution, licences, provenance, and
checksums are retained where applicable. See
[`docs/THIRD_PARTY_DATA.md`](docs/THIRD_PARTY_DATA.md).

## Licence and citation

Original contributions are licensed under
[CC BY 4.0](LICENSE.md). Amazon-derived inputs retain the source dataset's
CC BY-NC 4.0 terms; other third-party inputs remain subject to their original
terms. Please cite the dataset using [`CITATION.cff`](CITATION.cff). A permanent
archival DOI will be added after the versioned data release is deposited.
