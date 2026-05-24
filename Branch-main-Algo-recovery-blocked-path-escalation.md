# Algorithm: Recovery Blocked Path Escalation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_blocked_path_escalation.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-24T05:44:00Z |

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

# Recovery Blocked Path Escalation

```text
FUNCTION escalate_blocked_recovery(category, reason) -> EscalationDecision
  CASE NORMALIZE_STATE -> CONTAINMENT_REQUIRED when normalization path is not computable
  CASE APPLY_CORRECTION -> FALLBACK_REQUIRED when correction is ambiguous or blocked
  CASE FALLBACK_REQUIRED -> CONTAINMENT_REQUIRED when registry has no candidate
  CASE CONTAINMENT_REQUIRED -> TERMINAL_NO_RECOVERY when boundary is breached
  CASE ESCALATION_REQUIRED -> TERMINAL_NO_RECOVERY when no authority is reachable
END FUNCTION
```

Escalation is monotonic and always emits diagnostics and audit events.
