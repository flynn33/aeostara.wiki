# Contract: Fallbackdecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/FallbackDecision.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FallbackDecision",
  "description": "Fallback decision traceable to registry and diagnostics.",
  "type": "object",
  "properties": {
    "fallbackDecisionID": {
      "type": "string"
    },
    "registryReference": {
      "type": "string"
    },
    "selectedCandidateID": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "SELECTED",
        "UNAVAILABLE",
        "BLOCKED"
      ]
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "fallbackDecisionID",
    "registryReference",
    "selectedCandidateID",
    "status",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
