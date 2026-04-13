# Swift Module Reference (platform/macos)

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-13T05:24:11Z |

---

# Swift Module Reference (platform/macos)

Auto-generated from Swift source files.

## Package.swift Summary

```swift
.library(name: "AeostaraMacDomain", targets: ["AeostaraMacDomain"]),
.library(name: "AeostaraMacServices", targets: ["AeostaraMacServices"])
.target(
.target(
.executableTarget(
.testTarget(
```

## Module: `AeostaraMacCLI`

**Files:** 3

### Public API

_No public declarations found (internal module)._

---

## Module: `AeostaraMacDomain`

**Files:** 14

### Public API

**`AeostaraError.swift`**
- `enum AeostaraError`

**`AnyCodable.swift`**
- `struct AnyCodable`

**`AuditTrail.swift`**
- `final class AuditTrail`

**`BackupManager.swift`**
- `final class BackupManager`

**`Contracts.swift`**
- `enum ActionType`
- `struct AuditEvent`
- `enum AuditEventType`
- `struct DesiredState`
- `struct DiffResult`
- `struct DriftEvent`
- `enum DriftType`
- `struct EncodedState`
- `struct HealResult`
- `struct Invariant`
- `struct ModuleManifest`
- `struct ObservedState`
- `struct PolicyDecision`
- `struct RepairAction`
- `struct RepairPlan`
- `struct RollbackPlan`
- `enum Severity`
- `struct ValidationResult`
- `struct VerificationResult`

**`DriftAnalyzer.swift`**
- `final class DriftAnalyzer`

**`HealingEngine.swift`**
- `final class HealingEngine`

**`InvariantParser.swift`**
- `final class InvariantParser`

**`JsonPath.swift`**
- `enum JsonPath`

**`PolicyEvaluator.swift`**
- `final class PolicyEvaluator`

**`Protocols.swift`**
- `protocol IAuditSink`
- `protocol IBackupProvider`
- `protocol IConfigAdapter`
- `protocol IFileSystem`
- `protocol IHealingEngine`

**`RepairPlanner.swift`**
- `enum FNV1a`
- `final class RepairPlanner`

**`RollbackManager.swift`**
- `final class RollbackManager`

**`Verification.swift`**
- `final class Verification`

---

## Module: `AeostaraMacServices`

**Files:** 2

### Public API

**`DefaultFileSystem.swift`**
- `final class DefaultFileSystem`

**`JsonConfigAdapter.swift`**
- `final class JsonConfigAdapter`

---

## Test Module: `AeostaraMacTests`

**Test files:** 11

- `AcceptanceTests.swift`
- `AuditTrailTests.swift`
- `BackupRollbackTests.swift`
- `ContractsTests.swift`
- `DriftAnalyzerTests.swift`
- `HealingEngineTests.swift`
- `JsonPathTests.swift`
- `PolicyEvaluatorTests.swift`
- `RepairPlannerTests.swift`
- `TestHelpers.swift`
- `VerificationTests.swift`

---
