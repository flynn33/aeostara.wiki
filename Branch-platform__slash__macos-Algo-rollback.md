# Algorithm: Rollback

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/algorithms/rollback.pseudo.md` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-18T05:03:32Z |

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
