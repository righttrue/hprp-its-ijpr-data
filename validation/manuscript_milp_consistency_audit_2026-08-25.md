# Manuscript--MILP consistency audit (25 August 2026)

## Scope and canonical implementation

The audit compares Section 3 of the manuscript with the MILP invoked by the
paper experiments:

1. `code/milp_solver.py` (release 1.1.0 experiment entry point),
2. `code/milp_solver_reduced.py` (model builder), and
3. `code/milp_solver_release_1_0_0.py` (frozen reference used in the formal
   redundancy audit).

The 35-instance protocol binds the first three files by SHA-256 and identifies
the model as `hprp-its-milp-1.1.0`. The reduced model passed the existing
20-instance LP/fixed-solution comparison and the five-instance unrestricted
optimality comparison against the frozen release.

## Constraint-by-constraint result

| Manuscript component | Release 1.1 implementation | Result |
|---|---|---|
| Physical main/sub arc sets; no direct origin--terminal arc | `reduced_arcs` | Match |
| Makespan objective | `setObjective(makespan, GRB.MINIMIZE)` | Match |
| Route-use and intermediate-node flow constraints | lines 91--108 of the reduced builder | Match |
| Global transfer-node caps and exactly-once customer visits | lines 110--124 | Match |
| Exactly-one `(main, sub, transfer)` assignment | lines 125--127 | Match |
| Assignment-to-visit links | lines 146--162 | Match |
| Travel-time propagation and waiting | lines 129--144 | Match |
| Pairwise non-overlap of onboard operations | lines 171--194 | Match |
| Processing completion equations | lines 196--205 | Match |
| Arrival--handover--departure synchronisation | lines 163--166 | Match |
| Main completion before handover; sub start after handover; sub completion before delivery | lines 169 and 196--205 | Match |
| Makespan bounded by each vehicle return | lines 212--229 | Match |
| Five optional valid-inequality families | lines 206--242 | Match; enabled by default and disabled only for the ablation |
| Binary and non-negative domains | variable declarations | Match |
| Conservative Big-M horizon | `validate_big_m` / `safe_big_m` | Match |

## Alpha and beta decision

The implementation has no `alpha` or `beta` variable. It directly uses the
assignment sums over `psi`. The previous manuscript introduced alpha and beta
only as display shorthand, which made the paper appear less directly aligned
with the executed MILP. Section 3 now substitutes the corresponding `psi` sums
in every sequencing, precedence, and valid-inequality expression and removes
the two shorthand definitions.

## Redundancy boundary

The manuscript intentionally presents the release 1.1 reduced model. It does
not reintroduce depot-balance rows implied by node flow, per-vehicle degree caps
dominated by global visit constraints, the dominated per-assignment main-stage
completion rows, direct origin--terminal arcs, or unused endpoint time
variables. Their removal was already validated in
`validation/milp_redundancy_audit`.

## Conclusion

After removal of alpha and beta, Section 3 and the release 1.1 MILP coincide in
sets, variables, objective, active constraints, valid inequalities, and Big-M
construction. Separate comparator models in the experimental folders (for
example, the traditional production-then-delivery MILP) are not part of the
HPRP formulation and therefore fall outside this identity check.
