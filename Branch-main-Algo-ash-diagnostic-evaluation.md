# Algorithm: Ash Diagnostic Evaluation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/ash_diagnostic_evaluation.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-03T14:54:58Z |

## Visual Context

> Algorithm pages define deterministic platform-neutral behavior that downstream repos implement behind native adapters.

```mermaid
flowchart LR
  Input["Input contract"] --> Preconditions["Preconditions"]
  Preconditions --> Decision["Deterministic decision"]
  Decision --> Output["Output contract"]
  Decision --> Diagnostic["Diagnostic envelope"]
  Diagnostic --> Audit["Audit chain"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| What is deterministic? | Read the pseudocode branch table and preconditions. |
| What blocks unsafe behavior? | Look for blocked, ambiguous, policy, or precondition paths. |
| How is the decision reconstructable? | Trace diagnostic and audit requirements. |

---

## Source Content

# ASH Diagnostic Evaluation

```text
FUNCTION diagnose_mapped_state(mapping_result) -> StateValidityDiagnostic
  REQUIRE mapping_result.status == MAPPED
  admissibility = evaluate_state_admissibility(mapping_result.projectedState)
  envelope = DiagnosticEnvelope(kind=STATE_VALIDITY, ruleReferences=[ASH-STATE-VALIDITY-001])
  RETURN StateValidityDiagnostic(envelope, admissibility.status, normalizationStatus, recoverabilityCategory)
END FUNCTION
```
