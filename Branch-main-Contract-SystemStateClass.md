# Contract: Systemstateclass

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/SystemStateClass.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-22T05:13:39Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SystemStateClass",
  "description": "ASH-aligned system state classification outcome.",
  "type": "object",
  "properties": {
    "classificationID": {
      "type": "string"
    },
    "class": {
      "type": "string",
      "enum": ["STABLE", "UNSTABLE", "CORRECTABLE", "DEGRADED", "CONTAINED", "FAILED", "SAFE_HALT"]
    },
    "derivedFromDiagnosticID": {
      "type": "string"
    },
    "classifiedAt": {
      "type": "string",
      "format": "date-time"
    },
    "explanation": {
      "type": "string"
    }
  },
  "required": ["classificationID", "class", "derivedFromDiagnosticID", "classifiedAt", "explanation"],
  "additionalProperties": false
}
```
