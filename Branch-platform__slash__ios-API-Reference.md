# Swift Module Reference (platform/ios)

[Back to Branch Overview](Branch-platform__slash__ios-Overview)

| Field | Value |
|---|---|
| Branch | `platform/ios` |
| Commit | `0c931a7cbac3` |
| Synced (UTC) | 2026-04-16T05:16:53Z |

---

# Swift Module Reference (platform/ios)

Auto-generated from Swift source files.

## Package.swift Summary

```swift
.library(name: "AeostaraDomain", targets: ["AeostaraDomain"]),
.library(name: "AeostaraServices", targets: ["AeostaraServices"])
.target(
.target(
.testTarget(
```

## Module: `AeostaraApp`

**Files:** 3

### Public API

**`AeostaraViewModel.swift`**
- `final class AeostaraViewModel`

---

## Module: `AeostaraDomain`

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

## Module: `AeostaraServices`

**Files:** 3

### Public API

**`DocumentImporter.swift`**
- `final class DocumentImporter`

**`JsonConfigAdapter.swift`**
- `final class JsonConfigAdapter`

**`SandboxFileSystem.swift`**
- `final class SandboxFileSystem`

---

## Test Module: `AeostaraTests`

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

## Test Module: `AeostaraUITests`

**Test files:** 1

- `AeostaraUITests.swift`

---
