# Algorithm: Recovery Step Generation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_step_generation.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-21T06:02:23Z |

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

# Recovery Step Generation

```text
FUNCTION generate_recovery_steps(category) -> List[RecoveryStep]
  SWITCH category
    CASE NO_ACTION: RETURN []
    CASE NORMALIZE_STATE: RETURN [RecoveryStep(stepType=NORMALIZE_STATE)]
    CASE APPLY_CORRECTION: RETURN [RecoveryStep(stepType=APPLY_CORRECTION), RecoveryStep(stepType=VERIFY)]
    CASE FALLBACK_REQUIRED: RETURN [RecoveryStep(stepType=SELECT_FALLBACK), RecoveryStep(stepType=VERIFY)]
    CASE CONTAINMENT_REQUIRED: RETURN [RecoveryStep(stepType=ENTER_CONTAINMENT)]
    CASE ESCALATION_REQUIRED: RETURN [RecoveryStep(stepType=ESCALATE)]
    CASE TERMINAL_NO_RECOVERY: RETURN [RecoveryStep(stepType=ENTER_SAFE_HALT)]
END FUNCTION
```

There is no executable NO_OP step. `NO_ACTION` is represented as plan disposition with zero mutation steps.
