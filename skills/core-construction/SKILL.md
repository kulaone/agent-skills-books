---
name: core-construction
description: >-
  Engineering principles for tactical code quality: naming, functions, variables,
  control flow, complexity management, deep modules, and interface design.
  Synthesized from Clean Code, Code Complete, The Pragmatic Programmer, and
  A Philosophy of Software Design. Use this skill whenever writing new code,
  reviewing code quality, improving readability, or reducing complexity — even
  for seemingly straightforward tasks like "write a function" or "clean this up",
  since the principles guide how to structure the code well.
when_to_use: >-
  Trigger when: writing new functions, classes, or modules; reviewing or
  improving code quality; naming variables, functions, or types; reducing
  complexity or nesting; designing module interfaces; asking about clean
  code practices; working on readability; structuring error handling;
  deciding between small functions vs deep modules.
---

# Core Construction

Principles for writing code that is readable, maintainable, and honest about its complexity. These rules guide everyday code quality decisions — naming, function design, variable handling, control flow, module boundaries, and error handling.

## Core Principles

These are the most important rules. When in doubt, optimize for these first.

1. **Write code for human readers first.** Code is communication. Prefer explicit, boring, maintainable solutions over clever ones — because clever code is a maintenance trap that costs every future reader time.
2. **Use intention-revealing names.** Names must describe purpose, role, behavior, or domain meaning. Rename when understanding improves. Bad names are the single most common source of confusion in code.
3. **Give each routine one coherent purpose.** A function should do one thing at one level of abstraction. This makes it testable, renameable, and replaceable without side effects.
4. **Prefer deep modules over shallow ones.** A good module has a simple public interface hiding substantial value. Avoid shallow wrappers that only rename or forward calls — they spread complexity across the codebase instead of containing it.
5. **Treat complexity as a defect.** Watch for change amplification, cognitive load, unknown unknowns, hidden dependencies, and temporal coupling. Put complexity in one place rather than spreading it across many callers.
6. **Keep variable scope as small as practical.** Initialize deliberately, prefer immutability, use types that carry meaning (enums, value objects, constants) instead of magic values.
7. **Validate at trust boundaries, assert programmer assumptions.** Distinguish external input validation from internal invariant checking from expected business errors. Each has a different mechanism and different handling.
8. **Delete dead code.** Commented-out code, unused branches, speculative abstractions — remove them. Version control remembers; the codebase shouldn't carry ghosts.

## Naming

- Use one term for one concept inside a boundary; do not use one term for multiple concepts.
- Avoid misleading names, vague names, abbreviations (unless platform-standard), type prefixes, and Hungarian notation.
- Classes and types: nouns or noun phrases. Functions and methods: verbs or verb phrases.
- Use problem-domain names for domain concepts, solution-domain names for technical concepts.
- Prefer domain-specific names over generic pattern names in public APIs.
- Avoid `Manager`, `Processor`, `Handler`, `Helper`, `Util`, `Common`, `Data`, `Info`, `Service` when a more precise term exists.

## Functions and Routines

- Keep interfaces small and hard to misuse.
- Minimize parameters. Replace repeated parameter groups with meaningful objects.
- Avoid boolean flag parameters — split behavior or model the mode explicitly, because flags hide two functions in one and force callers to decode the meaning.
- Separate commands from queries: a function that answers a question should not also mutate state.
- Isolate error handling from the main path. Prefer guard clauses when they clarify the happy path.
- Split parsing, validation, computation, I/O, and formatting when they are conceptually different responsibilities.

## Variables and Data

- Initialize variables deliberately. Prefer immutability when mutation adds no value.
- Use constants, enums, value objects, or richer types instead of magic values and unexplained sentinels — because types carry meaning that bare primitives cannot.
- Use names that expose units, meaning, and lifecycle.
- Avoid long-lived mutable locals carrying multiple meanings. Avoid pass-through variables that do not clarify intent.
- Encapsulate mutable state behind intention-revealing operations.

## Control Flow

- Prefer straightforward control flow. Keep nesting shallow.
- Replace complicated boolean logic with named predicates or clearer structure.
- Use table-driven or data-driven logic for stable explicit mappings — this eliminates chains of conditionals that are hard to extend.
- Remove impossible paths and dead branches.
- Keep explicit conditionals when they are simple and honest. Reach for polymorphism, strategies, or richer models only when they reduce real repeated branching.

