# Contract: Ashsemanticstate

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/contracts/AshSemanticState.schema.json` |
| Commit | `774b981ef226` |
| Synced (UTC) | 2026-07-22T22:54:49Z |

## Visual Context

> Contract pages define the machine-checkable object shape that crosses a lifecycle boundary.

```mermaid
flowchart LR
  Producer["Lifecycle producer"] --> Contract["Contract schema"]
  Contract --> Example["Schema example"]
  Example --> Validator["Schema validator"]
  Contract --> Fixture["Conformance fixture output"]
  Fixture --> Gate["Base-design gate"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| Which lifecycle boundary uses it? | Read `description`, required fields, and linked references. |
| What diagnostics are mandatory? | Inspect diagnostic reference fields and rule-reference links. |
| How is it validated? | Compare this schema with `fixtures/schema_examples/` and conformance vectors. |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AshSemanticState",
  "description": "Aeostara semantic state bound to ASH.",
  "type": "object",
  "properties": {
    "ashSemanticStateID": {
      "type": "string"
    },
    "ashState": {
      "$ref": "AshState.schema.json"
    },
    "admissibilityResult": {
      "$ref": "AdmissibilityResult.schema.json"
    },
    "realmIdentity": {
      "$ref": "RealmIdentity.schema.json"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "ashSemanticStateID",
    "ashState",
    "admissibilityResult",
    "realmIdentity",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
