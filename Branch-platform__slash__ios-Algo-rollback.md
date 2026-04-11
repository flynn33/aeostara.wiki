# Algorithm: Rollback

[Back to Branch Overview](Branch-platform__slash__ios-Overview)

| Field | Value |
|---|---|
| Branch | `platform/ios` |
| Source | `specs/algorithms/rollback.pseudo.md` |
| Commit | `0c931a7cbac3` |
| Synced (UTC) | 2026-04-11T21:36:28Z |

---

## Source Content

# Rollback

Restores a configuration file from backup when verification fails.

## createRollbackPlan(planID, backupPath, originalPath) → RollbackPlan

```
RETURN RollbackPlan(
  planID = planID,
  backupFilePath = backupPath,
  originalFilePath = originalPath
)
```

## executeRollback(rollbackPlan) → Boolean

```
FUNCTION executeRollback(plan) → Boolean:
  success ← backup.restoreBackup(plan.backupFilePath, plan.originalFilePath)
  RETURN success
```
