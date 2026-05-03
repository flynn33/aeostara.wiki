# Contract: Jsonmutationoperation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/JsonMutationOperation.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "JsonMutationOperation",
  "description": "Guarded JSON mutation operation.",
  "type": "object",
  "properties": {
    "operationID": {
      "type": "string"
    },
    "op": {
      "type": "string",
      "enum": [
        "test",
        "add",
        "replace",
        "remove"
      ]
    },
    "path": {
      "$ref": "JsonPointer.schema.json"
    },
    "value": {},
    "preconditionHash": {
      "type": "string"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "operationID",
    "op",
    "path",
    "preconditionHash",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
