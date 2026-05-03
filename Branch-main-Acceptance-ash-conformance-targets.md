# Acceptance: Ash Conformance Targets

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/acceptance/ash_conformance_targets.md` |
| Commit | `194c181637a9` |
| Synced (UTC) | 2026-05-03T12:20:35Z |

---

## Source Content

# ASH Conformance Targets

## Objective

Define minimum downstream conformance targets required for Aeostara to be considered ASH-aligned.

## Target Set

1. ASH authority posture is explicit in repository architecture docs.
2. Diagnosis-first semantic flow is documented and authoritative.
3. State classification uses ASH-aligned classes.
4. Recoverability mapping is deterministic.
5. Recovery planning is recoverability-driven and actuator projections derive from ASH-aligned recovery plans.
6. Fallback decisions are registry-driven.
7. Containment and safe-halt behaviors are explicit and terminal semantics are maintained.
8. Diagnostic artifacts are schema/taxonomy compatible.
9. Observation, intent, encoding, evidence, actuator, repair, policy, and fixture artifacts are current ASH-built downstream specifications.
10. CI gates reject missing conformance artifacts and semantic-authority regressions.

## Minimum Evidence

Conformance evidence requires:

- Contract presence and schema validity
- Algorithm presence and semantic flow coherence
- Acceptance scenario coverage
- Traceability to ASH authority sources
- CI validation pass
