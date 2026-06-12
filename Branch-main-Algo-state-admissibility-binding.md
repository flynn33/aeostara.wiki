# Algorithm: State Admissibility Binding

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/state_admissibility_binding.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-12T05:58:56Z |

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

# State Admissibility Binding

```text
FUNCTION evaluate_state_admissibility(state) -> AdmissibilityResult
  IF state is not exactly 9 binary coordinates:
    RETURN UNCLASSIFIED with diagnostic
  IF state is recognized valid:
    RETURN VALID with diagnostic
  IF state is reachable through the canonical codeword orbit from a known valid state:
    RETURN TRANSFORMATION_COMPATIBLE with diagnostic
  RETURN TRANSFORMATION_INCOMPATIBLE with diagnostic
END FUNCTION
```
