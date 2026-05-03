# Aeostara Wiki

Aeostara is a downstream ASH-based product specification repository. ASH is the upstream semantic authority; Aeostara owns downstream conformance artifacts and execution mechanics.

Current repository commit documented here: `194c181`

## Start Here

- [Repository Overview](Repository-Overview)
- [ASH Conformance](ASH-Conformance)
- [Artifact Index](Artifact-Index)
- [Acceptance and CI](Acceptance-and-CI)
- [Branch and Platform Status](Branch-and-Platform-Status)
- [Wiki Maintenance](Wiki-Maintenance)
- [Main Branch Overview](Branch-main-Overview)

## Current Status

| Area | Current state |
|---|---|
| Remediation | Complete as of 2026-05-03 |
| Authority model | ASH upstream, Aeostara downstream |
| Contracts | 21 active schemas |
| Algorithms | 19 active algorithm specs plus index |
| Acceptance | 7 conformance scenarios |
| Fixtures | ASH conformance and execution fixtures |

## Required Decision Path

`observe -> normalize -> map -> diagnose -> classify -> recoverability -> recovery-plan -> gate -> backup -> execute -> verify -> rollback/fallback/containment/safe-halt`

Surface-difference evidence and actuator projections are authoritative downstream artifacts when generated through the ASH-aligned flow.
