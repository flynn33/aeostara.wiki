# Interface: Ihealingengine

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/interfaces/IHealingEngine.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-16T05:31:38Z |

## Visual Context

> Interface pages describe adapter boundaries that platform repos implement without changing base semantics.

```mermaid
flowchart LR
  Base["Aeostara contract"] --> Interface["Interface boundary"]
  Interface --> Native["Platform-native module"]
  Native --> Result["Contract result"]
  Result --> Diagnostics["Diagnostics and audit"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| What must the adapter provide? | Read purpose and boundary rules. |
| Which contracts flow through it? | Look for named input/output schemas. |
| Where can platform behavior vary? | Only behind the boundary, never in base semantics. |

---

## Source Content

# IHealingEngine

## Purpose

Coordinates observe, normalize, project, diagnose, plan, policy, backup, execute, verify, rollback, fallback, containment, safe halt, diagnostics, and audit.

## Contract Rules

- The interface is platform-neutral and specifies boundary behavior only.
- Downstream platform repos provide native implementations.
- All decisions, failures, blocked actions, and safety transitions must emit diagnostic references and audit events.
- Implementations must consume the schemas in `specs/contracts/` without changing base semantics.
