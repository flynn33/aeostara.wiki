# Contract: Healresult

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/HealResult.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "HealResult",
  "description": "Top-level healing result.",
  "type": "object",
  "properties": {
    "healResultID": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "NO_ACTION",
        "HEALED",
        "BLOCKED",
        "ESCALATED",
        "SAFE_HALT"
      ]
    },
    "recoveryPlan": {
      "$ref": "RecoveryPlan.schema.json"
    },
    "auditChain": {
      "$ref": "AuditChain.schema.json"
    },
    "diagnosticChain": {
      "$ref": "DiagnosticChain.schema.json"
    }
  },
  "required": [
    "healResultID",
    "status",
    "recoveryPlan",
    "auditChain",
    "diagnosticChain"
  ],
  "additionalProperties": false
}
```
