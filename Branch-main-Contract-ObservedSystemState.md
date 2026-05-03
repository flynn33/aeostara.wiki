# Contract: Observedsystemstate

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/ObservedSystemState.schema.json` |
| Commit | `fb67d362b38d` |
| Synced (UTC) | 2026-05-03T11:56:06Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ObservedSystemState",
  "description": "Captured observed runtime/system state before semantic normalization.",
  "type": "object",
  "properties": {
    "observationID": {
      "type": "string"
    },
    "observedAt": {
      "type": "string",
      "format": "date-time"
    },
    "sourceContext": {
      "type": "object",
      "properties": {
        "targetRealm": {
          "type": "string"
        },
        "adapterID": {
          "type": "string"
        },
        "artifactReferences": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "required": ["targetRealm", "adapterID"],
      "additionalProperties": false
    },
    "rawState": {
      "type": "object",
      "additionalProperties": true
    },
    "integrity": {
      "type": "object",
      "properties": {
        "sourceHash": {
          "type": "string"
        },
        "integrityMethod": {
          "type": "string"
        }
      },
      "required": ["sourceHash", "integrityMethod"],
      "additionalProperties": false
    }
  },
  "required": ["observationID", "observedAt", "sourceContext", "rawState"],
  "additionalProperties": false
}
```
