# Algorithm: Generation Materialization Boundary

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/generation_materialization_boundary.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-01T06:02:38Z |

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

# Generation Materialization Boundary

```text
FUNCTION create_generation_plan(inputs) -> GenerationPlan
  REQUIRE no filesystem, network, or platform mutation side effects
  plan = deterministic_plan(inputs)
  RETURN plan with planHash
END FUNCTION

FUNCTION create_artifact_emission_plan(plan) -> ArtifactEmissionPlan
  REQUIRE every artifact traces to a plan element
  REQUIRE emitter invents no semantics not present in plan
  RETURN ArtifactEmissionPlan
END FUNCTION
```
