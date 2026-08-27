# Literature-calibrated empirical-case protocol

Status: complete -- the design was frozen on 2026-08-25, the 12-run protected technical pilot passed, and all 300 registered overlap-allowed LNS runs were completed on 2026-08-26. All 60 data cells contain five valid search-seed records; no warm start or performance-based design change was used. Final record, table, figure, and selection-rule checks are reported in `../../results/empirical_case_overlap_allowed/FINAL_RESULT_VERIFICATION.json`.

The completed input-integrity audit is stored in
`../../results/empirical_case_overlap_allowed/FINAL_INPUT_VERIFICATION.json`;
it does not contain or imply performance results.

## 1. Purpose and admissible claim

The protocol constructs paired main- and sub-stage workloads for an HPRP-ITS case experiment. It combines openly licensed printable geometries, a fixed and archived slicing profile, a published Copenhagen-based routing instance family, and post-processing scenarios based on measured dissolution times.

The resulting experiment is a **literature-calibrated case experiment using published geometry and routing inputs**. It is not presented as observed operational data, field validation, or evidence that the proposed architecture is superior to another architecture.

All cases use the HPRP-ITS assumption that an enclosed onboard sub-stage module can operate while its vehicle travels. This overlap condition is fixed throughout the experiment; stationary-only operation is outside the present study.

## 2. Operational interpretation

- Main stage: material-extrusion printing of a polymer replacement part.
- Handover: transfer of the printed semi-finished part at a candidate transfer node.
- Sub stage: enclosed fluid-based removal of soluble internal support material.
- Delivery: transport of the finished part to the customer/maintenance location.

This narrow interpretation is selected because experimental time observations exist for support dissolution. Loading, rinsing, drying, inspection, packaging, CNC milling, manual assembly, and sterilisation are excluded from the calibrated sub-stage time.

## 3. Public STL source and selection

### Source

Thingi10K: Qingnan Zhou and Alec Jacobson, “Thingi10K: A Dataset of 10,000 3D-Printing Models.” Dataset and filtering software: https://github.com/Thingi10K/Thingi10K

### License gate

The code license does not override individual model licenses. Every selected model must have its own recorded licence. The admissible default is CC0, CC BY, or CC BY-SA. Models without a clear licence and models carrying non-commercial or no-derivatives restrictions are excluded from the reproducible bundle unless separately reviewed.

### Geometry gate

A model is admitted only when all checks pass:

1. one connected component;
2. solid, closed, oriented, and manifold;
3. no self-intersection reported by the dataset/mesh audit;
4. physical dimensions within the fixed printer build envelope without rescaling;
5. successful slicing under the frozen profile;
6. positive soluble-support volume;
7. at least one exact, case-insensitive metadata tag from the frozen whitelist `bracket`, `mount`, `adapter`, `clamp`, `housing`, `gear`, `pulley`, `hinge`, `connector`, `fixture`, `knob`, `handle`, `hook`, `tool`, `replacement`, or `spare part`;
8. no metadata tag from the frozen safety/exclusion list `weapon`, `gun`, `rifle`, `pistol`, `knife`, `medical implant`, `human`, `character`, `logo`, or `trademark`.

No model is admitted or rejected by manually judging whether its expected processing time is desirable. Eligible models are ordered by the SHA-256 hash of `selection_seed=20260825` and their immutable file identifier; the first 100 are selected. The target library is 100 parts so that 25-, 50-, and 99-customer cases can be populated without duplicating a geometry within an instance. A visual pilot audit may reject only a corrupt or prohibited-content model, using a recorded reason code; it may not reject a model because of its processing time, support demand, or likely routing effect. A rejected item is replaced only by the next eligible item in the same frozen hash order.

STL coordinates are treated as millimetres, which is an explicit slicer convention rather than verified dimensional metadata for every model. Original file orientation is retained and no manual rotation or rescaling is permitted. These assumptions are reported as limitations.

## 4. Main-stage time

Each admitted STL is sliced once with one frozen material-extrusion profile. The profile represents a generic dual-material process with soluble support; it is not described as the exact Stratasys apparatus used in the calibration paper. The profile, slicer version, executable hash, orientation rule, layer height, nozzle diameter, speeds, infill, support type, material assumptions, and profile hash are stored in the experiment manifest before any routing run.

For part `c`:

- `p_main[c]`: slicer-estimated total build time;
- `support_volume[c]`: slicer-reported support volume or support-material extrusion;
- `model_volume[c]`, bounding box, orientation, and G-code hash are retained for audit.

