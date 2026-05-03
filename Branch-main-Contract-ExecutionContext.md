# Contract: Executioncontext

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/ExecutionContext.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ExecutionContext",
  "description": "Context for executing an approved plan.",
  "type": "object",
  "properties": {
    "executionContextID": {
      "type": "string"
    },
    "recoveryPlanID": {
      "type": "string"
    },
    "policyDecision": {
      "$ref": "PolicyDecision.schema.json"
    },
    "backupResult": {
      "$ref": "BackupResult.schema.json"
    },
    "verificationPlan": {
      "$ref": "VerificationPlan.schema.json"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "executionContextID",
    "recoveryPlanID",
    "policyDecision",
    "backupResult",
    "verificationPlan",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
