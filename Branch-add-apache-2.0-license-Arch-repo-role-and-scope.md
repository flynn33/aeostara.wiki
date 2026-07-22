# Repo Role And Scope

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/architecture/repo_role_and_scope.md` |
| Commit | `774b981ef226` |
| Synced (UTC) | 2026-07-22T22:55:04Z |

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

# Repository Role and Scope

## Role

Aeostara is a downstream conformance and execution-spec repository for ASH-based healing behavior.

## Scope In

- Downstream ASH-aligned contracts and algorithms
- Execution interface boundaries for adapters and orchestration
- Acceptance targets proving downstream semantic conformance
- CI gates validating conformance artifacts and schema integrity

## Scope Out

- Upstream ASH semantic changes
- Platform-specific build verification and release operations
- Any framing where Aeostara defines independent semantic truth

## Repository Posture

- Deterministic
- Traceable to ASH sources
- Modular and execution-oriented
- Limited to current ASH-built authority and execution artifacts
