# Algorithm: Planned Agnostic Core File Index

[Back to Branch Overview](Branch-update-readme-apache-license-Overview)

| Field | Value |
|---|---|
| Branch | `update-readme-apache-license` |
| Source | `specs/algorithms/PLANNED_AGNOSTIC_CORE_FILE_INDEX.md` |
| Commit | `9d8cbaeb5f3f` |
| Synced (UTC) | 2026-07-22T23:24:34Z |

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

# Algorithm Index

This index records the active downstream ASH-aligned algorithm surface in Aeostara.

## Active Authoritative Algorithms

- `state_normalization.pseudo.md`
- `state_to_ash_mapping.pseudo.md`
- `ash_diagnostic_evaluation.pseudo.md`
- `state_classification.pseudo.md`
- `recovery_category_selection.pseudo.md`
- `recovery_plan_generation.pseudo.md`
- `fallback_selection.pseudo.md`
- `containment_mode.pseudo.md`
- `safe_halt_semantics.pseudo.md`
- `execution_and_verification.pseudo.md`
- `healing_flow.pseudo.md`

## Active Authoritative Downstream Execution Algorithms

- `drift_analysis.pseudo.md`
- `repair_planning.pseudo.md`
- `json_path.pseudo.md`
- `backup.pseudo.md`
- `rollback.pseudo.md`
- `verification.pseudo.md`
- `audit.pseudo.md`
- `policy_evaluation.pseudo.md`
