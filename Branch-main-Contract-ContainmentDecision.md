# Contract: Containmentdecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/ContainmentDecision.schema.json` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-18T05:46:56Z |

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
  "title": "ContainmentDecision",
  "description": "Containment boundary and restricted operations.",
  "type": "object",
  "properties": {
    "containmentDecisionID": {
      "type": "string"
    },
    "boundary": {
      "type": "object",
      "additionalProperties": true
    },
    "allowedOperations": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 0
    },
    "restrictedOperations": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 1
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "containmentDecisionID",
    "boundary",
    "allowedOperations",
    "restrictedOperations",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
