# Contract: Auditchain

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/AuditChain.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AuditChain",
  "description": "Ordered audit events tied to diagnostic chain.",
  "type": "object",
  "properties": {
    "auditChainID": {
      "type": "string"
    },
    "diagnosticChainReference": {
      "type": "string"
    },
    "events": {
      "type": "array",
      "items": {
        "$ref": "AuditEvent.schema.json"
      },
      "minItems": 1
    }
  },
  "required": [
    "auditChainID",
    "diagnosticChainReference",
    "events"
  ],
  "additionalProperties": false
}
```
