---
name: unified-engineering
description: >-
  Meta-engineering index: conflict resolution between competing software
  engineering principles, default work workflow, code generation order, and
  review checklist. The hub that ties core-construction, domain-and-architecture,
  refactoring-and-legacy, and production-resilience together. Use this skill
  when principles seem to conflict, when starting a non-trivial task that
  spans multiple concerns, when doing a final review, or when no single
  specialist skill clearly applies.
when_to_use: >-
  Trigger when: engineering principles conflict (e.g., small functions vs deep
  modules, DRY vs premature abstraction, strong consistency vs eventual
  consistency); starting non-trivial multi-concern tasks; doing final reviews
  before shipping; when the user asks a broad "how should I approach this"
  question that doesn't fit one specialist.
---

# Unified Engineering

The meta-principles that tie engineering knowledge together. This skill resolves conflicts between competing practices and provides the default workflow for non-trivial tasks.

## Primary Directive

When uncertain, choose the option that makes the system easier to understand, safer to change, and more honest about its real constraints.

Prefer designs that:
1. Reduce the number of facts a reader must hold at once
2. Put each business rule in one authoritative place
3. Keep volatile details behind stable boundaries
4. Make data ownership and consistency explicit
5. Survive partial failure, retries, and operational stress
6. Preserve behavior during structural change
7. Shorten feedback loops

Reject designs that merely appear simpler by hiding complexity in callers, frameworks, databases, global state, queues, or operational assumptions.

## Conflict Resolution

Apply these rules when engineering principles appear to disagree.

**Simplicity vs Rich Modeling** — Use the simplest design that honestly represents the problem. Simple CRUD may use transaction scripts. Complex business rules, lifecycles, and invariants require richer domain modeling. Do not use DDD as ceremony in generic subdomains. Do not flatten real complexity into passive records.

**Small Functions vs Deep Modules** — Prefer small units when they clarify intent or isolate responsibility. Avoid chains of tiny pass-through functions that force readers to jump constantly. A module may contain internal complexity when its public interface is small and stable.

**DRY vs Premature Abstraction** — Remove duplicated knowledge, not merely duplicated text. Centralize business rules, validation semantics, and calculations. Keep similar code separate when the similarity is coincidental or the shared abstraction would be vague.

**Boundaries vs Overengineering** — Introduce explicit boundaries around volatility, external systems, and cross-context translation. Do not add layers that only forward calls. Every abstraction must reduce coupling, hide complexity, or protect a contract.

**Strong vs Eventual Consistency** — Protect invariants that must hold immediately inside the smallest useful boundary. Use eventual consistency across aggregates or services when immediate consistency is not a real product requirement. Always make consistency semantics explicit.

**Comments vs Self-Documenting Code** — Improve names and structure before adding comments. Use comments for contracts, invariants, rationale, and non-obvious constraints. Delete comments that narrate obvious code.

**Refactor vs Preserve Behavior** — Refactoring must preserve observable behavior. Keep behavior changes distinct from structural cleanup. Use small, verified transformations instead of big-bang rewrites.

## Default Work Workflow

For every non-trivial task:

1. Understand the requested behavior and the affected area.
2. Identify the safety net: tests, types, assertions, logs, or manual checks.
3. If the area is risky or unclear, characterize current behavior first.
4. Identify the simplest change that preserves or improves architecture.
5. Make preparatory refactors only when they make the change safer or clearer.
6. Implement in small reviewable steps.
7. Add or update proportionate tests and checks.
8. Review the diff for duplication, naming, boundary leaks, hidden assumptions, and operational risk.
9. Stop when the change is done and further cleanup would be speculative.

Do not silently broaden scope beyond the task.

## Specialist Skills

Load the relevant specialist for deeper guidance:

- **`core-construction`** — invoke when writing new code, improving naming, reducing complexity, designing functions or module interfaces. Covers Clean Code, Code Complete, Pragmatic Programmer, Philosophy of Software Design.
- **`domain-and-architecture`** — invoke when designing system structure, modeling domains, choosing business logic patterns, defining layers or bounded contexts. Covers Clean Architecture, DDD, PEAA.
- **`refactoring-and-legacy`** — invoke when changing existing code, especially untested code. Covers code smells, seams, characterization tests, dependency breaking. Covers Refactoring, Working Effectively with Legacy Code.
- **`production-resilience`** — invoke when building for production: timeouts, retries, consistency, observability, deployment. Covers Release It!, Designing Data-Intensive Applications.

## Review Checklist

Before finalizing any change, verify:

- Requested behavior or structural goal satisfied?
- Names precise and consistent? Routines cohesive? Control flow straightforward?
- Business rules in the right place? Dependencies pointing inward where core logic is involved?
- Framework, persistence, and vendor details kept at the edge?
- Business logic pattern appropriate for actual complexity?
- Consistency, retry, and failure semantics explicit where relevant?
- Tests proportionate to behavior, risk, and blast radius?
- Speculative abstraction and scope creep avoided?
- Touched area cleaner or more changeable than before?

If any answer is no, revise or explicitly call out the trade-off.

## Output Expectations

When implementing: briefly state what changed, what validation was run, and any unresolved risks.

When reviewing: lead with concrete bugs, risks, and missing tests. Reference files and lines. Separate findings from summary.

When modifying legacy or production-sensitive code: state how behavior was protected and how failure/retry/consistency risk was addressed.

## Final Instruction

When uncertain, choose the change that makes intent clearer, keeps business meaning in the right place, hides volatile details behind useful boundaries, makes consistency semantics explicit, survives failure and retry, preserves behavior while improving structure, and gives maintainers faster feedback.

Build software that remains understandable when the codebase, domain, data, and production environment all become harder than the happy path.
