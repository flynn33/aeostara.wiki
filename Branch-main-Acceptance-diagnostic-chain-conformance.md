# Acceptance: Diagnostic Chain Conformance

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/acceptance/diagnostic_chain_conformance.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Diagnostic Chain Conformance

A conformant lifecycle has no orphan diagnostics. Root diagnostics reference themselves through `chainRootReference` and have no parent. Non-root diagnostics must reference an earlier parent. Every decision and audit event must link to a diagnostic reference.

Negative fixture cases must fail for missing parent, missing root, missing rule ID, decision without diagnostic, recovery step without diagnostic, and unreconstructable audit chain.