PrusaSlicer 2.9.6 is frozen as the reproducible slicer. The profile uses the official `Original Prusa XL - 2T 0.4 nozzle`, `0.20mm SOLUBLE FULL @XL 0.4`, `Prusament PLA @XL`, and `Verbatim BVOH @XL` preset chain; the executable, vendor bundle, and flattened profile are hashed in the manifests. The notebook must not silently substitute a newer slicer or profile. Slicer time is interpreted as an estimate under this profile, not an observed manufacturing time.

## 5. Sub-stage calibration data

Primary calibration source:

M. Lusic, F. Feuerstein, D. Morina, and R. Hornfeck, “Fluid-based Removal of Inner Support Structures Manufactured by Fused Deposition Modeling: An Investigation on Factors of Influence,” *Procedia CIRP*, 41, 1033–1038, 2016. DOI: https://doi.org/10.1016/j.procir.2015.12.002

The paper reports 16 measured dissolution times under a factorial combination of injection pressure, nozzle diameter, nozzle position, and inlet diameter. All observations concern the same solid SR-30 cylindrical specimen (40 mm high and 20 mm in diameter) enclosed by a shell; they are not measurements of 16 different products. The reported time covers dissolution, not the omitted handling and finishing activities listed in Section 2.

Mixing all 16 observations within one instance would incorrectly imply that the vehicle changes equipment settings by order. Therefore observations are grouped by fixed equipment configuration; within each configuration only the measured access conditions vary.

| Configuration | Fixed pressure and nozzle | Measured times retained (min) |
|---|---|---|
| F1 | 2.5 bar, 1.8 mm | 24, 26, 28.5, 82 |
| F2 | 2.5 bar, 1.3 mm | 34, 35, 36.5, 72 |
| F3 | 1.0 bar, 1.8 mm | 35, 38, 41, 134 |
| F4 | 1.0 bar, 1.3 mm | 40.5, 48, 50.5, 162.5 |

These are four separate experimental scenarios, not one pooled distribution.

## 6. Assigning literature-calibrated post-processing scenarios

The four observations in a fixed configuration correspond to two inlet diameters (5 or 10 mm) and two nozzle-accessibility classes (internal or external). They define four measured process archetypes. They are not interpreted as exact predictions for arbitrary STL geometries.

No geometry-to-accessibility classifier is fitted or selected in this experiment. The measured archetypes are assigned only by the balanced deterministic rule below. An objective value, route, heuristic result, support volume, or desired conclusion cannot affect the assignment.

The reference specimen has a volume of approximately 12.57 cm3, but matching this volume would not establish that an arbitrary sliced support structure has the same dissolution time. Consequently, support volume is retained only as a descriptive variable and is not used to admit a part or scale its dissolution time. The source paper does not establish a transferable volume--time law.

Within each instance, eligible orders are sorted by the hash of the published instance identifier, part identifier, and assignment replicate. The four measured archetypes are then assigned cyclically (`index mod 4`), giving class counts that differ by at most one. The starting class rotates across the five assignment replicates. This balanced rule is independent of geometry, routes, objective values, and solver results. It is used because a validated geometry-to-dissolution prediction model is unavailable.

For each order `c`, the manifest records the fixed equipment configuration, assigned measured archetype, source table row, assignment hash, and resulting scenario value `p_sub[c]`. The value is called a literature-derived scenario time, not a part-specific prediction.

## 7. Routing and demand data

