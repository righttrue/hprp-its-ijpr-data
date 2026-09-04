# LNS operator-ablation result

Status: **PASS** (`1050/1050` completed and structurally valid).

## Frozen design

- Protocol: `hprp-its-lns-ablation-v1`
- Canonical protocol hash: `5ee349ccbd2eb45b7eb0dd8d9c9268663750a0773d4257dd915ee223ecd4f52b`
- Instances: customer counts 10, 20, and 30; data seeds 110--119
- Repetitions: search seeds 0--4
- Budget: 30 seconds; 20 physical-core workers; runtime is descriptive only
- Reference: Gate 1-selected `A00_full_selected`
- Comparisons: 150 paired `instance_id x search_seed` blocks per ablation

## Overall paired results

Positive reductions favour the full selected configuration.

| Ablation | Full lower | Equal | Ablated lower | Median reduction | Mean reduction | 95% bootstrap CI for mean | Holm sign-test p |
|---|---:|---:|---:|---:|---:|---:|---:|
| no activation | 60 | 48 | 42 | 0.000% | 2.470% | [1.507, 3.556]% | 0.459 |
| no D relocate | 57 | 41 | 52 | 0.000% | 1.307% | [0.643, 2.032]% | 1.000 |
| no structural moves | 56 | 41 | 53 | 0.000% | 2.156% | [1.188, 3.211]% | 1.000 |
| no order local search | 44 | 57 | 49 | 0.000% | -0.016% | [-0.269, 0.227]% | 1.000 |
| no repair noise | 119 | 20 | 11 | 1.828% | 2.232% | [1.843, 2.630]% | 2.818e-23 |
| near-greedy acceptance | 44 | 51 | 55 | 0.000% | -0.232% | [-0.534, 0.059]% | 1.000 |

The two-sided exact paired sign tests exclude ties and use Holm family-wise
adjustment across the six contrasts. Confidence intervals are deterministic
10,000-resample paired bootstrap intervals. Only the repair-noise contrast has
directional support after the prespecified multiplicity adjustment.

Activation and structural moves have positive mean reductions but many ties
and no multiplicity-adjusted directional support. Activation was used only 61
times across the 150 reference runs, accepted 25 times, and produced nine new
bests. D-ownership relocate was called 292,377 times but produced 44 new bests.
Removing route-order local search or using near-greedy acceptance did not
degrade overall quality reliably at this 30-second budget; near-greedy was
favoured on the 30-customer subset. These are diagnostic findings, not grounds
for post hoc modification of the frozen Gate 2 solver.

## Integrity checks

- Raw records: 1,050; unique task keys: 1,050
- Completed and valid: 1,050; failed/missing: 0
- Each variant: 150 valid records
- Maximum deadline overrun: 0.011 seconds
- Removed-operator audit: activation and D-relocate variants record zero calls;
  the no-order-LS variant records zero changed/accepted order moves
- Frozen generator, LNS, and selected-configuration hashes match the protocol

## Artifact hashes

| Artifact | SHA-256 |
|---|---|
| `PROTOCOL.json` | `400bd195bf8e658cb1698ed534001b4be302ff528af22b25dd10bb594a31faa4` |
| `prepare_instances.py` | `2e33b98d64c8be025c543149a79b1c8a2401e7735b3a64db76cd377d083d1ab7` |
| `run_ablation.py` | `4b5e79a75cee729ac813765bf5f704f7117994b4cc8595ce742534cb080f5f0a` |
| `analyze_ablation.py` | `45694478ee432791b450441c931b3c7c1703fe491807b8f2f43598a9ec5808a9` |
| instance `manifest.json` | `39b210ec28d61a26e9854b82aca0deee302e6d474a48bacf5c87cc698e45ecac` |
| `ablation_summary.json` | `ecb87452fd847e50d2d506a49faabcb6c99a0415353d96259bbb2db3551faff1` |
| `ablation_inference.json` | `a9fce104975edf0a5872b48e7b670ac666103d2bdb8bc40695ffb1dd0d73e4dc` |

Raw per-run records are archived under `results/lns_ablation/` and checked by
the release reproducibility audit.
