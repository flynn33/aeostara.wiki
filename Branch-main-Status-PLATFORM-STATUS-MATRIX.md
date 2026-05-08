# Platform Status Matrix

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `PLATFORM_STATUS_MATRIX.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-08T05:16:43Z |

## Visual Context

> This page is part of the base-design evidence set and should be read in authority-stack order.

```mermaid
flowchart TB
  ASH["ASH authority"] --> Aeostara["Aeostara base design"]
  Aeostara --> Evidence["Contracts, algorithms, fixtures, CI"]
  Evidence --> Handoff["Downstream implementation handoff"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| What role does this page play? | Read the summary and source content. |
| What does it constrain? | Trace named contracts, algorithms, fixtures, or handoff docs. |
| How is it checked? | Use the linked CI and conformance artifacts. |

---

## Source Content

# Downstream Platform Status Matrix

This matrix is a downstream tracking template. It is not an active Aeostara base-design completion gate.

Aeostara completion does not require native Windows, Mac, or iOS source files. Platform repositories consume Aeostara and report their own implementation status using the handoff templates under `templates/platform_repo/`.

| Downstream repo | Aeostara version pin | Required adapters mapped | Required contracts implemented | Fixtures passed | Deviations logged | Judgment |
|---|---|---:|---:|---:|---:|---|
| Windows implementation repo | TBD by downstream repo | TBD | TBD | TBD | TBD | TBD |
| Mac implementation repo | TBD by downstream repo | TBD | TBD | TBD | TBD | TBD |
| iOS implementation repo | TBD by downstream repo | TBD | TBD | TBD | TBD | TBD |

A downstream repo may record platform limitations as caveats or deviations. It may not redefine Aeostara base semantics.
