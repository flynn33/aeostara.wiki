# C++ API Reference (platform/windows)

[Back to Branch Overview](Branch-platform__slash__windows-Overview)

| Field | Value |
|---|---|
| Branch | `platform/windows` |
| Commit | `0b5072181eb0` |
| Synced (UTC) | 2026-04-19T05:15:49Z |

---

# API Reference

> Auto-generated from public header files in `include/AeostaraCore/`.
> Do not edit manually — this page is updated by the Wiki Sync agent.

## Interfaces

| Interface | Defined In | Description |
|-----------|-----------|-------------|
| `IAuditSink` | `IAuditSink.h` | Abstract interface |
| `IBackupProvider` | `IBackupProvider.h` | Abstract interface |
| `IConfigAdapter` | `IConfigAdapter.h` | Abstract interface |
| `IFileSystem` | `IFileSystem.h` | Abstract interface |
| `IHealingEngine` | `IHealingEngine.h` | Abstract interface |

### IAuditSink

```cpp
virtual void record(const AuditEvent& event) = 0;
virtual std::vector<AuditEvent> getEvents() = 0;
```

### IBackupProvider

```cpp
virtual std::string createBackup(const std::string& filePath) = 0;
virtual bool restoreBackup(const std::string& backupPath, const std::string& originalPath) = 0;
```

### IConfigAdapter

```cpp
virtual ObservedState observe(const std::string& filePath) = 0;
virtual EncodedState encode(const ObservedState& observed, const DesiredState& desired) = 0;
virtual bool applyRepair(const std::string& filePath, const RepairPlan& plan) = 0;
```

### IFileSystem

```cpp
virtual std::string readFile(const std::string& path) = 0;
virtual void writeFile(const std::string& path, const std::string& content) = 0;
virtual bool fileExists(const std::string& path) = 0;
virtual bool copyFile(const std::string& from, const std::string& to) = 0;
```

### IHealingEngine

```cpp
virtual ValidationResult validate(const std::string& configPath,
                                       const std::string& desiredPath,
                                       const std::string& invariantsPath) = 0;
virtual DiffResult diff(const std::string& configPath,
                            const std::string& desiredPath,
                            const std::string& invariantsPath) = 0;
virtual HealResult heal(const std::string& configPath,
                            const std::string& desiredPath,
                            const std::string& invariantsPath,
                            const std::string& auditPath) = 0;
```

## Concrete Types

| Type | Kind | Final | Base | Defined In |
|------|------|-------|------|-----------|
| `JsonLinesAuditTrail` | class | Yes | `IAuditSink` | `AuditTrail.h` |
| `BackupManager` | class | Yes | `IBackupProvider` | `BackupManager.h` |
| `ObservedState` | struct | Yes | — | `Contracts.h` |
| `DesiredState` | struct | Yes | — | `Contracts.h` |
| `EncodedState` | struct | Yes | — | `Contracts.h` |
| `DriftType` | class | No | — | `Contracts.h` |
| `DriftEvent` | struct | Yes | — | `Contracts.h` |
| `RepairActionType` | class | No | — | `Contracts.h` |
| `RepairAction` | struct | Yes | — | `Contracts.h` |
| `RepairPlan` | struct | Yes | — | `Contracts.h` |
| `VerificationResult` | struct | Yes | — | `Contracts.h` |
| `RollbackPlan` | struct | Yes | — | `Contracts.h` |
| `AuditEventType` | class | No | — | `Contracts.h` |
| `AuditEvent` | struct | Yes | — | `Contracts.h` |
| `ModuleManifest` | struct | Yes | — | `Contracts.h` |
| `DriftAnalyzer` | class | Yes | — | `DriftAnalyzer.h` |
| `HealingEngine` | class | Yes | `IHealingEngine` | `HealingEngine.h` |
| `DefaultFileSystem` | class | Yes | `IFileSystem` | `IFileSystem.h` |
| `ValidationResult` | struct | Yes | — | `IHealingEngine.h` |
| `DiffResult` | struct | Yes | — | `IHealingEngine.h` |
| `HealResult` | struct | Yes | — | `IHealingEngine.h` |
| `InvariantSeverity` | class | No | — | `Invariant.h` |
| `Invariant` | struct | Yes | — | `Invariant.h` |
| `InvariantViolation` | struct | Yes | — | `Invariant.h` |
| `InvariantParser` | class | Yes | — | `InvariantParser.h` |
| `JsonConfigAdapter` | class | Yes | `IConfigAdapter` | `JsonConfigAdapter.h` |
| `JsonPath` | class | Yes | — | `JsonPath.h` |
| `PolicyDecision` | struct | Yes | — | `PolicyEvaluator.h` |
| `PolicyEvaluator` | class | Yes | — | `PolicyEvaluator.h` |
| `ParsedExpression` | struct | Yes | — | `PolicyEvaluator.h` |
| `RepairPlanner` | class | Yes | — | `RepairPlanner.h` |
| `RollbackManager` | class | Yes | — | `RollbackManager.h` |
| `Verifier` | class | Yes | — | `Verification.h` |
| `AeostaraVersion` | struct | Yes | — | `Version.h` |

## Enumerations

### DriftType
*Defined in `Contracts.h`*

| Value |
|-------|
| `ValueChanged` |
| `KeyAdded` |
| `KeyRemoved` |

### RepairActionType
*Defined in `Contracts.h`*

| Value |
|-------|
| `Set` |
| `Add` |
| `Remove` |

### AuditEventType
*Defined in `Contracts.h`*

| Value |
|-------|
| `ValidationPerformed` |
| `DiffGenerated` |
| `HealStarted` |
| `BackupCreated` |
| `RepairApplied` |
| `VerificationSucceeded` |
| `VerificationFailed` |
| `RollbackExecuted` |
| `PolicyBlocked` |
| `NoDrift` |

### InvariantSeverity
*Defined in `Invariant.h`*

| Value |
|-------|
| `Low` |
| `Medium` |
| `High` |
| `Critical` |
