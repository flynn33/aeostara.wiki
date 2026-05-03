# Aeostara Wiki

Aeostara is a downstream ASH-based product specification repository. ASH is the upstream semantic authority; Aeostara owns downstream conformance artifacts and execution mechanics.

Current repository commit documented here: `fb67d36`

## Start Here

- [Repository Overview](Repository-Overview)
- [ASH Conformance](ASH-Conformance)
- [Artifact Index](Artifact-Index)
- [Acceptance and CI](Acceptance-and-CI)
- [Branch and Platform Status](Branch-and-Platform-Status)
- [Wiki Maintenance](Wiki-Maintenance)

## Current Status

| Area | Current state |
|---|---|
| Remediation | Complete as of 2026-05-03 |
| Authority model | ASH upstream, Aeostara downstream |
| Contracts | 14 active schemas |
| Algorithms | 17 active algorithm specs |
| Acceptance | 7 conformance scenarios |
| Fixtures | ASH conformance fixtures only |
| Removed from active tree | Superseded transition contracts, diff/repair helper algorithms, configuration fixtures, and superseded remediation notes |

## Required Decision Path

`observe -> normalize -> map -> diagnose -> classify -> recoverability -> recovery-plan -> gate -> backup -> execute -> verify -> rollback/fallback/containment/safe-halt`

Flattened observed-vs-intent comparison is execution evidence only. It is not semantic authority.
