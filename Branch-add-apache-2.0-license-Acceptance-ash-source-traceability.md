# Acceptance: Ash Source Traceability

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/acceptance/ash_source_traceability.md` |
| Commit | `4347938e1851` |
| Synced (UTC) | 2026-07-22T22:55:14Z |

## Visual Context

> Acceptance pages define the evidence needed before Aeostara or a downstream repo may claim conformance.

```mermaid
flowchart LR
  Artifact["Spec artifact"] --> Fixture["Expected-output fixture"]
  Fixture --> Validator["CI checker"]
  Validator --> Report["Audit report"]
  Report --> Judgment["Acceptance judgment"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| What evidence is required? | Read the gate table or scenario list. |
| What must fail when broken? | Check negative fixture and diagnostic-chain requirements. |
| What judgment is allowed? | Use only the documented final judgment values. |

---

## Source Content

# ASH Source Traceability

Traceability is anchored in `ASH_BASELINE_REFERENCE.md`. Each required ASH source path has an Aeostara binding under `specs/ash_baseline/`, a contract under `specs/contracts/`, and fixture or acceptance coverage.
