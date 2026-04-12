# Interface: Ibackupprovider

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/interfaces/IBackupProvider.pseudo.md` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-12T05:12:25Z |

---

## Source Content

# IBackupProvider Interface

Backup provider for deterministic pre-mutation capture and restoration.

## Methods

### createBackup(targetReference) -> backupReference

Create a deterministic backup before mutation-capable recovery steps.

### restoreBackup(backupReference, restoreTargets) -> Boolean

Restore one or more execution targets from the specified backup reference.
