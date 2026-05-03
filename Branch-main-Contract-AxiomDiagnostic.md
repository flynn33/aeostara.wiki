# Contract: Axiomdiagnostic

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/AxiomDiagnostic.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AxiomDiagnostic",
  "description": "Explainable axiom evaluation.",
  "type": "object",
  "properties": {
    "axiomID": {
      "type": "string"
    },
    "diagnosticEnvelope": {
      "$ref": "DiagnosticEnvelope.schema.json"
    },
    "evaluationResult": {
      "type": "string",
      "enum": [
        "PASS",
        "FAIL",
        "BLOCKED"
      ]
    },
    "evidence": {
      "type": "object",
      "additionalProperties": true
    }
  },
  "required": [
    "axiomID",
    "diagnosticEnvelope",
    "evaluationResult",
    "evidence"
  ],
  "additionalProperties": false
}
```
