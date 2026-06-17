# Algorithm: State Classification

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/state_classification.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-17T06:04:20Z |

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

# State Classification

```text
FUNCTION classify_system_state(diagnostic, context) -> SystemStateClass
  IF context.safeHalt == true: RETURN SAFE_HALT
  IF context.contained == true: RETURN CONTAINED
  IF diagnostic.admissibilityStatus == VALID AND diagnostic.normalizationStatus == ALREADY_VALID: RETURN STABLE
  IF diagnostic.admissibilityStatus == TRANSFORMATION_COMPATIBLE AND diagnostic.normalizationStatus == NORMALIZABLE: RETURN CORRECTABLE
  IF diagnostic.admissibilityStatus == TRANSFORMATION_INCOMPATIBLE: RETURN DEGRADED
  RETURN FAILED
END FUNCTION
```
