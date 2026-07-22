# Branch Native Realization Clarification

[Back to Branch Overview](Branch-update-readme-apache-license-Overview)

| Field | Value |
|---|---|
| Branch | `update-readme-apache-license` |
| Source | `specs/architecture/branch_native_realization_clarification.md` |
| Commit | `9d8cbaeb5f3f` |
| Synced (UTC) | 2026-07-22T23:24:34Z |

## Visual Context

> Architecture pages define ownership, authority, and dependency direction for the base design.

```mermaid
flowchart TB
  ASH["ASH fixed authority"] --> Aeostara["Aeostara base design"]
  Aeostara --> Contracts["Contracts and algorithms"]
  Aeostara --> Handoff["Downstream handoff"]
  Handoff --> Platforms["Windows / Mac / iOS repos"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| Who owns the semantic decision? | Check the authority and boundary language. |
| What is platform-neutral? | Find Aeostara-owned obligations. |
| What moves downstream? | Find adapter, implementation, and deviation rules. |

---

## Source Content

# Native Realization Clarification

Native realization belongs to downstream platform repositories. Aeostara does not add Windows, Mac, or iOS source files to satisfy base-design completion.

## Correct Boundary

- Aeostara defines semantic lifecycle, contracts, fixtures, and conformance expectations.
- Platform repos implement native adapters, mutation mechanics, policy integrations, backup storage, verification probes, and halt behavior.
- Native implementation caveats are reported through downstream deviation logs.
