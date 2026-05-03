# Interface: Ihealingengine

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/interfaces/IHealingEngine.pseudo.md` |
| Commit | `fb67d362b38d` |
| Synced (UTC) | 2026-05-03T11:56:06Z |

---

## Source Content

# IHealingEngine Interface

Top-level downstream orchestration interface. Semantic authority is ASH; this interface exposes execution orchestration mechanics.

## Methods

### evaluate(observationSource, intentSource) -> EvaluationResult

Runs observe/normalize/map/diagnose/classify/recoverability selection without applying mutation.

**Returns:**
- `diagnostic` (StateValidityDiagnostic)
- `systemStateClass` (SystemStateClass)
- `recoveryCategory` (RecoveryCategory)
- `proposedRecoveryPlan` (RecoveryPlan)

### heal(observationSource, intentSource, policySource, auditSink) -> HealResult

Executes the full diagnosis-first flow with policy, backup, verification, rollback/fallback/containment/safe-halt handling.

**Returns:**
- `success` (boolean)
- `terminal` (boolean)
- `executedPlan` (RecoveryPlan)
- `verification` (VerificationResult)
- `fallbackDecision` (FallbackDecision, optional)
- `containmentDecision` (ContainmentDecision, optional)
- `safeHaltDecision` (SafeHaltDecision, optional)
- `auditEvents` (list of AuditEvent)
- `message` (string)

### dryRunRecovery(observationSource, intentSource, policySource) -> DryRunResult

Evaluates and plans recovery without mutating targets.
