# Contract: Desiredsystemintent

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DesiredSystemIntent.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-12T05:12:25Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DesiredSystemIntent",
  "description": "Declared desired intent used for ASH-aligned semantic evaluation and policy-constrained recovery.",
  "type": "object",
  "properties": {
    "intentID": {
      "type": "string"
    },
    "declaredAt": {
      "type": "string",
      "format": "date-time"
    },
    "intentSource": {
      "type": "string"
    },
    "intentState": {
      "type": "object",
      "additionalProperties": true
    },
    "constraints": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": ["intentID", "declaredAt", "intentSource", "intentState"],
  "additionalProperties": false
}
```
