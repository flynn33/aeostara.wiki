# Algorithm: Surface Difference Generation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/surface_difference_generation.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Surface Difference Generation

Surface differences are evidence only. They do not classify state, choose recovery, or override semantic projection.

```text
FUNCTION generate_surface_differences(observed, desired) -> List[SurfaceDifference]
  differences = []
  WALK desired and observed by JSON Pointer tokens
  FOR each present/missing/replaced/type-changed node:
    append SurfaceDifference with diagnosticReference
  RETURN differences
END FUNCTION
```

A surface difference may trigger semantic projection, but semantic projection determines meaning.
