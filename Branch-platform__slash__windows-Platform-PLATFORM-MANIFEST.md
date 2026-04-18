# Windows Platform Manifest

[Back to Branch Overview](Branch-platform__slash__windows-Overview)

| Field | Value |
|---|---|
| Branch | `platform/windows` |
| Source | `platform/windows/PLATFORM_MANIFEST.json` |
| Commit | `0b5072181eb0` |
| Synced (UTC) | 2026-04-18T05:03:32Z |

---

## JSON Payload

```json
{
  "platform": "windows",
  "displayName": "Aeostara for Windows",
  "status": "release-candidate",
  "version": "0.1.0",
  "toolchain": {
    "compiler": "MSVC (Visual Studio 2022)",
    "buildSystem": "CMake 3.28+",
    "packageManager": "vcpkg",
    "standard": "C++20"
  },
  "implementation": {
    "language": "C++20",
    "testFramework": "CppUnitTest (Microsoft)",
    "dependencies": ["nlohmann/json"],
    "compilerFlags": "/W4 /WX"
  },
  "shell": {
    "type": "CLI",
    "commands": ["validate", "diff", "heal"]
  },
  "forsettiBridge": "interface-ready"
}
```
