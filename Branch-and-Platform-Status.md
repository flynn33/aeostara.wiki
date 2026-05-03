# Branch and Platform Status

[Home](Home) | [Downstream Handoff Guide](Downstream-Handoff-Guide) | [Repository Overview](Repository-Overview)

Aeostara is the base-design authority. Platform repositories are downstream consumers.

## Status Model

```mermaid
flowchart TB
  Main["main branch<br/>base design"] --> Complete["Base conformance gates"]
  Complete --> Handoff["Downstream handoff package"]
  Handoff --> Win["Windows repo status"]
  Handoff --> Mac["Mac repo status"]
  Handoff --> Ios["iOS repo status"]
```

## Current Base Status

| Area | Status | Evidence |
|---|---|---|
| Base role | Complete | [Repository Role Contract](Branch-main-Arch-repository-role-contract) |
| ASH baseline | Complete | [ASH Baseline Reference](Branch-main-Core-README) and [ASH Conformance](ASH-Conformance) |
| Contracts | Complete | 59 schemas and examples |
| Fixtures | Complete | 10 conformance fixture files |
| CI | Complete | `conformance_runner.py` |
| Handoff | Complete | [Downstream Handoff Guide](Downstream-Handoff-Guide) |
| Platform source in base repo | Not present | Base repo remains platform-agnostic |

## Platform Tracking Template

| Downstream repo | Aeostara version pin | Adapters mapped | Fixtures passed | Deviations logged | Judgment |
|---|---|---:|---:|---:|---|
| Windows | TBD in downstream repo | TBD | TBD | TBD | TBD |
| Mac | TBD in downstream repo | TBD | TBD | TBD | TBD |
| iOS | TBD in downstream repo | TBD | TBD | TBD | TBD |

Platform status is intentionally tracked downstream. The base repo provides requirements, templates, and conformance fixtures.
