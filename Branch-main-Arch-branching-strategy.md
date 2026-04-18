# Branching Strategy

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/architecture/branching_strategy.md` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-18T05:03:32Z |

---

## Source Content

# Branching Strategy

## Branch Model

| Branch | Purpose |
|---|---|
| `main` | Downstream conformance specs, contracts, algorithms, acceptance, CI checks |
| `platform/windows` | Windows native realization |
| `platform/macos` | macOS native realization |
| `platform/ios` | iOS native realization |

## Merge Direction

`main -> platform/*`

Platform branches do not define semantic authority back into `main`.

## Conformance Rule

All platform branches must satisfy acceptance targets and traceability obligations defined in `specs/acceptance/`.
