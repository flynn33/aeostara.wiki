# Contract: Fallbackdecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/FallbackDecision.schema.json` |
| Commit | `fb67d362b38d` |
| Synced (UTC) | 2026-05-03T11:56:06Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FallbackDecision",
  "description": "Decision record for fallback policy selection in DEGRADED states.",
  "type": "object",
  "properties": {
    "decisionID": {
      "type": "string"
    },
    "required": {
      "type": "boolean"
    },
    "policyID": {
      "type": ["string", "null"],
      "pattern": "^(FALLBACK-[A-Z]+-[0-9]{3}|null)$"
    },
    "candidateStateReference": {
      "type": ["string", "null"]
    },
    "selectionOutcome": {
      "type": "string",
      "enum": ["SELECTED", "NO_CANDIDATE", "INVALID_CANDIDATE", "ESCALATE_TO_CONTAINMENT"]
    },
    "reason": {
      "type": "string"
    },
    "selectedAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "required": ["decisionID", "required", "selectionOutcome", "reason", "selectedAt"],
  "additionalProperties": false
}
```
