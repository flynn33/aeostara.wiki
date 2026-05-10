# main Branch Wiki

> Platform-agnostic Aeostara base-design authority

## Base-Design Navigation

```mermaid
flowchart TB
  ASH["ASH Pattern System<br/>fixed upstream authority"] --> Base["Aeostara<br/>platform-agnostic base design"]
  Base --> Contracts["Contract schemas"]
  Base --> Algorithms["Deterministic algorithms"]
  Base --> Fixtures["Expected-output fixtures"]
  Base --> Handoff["Platform repo handoff"]
  Contracts --> CI["Base conformance CI"]
  Algorithms --> CI
  Fixtures --> CI
  Handoff --> Platforms["Windows / Mac / iOS repos"]
```

## Healing Lifecycle

```mermaid
flowchart LR
  Observe["Observe JSON config"] --> Normalize["Normalize"]
  Normalize --> Project["Project semantic dimensions"]
  Project --> Bind["Bind to ASH state"]
  Bind --> Diagnose["Diagnose"]
  Diagnose --> Classify["Classify"]
  Classify --> Recover["Recoverability"]
  Recover --> Plan["Recovery plan"]
  Plan --> Policy["Policy gate"]
  Policy --> Backup["Backup"]
  Backup --> Execute["Execute"]
  Execute --> Verify["Verify"]
  Verify --> Outcome["Rollback / fallback / containment / safe halt"]
  Outcome --> Audit["Diagnostic + audit chain"]
```

## Conformance Gate Logic

```mermaid
flowchart LR
  Schemas["Schemas + examples"] --> Runner["conformance_runner.py"]
  Fixtures["Fixture vectors"] --> Runner
  Trace["ASH traceability"] --> Runner
  Json["JSON semantics"] --> Runner
  Diag["Diagnostic chain"] --> Runner
  Recovery["Recovery consistency"] --> Runner
  Handoff["Downstream handoff"] --> Runner
  Runner --> Judgment["CONFORMANT / CAVEATS / NON-CONFORMANT"]
```

## Snapshot

| Property | Value |
|---|---|
| Branch | `main` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-10T05:33:41Z |
| Profile | Platform-agnostic Aeostara base-design authority |

## Authority Map

```mermaid
flowchart LR
  ASH["ASH Upstream Authority"] --> MAIN["Aeostara base design"]
  MAIN --> BRANCH["main"]
```

## Coverage

| Area | Count |
|---|---:|
| Core Docs | 4 |
| Architecture Docs | 15 |
| Algorithms | 45 |
| Interfaces | 12 |
| Contracts | 59 |
| Acceptance Docs | 13 |

## Core

- [README](Branch-main-Core-README)
- [Changelog](Branch-main-Core-CHANGELOG)
- [License](Branch-main-Core-LICENSE)
- [Remediation Status](Branch-main-Core-REMEDIATION-STATUS)

## Architecture

- [Ash Authority And Aeostara Conformance](Branch-main-Arch-ash-authority-and-aeostara-conformance)
- [Base To Platform Versioning](Branch-main-Arch-base-to-platform-versioning)
- [Branch Alignment Contract](Branch-main-Arch-branch-alignment-contract)
- [Branch Native Realization Clarification](Branch-main-Arch-branch-native-realization-clarification)
- [Branching Strategy](Branch-main-Arch-branching-strategy)
- [Compliance Rules](Branch-main-Arch-compliance-rules)
- [Downstream Platform Repository Contract](Branch-main-Arch-downstream-platform-repository-contract)
- [Future Repo Split Plan](Branch-main-Arch-future-repo-split-plan)
- [Native Target Architecture](Branch-main-Arch-native-target-architecture)
- [Platform Implementation Boundary](Branch-main-Arch-platform-implementation-boundary)
- [Product Boundaries](Branch-main-Arch-product-boundaries)
- [Repo Role And Scope](Branch-main-Arch-repo-role-and-scope)
- [Repository Role Contract](Branch-main-Arch-repository-role-contract)
- [Roadmap Separation](Branch-main-Arch-roadmap-separation)
- [Wiki Automation](Branch-main-Arch-wiki-automation)

