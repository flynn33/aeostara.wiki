# Acceptance: Ash Invariant Acceptance Matrix

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/acceptance/ash_invariant_acceptance_matrix.md` |
| Commit | `774b981ef226` |
| Synced (UTC) | 2026-07-22T22:54:49Z |

## Visual Context

> Acceptance pages define the evidence needed before Aeostara or a downstream repo may claim conformance.

```mermaid
flowchart LR
  Artifact["Spec artifact"] --> Fixture["Expected-output fixture"]
  Fixture --> Validator["CI checker"]
  Validator --> Report["Audit report"]
  Report --> Judgment["Acceptance judgment"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| What evidence is required? | Read the gate table or scenario list. |
| What must fail when broken? | Check negative fixture and diagnostic-chain requirements. |
| What judgment is allowed? | Use only the documented final judgment values. |

---

## Source Content

# ASH Invariant Acceptance Matrix

| Category | Required families | Required fixtures |
|---|---|---|
| Algebraic/State Conformance | INV-STATE, INV-ADMISSIBILITY, INV-CODEWORD | ash_codeword_vectors, state_admissibility_vectors |
| Recovery/Fallback/Containment Conformance | INV-RECOVERY | recovery_escalation_vectors, safe_halt_terminal_vectors |
| Diagnostics Conformance | INV-DIAG, INV-AXIOM | diagnostic_chain_vectors |
| Generation/Materialization-Boundary Conformance | INV-PLAN, INV-BOUNDARY | end_to_end_healing_vectors |
| Contract/Module Conformance | INV-REALM, INV-TRANS, INV-TOPO | semantic_projection_vectors |
