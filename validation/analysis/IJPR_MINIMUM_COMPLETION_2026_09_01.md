# IJPR minimum-completion package (items 1--6)

Date: 2026-09-01

Items 7 (public code/DOI release) and 8 (generative-AI declaration) were outside
the requested execution scope.

## Completed corrections and additions

1. **Valid-inequality root LP audit.** The explicit relaxation was previously
   created before pending Gurobi model changes were committed. `model.update()`
   is now called before `relax()`, with a positive-bound regression assertion.
   In the corrected 25 pairs, all bounds-off LP objectives are zero and all
   bounds-on objectives are positive; the median increase is 125.0 and the
   range is 60.5--256.5. Existing time-limited MIP outcomes were not rerun or
   changed.
2. **Same-problem, equal-time baseline.** A basic LNS with the same
   representation, decoder, repair, route search, acceptance rule, and 60-second
   budget but a fixed active transfer set is now reported beside the
   expansion-only ablation. Existing five-source-block estimates favour the
   final configuration by 5.70% on the sequential suite and 8.54% on the
   Uchoa-derived suite.
3. **Paired overlap counterfactual.** For each of 300 empirical records, routes,
   assignments, ownership, and production order are fixed while timing is
   reoptimised with all same-vehicle travel--production overlap forbidden. The
   certified mean benefit of allowing overlap is 8.288%--8.314%. All paired
   certified lower endpoints are positive. There are 289 optimal records and
   11 time-limited feasible records; the maximum remaining gap is 1.830%.
4. **Independent-block extension.** Twenty new data seeds at 50 orders give 720
   factor records and 120 paired basic/final ablation records; all 840 are
   valid. The fleet, transfer-density, production-scale, and interaction
   directions replicate. The basic/final comparison is inconclusive: mean
   reduction 0.54%, 95% block-bootstrap interval [-0.34%, 1.46%], 11/1/8
   wins/ties/losses, sign p=0.648.
5. **Literature positioning.** The review now includes the 2021 mobile-supply-
   chain master-planning model and the 2025 synchronized mobile-facility model,
   plus a feature table that separates mobile production, production in
   transit, multiple stages, semi-finished handover, endogenous handover
   location, and storage-free co-presence.
6. **Formal timing extensions.** Section 3 now states the positive-handover
   occupancy, serialisation, horizon, and sub-stage precedence equations used
   by the specialised architecture experiment. It also defines the integrated
   comparator's combined processing duration and between-job setup time.

## Claim boundaries retained

- The basic LNS is an internal same-problem comparator, not an external
  state-of-the-art algorithm.
- The no-overlap result is a fixed-discrete-plan scheduling counterfactual, not
  a globally reoptimised no-overlap architecture.
- The 20-block extension fixes 50 orders and a 60-second budget; it strengthens
  directional robustness but does not replace the original full factorial.
- The larger-block ablation does not support a uniform final-LNS advantage.

## Verification

- Root-relaxation regression: PASS.
- Analytic one-order no-overlap regression: PASS (17 overlap-allowed versus 19
  overlap-forbidden).
- Citation-key audit: 44 cited keys, zero missing.
- Final LaTeX compilation: PASS with bundled Tectonic.
- PDF visual QA: all 30 pages rendered and inspected; no clipping, overlap, or
  reversed table order remains.
