# Algorithm: Verification

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/verification.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Verification

Verification compares expected semantic state against actual semantic state and emits a `VerificationResult`. Failure triggers rollback, fallback, containment, or safe halt according to the recovery lifecycle.
