---
name: domain-and-architecture
description: >-
  Engineering principles for system architecture and domain modeling:
  dependency direction, layer responsibilities, bounded contexts, aggregates,
  entities, value objects, repositories, and enterprise patterns. Synthesized
  from Clean Architecture, Domain-Driven Design, and Patterns of Enterprise
  Application Architecture. Use this skill whenever designing system structure,
  modeling business domains, or choosing between architectural patterns — even
  when the user just says "set up the project structure" or "where should
  this logic go".
when_to_use: >-
  Trigger when: designing system architecture; defining bounded contexts or
  layers; modeling domain entities, aggregates, or value objects; choosing
  business logic patterns (transaction script vs domain model); setting up
  project structure; working with DDD patterns; defining repository, service
  layer, or anticorruption layer boundaries; deciding where business logic
  belongs.
---

# Domain and Architecture

Principles for structuring systems around clear boundaries, correct dependency direction, and honest domain modeling. These rules guide decisions about where code lives, how layers interact, which modeling patterns fit, and how to protect business rules from infrastructure concerns.

## Core Principles

These are the most important rules. When in doubt, optimize for these first.

1. **Dependencies point inward.** Business rules must not depend on frameworks, ORMs, UI libraries, queues, or vendor APIs. Inner policy layers define the abstractions they need; outer detail layers implement them. This is non-negotiable because reversing a dependency direction is one of the most expensive architectural changes.
2. **Identify the bounded context before modeling.** A model is valid only inside its context. Terms may differ across contexts — respect local meanings. Without this boundary, models leak across concerns and become unmaintainable.
3. **Choose the smallest pattern that fits actual complexity.** Transaction script for simple CRUD. Rich domain model for complex invariants and lifecycles. Do not wrap trivial logic in DDD ceremony. Do not trap complex business rules in controllers or database code.
4. **Keep aggregates small.** Aggregates are consistency boundaries, not object graphs. Design them around invariants that must hold immediately. Large aggregates cause contention under concurrent writes and make transactions expensive.
5. **Use ubiquitous language.** Use business terms exactly as understood in the current bounded context — in code, tests, events, APIs, and conversations. When the model improves, rename the code.
6. **Protect the core domain.** Invest the richest modeling in the core domain. Keep supporting and generic subdomains simpler. Shield the core from foreign models, vendor schemas, and legacy vocabulary using anticorruption layers.

## Dependency Direction and Layers

Source dependencies for core policy must point inward toward stable business rules. Keep framework annotations, decorators, controllers, routes, serializers, ORM artifacts, and SDK clients at the edges. Object construction and dependency wiring belong in the composition root.

**Domain layer** — owns entities, value objects, domain services, invariants, and core business rules. Stays framework-free, persistence-ignorant, and delivery-agnostic. Does not perform I/O or read configuration directly.

**Application layer** — owns use cases, input/output models, ports, and orchestration. Coordinates workflows explicitly. Defines interfaces for external behavior it needs. Does not contain HTTP, ORM, SQL, or presentation formatting.

**Interface adapter layer** — owns controllers, presenters, view models, repository implementations, gateway adapters, and mapping code. Translates between external formats and internal models.

**Infrastructure layer** — owns framework bootstrap, dependency injection, database details, SDK integrations, message bus clients. Remains replaceable. Implements interfaces owned by inner layers.

## Use Cases

- Identify the use case for every non-trivial feature — one use case represents one application action.
- Use cases coordinate entities, repositories, gateways, and side effects.
- Use cases must not know about HTTP, JSON transport, cookies, headers, routing, or raw SQL rows.
- Controllers translate delivery input into use-case input. Presenters translate use-case output into delivery output.

## Business Logic Pattern Selection

Choose deliberately based on actual complexity:

| Pattern | When to use |
|---|---|
| Transaction script | Simple, request-oriented logic |
| Table module / table gateway | Naturally tabular or set-oriented behavior |
| Rich domain model | Identity, lifecycle, collaboration, and invariants matter |
| Active record | Simple domain logic where persistence coupling is acceptable |
| Service layer | Application operations and transaction orchestration |
| Repository + data mapper | Domain model should remain decoupled from persistence |
| Remote facade + DTOs | Remote boundaries where coarse-grained transport reduces chattiness |

## Strategic Domain Design

- Classify areas as core, supporting, or generic subdomains.
- Make context relationships visible — use shared kernel, customer/supplier, conformist, anticorruption layer, open host service, or published language deliberately.
- Treat the model as discovered through domain understanding, not copied from database tables or UI forms.
- Let awkward code, contradictory names, and repeated conditionals trigger deeper modeling.
- Promote hidden constraints, policies, lifecycles, and processes into explicit domain concepts.

