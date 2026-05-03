# Algorithm: Containment Mode

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/containment_mode.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Containment Mode

```text
FUNCTION enter_containment(trigger, boundary) -> ContainmentDecision
  diagnostic = DiagnosticEnvelope(kind=CONTAINMENT, severity=CRITICAL)
  decision = ContainmentDecision(boundary, allowedOperations, restrictedOperations, diagnostic)
  audit(decision)
  RETURN decision
END FUNCTION

FUNCTION evaluate_containment_breach(decision, attempted_operation) -> EscalationDecision
  IF attempted_operation in decision.restrictedOperations:
    RETURN escalate to TERMINAL_NO_RECOVERY with diagnostic
END FUNCTION
```