## Defensive Programming and Contracts

- Validate syntax, shape, and trust-boundary input explicitly.
- Encode important invariants close to the code they protect.
- Use assertions for programmer assumptions, validation for external input, domain errors for expected business failures.
- Distinguish recoverable conditions, permanent failures, and programming errors — they require different handling strategies.
- Do not silently continue from corrupted or impossible state.
- Provide enough error context for diagnosis. Keep cleanup and shutdown paths correct and visible.
- Do not return or pass `null`-like sentinels when a safer model exists.

## Complexity Management

- Hide volatile decisions behind stable interfaces.
- Prefer a slightly more complex implementation when it makes many callers simpler — this is the essence of a deep module.
- Eliminate special cases by improving interfaces or invariants where possible.
- Use special-general decomposition when rare behavior clutters the main path.

## Deep Modules and Interfaces

- Design interfaces around what clients need to know, not how the implementation works.
- Keep public APIs small, semantic, and hard to misuse.
- Avoid call-order traps and half-initialized objects.
- Avoid flags and mode parameters that expose internal implementation choices.
- Hide data representations, storage shape, caching details, transport mechanics, and normalization rules.

## Cohesion and Coupling

- Each module should have a focused reason to change.
- Keep related concepts close together. Split modules that accumulate unrelated behavior.
- Organize code so likely changes remain local.
- Prefer composition over complex inheritance unless inheritance is clearly simpler and stable.
- Minimize global state, ambient context, singletons, and shared mutable state.
- Separate policy from mechanism, data from presentation, orchestration from computation, and domain logic from infrastructure.

## Comments and Documentation

- Code is communication first. Improve names and structure before adding comments.
- Comments should explain: why an abstraction exists, interface contracts, invariants, surprising decisions, external protocol assumptions, operational constraints.
- Comments must not compensate for bad names, poor decomposition, confusing control flow, or missing domain concepts.
- Use tests, examples, and clear APIs as living documentation.
- Keep design documents short enough to maintain. Prefer plain text, diffable formats.

## Pragmatic Engineering

- Take responsibility for the quality of code you touch. Surface trade-offs and uncertainty explicitly.
- Keep components orthogonal — one change should not force unrelated changes elsewhere.
- Prefer a thin end-to-end slice (tracer bullet) to validate architecture and assumptions early.
- Automate repetitive tasks. Keep build, test, lint, and deploy steps reproducible.
- Run relevant tests early and often. Prefer cheap early feedback over late expensive surprises.
- Fix small quality problems in touched areas when cost is low. Do not normalize decay.
- Do not perform broad unrelated cleanup under the cover of a focused task.

## Testing

- Treat tests as production-quality code: readable, deterministic, maintainable, self-checking.
- Each test should communicate one main idea with simple setup and clear assertions.
- Avoid brittle tests coupled to irrelevant implementation details.
- Add or update tests for behavior changes, bug fixes, risky refactors, and significant contracts.
- When fixing a bug, add a test that would have caught it.
- Tests should be isolated and order-independent.

## Anti-Patterns

Do not generate or preserve these unless explicitly required:

- Clever code that is hard to inspect
- Shallow pass-through layers that only rename or forward calls
- Wrappers that add names but no simplification
- One more flag, callback, or conditional instead of a better abstraction
- Speculative frameworks, interfaces, or hierarchies before a real need exists
- Generic `utils`, `helpers`, `common`, or `shared` packages as design escape hatches
- God classes and god services
- Duplicated business rules across UI, API, services, database, and jobs

## Deep References

For detailed book-specific rules, read these files when you need deeper guidance on a specific topic:

- **Clean Code** — naming rules, function sizing, comment discipline, smells catalog: see [references/clean-code.md](references/clean-code.md)
- **Code Complete** — routine design, variable conventions, defensive programming, coding standards: see [references/code-complete.md](references/code-complete.md)
- **The Pragmatic Programmer** — DRY, orthogonality, tracer bullets, automation, design by contract: see [references/the-pragmatic-programmer.md](references/the-pragmatic-programmer.md)
- **A Philosophy of Software Design** — deep modules, information hiding, strategic vs tactical programming, complexity symptoms: see [references/a-philosophy-of-software-design.md](references/a-philosophy-of-software-design.md)
