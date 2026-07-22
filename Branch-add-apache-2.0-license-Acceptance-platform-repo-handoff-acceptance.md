# Acceptance: Platform Repo Handoff Acceptance

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/acceptance/platform_repo_handoff_acceptance.md` |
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

# Platform Repository Handoff Acceptance

A downstream platform repo is acceptable when it pins Aeostara, maps every required contract/interface, runs all fixture vectors, emits diagnostic/audit records, records deviations, and uses one final judgment: `CONFORMANT`, `CONFORMANT WITH CAVEATS`, or `NON-CONFORMANT`.
