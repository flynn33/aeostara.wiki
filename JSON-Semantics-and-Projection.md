# JSON Semantics and Projection

[Home](Home) | [Runtime Logic and Workflows](Runtime-Logic-and-Workflows) | [Contract and Schema Atlas](Contract-and-Schema-Atlas)

Aeostara is a JSON configuration self-healing engine. JSON surface differences are evidence, not semantic truth. Semantic projection decides what a document means.

## JSON Rule Stack

```mermaid
flowchart TB
  Pointer["JSON Pointer addressing"] --> Resolution["Present / missing / null resolution"]
  Resolution --> Canonical["Canonical serialization + hash"]
  Canonical --> Difference["SurfaceDifference evidence"]
  Difference --> Projection["Semantic projection"]
  Projection --> AshState["9-coordinate ASH state"]
  AshState --> Diagnosis["State validity diagnostic"]
```

## Addressing Rules

| Concern | Required behavior | Evidence page |
|---|---|---|
| Object key with dot | Treat dot as an ordinary key, not a separator | [Json Pointer Operations](Branch-main-Algo-json-pointer-operations) |
| Missing vs null | Missing path and JSON `null` are distinct states | [Json Pointer](Branch-main-Contract-JsonPointer) |
| Arrays | Address deterministically by JSON Pointer array token | [Json Semantics Fixtures](Branch-main-Acceptance-acceptance-targets) |
| Canonical hash | Stable serialization and SHA-256 hash | [Json Canonicalization](Branch-main-Algo-json-canonicalization) |
| Mutation preconditions | Test current value/hash before mutation | [Mutation Precondition Check](Branch-main-Algo-mutation-precondition-check) |

## Projection Coordinates

```mermaid
flowchart LR
  JSON["Observed + desired JSON"] --> b0["b0 enabled intent"]
  JSON --> b1["b1 policy permitted"]
  JSON --> b2["b2 backup ready"]
  JSON --> b3["b3 verification ready"]
  JSON --> b4["b4 fallback available"]
  JSON --> b5["b5 containment boundary"]
  JSON --> b6["b6 rollback available"]
  JSON --> b7["b7 audit continuity"]
  JSON --> b8["b8 safe halt terminal"]
  b0 --> State["AshState coordinates[9]"]
  b1 --> State
  b2 --> State
  b3 --> State
  b4 --> State
  b5 --> State
  b6 --> State
  b7 --> State
  b8 --> State
```

## Ambiguity Handling

```mermaid
stateDiagram-v2
  [*] --> MAPPED: one rule emits one bit
  [*] --> BLOCKED: required source missing
  [*] --> AMBIGUOUS: conflicting bits
  [*] --> FAILED: type violation
  AMBIGUOUS --> Diagnostic: emit MappingAmbiguity
  BLOCKED --> Diagnostic: emit blocked mapping diagnostic
  FAILED --> Diagnostic: emit failed mapping diagnostic
  Diagnostic --> NoMutation: do not coerce state
```

## Contract Links

| Contract | Role |
|---|---|
| [JsonPointer](Branch-main-Contract-JsonPointer) | Address model and missing/null flags |
| [JsonDocumentReference](Branch-main-Contract-JsonDocumentReference) | Observed, desired, canonicalized, and backup documents |
| [JsonMutationOperation](Branch-main-Contract-JsonMutationOperation) | Guarded mutation operation |
| [JsonCanonicalizationRule](Branch-main-Contract-JsonCanonicalizationRule) | Deterministic serialization rules |
| [SurfaceDifference](Branch-main-Contract-SurfaceDifference) | Evidence-only difference record |
| [SemanticProjectionSpec](Branch-main-Contract-SemanticProjectionSpec) | Declares coordinate projection rules |
| [MappingResult](Branch-main-Contract-MappingResult) | Mapped, ambiguous, blocked, or failed output |
| [MappingAmbiguity](Branch-main-Contract-MappingAmbiguity) | Evidence for blocked ambiguous mapping |
