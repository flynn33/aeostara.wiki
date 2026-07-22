# Acceptance: Compliance Checklist

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/acceptance/compliance_checklist.md` |
| Commit | `774b981ef226` |
| Synced (UTC) | 2026-07-22T22:54:49Z |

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

# Compliance Checklist

- [x] Aeostara is platform-agnostic.
- [x] ASH is upstream authority.
- [x] Platform repos consume Aeostara.
- [x] Base CI does not require native platform source.
- [x] Schemas and examples are validated.
- [x] Fixtures encode expected outputs.
- [x] Diagnostic-chain integrity is enforceable.
- [x] Recovery consistency is validated.
