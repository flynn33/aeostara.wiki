# Contract: Executionstepresult

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/ExecutionStepResult.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ExecutionStepResult",
  "description": "Result for each recovery or execution step.",
  "type": "object",
  "properties": {
    "executionStepResultID": {
      "type": "string"
    },
    "stepID": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "SUCCEEDED",
        "FAILED",
        "SKIPPED",
        "BLOCKED"
      ]
    },
    "observedHashAfterStep": {
      "type": "string"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "executionStepResultID",
    "stepID",
    "status",
    "observedHashAfterStep",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
