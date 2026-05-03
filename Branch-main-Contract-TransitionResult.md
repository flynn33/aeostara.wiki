# Contract: Transitionresult

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/TransitionResult.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "TransitionResult",
  "description": "Transition result.",
  "type": "object",
  "properties": {
    "resultID": {
      "type": "string"
    },
    "transitionID": {
      "type": "string"
    },
    "inputState": {
      "$ref": "AshState.schema.json"
    },
    "outputState": {
      "$ref": "AshState.schema.json"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "resultID",
    "transitionID",
    "inputState",
    "outputState",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
