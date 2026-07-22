# Acceptance: Traceability Matrix

[Back to Branch Overview](Branch-update-readme-apache-license-Overview)

| Field | Value |
|---|---|
| Branch | `update-readme-apache-license` |
| Source | `specs/acceptance/traceability_matrix.md` |
| Commit | `372923184041` |
| Synced (UTC) | 2026-07-22T23:24:23Z |

## Visual Context

> Acceptance pages define the evidence needed before Aeostara or a downstream repo may claim conformance.

```mermaid
flowchart LR
  Artifact["Spec artifact"] --> Fixture["Expected-output fixture"]
  Fixture --> Validator["CI checker"]
  Validator --> Report["Audit report"]
  Report --> Judgment["Acceptance judgment"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| What evidence is required? | Read the gate table or scenario list. |
| What must fail when broken? | Check negative fixture and diagnostic-chain requirements. |
| What judgment is allowed? | Use only the documented final judgment values. |

---

## Source Content

# Traceability Matrix

| Lifecycle area | Contract | Algorithm | Fixture evidence |
|---|---|---|---|
| Observation | ObservedSystemState | healing_flow | end_to_end_healing_vectors |
| Desired intent | DesiredSystemIntent | healing_flow | end_to_end_healing_vectors |
| JSON semantics | JsonPointer, JsonMutationOperation | json_pointer_operations, mutation_precondition_check | json_semantics_vectors |
| Semantic projection | SemanticProjectionSpec, MappingResult | semantic_projection | semantic_projection_vectors |
| ASH state | AshState, AshSemanticState | state_to_ash_mapping | ash_codeword_vectors |
| Diagnostics | StateValidityDiagnostic, DiagnosticEnvelope, DiagnosticChain | diagnostic_chain_integrity | diagnostic_chain_vectors |
| Classification | SystemStateClass | state_classification | state_admissibility_vectors |
| Recovery | RecoveryCategory, RecoveryPlan, RecoveryStep | recovery_plan_generation | recovery_escalation_vectors |
| Fallback | FallbackDecision | fallback_selection | recovery_escalation_vectors |
| Containment | ContainmentDecision | containment_mode | safe_halt_terminal_vectors |
| Safe halt | SafeHaltDecision | safe_halt_semantics | safe_halt_terminal_vectors |
| Policy | PolicyBundle, PolicyDecision | policy_gate_lifecycle | policy_block_vectors |
| Backup/rollback | BackupRecord, BackupResult, RollbackResult | backup_lifecycle, rollback_lifecycle | backup_rollback_vectors |
| Verification | VerificationPlan, VerificationResult | verification_plan_generation | backup_rollback_vectors |
| Audit | AuditEvent, AuditChain | audit_chain_lifecycle | diagnostic_chain_vectors |
