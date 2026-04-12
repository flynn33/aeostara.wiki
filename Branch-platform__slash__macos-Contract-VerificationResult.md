# Contract: Verificationresult

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/VerificationResult.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-12T05:12:25Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VerificationResult",
  "description": "Outcome of post-repair verification",
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean",
      "description": "Whether verification passed"
    },
    "failedChecks": {
      "type": "array",
      "items": { "type": "string" },
      "description": "List of checks that failed (empty if success)"
    },
    "verifiedAt": {
      "type": "string",
      "format": "date-time",
      "description": "ISO 8601 timestamp of verification"
    }
  },
  "required": ["success", "failedChecks", "verifiedAt"],
  "additionalProperties": false
}
```
