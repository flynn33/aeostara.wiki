# Contract: Safehaltdecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/SafeHaltDecision.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SafeHaltDecision",
  "description": "Terminal safe-halt decision.",
  "type": "object",
  "properties": {
    "safeHaltDecisionID": {
      "type": "string"
    },
    "terminal": {
      "type": "boolean",
      "const": true
    },
    "blockedTransitions": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 1
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "safeHaltDecisionID",
    "terminal",
    "blockedTransitions",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