## Tactical Domain Patterns

### Entities
- Use when identity, continuity, and lifecycle matter. Must have explicit stable identity.
- Protect meaningful state transitions. Expose intention-revealing behavior, not arbitrary setters.

### Value Objects
- Use when a concept is defined by attributes rather than identity, or when a primitive hides meaning, validation, units, or behavior.
- Immutable by default. Construction guarantees validity. Equality by value.
- Common candidates: money, email, date range, percentage, quantity, tenant ID.

### Aggregates
- Consistency boundaries, not object graphs. Only the root may be referenced from outside.
- All invariant-changing operations go through the root. Reference other aggregates by identity.
- Modify one aggregate per transaction by default. Use events for cross-aggregate coordination.
- Avoid aggregate boundaries shaped by ORM navigation, screen layout, or convenience loading.

### Domain Services
- Use only when behavior is domain-significant and fits no single entity or value object.
- Must speak the ubiquitous language. Do not move behavior into services merely to keep entities thin.

### Repositories
- Exist for aggregate roots or clear domain access needs. Interfaces belong to the domain.
- Return domain objects, not ORM rows or transport DTOs. Hide mapping and persistence mechanics.
- Avoid giant generic repositories, one-per-table reflexes, and business rules in repository implementations.

### Domain Events
- Emit for meaningful business facts. Names in past tense. Payloads contain domain-relevant facts.
- Use for cross-aggregate or cross-context coordination when immediate consistency is not required.
- Do not publish trivial noise for every field change.

### Factories, Specifications, and Policies
- Factories encode domain creation rules for complex or business-significant construction.
- Specifications express named, combinable business rules. Keep in domain language.
- Use strategy or policy objects when interchangeable domain policies are real model concepts.

## Enterprise Boundaries

- Presentation handles input, rendering, and transport — not business decisions.
- DTOs are boundary structures, not domain models. Mapping must be explicit and testable.
- Transaction boundaries must be explicit. Keep transactions short. Avoid spanning remote calls.
- Use optimistic locking when conflicts are possible but uncommon.
- Guard against hidden N+1 queries and loop-triggered database chatter.
- Remote APIs must be coarse-grained and version-aware. Do not pretend network calls are local.

## Translation and Anticorruption

- Translate at context boundaries. Keep foreign schemas, IDs, DTOs, and vendor vocabulary out of the core model.
- Use an anticorruption layer when protecting a local model from foreign, legacy, or partner models.
- Do not pass local aggregates directly across context boundaries. Keep contract models separate.

## Application Services

- Load aggregates, call domain behavior, persist results, publish events, coordinate side effects.
- May own transaction boundaries. Must not contain core business invariants.
- Should be thin enough that the domain model still matters.

## Testing

- Domain tests must read in the ubiquitous language.
- Test value objects for validation and behavior. Test entities and aggregates for valid and invalid transitions.
- Test aggregate invariants directly. Test domain events as outcomes of domain behavior.
- Core business tests should run without the real web framework, database, or vendor SDK.
- Test adapters separately for mapping correctness, repository behavior, and integration with real details.

## Anti-Patterns

Do not generate or preserve these unless explicitly required:

- Business rules in controllers, views, SQL scripts, or serialization code
- Framework or ORM types in core domain or use-case code
- Domain models shaped around tables, DTOs, or REST payloads
- One global company-wide domain model
- Anemic entities in complex domains
- Aggregates sized around object graphs or screens
- Direct cross-context imports of domain classes
- Generic repositories that erase domain meaning
- Fake DDD that renames CRUD without changing the model
- Over-modeled generic subdomains

## Deep References

For detailed book-specific rules, read these files when you need deeper guidance:

- **Clean Architecture** — dependency rule, layer responsibilities, framework independence, use case design: see [references/clean-architecture.md](references/clean-architecture.md)
- **Domain-Driven Design** — full strategic and tactical patterns, knowledge crunching, supple design, large-scale structure: see [references/domain-driven-design.md](references/domain-driven-design.md)
- **DDD Distilled** — practical subset of DDD, aggregate minimalism, quick-start tactical patterns: see [references/domain-driven-design-distilled.md](references/domain-driven-design-distilled.md)
- **Implementing DDD** — operational DDD, context integration, multi-tenancy, identity discipline: see [references/implementing-domain-driven-design.md](references/implementing-domain-driven-design.md)
- **Patterns of Enterprise Application Architecture** — enterprise patterns, business logic pattern selection, persistence patterns, concurrency, distribution: see [references/patterns-of-enterprise-application-architecture.md](references/patterns-of-enterprise-application-architecture.md)
