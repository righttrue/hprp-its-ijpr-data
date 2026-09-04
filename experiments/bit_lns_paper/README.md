# Final LNS paper experiment

Status: complete. Core equal-time and fixed-work confirmations, the 2x2
transfer-state ablation, all 1,563 standard-portfolio replacements, and all
1,080 specialised Gate 2-D replacements passed their validation audits.

This directory is the execution layer for validating the paper's final LNS,
which contains both expansion and contraction transfer-state moves. The
`bit_lns` path prefix is retained only for frozen-record compatibility. Earlier
unidirectional records are immutable configuration evidence rather than a
second paper-facing algorithm.

## Registered evidence

1. `run_core_benchmark.py`: contemporaneous, serially paired unidirectional/final-configuration runs
   on the sequential 35 and Uchoa-derived 25 suites (five seeds, 60 seconds).
   Pair order alternates within a one-thread worker.
2. `run_fixed_work.py`: the same 60 instances and five seeds at 20,000
   top-level iterations, separating solution quality from wall-clock throughput.
3. `run_transfer_state_ablation.py`: a rotated-block 2x2 factorial crossing
   transfer expansion and contraction (three seeds, 60 seconds).
4. `run_standard_portfolio.py`: final-LNS regeneration of the standard HPRP
   records underlying Gates 2A--2C, the runtime-budget experiment, and the
   empirical case.
5. `run_gate2d_specialised.py`: handover-aware final-LNS regeneration for the
   specialised HPRP side of Gate 2D. The integrated-vehicle comparator has no
   transfer state and therefore remains unchanged.

All execution protocols include source inventories and SHA-256 identities.
Every completed heuristic record contains a structural validation result, the
decoded feasible schedule objective, search telemetry, and the stored best
solution. Analysers fail on missing, incompatible, or invalid records rather
than silently omitting them.

The 35 generated size variants reuse five source-data seeds, and the 25
Uchoa-derived variants are nested within five original X-set instances.
Consequently, counts of lower, equal, and higher instance medians are descriptive. Inferential intervals and
sign tests first average size variants within the five independent source-data
blocks and then resample or test those five block effects.

The Uchoa MILP comparison additionally requires the PASS audit produced by
`../uchoa_xset_benchmark/run_connected_correction.py`. Four original MILP
incumbents were rejected for disconnected near-zero-distance cycles and are
rerun with route-order connectivity rows; the remaining 21 connected records
are explicitly reused under the versioned correction protocol.
