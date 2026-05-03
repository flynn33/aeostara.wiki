# Contract: Realmidentity

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RealmIdentity.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RealmIdentity",
  "description": "Deterministic realm identity.",
  "type": "object",
  "properties": {
    "realmID": {
      "type": "string"
    },
    "stateReference": {
      "type": "string"
    },
    "encoding": {
      "type": "string"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "realmID",
    "stateReference",
    "encoding",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
