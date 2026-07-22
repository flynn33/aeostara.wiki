# add-apache-2.0-license Branch Wiki

> Feature/custom branch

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
| Branch | `add-apache-2.0-license` |
| Commit | `e0103606fd36` |
| Synced (UTC) | 2026-07-22T22:57:15Z |
| Profile | Feature/custom branch |

## Authority Map

```mermaid
flowchart LR
  ASH["ASH Upstream Authority"] --> MAIN["Aeostara base design"]
  MAIN --> BRANCH["add-apache-2.0-license"]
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

- [README](Branch-add-apache-2.0-license-Core-README)
- [Changelog](Branch-add-apache-2.0-license-Core-CHANGELOG)
- [License](Branch-add-apache-2.0-license-Core-LICENSE)
- [Remediation Status](Branch-add-apache-2.0-license-Core-REMEDIATION-STATUS)

## Architecture

- [Ash Authority And Aeostara Conformance](Branch-add-apache-2.0-license-Arch-ash-authority-and-aeostara-conformance)
- [Base To Platform Versioning](Branch-add-apache-2.0-license-Arch-base-to-platform-versioning)
- [Branch Alignment Contract](Branch-add-apache-2.0-license-Arch-branch-alignment-contract)
- [Branch Native Realization Clarification](Branch-add-apache-2.0-license-Arch-branch-native-realization-clarification)
- [Branching Strategy](Branch-add-apache-2.0-license-Arch-branching-strategy)
- [Compliance Rules](Branch-add-apache-2.0-license-Arch-compliance-rules)
- [Downstream Platform Repository Contract](Branch-add-apache-2.0-license-Arch-downstream-platform-repository-contract)
- [Future Repo Split Plan](Branch-add-apache-2.0-license-Arch-future-repo-split-plan)
- [Native Target Architecture](Branch-add-apache-2.0-license-Arch-native-target-architecture)
- [Platform Implementation Boundary](Branch-add-apache-2.0-license-Arch-platform-implementation-boundary)
- [Product Boundaries](Branch-add-apache-2.0-license-Arch-product-boundaries)
- [Repo Role And Scope](Branch-add-apache-2.0-license-Arch-repo-role-and-scope)
- [Repository Role Contract](Branch-add-apache-2.0-license-Arch-repository-role-contract)
- [Roadmap Separation](Branch-add-apache-2.0-license-Arch-roadmap-separation)
- [Wiki Automation](Branch-add-apache-2.0-license-Arch-wiki-automation)

## Specifications

- [Algorithm: Planned Agnostic Core File Index](Branch-add-apache-2.0-license-Algo-PLANNED-AGNOSTIC-CORE-FILE-INDEX)
- [Algorithm: Ash Diagnostic Evaluation](Branch-add-apache-2.0-license-Algo-ash-diagnostic-evaluation)
- [Algorithm: Audit](Branch-add-apache-2.0-license-Algo-audit)
- [Algorithm: Audit Chain Lifecycle](Branch-add-apache-2.0-license-Algo-audit-chain-lifecycle)
- [Algorithm: Axiom Evaluation Binding](Branch-add-apache-2.0-license-Algo-axiom-evaluation-binding)
- [Algorithm: Backup](Branch-add-apache-2.0-license-Algo-backup)
- [Algorithm: Backup Lifecycle](Branch-add-apache-2.0-license-Algo-backup-lifecycle)
- [Algorithm: Codeword Transformation Binding](Branch-add-apache-2.0-license-Algo-codeword-transformation-binding)
- [Algorithm: Containment Mode](Branch-add-apache-2.0-license-Algo-containment-mode)
- [Algorithm: Diagnostic Chain Integrity](Branch-add-apache-2.0-license-Algo-diagnostic-chain-integrity)
- [Algorithm: Drift Analysis](Branch-add-apache-2.0-license-Algo-drift-analysis)
- [Algorithm: Execution And Verification](Branch-add-apache-2.0-license-Algo-execution-and-verification)
- [Algorithm: Execution Step Lifecycle](Branch-add-apache-2.0-license-Algo-execution-step-lifecycle)
- [Algorithm: Fallback Selection](Branch-add-apache-2.0-license-Algo-fallback-selection)
- [Algorithm: Generation Materialization Boundary](Branch-add-apache-2.0-license-Algo-generation-materialization-boundary)
- [Algorithm: Healing Flow](Branch-add-apache-2.0-license-Algo-healing-flow)
- [Algorithm: Json Canonicalization](Branch-add-apache-2.0-license-Algo-json-canonicalization)
- [Algorithm: Json Path](Branch-add-apache-2.0-license-Algo-json-path)
- [Algorithm: Json Pointer Operations](Branch-add-apache-2.0-license-Algo-json-pointer-operations)
- [Algorithm: Mapping Confidence Evaluation](Branch-add-apache-2.0-license-Algo-mapping-confidence-evaluation)
- [Algorithm: Mapping Failure Handling](Branch-add-apache-2.0-license-Algo-mapping-failure-handling)
- [Algorithm: Mutation Precondition Check](Branch-add-apache-2.0-license-Algo-mutation-precondition-check)
- [Algorithm: Policy Evaluation](Branch-add-apache-2.0-license-Algo-policy-evaluation)
- [Algorithm: Policy Gate Lifecycle](Branch-add-apache-2.0-license-Algo-policy-gate-lifecycle)
- [Algorithm: Realm Identity Binding](Branch-add-apache-2.0-license-Algo-realm-identity-binding)
- [Algorithm: Recovery Blocked Path Escalation](Branch-add-apache-2.0-license-Algo-recovery-blocked-path-escalation)
- [Algorithm: Recovery Category Selection](Branch-add-apache-2.0-license-Algo-recovery-category-selection)
- [Algorithm: Recovery Plan Deterministic Identity](Branch-add-apache-2.0-license-Algo-recovery-plan-deterministic-identity)
- [Algorithm: Recovery Plan Generation](Branch-add-apache-2.0-license-Algo-recovery-plan-generation)
- [Algorithm: Recovery Step Generation](Branch-add-apache-2.0-license-Algo-recovery-step-generation)
- [Algorithm: Repair Planning](Branch-add-apache-2.0-license-Algo-repair-planning)
- [Algorithm: Rollback](Branch-add-apache-2.0-license-Algo-rollback)
- [Algorithm: Rollback Lifecycle](Branch-add-apache-2.0-license-Algo-rollback-lifecycle)
- [Algorithm: Rule Id Validation](Branch-add-apache-2.0-license-Algo-rule-id-validation)
- [Algorithm: Safe Halt Semantics](Branch-add-apache-2.0-license-Algo-safe-halt-semantics)
- [Algorithm: Semantic Projection](Branch-add-apache-2.0-license-Algo-semantic-projection)
- [Algorithm: State Admissibility Binding](Branch-add-apache-2.0-license-Algo-state-admissibility-binding)
- [Algorithm: State Classification](Branch-add-apache-2.0-license-Algo-state-classification)
- [Algorithm: State Normalization](Branch-add-apache-2.0-license-Algo-state-normalization)
- [Algorithm: State To Ash Mapping](Branch-add-apache-2.0-license-Algo-state-to-ash-mapping)
- [Algorithm: Surface Difference Generation](Branch-add-apache-2.0-license-Algo-surface-difference-generation)
- [Algorithm: Topology Generation Binding](Branch-add-apache-2.0-license-Algo-topology-generation-binding)
- [Algorithm: Transition Registry Binding](Branch-add-apache-2.0-license-Algo-transition-registry-binding)
- [Algorithm: Verification](Branch-add-apache-2.0-license-Algo-verification)
- [Algorithm: Verification Plan Generation](Branch-add-apache-2.0-license-Algo-verification-plan-generation)
- [Interface: Iashbindingprovider](Branch-add-apache-2.0-license-Interface-IAshBindingProvider)
- [Interface: Iauditsink](Branch-add-apache-2.0-license-Interface-IAuditSink)
- [Interface: Ibackupprovider](Branch-add-apache-2.0-license-Interface-IBackupProvider)
- [Interface: Iconfigadapter](Branch-add-apache-2.0-license-Interface-IConfigAdapter)
- [Interface: Iexecutionadapter](Branch-add-apache-2.0-license-Interface-IExecutionAdapter)
- [Interface: Ifilesystem](Branch-add-apache-2.0-license-Interface-IFileSystem)
- [Interface: Ihealingengine](Branch-add-apache-2.0-license-Interface-IHealingEngine)
- [Interface: Iplatformmutationadapter](Branch-add-apache-2.0-license-Interface-IPlatformMutationAdapter)
- [Interface: Iplatformobservationadapter](Branch-add-apache-2.0-license-Interface-IPlatformObservationAdapter)
- [Interface: Ipolicygate](Branch-add-apache-2.0-license-Interface-IPolicyGate)
- [Interface: Isemanticprojector](Branch-add-apache-2.0-license-Interface-ISemanticProjector)
- [Interface: Iverificationadapter](Branch-add-apache-2.0-license-Interface-IVerificationAdapter)
- [Contract: Admissibilityresult](Branch-add-apache-2.0-license-Contract-AdmissibilityResult)
- [Contract: Artifactemissionplan](Branch-add-apache-2.0-license-Contract-ArtifactEmissionPlan)
- [Contract: Ashsemanticstate](Branch-add-apache-2.0-license-Contract-AshSemanticState)
- [Contract: Ashstate](Branch-add-apache-2.0-license-Contract-AshState)
- [Contract: Auditchain](Branch-add-apache-2.0-license-Contract-AuditChain)
- [Contract: Auditevent](Branch-add-apache-2.0-license-Contract-AuditEvent)
- [Contract: Axiomdiagnostic](Branch-add-apache-2.0-license-Contract-AxiomDiagnostic)
- [Contract: Backuprecord](Branch-add-apache-2.0-license-Contract-BackupRecord)
- [Contract: Backupresult](Branch-add-apache-2.0-license-Contract-BackupResult)
- [Contract: Canonicalcodewordset](Branch-add-apache-2.0-license-Contract-CanonicalCodewordSet)
- [Contract: Codewordtransformation](Branch-add-apache-2.0-license-Contract-CodewordTransformation)
- [Contract: Containmentdecision](Branch-add-apache-2.0-license-Contract-ContainmentDecision)
- [Contract: Desiredstate](Branch-add-apache-2.0-license-Contract-DesiredState)
- [Contract: Desiredsystemintent](Branch-add-apache-2.0-license-Contract-DesiredSystemIntent)
- [Contract: Diagnosticchain](Branch-add-apache-2.0-license-Contract-DiagnosticChain)
- [Contract: Diagnosticenvelope](Branch-add-apache-2.0-license-Contract-DiagnosticEnvelope)
- [Contract: Diagnosticreference](Branch-add-apache-2.0-license-Contract-DiagnosticReference)
- [Contract: Driftevent](Branch-add-apache-2.0-license-Contract-DriftEvent)
- [Contract: Dryrunresult](Branch-add-apache-2.0-license-Contract-DryRunResult)
- [Contract: Encodedstate](Branch-add-apache-2.0-license-Contract-EncodedState)
- [Contract: Escalationdecision](Branch-add-apache-2.0-license-Contract-EscalationDecision)
- [Contract: Executioncontext](Branch-add-apache-2.0-license-Contract-ExecutionContext)
- [Contract: Executionstepresult](Branch-add-apache-2.0-license-Contract-ExecutionStepResult)
- [Contract: Fallbackdecision](Branch-add-apache-2.0-license-Contract-FallbackDecision)
- [Contract: Generationplan](Branch-add-apache-2.0-license-Contract-GenerationPlan)
- [Contract: Healresult](Branch-add-apache-2.0-license-Contract-HealResult)
- [Contract: Invariant](Branch-add-apache-2.0-license-Contract-Invariant)
- [Contract: Jsoncanonicalizationrule](Branch-add-apache-2.0-license-Contract-JsonCanonicalizationRule)
- [Contract: Jsondocumentreference](Branch-add-apache-2.0-license-Contract-JsonDocumentReference)
- [Contract: Jsonmutationoperation](Branch-add-apache-2.0-license-Contract-JsonMutationOperation)
- [Contract: Jsonpointer](Branch-add-apache-2.0-license-Contract-JsonPointer)
- [Contract: Mappingambiguity](Branch-add-apache-2.0-license-Contract-MappingAmbiguity)
- [Contract: Mappingresult](Branch-add-apache-2.0-license-Contract-MappingResult)
- [Contract: Modulemanifest](Branch-add-apache-2.0-license-Contract-ModuleManifest)
- [Contract: Observedstate](Branch-add-apache-2.0-license-Contract-ObservedState)
- [Contract: Observedsystemstate](Branch-add-apache-2.0-license-Contract-ObservedSystemState)
- [Contract: Policybundle](Branch-add-apache-2.0-license-Contract-PolicyBundle)
- [Contract: Policydecision](Branch-add-apache-2.0-license-Contract-PolicyDecision)
- [Contract: Realmidentity](Branch-add-apache-2.0-license-Contract-RealmIdentity)
- [Contract: Recoverycategory](Branch-add-apache-2.0-license-Contract-RecoveryCategory)
- [Contract: Recoveryoutcome](Branch-add-apache-2.0-license-Contract-RecoveryOutcome)
- [Contract: Recoveryplan](Branch-add-apache-2.0-license-Contract-RecoveryPlan)
- [Contract: Recoverystep](Branch-add-apache-2.0-license-Contract-RecoveryStep)
- [Contract: Repairaction](Branch-add-apache-2.0-license-Contract-RepairAction)
- [Contract: Repairplan](Branch-add-apache-2.0-license-Contract-RepairPlan)
- [Contract: Rollbackplan](Branch-add-apache-2.0-license-Contract-RollbackPlan)
- [Contract: Rollbackresult](Branch-add-apache-2.0-license-Contract-RollbackResult)
- [Contract: Rulereference](Branch-add-apache-2.0-license-Contract-RuleReference)
- [Contract: Safehaltdecision](Branch-add-apache-2.0-license-Contract-SafeHaltDecision)
- [Contract: Semanticdimensionbinding](Branch-add-apache-2.0-license-Contract-SemanticDimensionBinding)
- [Contract: Semanticprojectionspec](Branch-add-apache-2.0-license-Contract-SemanticProjectionSpec)
- [Contract: Statevaliditydiagnostic](Branch-add-apache-2.0-license-Contract-StateValidityDiagnostic)
- [Contract: Surfacedifference](Branch-add-apache-2.0-license-Contract-SurfaceDifference)
- [Contract: Systemstateclass](Branch-add-apache-2.0-license-Contract-SystemStateClass)
- [Contract: Topologyplan](Branch-add-apache-2.0-license-Contract-TopologyPlan)
- [Contract: Transitiondefinition](Branch-add-apache-2.0-license-Contract-TransitionDefinition)
- [Contract: Transitionresult](Branch-add-apache-2.0-license-Contract-TransitionResult)
- [Contract: Verificationplan](Branch-add-apache-2.0-license-Contract-VerificationPlan)
- [Contract: Verificationresult](Branch-add-apache-2.0-license-Contract-VerificationResult)
- [Acceptance: Acceptance Execution Model](Branch-add-apache-2.0-license-Acceptance-acceptance-execution-model)
- [Acceptance: Acceptance Targets](Branch-add-apache-2.0-license-Acceptance-acceptance-targets)
- [Acceptance: Ash Authority Traceability Matrix](Branch-add-apache-2.0-license-Acceptance-ash-authority-traceability-matrix)
- [Acceptance: Ash Conformance Targets](Branch-add-apache-2.0-license-Acceptance-ash-conformance-targets)
- [Acceptance: Ash Invariant Acceptance Matrix](Branch-add-apache-2.0-license-Acceptance-ash-invariant-acceptance-matrix)
- [Acceptance: Ash Source Traceability](Branch-add-apache-2.0-license-Acceptance-ash-source-traceability)
- [Acceptance: Base Design Completion Gates](Branch-add-apache-2.0-license-Acceptance-base-design-completion-gates)
- [Acceptance: Branch Alignment Targets](Branch-add-apache-2.0-license-Acceptance-branch-alignment-targets)
- [Acceptance: Compliance Checklist](Branch-add-apache-2.0-license-Acceptance-compliance-checklist)
- [Acceptance: Diagnostic Chain Conformance](Branch-add-apache-2.0-license-Acceptance-diagnostic-chain-conformance)
- [Acceptance: Platform Repo Handoff Acceptance](Branch-add-apache-2.0-license-Acceptance-platform-repo-handoff-acceptance)
- [Acceptance: Remediation Acceptance Targets](Branch-add-apache-2.0-license-Acceptance-remediation-acceptance-targets)
- [Acceptance: Traceability Matrix](Branch-add-apache-2.0-license-Acceptance-traceability-matrix)
- [Specs Index](Branch-add-apache-2.0-license-Specs-Index)

## API

- [API Reference](Branch-add-apache-2.0-license-API-Reference)

## Status

- [Phase 5 Closeout](Branch-add-apache-2.0-license-Status-PHASE-5-CLOSEOUT)
- [Platform Status Matrix](Branch-add-apache-2.0-license-Status-PLATFORM-STATUS-MATRIX)

## Repository Top-Level Folders

- `branch_profiles`
- `ci`
- `conformance`
- `fixtures`
- `implementation_handoff`
- `specs`
- `templates`
