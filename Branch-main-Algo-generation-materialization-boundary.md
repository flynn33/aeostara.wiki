# Algorithm: Generation Materialization Boundary

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/generation_materialization_boundary.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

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
