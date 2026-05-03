# Contract: Diagnosticchain

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DiagnosticChain.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DiagnosticChain",
  "description": "Ordered diagnostic chain with root/parent integrity.",
  "type": "object",
  "properties": {
    "chainID": {
      "type": "string"
    },
    "rootDiagnosticID": {
      "type": "string"
    },
    "diagnostics": {
      "type": "array",
      "items": {
        "$ref": "DiagnosticEnvelope.schema.json"
      },
      "minItems": 1
    }
  },
  "required": [
    "chainID",
    "rootDiagnosticID",
    "diagnostics"
  ],
  "additionalProperties": false
}
```
