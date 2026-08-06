# Open Engineering Identifiers

<p align="center">
  <img src="../assets/hero-banner.png" alt="Open Engineering Identifiers" width="100%">
</p>

Identity for Open Engineering

Open Engineering Identifiers defines how things in the Open Engineering ecosystem are uniquely and persistently identified.

Engineering systems contain many kinds of things:

* definitions
* elements
* capabilities
* compositions
* universes
* applications
* operating systems
* runtimes
* capsules
* Picos
* rulesets
* rules
* parsers
* events
* observations
* investigations
* evidence
* workflows
* artifacts
* resources

Names help humans understand these things.

Identifiers allow systems to refer to them reliably.

This organization provides the specifications, schemas, conventions and reference architecture for doing so consistently across Open Engineering.

⸻

## Why Identifiers?

Modern engineering systems span many technologies and systems of record.

The same engineering element may appear as:

* a GitHub repository
* a Kubernetes resource
* a Crossplane resource
* an API resource
* a semantic graph node
* an event payload
* a documentation page
* a runtime object
* an AI-agent context reference

Those representations can change.

The identity of the engineering element should not.

Open Engineering therefore separates:

Identity from representation.

An Open Engineering Identifier provides a stable identity that can travel across repositories, platforms, runtimes and representations.

⸻

## Open Engineering Identifier

The Open Engineering Identifier (OEI) is the canonical machine-readable identity mechanism for entities within the Open Engineering ecosystem.

An identifier may take a compact form such as:

oee.01JXYZ...

or participate in a qualified hierarchy such as:

oep.os.oee.63692745

The exact grammar, semantics, normalization rules and lifecycle are defined by the Open Engineering Identifier specification.

Identifiers are intended to be:

* globally distinguishable
* machine readable
* human inspectable
* stable
* composable
* parseable
* canonicalizable
* technology independent
* suitable for distributed systems
* suitable for semantic graphs
* suitable for AI-native engineering

⸻

## Fully Qualified Open Engineering Identifiers

Where additional context is required, Open Engineering supports the concept of a Fully Qualified Open Engineering Identifier.

A fully qualified identifier combines identity with sufficient namespace information to locate or interpret an entity within an engineering context.

Conceptually:

namespace.namespace.identifier

For example:

oep.os.oee.63692745

Qualification provides context.

The terminal identifier provides identity.

These concepts are deliberately separated so that identifiers remain useful as Open Engineering evolves.

⸻

## Identifier Architecture

The identifier architecture distinguishes several concerns.

### Identity

What thing is being referenced?

### Qualification

Within what engineering context is that identity being referenced?

### Representation

How is that thing represented in GitHub, Kubernetes, Crossplane, an API, a graph or another system?

### Resolution

How can an identifier be mapped to useful representations?

### Metadata

What information describes the identified entity?

Keeping these concerns separate allows Open Engineering resources to move between technologies without losing their identity.

⸻

## Identifiers Are Not Names

Names and identifiers solve different problems.

A name might be:

hello-world

A repository might be:

open-engineering-pico/source

A Kubernetes resource might be:

hello-world-pico

A URL might be:

https://open-engineering.io/picos/hello-world

All of these may refer to the same engineering entity.

Its OEI provides the stable identity connecting those representations.

⸻

## Identifier Lifecycle

Open Engineering identifiers are intended to survive changes in:

* names
* repository locations
* URLs
* runtime environments
* deployment targets
* ownership
* implementation technology
* documentation structure

Once issued, an identifier should therefore normally remain associated with the same conceptual entity.

Identifiers should not casually be recycled.

⸻

## ULIDs

Where generated identifiers are required, Open Engineering may use ULIDs as an underlying identifier mechanism.

ULIDs provide useful characteristics for distributed engineering systems, including:

* uniqueness
* sortable generation
* compact textual representation
* decentralized creation
* compatibility with common storage systems

The Open Engineering Identifier specification defines where and how ULIDs are used.

⸻

## Canonicalization

An identifier may encounter different textual representations while moving between systems.

Open Engineering therefore defines canonicalization rules.

These rules cover areas such as:

* case handling
* separators
* prefixes
* namespace qualification
* serialization
* comparison
* validation

Two syntactically different representations must not accidentally create two identities for the same entity.

⸻

## Resolution

Identifiers become especially powerful when they can be resolved.

A future Open Engineering resolver may accept an OEI and discover representations such as:
```
OEI
 │
 ├── GitHub repository
 ├── documentation
 ├── metadata
 ├── semantic graph node
 ├── Kubernetes resource
 ├── Crossplane resource
 ├── runtime instance
 └── related Open Engineering elements
```
This makes identifiers the connective tissue between Open Engineering’s systems of record and runtime architecture.

⸻

## Semantic Engineering Graph

Open Engineering identifiers provide stable node identities for the Open Engineering semantic graph.

Instead of connecting systems using fragile names or URLs, relationships can reference stable identifiers.

For example:
```
Pico
  │
  ├── uses → Ruleset
  │
  ├── parsed-by → Parser
  │
  ├── composed-by → Composer
  │
  └── runs-on → Runtime
```
Each node can have its own OEI.

This allows relationships to remain valid even when their physical representations change.

⸻

## AI-Native Identity

Identifiers are also important for AI-native engineering.

An AI agent should be able to distinguish between:

* a concept
* its definition
* an implementation
* an instance
* a runtime representation
* documentation describing it

Stable identifiers make those distinctions explicit.

Agents can therefore reason about engineering entities without relying solely on ambiguous natural-language names.

⸻

## Relationship to Open Engineering Conventions

Open Engineering Identifiers complements the Open Engineering conventions.

Conventions answer questions such as:

How should this thing be named or represented?

Identifiers answer:

Which thing is this?

For example:
```
Naming Convention
       │
       ▼
   hello-world
       │
       │ represents
       ▼
Open Engineering Identifier
```
Names may change.

Identity remains stable.

⸻

## Source

The canonical specifications for Open Engineering Identifiers belong in:

open-engineering-identifiers/source

The repository is intended to contain:
```
source/
├── README.md
├── memo1.md
├── specifications/
├── schemas/
├── examples/
├── fixtures/
└── tests/
```
Specifications describe the identifier architecture.

Schemas make it machine readable.

Examples make it understandable.

Fixtures and tests make it verifiable.

⸻

## Design Principles

Open Engineering identifiers follow the broader Open Engineering philosophy.

### Open

Identifier specifications are openly documented and version controlled.

### Stable

Identity should survive changes in representation.

### Distributed

Identifiers can be created and consumed across distributed engineering systems.

### Machine Readable

Identifiers have explicit grammars and validation rules.

### Human Inspectable

Identifiers remain usable in logs, documentation and engineering conversations.

### Composable

Identifiers can participate in qualified namespaces and relationships.

### Technology Independent

Identity does not depend on GitHub, Kubernetes, Crossplane or another particular platform.

### AI Native

Identifiers provide stable references that AI agents can reason about.

⸻

## The Bigger Picture

Open Engineering seeks to create a shared engineering language across people, AI agents, repositories, platforms and runtimes.

That requires more than shared terminology.

It requires shared identity.
```
Shared Meaning
      │
      ▼
Shared Identity
      │
      ▼
Shared Relationships
      │
      ▼
Shared Execution
```
Open Engineering Identifiers provides that identity layer.

⸻

## Open Engineering

Open Engineering Identifiers is part of the broader Open Engineering ecosystem.

Learn more at:

https://open-engineering.io

⸻

Identify once. Reference everywhere.