## Specifications

- [Algorithm: Planned Agnostic Core File Index](Branch-main-Algo-PLANNED-AGNOSTIC-CORE-FILE-INDEX)
- [Algorithm: Ash Diagnostic Evaluation](Branch-main-Algo-ash-diagnostic-evaluation)
- [Algorithm: Audit](Branch-main-Algo-audit)
- [Algorithm: Audit Chain Lifecycle](Branch-main-Algo-audit-chain-lifecycle)
- [Algorithm: Axiom Evaluation Binding](Branch-main-Algo-axiom-evaluation-binding)
- [Algorithm: Backup](Branch-main-Algo-backup)
- [Algorithm: Backup Lifecycle](Branch-main-Algo-backup-lifecycle)
- [Algorithm: Codeword Transformation Binding](Branch-main-Algo-codeword-transformation-binding)
- [Algorithm: Containment Mode](Branch-main-Algo-containment-mode)
- [Algorithm: Diagnostic Chain Integrity](Branch-main-Algo-diagnostic-chain-integrity)
- [Algorithm: Drift Analysis](Branch-main-Algo-drift-analysis)
- [Algorithm: Execution And Verification](Branch-main-Algo-execution-and-verification)
- [Algorithm: Execution Step Lifecycle](Branch-main-Algo-execution-step-lifecycle)
- [Algorithm: Fallback Selection](Branch-main-Algo-fallback-selection)
- [Algorithm: Generation Materialization Boundary](Branch-main-Algo-generation-materialization-boundary)
- [Algorithm: Healing Flow](Branch-main-Algo-healing-flow)
- [Algorithm: Json Canonicalization](Branch-main-Algo-json-canonicalization)
- [Algorithm: Json Path](Branch-main-Algo-json-path)
- [Algorithm: Json Pointer Operations](Branch-main-Algo-json-pointer-operations)
- [Algorithm: Mapping Confidence Evaluation](Branch-main-Algo-mapping-confidence-evaluation)
- [Algorithm: Mapping Failure Handling](Branch-main-Algo-mapping-failure-handling)
- [Algorithm: Mutation Precondition Check](Branch-main-Algo-mutation-precondition-check)
- [Algorithm: Policy Evaluation](Branch-main-Algo-policy-evaluation)
- [Algorithm: Policy Gate Lifecycle](Branch-main-Algo-policy-gate-lifecycle)
- [Algorithm: Realm Identity Binding](Branch-main-Algo-realm-identity-binding)
- [Algorithm: Recovery Blocked Path Escalation](Branch-main-Algo-recovery-blocked-path-escalation)
- [Algorithm: Recovery Category Selection](Branch-main-Algo-recovery-category-selection)
- [Algorithm: Recovery Plan Deterministic Identity](Branch-main-Algo-recovery-plan-deterministic-identity)
- [Algorithm: Recovery Plan Generation](Branch-main-Algo-recovery-plan-generation)
- [Algorithm: Recovery Step Generation](Branch-main-Algo-recovery-step-generation)
- [Algorithm: Repair Planning](Branch-main-Algo-repair-planning)
- [Algorithm: Rollback](Branch-main-Algo-rollback)
- [Algorithm: Rollback Lifecycle](Branch-main-Algo-rollback-lifecycle)
- [Algorithm: Rule Id Validation](Branch-main-Algo-rule-id-validation)
- [Algorithm: Safe Halt Semantics](Branch-main-Algo-safe-halt-semantics)
- [Algorithm: Semantic Projection](Branch-main-Algo-semantic-projection)
- [Algorithm: State Admissibility Binding](Branch-main-Algo-state-admissibility-binding)
- [Algorithm: State Classification](Branch-main-Algo-state-classification)
- [Algorithm: State Normalization](Branch-main-Algo-state-normalization)
- [Algorithm: State To Ash Mapping](Branch-main-Algo-state-to-ash-mapping)
- [Algorithm: Surface Difference Generation](Branch-main-Algo-surface-difference-generation)
- [Algorithm: Topology Generation Binding](Branch-main-Algo-topology-generation-binding)
- [Algorithm: Transition Registry Binding](Branch-main-Algo-transition-registry-binding)
- [Algorithm: Verification](Branch-main-Algo-verification)
- [Algorithm: Verification Plan Generation](Branch-main-Algo-verification-plan-generation)
- [Interface: Iashbindingprovider](Branch-main-Interface-IAshBindingProvider)
- [Interface: Iauditsink](Branch-main-Interface-IAuditSink)
- [Interface: Ibackupprovider](Branch-main-Interface-IBackupProvider)
- [Interface: Iconfigadapter](Branch-main-Interface-IConfigAdapter)
- [Interface: Iexecutionadapter](Branch-main-Interface-IExecutionAdapter)
- [Interface: Ifilesystem](Branch-main-Interface-IFileSystem)
- [Interface: Ihealingengine](Branch-main-Interface-IHealingEngine)
- [Interface: Iplatformmutationadapter](Branch-main-Interface-IPlatformMutationAdapter)
- [Interface: Iplatformobservationadapter](Branch-main-Interface-IPlatformObservationAdapter)
- [Interface: Ipolicygate](Branch-main-Interface-IPolicyGate)
- [Interface: Isemanticprojector](Branch-main-Interface-ISemanticProjector)
- [Interface: Iverificationadapter](Branch-main-Interface-IVerificationAdapter)
- [Contract: Admissibilityresult](Branch-main-Contract-AdmissibilityResult)
- [Contract: Artifactemissionplan](Branch-main-Contract-ArtifactEmissionPlan)
- [Contract: Ashsemanticstate](Branch-main-Contract-AshSemanticState)
- [Contract: Ashstate](Branch-main-Contract-AshState)
- [Contract: Auditchain](Branch-main-Contract-AuditChain)
- [Contract: Auditevent](Branch-main-Contract-AuditEvent)
- [Contract: Axiomdiagnostic](Branch-main-Contract-AxiomDiagnostic)
- [Contract: Backuprecord](Branch-main-Contract-BackupRecord)
- [Contract: Backupresult](Branch-main-Contract-BackupResult)
- [Contract: Canonicalcodewordset](Branch-main-Contract-CanonicalCodewordSet)
- [Contract: Codewordtransformation](Branch-main-Contract-CodewordTransformation)
- [Contract: Containmentdecision](Branch-main-Contract-ContainmentDecision)
- [Contract: Desiredstate](Branch-main-Contract-DesiredState)
- [Contract: Desiredsystemintent](Branch-main-Contract-DesiredSystemIntent)
- [Contract: Diagnosticchain](Branch-main-Contract-DiagnosticChain)
- [Contract: Diagnosticenvelope](Branch-main-Contract-DiagnosticEnvelope)
- [Contract: Diagnosticreference](Branch-main-Contract-DiagnosticReference)
- [Contract: Driftevent](Branch-main-Contract-DriftEvent)
- [Contract: Dryrunresult](Branch-main-Contract-DryRunResult)
- [Contract: Encodedstate](Branch-main-Contract-EncodedState)
- [Contract: Escalationdecision](Branch-main-Contract-EscalationDecision)
- [Contract: Executioncontext](Branch-main-Contract-ExecutionContext)
- [Contract: Executionstepresult](Branch-main-Contract-ExecutionStepResult)
- [Contract: Fallbackdecision](Branch-main-Contract-FallbackDecision)
- [Contract: Generationplan](Branch-main-Contract-GenerationPlan)
- [Contract: Healresult](Branch-main-Contract-HealResult)
- [Contract: Invariant](Branch-main-Contract-Invariant)
- [Contract: Jsoncanonicalizationrule](Branch-main-Contract-JsonCanonicalizationRule)
- [Contract: Jsondocumentreference](Branch-main-Contract-JsonDocumentReference)
- [Contract: Jsonmutationoperation](Branch-main-Contract-JsonMutationOperation)
- [Contract: Jsonpointer](Branch-main-Contract-JsonPointer)
- [Contract: Mappingambiguity](Branch-main-Contract-MappingAmbiguity)
- [Contract: Mappingresult](Branch-main-Contract-MappingResult)
- [Contract: Modulemanifest](Branch-main-Contract-ModuleManifest)
- [Contract: Observedstate](Branch-main-Contract-ObservedState)
- [Contract: Observedsystemstate](Branch-main-Contract-ObservedSystemState)
- [Contract: Policybundle](Branch-main-Contract-PolicyBundle)
- [Contract: Policydecision](Branch-main-Contract-PolicyDecision)
- [Contract: Realmidentity](Branch-main-Contract-RealmIdentity)
- [Contract: Recoverycategory](Branch-main-Contract-RecoveryCategory)
- [Contract: Recoveryoutcome](Branch-main-Contract-RecoveryOutcome)
- [Contract: Recoveryplan](Branch-main-Contract-RecoveryPlan)
- [Contract: Recoverystep](Branch-main-Contract-RecoveryStep)
- [Contract: Repairaction](Branch-main-Contract-RepairAction)
- [Contract: Repairplan](Branch-main-Contract-RepairPlan)
- [Contract: Rollbackplan](Branch-main-Contract-RollbackPlan)
- [Contract: Rollbackresult](Branch-main-Contract-RollbackResult)
- [Contract: Rulereference](Branch-main-Contract-RuleReference)
- [Contract: Safehaltdecision](Branch-main-Contract-SafeHaltDecision)
- [Contract: Semanticdimensionbinding](Branch-main-Contract-SemanticDimensionBinding)
- [Contract: Semanticprojectionspec](Branch-main-Contract-SemanticProjectionSpec)
- [Contract: Statevaliditydiagnostic](Branch-main-Contract-StateValidityDiagnostic)
- [Contract: Surfacedifference](Branch-main-Contract-SurfaceDifference)
- [Contract: Systemstateclass](Branch-main-Contract-SystemStateClass)
- [Contract: Topologyplan](Branch-main-Contract-TopologyPlan)
- [Contract: Transitiondefinition](Branch-main-Contract-TransitionDefinition)
- [Contract: Transitionresult](Branch-main-Contract-TransitionResult)
- [Contract: Verificationplan](Branch-main-Contract-VerificationPlan)
- [Contract: Verificationresult](Branch-main-Contract-VerificationResult)
- [Acceptance: Acceptance Execution Model](Branch-main-Acceptance-acceptance-execution-model)
- [Acceptance: Acceptance Targets](Branch-main-Acceptance-acceptance-targets)
- [Acceptance: Ash Authority Traceability Matrix](Branch-main-Acceptance-ash-authority-traceability-matrix)
- [Acceptance: Ash Conformance Targets](Branch-main-Acceptance-ash-conformance-targets)
- [Acceptance: Ash Invariant Acceptance Matrix](Branch-main-Acceptance-ash-invariant-acceptance-matrix)
- [Acceptance: Ash Source Traceability](Branch-main-Acceptance-ash-source-traceability)
- [Acceptance: Base Design Completion Gates](Branch-main-Acceptance-base-design-completion-gates)
- [Acceptance: Branch Alignment Targets](Branch-main-Acceptance-branch-alignment-targets)
- [Acceptance: Compliance Checklist](Branch-main-Acceptance-compliance-checklist)
- [Acceptance: Diagnostic Chain Conformance](Branch-main-Acceptance-diagnostic-chain-conformance)
- [Acceptance: Platform Repo Handoff Acceptance](Branch-main-Acceptance-platform-repo-handoff-acceptance)
- [Acceptance: Remediation Acceptance Targets](Branch-main-Acceptance-remediation-acceptance-targets)
- [Acceptance: Traceability Matrix](Branch-main-Acceptance-traceability-matrix)
- [Specs Index](Branch-main-Specs-Index)

## API

- [API Reference](Branch-main-API-Reference)

## Status

- [Phase 5 Closeout](Branch-main-Status-PHASE-5-CLOSEOUT)
- [Platform Status Matrix](Branch-main-Status-PLATFORM-STATUS-MATRIX)

## Repository Top-Level Folders

- `branch_profiles`
- `ci`
- `conformance`
- `fixtures`
- `implementation_handoff`
- `specs`
- `templates`
