# Algorithm: State To Ash Mapping

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/state_to_ash_mapping.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-25T05:50:40Z |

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

# State to ASH Mapping

This algorithm is now a thin orchestration wrapper around semantic projection and ASH admissibility binding.

```text
FUNCTION map_state_to_ash(observed_system_state, desired_system_intent, projection_spec) -> MappingResult
  mapping = project_semantics(observed_system_state, desired_system_intent, projection_spec)
  IF mapping.status != MAPPED:
    RETURN mapping
  admissibility = evaluate_state_admissibility(mapping.projectedState)
  IF admissibility.status == UNCLASSIFIED:
    RETURN MappingResult(status=BLOCKED, diagnosticReferences=[admissibility.diagnosticReference])
  RETURN mapping
END FUNCTION
```

Undefined helper placeholders are not permitted; projection, confidence, and failure behavior are defined in the companion algorithms.