The spatial layer uses the Copenhagen-based MoP-VRP instance family from Wang et al. (Zenodo DOI: https://doi.org/10.5281/zenodo.4835755). Customer sizes 25, 50, and 99 and their published customer/travel information are retained where technically available. The source authors generated the coordinates and estimated travel and production inputs; the data are not described here as observed customer orders.

Before use, customer identifiers and the travel matrix are hashed. Spatially identical records appearing under different source scenario names are deduplicated. Up to five unique published spatial blocks per size are retained. If fewer than five unique blocks exist, the missing blocks are formed only by five deterministic part-to-location permutations and are labelled `assignment replicates`, not independent geographic samples.

The Wang printing times are not combined with the newly sliced part times; doing so would break the part-level provenance. Wang data supply the geography/travel layer, while the STL/slicing pipeline supplies the order-processing layer.

Transfer candidates are not present in the source data. For each spatial block, `|D|=ceil(|C|/5)` customer locations are selected by deterministic PAM k-medoids using the published travel matrix, customer identifier as the tie-break, and no random restart. A transfer node is represented as a separate planning node colocated with its selected medoid. These are candidate rendezvous locations, not observed transfer facilities.

The reference operating day is 600 minutes, following the source instance setting. Fleet sizes are fixed before optimisation by workload lower bounds. For each customer size, `|M|` is the maximum over retained blocks of `ceil(sum(p_main)/600)`, and `|S|` is the maximum over all retained blocks and F1--F4 configurations of `ceil(sum(p_sub)/600)`. Both are at least one and remain unchanged across F1--F4 for the same customer size. This is a transparent sizing convention, not an economically optimal fleet decision or a hard 600-minute completion constraint.

Handover duration is zero in accordance with the studied formulation. Loading and physical exchange time are outside the calibrated process and no practical claim is made about instantaneous transfer.

## 8. Experimental factors

Core factors:

- customer size: 25, 50, 99;
- post-processing configuration: F1–F4;
- spatial/assignment block: five per customer size, classified as published spatial blocks or assignment replicates in the manifest;
- method: the proposed HPRP-ITS only;
- search seed: 0--4 for each case;
- LNS budget: 300 seconds per run using the already frozen Gate 1 configuration.

Travel--sub-stage overlap is not an experimental factor. It is enabled in every case in accordance with the studied formulation. No parameter is tuned on this case experiment.

The full design has `3 sizes x 4 configurations x 5 blocks x 5 search seeds = 300` LNS runs. A 12-run pilot uses one block, one search seed, and all size--configuration cells. The pilot may change the design only after a documented technical failure such as unavailable data, failed slicing, schema incompatibility, or invalid decoding; pilot objective values cannot be used to change factors, select parts, or tune the LNS.

## 9. Required outcomes

At minimum, record:

- makespan;
- total and fleet-specific travel time;
- main/sub processing load and utilisation;
- handover waiting;
- vehicle completion times;
- feasibility-validation status;
- runtime and search-seed dispersion.

The outcome calculations are fixed as follows:

- main utilisation: `sum(p_main) / (|M| * makespan)`;
- sub utilisation: `sum(p_sub) / (|S| * makespan)`;
- main handover waiting for order `c`: handover time minus the later of main-vehicle arrival and main-stage completion, truncated at zero;
- sub handover waiting for order `c`: handover time minus sub-vehicle arrival, truncated at zero;
- overlap minutes: total intersection length between sub-stage processing intervals and travel intervals of the same sub vehicle;
- overlap ratio: overlap minutes divided by total sub-stage processing time.

All time intervals are taken from the independently validated decoded schedule; a metric is marked unavailable rather than reconstructed from an incompatible legacy record.

For each data cell, the primary outcome is the median makespan over five search seeds. Best makespan is supplementary and cannot support the main interpretation. Secondary outcomes are reported descriptively. `F2--F4` may be compared with paired `F1` values using percentage differences, but the language `improvement`, `benefit`, or `superiority` is not used for these equipment-condition contrasts.

Search-seed runs are algorithmic repetitions, not independent operational observations. The five spatial/assignment blocks are too few and not necessarily independent geographic samples; therefore the case experiment reports paired effects, medians, ranges, and raw values without population-level p-values or causal confidence statements.

The central analysis describes how makespan, waiting, utilisation, and processing--travel overlap vary across the literature-derived post-processing configurations within the proposed system. It does not test whether specialisation is better than an integrated or fixed-facility architecture; those questions belong to separate registered experiments.

## 10. Overlap-only scope

The calibration paper measures post-processing in a stationary apparatus and does not validate operation while a vehicle is moving. In this study, overlap between vehicle travel and enclosed sub-stage processing is an explicit modelling assumption defining the proposed operating concept. It is not presented as an experimentally verified property of the cited apparatus.

Only overlap-allowed cases are evaluated. A stationary-only variant would change the feasible set and research question and is therefore excluded rather than treated as an additional robustness experiment.

## 11. Result visualisation

Two result figures are preregistered for the manuscript.

### 11.1 Complete-design summary

The first figure covers all 60 data cells rather than selecting favourable cases. It shows the five-search-seed median for each customer size, F1--F4 configuration, and spatial/assignment block. Makespan is shown in the main panel; waiting, stage utilisation, and overlap ratio are shown in aligned secondary panels or a compact companion panel. Raw block values remain visible, with an across-block median used only as a summary marker. Axes and colour scales are fixed across comparable panels, and missing or invalid cells are displayed explicitly rather than omitted.

### 11.2 Representative decoded solution

The second figure explains one decoded solution through two linked panels:

1. a route map distinguishing main and sub vehicles, depot, customers, active transfer nodes, and handover assignments;
2. a synchronized vehicle timeline distinguishing travel, main-stage processing, waiting, handover, sub-stage processing, delivery, and return to the depot.

The representative case is not selected manually. Selection is restricted to the 50-customer cells. For every valid cell, makespan, total handover waiting, main utilisation, sub utilisation, and overlap ratio are robustly scaled over the 50-customer candidate set. The selected cell is the medoid with the smallest sum of absolute distances to the component-wise median vector. Ties are broken by the lexicographically smallest scenario identifier. Within that cell, the run with the median makespan over search seeds 0--4 is visualised; a tie is broken by the smaller search seed. This rule is executed by code and recorded in the figure manifest.

The figure is illustrative of the registered case set, not evidence of typical field operation or architecture superiority. Its caption reports the scenario identifier, source block type, F configuration, fleet sizes, transfer-node count, search seed, makespan, and validation status.

Both figures are generated from validated records by a versioned script. Data-bearing geometry is exported as SVG and PDF, with the source CSV/JSON and script retained. An editable `.drawio` file may be used for labels, legend placement, and panel composition, but it cannot alter routes, event times, scales, or numerical values. The final PDF/SVG is regenerated and checked against the source manifest before manuscript inclusion.

## 12. Notebook controls

The final one-click notebook will:

1. download or verify source data without bypassing model-level licences;
2. apply the frozen metadata rules and render a pilot contact sheet for corruption/prohibited-content review only;
3. apply mesh and licence gates;
4. freeze the selected-part manifest;
5. slice parts and retain G-code/profile hashes;
6. construct paired HPRP-ITS instances;
7. verify that every transformed instance applies the overlap-allowed formulation;
8. preflight every transformed instance;
9. run or reuse only protocol-hash-matched results;
10. checkpoint and resume incomplete runs;
11. validate solutions and calculate the preregistered visualisation-selection rule;
12. generate paper tables, the complete-design summary, and the representative route--timeline figure;
13. export SVG/PDF, editable draw.io composition, source data, and a figure manifest.

Every successful solution is checked by the independent feasibility validator. A failed or infeasible run is retained with its status and is not replaced by another seed. A software defect requires a versioned correction and rerun of all affected cells; no performance-based case exclusion is allowed. Source-data, licence, slicing, transformation, validation, and execution exclusions are counted separately with reason codes.

The planned paper output is limited to (i) one provenance and processing-time summary table, (ii) one size-by-configuration table based on seed medians, (iii) one complete-design result figure, and (iv) one representative route--timeline figure. Instance-level and seed-level records remain supplementary.

The experimental design is frozen. Performance execution begins only after the source archive, selected-part manifest, slicer executable/profile, transformed-instance manifest, solver release, and validator release have been hashed and the 12-run technical pilot has passed.

## 13. Source inventory and evidential roles

| Source | Role in this experiment | Limitation |
|---|---|---|
| Thingi10K | Public printable geometries selected through the frozen licence and geometry gates | STL units and orientation follow explicit slicer conventions rather than verified product metadata |
| Wang et al. MoP-VRP data | Copenhagen-based customer locations and routing inputs for 25, 50, and 99 customers | Locations were generated within the study region; they are not observed customer orders |
| Published support-dissolution experiments | F1--F4 post-processing scenario calibration | Stationary laboratory observations do not validate operation on a moving vehicle |
| Yuan and Cui MP-VRP repository | Optional cross-paper production-routing robustness source | One-stage formulation; no direct second-stage observation |
| Solomon/Gehring--Homberger data | Optional spatial-pattern robustness source | The current model does not reproduce VRPTW capacities, demands, service times, or time windows |
| EU CassaMobile report | Physical motivation for a modular multi-process chain | Does not validate the two-vehicle transfer architecture or provide order-level routing data |

The admissible description is a **literature-calibrated case experiment using
published geometry and routing inputs**. It is not real-world field validation.

## 14. Bias and interpretation controls

The frozen design passed a pre-execution bias audit. Its principal controls are:

- licence, geometry, safety, and metadata filters are fixed before performance
  results are inspected;
- eligible parts use deterministic hash ordering, without manual selection by
  processing time or expected routing effect;
- slicer profile, orientation, fleet-sizing rule, scenario assignment, search
  budget, and five search seeds are fixed in advance;
- medians, not best runs, are the primary stochastic summaries;
- exclusions require technical reason codes, and unfavourable valid cases
  cannot be removed;
- the complete-design figure shows all registered cells, while the explanatory
  route--timeline case is selected by the coded medoid rule;
- conclusions are limited to makespan, waiting, utilisation, and overlap within
  the registered HPRP-ITS cases.

The experiment cannot support claims of field performance, exact processing
times for arbitrary parts, safe chemical processing in motion, economic
feasibility, architecture superiority, population-level inference, or
large-instance near-optimality.

The executable specification remains `PROTOCOL.json`. Earlier separate source
and bias-audit documents are preserved under
`../../old/markdown_cleanup_2026-08-25/experiments/empirical_case/`.
