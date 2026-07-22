# Algorithm: Policy Evaluation

[Back to Branch Overview](Branch-update-readme-apache-license-Overview)

| Field | Value |
|---|---|
| Branch | `update-readme-apache-license` |
| Source | `specs/algorithms/policy_evaluation.pseudo.md` |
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

# Policy Evaluation

## Superseded Algorithm Notice

This file is retained only as historical traceability. It is not an active algorithm and must not be referenced by interfaces, acceptance gates, conformance fixtures, handoff documents, or release claims.

Active replacement: `policy_gate_lifecycle.pseudo.md`.

Downstream implementations must use the active replacement and its DiagnosticEnvelope, AuditEvent, failure, and side-effect rules. This superseded notice introduces no contract fields, enum values, lifecycle phases, ASH coordinates, or execution behavior.
