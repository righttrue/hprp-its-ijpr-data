# Fixed-plan overlap counterfactual: protocol deviation

The protocol targeted zero-gap optimality for all 300 fixed-plan scheduling
models within 120 seconds.  The first complete execution on 2026-09-01 found
feasible solutions for all records but left a positive MIP gap for 23 records
(maximum 2.592%).  No time limit, source record, fixed discrete decision, or
primary estimand was changed after inspecting those outcomes.

The reporting rule was therefore tightened post hoc: every nonoptimal record
is reported as a certified interval.  The solver objective bound yields the
lower endpoint and the feasible incumbent yields the upper endpoint of the
overlap-benefit percentage.  A point estimate is not labelled exact, and a
positive effect is claimed only if every paired certified lower endpoint is
positive.  This deviation makes the inference more conservative; it does not
turn the exercise into global no-overlap reoptimisation.

The final strengthened formulation added logically redundant monotonicity
constraints for the two fixed activity orders. It proved 289 of 300 records
optimal; 11 retained a positive gap, with maximum 1.830%. The mean benefit is
certified to lie in [8.288%, 8.314%], and all 300 paired lower endpoints are
positive. A separate audit confirmed that the stored and decoder-derived
production orders agree in all 300 source records.
