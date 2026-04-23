# Contract: Containmentdecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/ContainmentDecision.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-23T05:16:13Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ContainmentDecision",
  "description": "Decision record for containment entry and restricted-operations posture.",
  "type": "object",
  "properties": {
    "decisionID": {
      "type": "string"
    },
    "enterContainment": {
      "type": "boolean"
    },
    "trigger": {
      "type": "string",
      "enum": ["FALLBACK_FAILURE", "PROPAGATION_RISK", "OPERATOR_REQUEST", "RECOVERY_VALIDATION_FAILURE", "NONE"]
    },
    "restrictedOperations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "awaitingResolution": {
      "type": "boolean"
    },
    "reason": {
      "type": "string"
    },
    "decidedAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "required": ["decisionID", "enterContainment", "trigger", "restrictedOperations", "awaitingResolution", "reason", "decidedAt"],
  "additionalProperties": false
}
```
