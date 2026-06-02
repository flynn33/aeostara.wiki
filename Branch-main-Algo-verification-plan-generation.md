# Algorithm: Verification Plan Generation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/verification_plan_generation.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-02T05:59:20Z |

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

# Verification Plan Generation

```text
FUNCTION generate_verification_plan(desired_semantic_state, recovery_goal) -> VerificationPlan
  checks = deterministic checks covering desired state, mutation effect, diagnostic emission, and audit chain
  RETURN VerificationPlan(generatedBeforeMutation=true, expectedSemanticState=desired_semantic_state, checks=checks)
END FUNCTION
```
