# Algorithm: Realm Identity Binding

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/realm_identity_binding.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Realm Identity Binding

```text
FUNCTION encode_realm_identity(state) -> RealmIdentity
  IF state is not valid:
    RETURN diagnostic rejection
  encoding = "realm:" + bits_to_binary_string(state.coordinates)
  RETURN RealmIdentity(encoding)
END FUNCTION
```
