# Contract: Policydecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/PolicyDecision.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PolicyDecision",
  "description": "ALLOW/BLOCK/ESCALATE decision with reasons and diagnostics.",
  "type": "object",
  "properties": {
    "policyDecisionID": {
      "type": "string"
    },
    "decision": {
      "type": "string",
      "enum": [
        "ALLOW",
        "BLOCK",
        "ESCALATE"
      ]
    },
    "policyBundleID": {
      "type": "string"
    },
    "reasons": {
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
    "policyDecisionID",
    "decision",
    "policyBundleID",
    "reasons",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
