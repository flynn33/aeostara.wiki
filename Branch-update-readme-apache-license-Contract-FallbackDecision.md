# Contract: Fallbackdecision

[Back to Branch Overview](Branch-update-readme-apache-license-Overview)

| Field | Value |
|---|---|
| Branch | `update-readme-apache-license` |
| Source | `specs/contracts/FallbackDecision.schema.json` |
| Commit | `372923184041` |
| Synced (UTC) | 2026-07-22T23:24:23Z |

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
  "title": "FallbackDecision",
  "description": "Fallback decision traceable to registry and diagnostics.",
  "type": "object",
  "properties": {
    "fallbackDecisionID": {
      "type": "string"
    },
    "registryReference": {
      "type": "string"
    },
    "selectedCandidateID": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "SELECTED",
        "UNAVAILABLE",
        "BLOCKED"
      ]
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "fallbackDecisionID",
    "registryReference",
    "selectedCandidateID",
    "status",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
