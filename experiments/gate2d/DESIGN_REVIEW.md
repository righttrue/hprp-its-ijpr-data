# Gate 2-D architecture protocol pre-review

Review status: **PASS; IMPLEMENTATION PREREQUISITES SATISFIED**. The conceptual
design review originally required two new evaluators to pass Gate D0. They now
pass, and the final protocol can be frozen and committed before execution.

## Decisions made in pre-review

### 1. Chassis and stage capacity cannot both be matched

An integrated vehicle carries both stage-1 and stage-2 resources. With four
integrated vehicles there are four chassis and four servers for each stage.
A specialised fleet with four total chassis must split them between stages;
the balanced allocation is two main plus two sub vehicles. Conversely, four
main plus four sub vehicles match the stage-specific server counts but require
eight chassis. No non-degenerate comparison matches both quantities.

The primary analysis therefore fixes four total chassis: four integrated
vehicles versus two main plus two sub vehicles. This is a practical chassis-
budget comparison, but equipment duplication and stage parallelism remain
intrinsic architecture differences. A secondary analysis compares four
integrated vehicles with four main plus four sub vehicles and is explicitly
labelled fleet expansion/same-stage-capacity.

### 2. The current frozen solver cannot represent positive handover duration

Release 1.0.0 assumes instantaneous handover. Adding a constant to a completed
solution after optimisation is invalid because route, assignment, transfer
node, and processing-order decisions may change. Gate 2-D therefore requires
an architecture-specific decoder/search wrapper whose positive-duration event
logic is independently checked by fixed-decision MILPs. The frozen Gate 2
solver remains unchanged.

### 3. The integrated comparator is a new algorithm

No integrated-vehicle solver currently exists in the final folder. It must
represent a vehicle assignment, a production order, and a delivery route. For
fixed decisions, production may overlap travel; a delivery can occur only
after both the vehicle arrival and that customer's integrated processing
completion. Setup is charged only between successive production jobs.

Because the two architecture solvers need not have identical search spaces or
operators, equal wall-clock budgets do not establish an algorithm-speed
comparison. Gate D0 exact checks and within-architecture replication are used
to control solution-quality risk. Main architecture conclusions use median
objectives and are described as best-known heuristic comparisons unless exact
certificates are available.

### 4. Processing work is held constant

For every customer, a paired total work draw is generated once. The processing
share factor splits that total into main and sub stages, while the integrated
vehicle always performs their sum. Thus, changing specialisation does not
silently change total customer work. Coordinates and total work are shared
within each customer-count/data-seed block.

### 5. Threshold language is restricted

The experiment evaluates six registered setup/handover combinations. A change
in the sign of the paired architecture difference is a **tested-grid
crossover**. It is not a continuous economic break-even threshold and is not
called an optimal threshold unless both sides are proven optimal.

## Planned matrix and computation

- Base random blocks: 3 customer counts x 5 data seeds = 15.
- Integrated scenarios: 45.
- Same-chassis specialised scenarios: 180.
- Same-stage-capacity specialised scenarios: 180.
- Unique solver scenarios: 405.
- Three search seeds per scenario: 1,215 runs.
- Budget: 300 seconds per run; 101.25 serial hours, approximately 5.06 ideal
  hours with 20 workers before overhead.
- Analysis rows: 540 for each comparison mode after joining the unique outcomes
  over setup and handover factors.

## Gate D0 checklist before final preregistration

- [x] Implement integrated instance construction and solver.
- [x] Implement positive-duration specialised decoder/search wrapper without
      modifying frozen release 1.0.0.
- [x] Complete fixed-decision MILP cross-checks for both evaluators.
- [x] Complete free small-instance exact checks.
- [x] Verify paired work/coordinates and all task counts.
- [x] Bind all new file hashes in final `PROTOCOL.json`.
- [ ] Commit final protocol before running any performance task.

`PROTOCOL_DRAFT.json` remains immutable historical evidence. Execution authority
is provided only by the final `PROTOCOL.json` after the final unchecked box is
satisfied by a pre-execution commit.
