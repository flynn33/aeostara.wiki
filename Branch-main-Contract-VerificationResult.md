# Contract: Verificationresult

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/VerificationResult.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-30T05:32:27Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VerificationResult",
  "description": "Post-execution verification result for ASH-aligned recovery outcomes.",
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean"
    },
    "verifiedAt": {
      "type": "string",
      "format": "date-time"
    },
    "verificationStage": {
      "type": "string",
      "enum": ["POST_EXECUTION", "POST_FALLBACK", "POST_CONTAINMENT_CHECK"]
    },
    "resultingSystemStateClass": {
      "type": "string",
      "enum": ["STABLE", "UNSTABLE", "CORRECTABLE", "DEGRADED", "CONTAINED", "FAILED", "SAFE_HALT"]
    },
    "failedChecks": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "ruleIDs": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": ["success", "verifiedAt", "verificationStage", "resultingSystemStateClass", "failedChecks"],
  "additionalProperties": false
}
```
