# Algorithm: Mapping Confidence Evaluation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/mapping_confidence_evaluation.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-04T05:33:07Z |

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

# Mapping Confidence Evaluation

Projection confidence is deterministic; it never uses vague thresholds.

| Evidence condition | Result |
|---|---|
| exactly one applicable rule emits one bit | MAPPED |
| two or more applicable rules emit different bits | AMBIGUOUS |
| required source pointer is missing and no default is declared | BLOCKED |
| source value type violates binding rule | FAILED |

```text
FUNCTION evaluate_mapping_confidence(coordinate, evidence) -> ConfidenceResult
  applicable = rules_with_present_evidence(coordinate, evidence)
  IF any type violation: RETURN FAILED
  IF no applicable rule and no explicit default: RETURN BLOCKED
  IF distinct emitted bits count > 1: RETURN AMBIGUOUS
  RETURN MAPPED(bit = only emitted bit)
END FUNCTION
```
