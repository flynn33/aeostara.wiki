# Contract: Safehaltdecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/SafeHaltDecision.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-22T05:13:39Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SafeHaltDecision",
  "description": "Decision record for terminal safe-halt transition with preserved diagnostic chain.",
  "type": "object",
  "properties": {
    "decisionID": {
      "type": "string"
    },
    "enterSafeHalt": {
      "type": "boolean"
    },
    "trigger": {
      "type": "string",
      "enum": [
        "ESCALATION_FROM_FAILED",
        "CONTAINMENT_BREACH",
        "OPERATOR_HALT_REQUEST",
        "POLICY_HALT_REQUEST",
        "UNRESOLVABLE_BLOCKED_RECOVERY",
        "NONE"
      ]
    },
    "isTerminal": {
      "type": "boolean"
    },
    "diagnosticChainReference": {
      "type": "string"
    },
    "reason": {
      "type": "string"
    },
    "decidedAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "required": ["decisionID", "enterSafeHalt", "trigger", "isTerminal", "diagnosticChainReference", "reason", "decidedAt"],
  "additionalProperties": false
}
```
