# Algorithm: Repair Planning

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/repair_planning.pseudo.md` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-12T05:12:25Z |

---

## Source Content

# Repair Planning (Legacy Helper)

Status: legacy helper only.

CRUD-style action lists are subordinate actuator helpers. Top-level planning authority is `recovery_plan_generation.pseudo.md`.

## to_actuator_mutations(evidence) -> steps

```text
FUNCTION to_actuator_mutations(evidence):
  RETURN deterministic_mutation_steps(evidence)
END FUNCTION
```
