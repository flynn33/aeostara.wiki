# Contract: Ashsemanticstate

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/AshSemanticState.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AshSemanticState",
  "description": "Aeostara semantic state bound to ASH.",
  "type": "object",
  "properties": {
    "ashSemanticStateID": {
      "type": "string"
    },
    "ashState": {
      "$ref": "AshState.schema.json"
    },
    "admissibilityResult": {
      "$ref": "AdmissibilityResult.schema.json"
    },
    "realmIdentity": {
      "$ref": "RealmIdentity.schema.json"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "ashSemanticStateID",
    "ashState",
    "admissibilityResult",
    "realmIdentity",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
