# Algorithm: Rollback Lifecycle

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/rollback_lifecycle.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Rollback Lifecycle

```text
FUNCTION handle_verification_failure(context, verification_result) -> RollbackResult
  IF verification_result.status != FAILED: RETURN NOT_REQUIRED
  IF context.backupResult.status != SUCCEEDED: escalate to fallback/containment/safe halt
  restore backup by source hash
  IF restore fails: escalate monotonically and emit diagnostics
  RETURN RollbackResult
END FUNCTION
```
