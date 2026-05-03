# Algorithm: Backup

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/backup.pseudo.md` |
| Commit | `fb67d362b38d` |
| Synced (UTC) | 2026-05-03T11:56:06Z |

---

## Source Content

# Backup

Creates deterministic backup artifacts before execution of mutation-capable steps.

## create_backup(execution_context) -> backup_reference

```text
FUNCTION create_backup(execution_context):
  timestamp = current_timestamp("YYYYMMDD_HHmmss")
  backup_reference = execution_context.target + ".backup." + timestamp
  success = file_copy(execution_context.target, backup_reference)
  IF NOT success:
    ERROR "backup creation failed"
  RETURN backup_reference
END FUNCTION
```
