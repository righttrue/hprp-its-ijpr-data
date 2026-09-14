# Third-party data and software

Third-party licences are not replaced by the CC BY 4.0 licence for the authors'
original contributions. Source code is not distributed in this data release.

## Amazon Last Mile Routing Research Challenge and Ng et al.

- Amazon source: <https://registry.opendata.aws/amazon-last-mile-challenges/>;
  original material is CC BY-NC 4.0. The official source URLs and SHA-256 hashes
  are in `data/amazon_ng_case/source/manifest.json`.
- Use here: 13 official example routes, transformed into 195 synthetic
  production-routing scenarios. Original route and travel-time JSON files are
  not bundled; derived inputs are in `data/amazon_ng_case/instances/`.
- Processing times: Ng et al. (2022), DOI
  <https://doi.org/10.1016/j.matpr.2021.11.046>, Table 2. The numerical
  transcription and method notes are in
  `data/amazon_ng_case/source/ng_2022_table2.json`. The article/PDF is not
  redistributed.
- The repository's CC BY 4.0 grant does not override Amazon's noncommercial
  terms or any rights in the cited article.

## Augerat CVRP benchmark

- Source: the 27 Set A and 23 Set B instances published by the NEO CVRP
  benchmark page at
  <https://neo.lcc.uma.es/radi-aeb/WebVRP/Problem_Instances/CVRPinstances.html>.
- Use here: customer coordinates only, transformed into 250 nested
  production-routing instances. Source `.vrp` files are not bundled.
- `data/instances/augerat_coordinate_derived_v1/manifest.json` records each
  source instance and SHA-256. `GENERATION_PROTOCOL.json` records the
  deterministic transformation. The original benchmark coordinates are not
  relicensed by this repository; consult the source for its terms.

## Thingi10K

- Source: Qingnan Zhou and Alec Jacobson, *Thingi10K: A Dataset of 10,000
  3D-Printing Models*, revision `v1.5.0`.
- Dataset/software page: <https://github.com/Thingi10K/Thingi10K>
- Use here: deterministic selection of 100 printable geometries.
- Per-file licences: 12 CC BY and 88 CC BY-SA in the frozen selection.
- Distribution decision: STL files are not bundled. Creators, source URLs,
  licences, byte sizes, and hashes are in
  `data/empirical_case/selection/selected_parts_manifest.json`.

This avoids presenting the repository-wide data licence as overriding the
model-level ShareAlike and attribution terms. Users who download a model must
comply with its recorded licence.

## Wang et al. MoP-VRP benchmark

- Record: *The Benchmark and Realistic Instance for the Mobile Production
  Vehicle Routing Problem*.
- DOI: <https://doi.org/10.5281/zenodo.4835755>
- Licence recorded by Zenodo: CC BY 4.0.
- Use here: selected Copenhagen-based customer and travel inputs for 25, 50,
  and 99 customers.
- Redistributed subset: `data/empirical_case/source/wang_selected_routing/`,
  with hashes in `SOURCE_MANIFEST.json`.

## PrusaSlicer

- Version: 2.9.6.
- Release: <https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.9.6>
- Use here: deterministic build-time and support-material estimates under the
  frozen profile.
- Distribution decision: the 106MB release archive and extracted executable
  are not bundled. The release URL, archive/executable hashes, profile hashes,
  flattened profile, and per-part slicing records are retained.

PrusaSlicer is external software and is not relicensed by this repository.

## Lusic et al. dissolution measurements

- DOI: <https://doi.org/10.1016/j.procir.2015.12.002>
- Use here: 16 published dissolution observations grouped into four fixed
  equipment scenarios (F1-F4).
- Interpretation: scenario calibration, not part-specific prediction and not
  validation of processing while a vehicle is moving.

The article and its tables are not redistributed. Source metadata and the
derived scenario specification are retained with citation and limitations.

## Gurobi

Exact MILP runs used Gurobi 12.0.1. `gurobipy` and the Gurobi optimizer are
proprietary third-party software. This repository does not provide a Gurobi
licence; users must obtain one separately. Archived result inspection and the
repository verifier do not require Gurobi.
