# platform/macos Branch Wiki

> macOS native realization branch

## Snapshot

| Property | Value |
|---|---|
| Branch | `platform/macos` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-20T05:23:04Z |
| Profile | macOS native realization branch |

## Branch Map

```mermaid
flowchart LR
  ASH["ASH Upstream Authority"] --> MAIN["aeostara main (conformance)"]
  MAIN --> BRANCH["platform/macos"]
```

## Coverage

| Area | Count |
|---|---:|
| Core Docs | 4 |
| Architecture Docs | 5 |
| Algorithms | 9 |
| Interfaces | 5 |
| Contracts | 11 |
| Acceptance Docs | 3 |

## Core

- [README](Branch-platform__slash__macos-Core-README)
- [Changelog](Branch-platform__slash__macos-Core-CHANGELOG)
- [License](Branch-platform__slash__macos-Core-LICENSE)
- [Remediation Status](Branch-platform__slash__macos-Core-REMEDIATION-STATUS)

## Platform

- [Governance Policy](Branch-platform__slash__macos-Policy-agentic-coding-policy)
- [macOS Platform README](Branch-platform__slash__macos-Platform-README)
- [macOS Platform Manifest](Branch-platform__slash__macos-Platform-PLATFORM-MANIFEST)

## Architecture

- [Branching Strategy](Branch-platform__slash__macos-Arch-branching-strategy)
- [Compliance Rules](Branch-platform__slash__macos-Arch-compliance-rules)
- [Native Target Architecture](Branch-platform__slash__macos-Arch-native-target-architecture)
- [Product Boundaries](Branch-platform__slash__macos-Arch-product-boundaries)
- [Wiki Automation](Branch-platform__slash__macos-Arch-wiki-automation)

## Specifications

- [Algorithm: Audit](Branch-platform__slash__macos-Algo-audit)
- [Algorithm: Backup](Branch-platform__slash__macos-Algo-backup)
- [Algorithm: Drift Analysis](Branch-platform__slash__macos-Algo-drift-analysis)
- [Algorithm: Healing Flow](Branch-platform__slash__macos-Algo-healing-flow)
- [Algorithm: Json Path](Branch-platform__slash__macos-Algo-json-path)
- [Algorithm: Policy Evaluation](Branch-platform__slash__macos-Algo-policy-evaluation)
- [Algorithm: Repair Planning](Branch-platform__slash__macos-Algo-repair-planning)
- [Algorithm: Rollback](Branch-platform__slash__macos-Algo-rollback)
- [Algorithm: Verification](Branch-platform__slash__macos-Algo-verification)
- [Interface: Iauditsink](Branch-platform__slash__macos-Interface-IAuditSink)
- [Interface: Ibackupprovider](Branch-platform__slash__macos-Interface-IBackupProvider)
- [Interface: Iconfigadapter](Branch-platform__slash__macos-Interface-IConfigAdapter)
- [Interface: Ifilesystem](Branch-platform__slash__macos-Interface-IFileSystem)
- [Interface: Ihealingengine](Branch-platform__slash__macos-Interface-IHealingEngine)
- [Contract: Auditevent](Branch-platform__slash__macos-Contract-AuditEvent)
- [Contract: Desiredstate](Branch-platform__slash__macos-Contract-DesiredState)
- [Contract: Driftevent](Branch-platform__slash__macos-Contract-DriftEvent)
- [Contract: Encodedstate](Branch-platform__slash__macos-Contract-EncodedState)
- [Contract: Invariant](Branch-platform__slash__macos-Contract-Invariant)
- [Contract: Modulemanifest](Branch-platform__slash__macos-Contract-ModuleManifest)
- [Contract: Observedstate](Branch-platform__slash__macos-Contract-ObservedState)
- [Contract: Repairaction](Branch-platform__slash__macos-Contract-RepairAction)
- [Contract: Repairplan](Branch-platform__slash__macos-Contract-RepairPlan)
- [Contract: Rollbackplan](Branch-platform__slash__macos-Contract-RollbackPlan)
- [Contract: Verificationresult](Branch-platform__slash__macos-Contract-VerificationResult)
- [Acceptance: Acceptance Targets](Branch-platform__slash__macos-Acceptance-acceptance-targets)
- [Acceptance: Branch Alignment Targets](Branch-platform__slash__macos-Acceptance-branch-alignment-targets)
- [Acceptance: Compliance Checklist](Branch-platform__slash__macos-Acceptance-compliance-checklist)
- [Specs Index](Branch-platform__slash__macos-Specs-Index)

## API

- [Swift Module Reference](Branch-platform__slash__macos-API-Reference)

## Status

- [Phase 5 Closeout](Branch-platform__slash__macos-Status-PHASE-5-CLOSEOUT)
- [Platform Status Matrix](Branch-platform__slash__macos-Status-PLATFORM-STATUS-MATRIX)

## Repository Top-Level Folders

- `Sources`
- `Tests`
- `_quarantine`
- `branch_profiles`
- `ci`
- `fixtures`
- `platform`
- `specs`
