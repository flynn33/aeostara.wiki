# Algorithm: Recovery Category Selection

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_category_selection.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-10T05:50:08Z |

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

# Recovery Category Selection

```text
FUNCTION classify_recoverability(state_class) -> RecoveryCategory
  STABLE -> NO_ACTION
  UNSTABLE -> NORMALIZE_STATE
  CORRECTABLE -> APPLY_CORRECTION
  DEGRADED -> FALLBACK_REQUIRED
  CONTAINED -> CONTAINMENT_REQUIRED
  FAILED -> ESCALATION_REQUIRED
  SAFE_HALT -> TERMINAL_NO_RECOVERY
END FUNCTION
```
