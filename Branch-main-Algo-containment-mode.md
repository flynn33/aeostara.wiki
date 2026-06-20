# Algorithm: Containment Mode

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/containment_mode.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-20T05:49:16Z |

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
