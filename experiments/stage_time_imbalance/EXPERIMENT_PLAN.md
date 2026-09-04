# Stage-time imbalance and production--travel concurrency experiment

Status: **proposed design; execution not started**

## 1. Research questions

This experiment answers two questions that the completed processing-scale and
architecture experiments do not isolate.

1. How does performance change when semi-finished production (main stage) and
   finished production (sub stage) have substantially different means or
   dispersions while total production work is held constant?
2. For a fixed operational plan, how much makespan is saved because a vehicle
   may produce while moving?

The processing-scale experiment multiplies both stage times together. Gate 2-D
varies the stage share as part of an architecture comparison. Neither design
separates stage-time imbalance from architecture and order-level dispersion.

## 2. Paired source instances

Use the 35 registered instances in
`data/instances/sequential_c5_50_dceil5_subgtmain_v2`. Customer coordinates,
transfer nodes, fleets, capacities, and data seeds remain unchanged. Each
source instance produces 12 transformed instances, so all factor contrasts are
paired within the same spatial and fleet structure.

The reference total processing mean is 50 time units per order, corresponding
to the existing mean-25 main and mean-25 sub stages. Every transformed instance
has exactly the same aggregate total work, \(50|C|\).

## 3. Experimental factors

### 3.1 Mean work allocation

Let \(r\) be the main-stage share of total processing work:

| Level | Main-stage mean | Sub-stage mean | Main:sub work ratio |
|---|---:|---:|---:|
| Sub-stage dominant | 12.5 | 37.5 | 1:3 |
| Balanced | 25.0 | 25.0 | 1:1 |
| Main-stage dominant | 37.5 | 12.5 | 3:1 |

Thus \(r\in\{0.25,0.50,0.75\}\). These levels are large enough to expose a
stage bottleneck while remaining aligned with the processing shares already
used in Gate 2-D.

### 3.2 Distributional dispersion

Use four preregistered coefficient-of-variation (CV) profiles:

| Profile | Main-stage CV | Sub-stage CV | Purpose |
|---|---:|---:|---|
| LL | 0.10 | 0.10 | Existing low-dispersion reference |
| HL | 0.50 | 0.10 | Highly variable main stage |
| LH | 0.10 | 0.50 | Highly variable sub stage |
| HH | 0.50 | 0.50 | Common high-dispersion robustness case |

For each source instance, stage-specific positive lognormal weights are
generated from immutable hashes of the source instance, customer, stage, and a
frozen generation seed. The weights are normalised so that the exact stage
totals equal \(50r|C|\) and \(50(1-r)|C|\). Consequently, the comparison changes
the distribution of work across orders but not the total amount of work.
Independent stage-specific hash streams are used; cross-stage correlation is
not varied in the primary experiment and must be stated as a scope limit.

The manifest records target and realised means, standard deviations, CVs,
minima, maxima, and main--sub rank correlation. All processing times must be
strictly positive and big-M must be recomputed and audited.

### 3.3 Capacity-normalised imbalance

Raw stage share is not sufficient when the fleet sizes differ. Every result
therefore reports

\[
\kappa=
\frac{\sum_c p_c^M/|M|}{\sum_c p_c^S/|S|},
\]

the main-to-sub workload ratio per onboard unit. This is the primary managerial
explanatory variable; \(\kappa>1\) indicates main-stage pressure and
\(\kappa<1\) indicates sub-stage pressure.

## 4. Optimisation experiment

The full design contains
\(35\times3\times4=420\) transformed instances.

- LNS: 60 seconds, search seeds 0--4, one CPU thread, no warm start. This gives
  2,100 runs. The primary instance response is the median of the five runs;
  best, mean, SD, CV, and every raw run are retained.
- MILP: customer counts 5 and 7 only, 3,600 seconds, one Gurobi thread, solver
  seed equal to the data seed. This gives 120 small-instance runs and provides
  exact or bounded checks without making an optimality claim for larger cases.
- Resource policy: 20 within-stage workers; MILP, LNS, and counterfactual
  stages never overlap. A record is reused only when all instance, protocol,
  solver, time-limit, thread, and seed hashes match.

