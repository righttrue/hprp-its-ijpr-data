# Final LNS algorithm and evidence audit

Status date: 2026-08-31. This note is the compact technical audit for the
paper-facing final Large Neighbourhood Search (LNS). Historical paths retain
the `bit_lns` identifier so that frozen records and hashes remain reproducible;
this identifier is not a second algorithm name in the manuscript.
The manuscript remains the authoritative scientific description; JSON
protocols and audits remain the authoritative numerical evidence.

## Search-state transition

The final LNS uses the validated representation, precedence-graph decoder,
regret-2 assignment repair, route reconstruction, route-order local search,
and simulated-annealing acceptance rule. Its paper-facing change is a coupled
pair of structural transfer-state moves:

1. Expansion selects an inactive transfer node, inserts it in one main and one
   sub route, and makes it available to customer assignment.
2. Contraction is allowed only when at least two transfer nodes are active. It
   selects one active node, removes that node from both fleet routes, moves it
   to the inactive set, deletes every customer assignment incident to the
   node, and sends those customers to regret-2 repair in the same iteration.
3. The ordinary destroy set is completed up to the sampled removal target,
   after accounting for contraction-forced removals. Repair then restores all
   customer assignments, deterministic projection restores route consistency,
   and the precedence DAG rejects cyclic candidates.
4. A feasible candidate is optionally polished by route-order local search and
   accepted by the unchanged simulated-annealing rule. At least one transfer
   node is active at every completed state.

The defining mechanism is therefore not merely choosing a different transfer
location. It lets accepted solutions move between different active-transfer
cardinalities in both directions while jointly repairing the assignments made
invalid by a contraction.

## Controlled confirmation design

- Equal-time configuration check: 60 instances (sequential 35 and Uchoa-derived 25),
  five search seeds, unidirectional versus final configuration, 60 seconds per configuration. Each
  pair runs serially and the within-worker order alternates. Audit: PASS, 300
  pairs and 600 algorithm runs.
- Equal-work confirmation: the same 300 pairs at 20,000 top-level iterations.
  Audit: PASS, 600 algorithm runs. Median decoder-evaluation ratios are 1.000
  on the sequential set and 1.002 on the Uchoa-derived set.
- Transfer-state ablation: a rotated serial 2x2 design crossing expansion and
  contraction, with three search seeds and 60 seconds per configuration.
- Paper-wide finalisation: every standard search record supporting Gates 2A--2C,
  the budget experiment, the empirical case, and the specialised side of Gate
  2D is rerun with the final LNS under the source record's registered time limit.

## Statistical unit

The sequential size variants reuse five source-data seeds and the Uchoa size
variants are nested within five original X-set instances. Counts of lower,
equal, and higher instance medians are consequently descriptive. Inferential means, intervals, and sign
tests first average size variants within each of the five independent source
blocks; they do not treat 35 or 25 nested variants as independent replicates.

## Completed primary results

- Equal time, sequential 35: the final configuration has a lower median on 18 instances, an
  equal median on 10, and a higher median on seven; five-block mean
  improvement 0.67%, bootstrap interval [-0.07%, 1.43%], sign-test p=0.375.
- Equal time, Uchoa-derived 25: the final configuration has a lower median on 24 instances and
  a higher median on one; five-block mean
  improvement 8.65%, bootstrap interval [5.51%, 11.44%], sign-test p=0.0625.
- Equal work, sequential 35: the final configuration has a lower median on 14 instances, an
  equal median on 16, and a higher median on five; five-block mean
  improvement 0.49%, interval [0.01%, 1.14%], sign-test p=0.375.
- Equal work, Uchoa-derived 25: the final configuration has a lower median on 23 instances and
  a higher median on two; five-block mean
  improvement 8.47%, interval [5.13%, 11.45%], sign-test p=0.0625.
- Route-connected Uchoa MILP correction: PASS, 25/25 canonical records; four
  rejected incumbents rerun for 3,600 seconds and 21 independently connected
  records reused under the hash-bound correction protocol.
- Incremental contraction ablation: the final LNS configuration has a lower
  median on 14 sequential variants, an equal median on 11, and a higher median
  on 10; its mean incremental effect is 0.63%
  on the sequential variants, with five-block interval [0.17%, 1.04%] and
  p=0.375. On Uchoa-derived variants it has a lower median on 23 and a higher
  median on two, with a mean incremental effect of 8.12% and
  five-block interval [5.30%, 10.94%] and p=0.0625. The full LNS
  improves the means over disabling both state moves by 5.70% and 8.54%.

The minimum attainable two-sided sign-test p-value with five nonzero block
effects is 0.0625. The evidence is therefore reported with effect sizes and
block intervals rather than converted into a conventional 5% significance
claim.
