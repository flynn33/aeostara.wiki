# Contract: Rollbackplan

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/RollbackPlan.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-29T05:31:51Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RollbackPlan",
  "description": "Recovery procedure to restore a config file from backup",
  "type": "object",
  "properties": {
    "planID": {
      "type": "string",
      "description": "ID of the repair plan that triggered this rollback"
    },
    "backupFilePath": {
      "type": "string",
      "description": "Path to the backup file"
    },
    "originalFilePath": {
      "type": "string",
      "description": "Path to the original config file to restore"
    }
  },
  "required": ["planID", "backupFilePath", "originalFilePath"],
  "additionalProperties": false
}
```
