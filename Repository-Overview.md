# Repository Overview

[Home](Home)

## Role

Aeostara is a downstream conformance and execution-spec repository for ASH-based healing behavior.

## Authority Hierarchy

1. ASH semantic specifications
2. Aeostara downstream conformance artifacts
3. Aeostara product execution mechanics

When Aeostara conflicts with ASH, Aeostara changes.

## Repository Contents

| Area | Location | Purpose |
|---|---|---|
| Contracts | `specs/contracts/` | ASH-aligned contract schemas plus execution helper schemas |
| Algorithms | `specs/algorithms/` | Diagnosis-first recovery orchestration and execution helpers |
| Interfaces | `specs/interfaces/` | Adapter and orchestration boundaries |
| Architecture | `specs/architecture/` | Authority hierarchy, branch alignment, and scope |
| Acceptance | `specs/acceptance/` | Conformance scenarios, traceability, and validation model |
| Branch profiles | `branch_profiles/` | Main and platform branch profile contracts |
| Fixtures | `fixtures/ash_conformance/` | Deterministic conformance scenario fixtures |
| CI | `ci/` | Schema, conformance, acceptance, and branch-profile validation |

## Scope In

- Downstream ASH-aligned contracts and algorithms
- Execution mechanics: policy gates, backup, rollback, verification, audit, and adapters
- Acceptance targets and traceability matrix
- Branch profile validation

## Scope Out

- Upstream ASH semantic changes
- Platform release ownership
- Any local semantic fork of ASH validity, classification, recoverability, fallback, containment, or safe-halt behavior
