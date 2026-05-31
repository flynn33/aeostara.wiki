# Algorithm: Recovery Plan Generation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_plan_generation.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-31T05:49:29Z |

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

# Recovery Plan Generation

```text
FUNCTION generate_recovery_plan(state_class, recovery_category, diagnostic) -> RecoveryPlan
  plan.stateClass = state_class
  plan.recoveryCategory = recovery_category
  plan.diagnosticReference = diagnostic.ref
  IF recovery_category == NO_ACTION:
    plan.planDisposition = NO_ACTION
    plan.recoverySteps = []
  ELSE IF recovery_category == TERMINAL_NO_RECOVERY:
    plan.planDisposition = TERMINAL
    plan.recoverySteps = generate_recovery_steps(recovery_category)
  ELSE:
    plan.planDisposition = MUTATION_REQUIRED or ESCALATION_REQUIRED according to category
    plan.recoverySteps = generate_recovery_steps(recovery_category)
  plan.planHash = recovery_plan_hash(plan)
  RETURN plan
END FUNCTION
```

`NO_ACTION` is a plan disposition with zero mutation/execution steps. No executable `NO_OP` step is valid.
