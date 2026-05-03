# Branching Strategy

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/architecture/branching_strategy.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Branching Strategy - Base Repository

Aeostara's base repository uses normal source-control branches for specification work. Platform implementation branches are not required for Aeostara base-design completion.

## Base Branch Expectations

The base repository must keep these artifacts valid on its main integration branch:

- ASH baseline reference and bindings.
- Contract schemas and examples.
- Conformance fixtures with expected outputs.
- CI validators.
- Downstream handoff templates.

## Platform Implementation Repositories

Windows, Mac, and iOS repositories manage their own implementation branches. They consume Aeostara by version pin and prove conformance with the downstream handoff templates.
