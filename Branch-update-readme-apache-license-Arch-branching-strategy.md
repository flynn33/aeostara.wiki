# Branching Strategy

[Back to Branch Overview](Branch-update-readme-apache-license-Overview)

| Field | Value |
|---|---|
| Branch | `update-readme-apache-license` |
| Source | `specs/architecture/branching_strategy.md` |
| Commit | `372923184041` |
| Synced (UTC) | 2026-07-22T23:24:23Z |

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
