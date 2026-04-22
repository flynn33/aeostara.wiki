# Contract: Modulemanifest

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/ModuleManifest.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-22T05:13:39Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ModuleManifest",
  "description": "Aeostara module metadata (NOT Forsetti's module manifest)",
  "type": "object",
  "properties": {
    "moduleID": {
      "type": "string",
      "description": "Unique module identifier"
    },
    "displayName": {
      "type": "string",
      "description": "Human-readable module name"
    },
    "version": {
      "type": "string",
      "description": "Module version string"
    },
    "description": {
      "type": "string",
      "description": "What this module does"
    },
    "supportedConfigTypes": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Config file types this module can handle (e.g., 'json')"
    }
  },
  "required": ["moduleID", "displayName", "version", "supportedConfigTypes"],
  "additionalProperties": false
}
```
