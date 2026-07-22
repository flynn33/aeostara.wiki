# update-readme-apache-license Branch Wiki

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
| Branch | `update-readme-apache-license` |
| Commit | `372923184041` |
| Synced (UTC) | 2026-07-22T23:24:23Z |
| Profile | Feature/custom branch |

## Authority Map

```mermaid
flowchart LR
  ASH["ASH Upstream Authority"] --> MAIN["Aeostara base design"]
  MAIN --> BRANCH["update-readme-apache-license"]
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

- [README](Branch-update-readme-apache-license-Core-README)
- [Changelog](Branch-update-readme-apache-license-Core-CHANGELOG)
- [License](Branch-update-readme-apache-license-Core-LICENSE)
- [Remediation Status](Branch-update-readme-apache-license-Core-REMEDIATION-STATUS)

## Architecture

- [Ash Authority And Aeostara Conformance](Branch-update-readme-apache-license-Arch-ash-authority-and-aeostara-conformance)
- [Base To Platform Versioning](Branch-update-readme-apache-license-Arch-base-to-platform-versioning)
- [Branch Alignment Contract](Branch-update-readme-apache-license-Arch-branch-alignment-contract)
- [Branch Native Realization Clarification](Branch-update-readme-apache-license-Arch-branch-native-realization-clarification)
- [Branching Strategy](Branch-update-readme-apache-license-Arch-branching-strategy)
- [Compliance Rules](Branch-update-readme-apache-license-Arch-compliance-rules)
- [Downstream Platform Repository Contract](Branch-update-readme-apache-license-Arch-downstream-platform-repository-contract)
- [Future Repo Split Plan](Branch-update-readme-apache-license-Arch-future-repo-split-plan)
- [Native Target Architecture](Branch-update-readme-apache-license-Arch-native-target-architecture)
- [Platform Implementation Boundary](Branch-update-readme-apache-license-Arch-platform-implementation-boundary)
- [Product Boundaries](Branch-update-readme-apache-license-Arch-product-boundaries)
- [Repo Role And Scope](Branch-update-readme-apache-license-Arch-repo-role-and-scope)
- [Repository Role Contract](Branch-update-readme-apache-license-Arch-repository-role-contract)
- [Roadmap Separation](Branch-update-readme-apache-license-Arch-roadmap-separation)
- [Wiki Automation](Branch-update-readme-apache-license-Arch-wiki-automation)

## Specifications

- [Algorithm: Planned Agnostic Core File Index](Branch-update-readme-apache-license-Algo-PLANNED-AGNOSTIC-CORE-FILE-INDEX)
- [Algorithm: Ash Diagnostic Evaluation](Branch-update-readme-apache-license-Algo-ash-diagnostic-evaluation)
- [Algorithm: Audit](Branch-update-readme-apache-license-Algo-audit)
- [Algorithm: Audit Chain Lifecycle](Branch-update-readme-apache-license-Algo-audit-chain-lifecycle)
- [Algorithm: Axiom Evaluation Binding](Branch-update-readme-apache-license-Algo-axiom-evaluation-binding)
- [Algorithm: Backup](Branch-update-readme-apache-license-Algo-backup)
- [Algorithm: Backup Lifecycle](Branch-update-readme-apache-license-Algo-backup-lifecycle)
- [Algorithm: Codeword Transformation Binding](Branch-update-readme-apache-license-Algo-codeword-transformation-binding)
- [Algorithm: Containment Mode](Branch-update-readme-apache-license-Algo-containment-mode)
- [Algorithm: Diagnostic Chain Integrity](Branch-update-readme-apache-license-Algo-diagnostic-chain-integrity)
- [Algorithm: Drift Analysis](Branch-update-readme-apache-license-Algo-drift-analysis)
- [Algorithm: Execution And Verification](Branch-update-readme-apache-license-Algo-execution-and-verification)
- [Algorithm: Execution Step Lifecycle](Branch-update-readme-apache-license-Algo-execution-step-lifecycle)
- [Algorithm: Fallback Selection](Branch-update-readme-apache-license-Algo-fallback-selection)
- [Algorithm: Generation Materialization Boundary](Branch-update-readme-apache-license-Algo-generation-materialization-boundary)
- [Algorithm: Healing Flow](Branch-update-readme-apache-license-Algo-healing-flow)
- [Algorithm: Json Canonicalization](Branch-update-readme-apache-license-Algo-json-canonicalization)
- [Algorithm: Json Path](Branch-update-readme-apache-license-Algo-json-path)
- [Algorithm: Json Pointer Operations](Branch-update-readme-apache-license-Algo-json-pointer-operations)
- [Algorithm: Mapping Confidence Evaluation](Branch-update-readme-apache-license-Algo-mapping-confidence-evaluation)
- [Algorithm: Mapping Failure Handling](Branch-update-readme-apache-license-Algo-mapping-failure-handling)
- [Algorithm: Mutation Precondition Check](Branch-update-readme-apache-license-Algo-mutation-precondition-check)
- [Algorithm: Policy Evaluation](Branch-update-readme-apache-license-Algo-policy-evaluation)
- [Algorithm: Policy Gate Lifecycle](Branch-update-readme-apache-license-Algo-policy-gate-lifecycle)
- [Algorithm: Realm Identity Binding](Branch-update-readme-apache-license-Algo-realm-identity-binding)
- [Algorithm: Recovery Blocked Path Escalation](Branch-update-readme-apache-license-Algo-recovery-blocked-path-escalation)
- [Algorithm: Recovery Category Selection](Branch-update-readme-apache-license-Algo-recovery-category-selection)
- [Algorithm: Recovery Plan Deterministic Identity](Branch-update-readme-apache-license-Algo-recovery-plan-deterministic-identity)
- [Algorithm: Recovery Plan Generation](Branch-update-readme-apache-license-Algo-recovery-plan-generation)
- [Algorithm: Recovery Step Generation](Branch-update-readme-apache-license-Algo-recovery-step-generation)
- [Algorithm: Repair Planning](Branch-update-readme-apache-license-Algo-repair-planning)
- [Algorithm: Rollback](Branch-update-readme-apache-license-Algo-rollback)
- [Algorithm: Rollback Lifecycle](Branch-update-readme-apache-license-Algo-rollback-lifecycle)
- [Algorithm: Rule Id Validation](Branch-update-readme-apache-license-Algo-rule-id-validation)
- [Algorithm: Safe Halt Semantics](Branch-update-readme-apache-license-Algo-safe-halt-semantics)
- [Algorithm: Semantic Projection](Branch-update-readme-apache-license-Algo-semantic-projection)
- [Algorithm: State Admissibility Binding](Branch-update-readme-apache-license-Algo-state-admissibility-binding)
- [Algorithm: State Classification](Branch-update-readme-apache-license-Algo-state-classification)
- [Algorithm: State Normalization](Branch-update-readme-apache-license-Algo-state-normalization)
- [Algorithm: State To Ash Mapping](Branch-update-readme-apache-license-Algo-state-to-ash-mapping)
- [Algorithm: Surface Difference Generation](Branch-update-readme-apache-license-Algo-surface-difference-generation)
- [Algorithm: Topology Generation Binding](Branch-update-readme-apache-license-Algo-topology-generation-binding)
- [Algorithm: Transition Registry Binding](Branch-update-readme-apache-license-Algo-transition-registry-binding)
- [Algorithm: Verification](Branch-update-readme-apache-license-Algo-verification)
- [Algorithm: Verification Plan Generation](Branch-update-readme-apache-license-Algo-verification-plan-generation)
- [Interface: Iashbindingprovider](Branch-update-readme-apache-license-Interface-IAshBindingProvider)
- [Interface: Iauditsink](Branch-update-readme-apache-license-Interface-IAuditSink)
- [Interface: Ibackupprovider](Branch-update-readme-apache-license-Interface-IBackupProvider)
- [Interface: Iconfigadapter](Branch-update-readme-apache-license-Interface-IConfigAdapter)
- [Interface: Iexecutionadapter](Branch-update-readme-apache-license-Interface-IExecutionAdapter)
- [Interface: Ifilesystem](Branch-update-readme-apache-license-Interface-IFileSystem)
- [Interface: Ihealingengine](Branch-update-readme-apache-license-Interface-IHealingEngine)
- [Interface: Iplatformmutationadapter](Branch-update-readme-apache-license-Interface-IPlatformMutationAdapter)
- [Interface: Iplatformobservationadapter](Branch-update-readme-apache-license-Interface-IPlatformObservationAdapter)
- [Interface: Ipolicygate](Branch-update-readme-apache-license-Interface-IPolicyGate)
- [Interface: Isemanticprojector](Branch-update-readme-apache-license-Interface-ISemanticProjector)
- [Interface: Iverificationadapter](Branch-update-readme-apache-license-Interface-IVerificationAdapter)
- [Contract: Admissibilityresult](Branch-update-readme-apache-license-Contract-AdmissibilityResult)
- [Contract: Artifactemissionplan](Branch-update-readme-apache-license-Contract-ArtifactEmissionPlan)
- [Contract: Ashsemanticstate](Branch-update-readme-apache-license-Contract-AshSemanticState)
- [Contract: Ashstate](Branch-update-readme-apache-license-Contract-AshState)
- [Contract: Auditchain](Branch-update-readme-apache-license-Contract-AuditChain)
- [Contract: Auditevent](Branch-update-readme-apache-license-Contract-AuditEvent)
- [Contract: Axiomdiagnostic](Branch-update-readme-apache-license-Contract-AxiomDiagnostic)
- [Contract: Backuprecord](Branch-update-readme-apache-license-Contract-BackupRecord)
- [Contract: Backupresult](Branch-update-readme-apache-license-Contract-BackupResult)
- [Contract: Canonicalcodewordset](Branch-update-readme-apache-license-Contract-CanonicalCodewordSet)
- [Contract: Codewordtransformation](Branch-update-readme-apache-license-Contract-CodewordTransformation)
- [Contract: Containmentdecision](Branch-update-readme-apache-license-Contract-ContainmentDecision)
- [Contract: Desiredstate](Branch-update-readme-apache-license-Contract-DesiredState)
- [Contract: Desiredsystemintent](Branch-update-readme-apache-license-Contract-DesiredSystemIntent)
- [Contract: Diagnosticchain](Branch-update-readme-apache-license-Contract-DiagnosticChain)
- [Contract: Diagnosticenvelope](Branch-update-readme-apache-license-Contract-DiagnosticEnvelope)
- [Contract: Diagnosticreference](Branch-update-readme-apache-license-Contract-DiagnosticReference)
- [Contract: Driftevent](Branch-update-readme-apache-license-Contract-DriftEvent)
- [Contract: Dryrunresult](Branch-update-readme-apache-license-Contract-DryRunResult)
- [Contract: Encodedstate](Branch-update-readme-apache-license-Contract-EncodedState)
- [Contract: Escalationdecision](Branch-update-readme-apache-license-Contract-EscalationDecision)
- [Contract: Executioncontext](Branch-update-readme-apache-license-Contract-ExecutionContext)
- [Contract: Executionstepresult](Branch-update-readme-apache-license-Contract-ExecutionStepResult)
- [Contract: Fallbackdecision](Branch-update-readme-apache-license-Contract-FallbackDecision)
- [Contract: Generationplan](Branch-update-readme-apache-license-Contract-GenerationPlan)
- [Contract: Healresult](Branch-update-readme-apache-license-Contract-HealResult)
- [Contract: Invariant](Branch-update-readme-apache-license-Contract-Invariant)
- [Contract: Jsoncanonicalizationrule](Branch-update-readme-apache-license-Contract-JsonCanonicalizationRule)
- [Contract: Jsondocumentreference](Branch-update-readme-apache-license-Contract-JsonDocumentReference)
- [Contract: Jsonmutationoperation](Branch-update-readme-apache-license-Contract-JsonMutationOperation)
- [Contract: Jsonpointer](Branch-update-readme-apache-license-Contract-JsonPointer)
- [Contract: Mappingambiguity](Branch-update-readme-apache-license-Contract-MappingAmbiguity)
- [Contract: Mappingresult](Branch-update-readme-apache-license-Contract-MappingResult)
- [Contract: Modulemanifest](Branch-update-readme-apache-license-Contract-ModuleManifest)
- [Contract: Observedstate](Branch-update-readme-apache-license-Contract-ObservedState)
- [Contract: Observedsystemstate](Branch-update-readme-apache-license-Contract-ObservedSystemState)
- [Contract: Policybundle](Branch-update-readme-apache-license-Contract-PolicyBundle)
- [Contract: Policydecision](Branch-update-readme-apache-license-Contract-PolicyDecision)
- [Contract: Realmidentity](Branch-update-readme-apache-license-Contract-RealmIdentity)
- [Contract: Recoverycategory](Branch-update-readme-apache-license-Contract-RecoveryCategory)
- [Contract: Recoveryoutcome](Branch-update-readme-apache-license-Contract-RecoveryOutcome)
- [Contract: Recoveryplan](Branch-update-readme-apache-license-Contract-RecoveryPlan)
- [Contract: Recoverystep](Branch-update-readme-apache-license-Contract-RecoveryStep)
- [Contract: Repairaction](Branch-update-readme-apache-license-Contract-RepairAction)
- [Contract: Repairplan](Branch-update-readme-apache-license-Contract-RepairPlan)
- [Contract: Rollbackplan](Branch-update-readme-apache-license-Contract-RollbackPlan)
- [Contract: Rollbackresult](Branch-update-readme-apache-license-Contract-RollbackResult)
- [Contract: Rulereference](Branch-update-readme-apache-license-Contract-RuleReference)
- [Contract: Safehaltdecision](Branch-update-readme-apache-license-Contract-SafeHaltDecision)
- [Contract: Semanticdimensionbinding](Branch-update-readme-apache-license-Contract-SemanticDimensionBinding)
- [Contract: Semanticprojectionspec](Branch-update-readme-apache-license-Contract-SemanticProjectionSpec)
- [Contract: Statevaliditydiagnostic](Branch-update-readme-apache-license-Contract-StateValidityDiagnostic)
- [Contract: Surfacedifference](Branch-update-readme-apache-license-Contract-SurfaceDifference)
- [Contract: Systemstateclass](Branch-update-readme-apache-license-Contract-SystemStateClass)
- [Contract: Topologyplan](Branch-update-readme-apache-license-Contract-TopologyPlan)
- [Contract: Transitiondefinition](Branch-update-readme-apache-license-Contract-TransitionDefinition)
- [Contract: Transitionresult](Branch-update-readme-apache-license-Contract-TransitionResult)
- [Contract: Verificationplan](Branch-update-readme-apache-license-Contract-VerificationPlan)
- [Contract: Verificationresult](Branch-update-readme-apache-license-Contract-VerificationResult)
- [Acceptance: Acceptance Execution Model](Branch-update-readme-apache-license-Acceptance-acceptance-execution-model)
- [Acceptance: Acceptance Targets](Branch-update-readme-apache-license-Acceptance-acceptance-targets)
- [Acceptance: Ash Authority Traceability Matrix](Branch-update-readme-apache-license-Acceptance-ash-authority-traceability-matrix)
- [Acceptance: Ash Conformance Targets](Branch-update-readme-apache-license-Acceptance-ash-conformance-targets)
- [Acceptance: Ash Invariant Acceptance Matrix](Branch-update-readme-apache-license-Acceptance-ash-invariant-acceptance-matrix)
- [Acceptance: Ash Source Traceability](Branch-update-readme-apache-license-Acceptance-ash-source-traceability)
- [Acceptance: Base Design Completion Gates](Branch-update-readme-apache-license-Acceptance-base-design-completion-gates)
- [Acceptance: Branch Alignment Targets](Branch-update-readme-apache-license-Acceptance-branch-alignment-targets)
- [Acceptance: Compliance Checklist](Branch-update-readme-apache-license-Acceptance-compliance-checklist)
- [Acceptance: Diagnostic Chain Conformance](Branch-update-readme-apache-license-Acceptance-diagnostic-chain-conformance)
- [Acceptance: Platform Repo Handoff Acceptance](Branch-update-readme-apache-license-Acceptance-platform-repo-handoff-acceptance)
- [Acceptance: Remediation Acceptance Targets](Branch-update-readme-apache-license-Acceptance-remediation-acceptance-targets)
- [Acceptance: Traceability Matrix](Branch-update-readme-apache-license-Acceptance-traceability-matrix)
- [Specs Index](Branch-update-readme-apache-license-Specs-Index)

## API

- [API Reference](Branch-update-readme-apache-license-API-Reference)

## Status

- [Phase 5 Closeout](Branch-update-readme-apache-license-Status-PHASE-5-CLOSEOUT)
- [Platform Status Matrix](Branch-update-readme-apache-license-Status-PLATFORM-STATUS-MATRIX)

## Repository Top-Level Folders

- `branch_profiles`
- `ci`
- `conformance`
- `fixtures`
- `implementation_handoff`
- `specs`
- `templates`
