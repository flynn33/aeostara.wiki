# Contract: Dryrunresult

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DryRunResult.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DryRunResult",
  "description": "Top-level dry-run result.",
  "type": "object",
  "properties": {
    "dryRunResultID": {
      "type": "string"
    },
    "wouldMutate": {
      "type": "boolean"
    },
    "recoveryPlan": {
      "$ref": "RecoveryPlan.schema.json"
    },
    "verificationPlan": {
      "$ref": "VerificationPlan.schema.json"
    },
    "diagnosticChain": {
      "$ref": "DiagnosticChain.schema.json"
    }
  },
  "required": [
    "dryRunResultID",
    "wouldMutate",
    "recoveryPlan",
    "verificationPlan",
    "diagnosticChain"
  ],
  "additionalProperties": false
}
```
