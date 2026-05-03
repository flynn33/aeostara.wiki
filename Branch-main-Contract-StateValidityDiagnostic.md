# Contract: Statevaliditydiagnostic

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/StateValidityDiagnostic.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "StateValidityDiagnostic",
  "description": "State-validity diagnostic composing the diagnostic envelope.",
  "type": "object",
  "properties": {
    "stateValidityDiagnosticID": {
      "type": "string"
    },
    "diagnosticEnvelope": {
      "$ref": "DiagnosticEnvelope.schema.json"
    },
    "admissibilityStatus": {
      "type": "string",
      "enum": [
        "VALID",
        "TRANSFORMATION_COMPATIBLE",
        "TRANSFORMATION_INCOMPATIBLE",
        "UNCLASSIFIED"
      ]
    },
    "normalizationStatus": {
      "type": "string",
      "enum": [
        "ALREADY_VALID",
        "NORMALIZABLE",
        "NOT_NORMALIZABLE",
        "BLOCKED"
      ]
    },
    "recoverabilityRelevance": {
      "$ref": "RecoveryCategory.schema.json"
    }
  },
  "required": [
    "stateValidityDiagnosticID",
    "diagnosticEnvelope",
    "admissibilityStatus",
    "normalizationStatus",
    "recoverabilityRelevance"
  ],
  "additionalProperties": false
}
```
