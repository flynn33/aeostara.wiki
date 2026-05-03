# Algorithm: Ash Diagnostic Evaluation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/ash_diagnostic_evaluation.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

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
