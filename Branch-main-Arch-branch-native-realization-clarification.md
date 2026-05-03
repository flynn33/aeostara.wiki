# Branch Native Realization Clarification

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/architecture/branch_native_realization_clarification.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Native Realization Clarification

Native realization belongs to downstream platform repositories. Aeostara does not add Windows, Mac, or iOS source files to satisfy base-design completion.

## Correct Boundary

- Aeostara defines semantic lifecycle, contracts, fixtures, and conformance expectations.
- Platform repos implement native adapters, mutation mechanics, policy integrations, backup storage, verification probes, and halt behavior.
- Native implementation caveats are reported through downstream deviation logs.