Primary optimisation outcomes are makespan, main/sub utilisation, handover
waiting by fleet, active transfer-node count, and LNS seed dispersion. Effects
are reported as paired percentage changes from \((r=0.50,\mathrm{LL})\).

## 5. Production--travel concurrency measurement

For every selected LNS schedule, report four descriptive quantities:

1. main-stage processing minutes concurrent with main-vehicle travel;
2. sub-stage processing minutes concurrent with sub-vehicle travel;
3. concurrent processing divided by total processing work;
4. concurrent processing divided by total travel vehicle-minutes.

These are workload-use measures, not makespan gains.

## 6. Fixed-plan no-overlap counterfactual

For each of the 420 cells, select the median-objective LNS run, breaking ties by
the smallest search seed. Keep its routes, assignments, transfer-node choices,
and both production orders fixed. Solve a separate scheduling MILP in which:

- all original route, production, handover, and delivery precedences remain;
- every travel arc and production operation is an explicit task;
- travel and production tasks belonging to the same vehicle use one unary
  resource and therefore cannot overlap;
- disjunctive binaries choose their feasible order; and
- makespan is minimised.

The fixed-plan concurrency gain is

\[
G(X)=100\frac{T^{\mathrm{no}}(X)-T^{\mathrm{ov}}(X)}
                 {T^{\mathrm{no}}(X)},
\]

where \(T^{\mathrm{ov}}(X)\) is the current DAG decoder value and
\(T^{\mathrm{no}}(X)\) is the optimal fixed-plan no-overlap schedule. The
counterfactual MILP uses 300 seconds and one thread. The primary point estimate
uses only proven optima; otherwise its lower and upper bounds are reported.
Every solved case must satisfy \(T^{\mathrm{no}}(X)\ge T^{\mathrm{ov}}(X)\)
within numerical tolerance.

This comparison isolates concurrency while holding the operational plan fixed.
It does **not** estimate the difference from a globally re-optimised
no-overlap routing solution.

Before the transformed-instance experiment, apply the same fixed-plan model to
the preregistered median run in each of the 60 completed empirical cells. This
converts the already measured concurrency use into a conditional makespan
effect without rerunning the empirical LNS experiment.

## 7. Analysis

The experimental unit is the source instance. For each factor cell, aggregate
the five search seeds first and then form within-source contrasts.

- Primary contrasts: \(r=0.25\) and \(r=0.75\) versus \(r=0.50\); HL and LH
  versus LL; and their interactions with \(\kappa\).
- Primary concurrency response: median fixed-plan gain \(G(X)\).
- Secondary responses: stage-specific overlap ratios, waiting, utilisation,
  and LNS CV.
- Uncertainty: 10,000 deterministic bootstrap resamples of the 35 source
  instances. Report paired median/geometric-mean effects and 95% intervals;
  avoid population-level causal language.
- Heterogeneity: report results by customer count and by bins of \(\kappa\),
  but do not interpret five-instance size cells as population estimates.

## 8. Required tables and figure

1. Factor definition and realised distribution audit.
2. Makespan and fixed-plan concurrency gain by mean share and CV profile.
3. Results by capacity-normalised imbalance \(\kappa\).
4. Small-instance MILP status and LNS comparison.
5. A two-panel figure: paired makespan change and fixed-plan concurrency gain
   across \(\kappa\), with the balanced reference marked.
6. One representative route/timeline showing production--travel overlap and
   its optimally serialised fixed-plan counterfactual. The source must be saved
   as editable draw.io plus SVG/PDF/PNG exports.

## 9. Claim limits and decision rule

The experiment may support claims about tested-grid sensitivity, bottleneck
location, and conditional fixed-plan concurrency value. It may not claim
global superiority over a no-overlap system, physical feasibility of printing
while moving, or population-level field performance.

The design is ready to freeze if the following choices are accepted:

- mean shares 0.25/0.50/0.75;
- CV profiles LL/HL/LH/HH with low=0.10 and high=0.50;
- 60-second, five-seed LNS runs;
- median-run fixed-plan counterfactual; and
- cross-stage correlation recorded but not manipulated.
