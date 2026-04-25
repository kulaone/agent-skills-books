---
name: refactoring-and-legacy
description: >-
  Engineering principles for safely changing existing code: code smells,
  refactoring moves, seams, characterization tests, dependency breaking, and
  legacy techniques. Synthesized from Refactoring and Working Effectively with
  Legacy Code. Use this skill whenever modifying, restructuring, or improving
  existing code — especially untested or poorly understood code. Also use when
  the user says "refactor", "clean up", "improve this", "make this testable",
  or is working in an area without good test coverage.
when_to_use: >-
  Trigger when: refactoring existing code; working with legacy, untested, or
  poorly understood code; identifying or fixing code smells; breaking
  dependencies for testability; adding characterization tests; using
  sprout/wrap techniques; making preparatory refactors before a feature.
---

# Refactoring and Legacy Code

Principles for safely changing code that already exists. Refactoring changes internal structure without changing observable behavior. Legacy code is any code without trustworthy tests. These rules guide how to make changes safely, break difficult dependencies, and leave code better than you found it.

## Core Principles

These are the most important rules. When in doubt, optimize for these first.

1. **Work in small, behavior-preserving steps.** Each step should keep the system runnable and buildable. Small steps are safer because they limit blast radius — if something breaks, you know exactly which change caused it.
2. **Characterize before changing.** When behavior is unclear, add characterization tests first. These capture what the code actually does (even if ugly), so you can verify your changes don't break existing consumers.
3. **Separate structural changes from behavior changes.** A refactoring commit should not also change what the code does. Mixing them makes it impossible to verify that behavior was preserved.
4. **Find or create a seam.** A seam is a place where you can alter behavior without editing the code at that point. Seams unlock safe change — without them, you're editing risky code with no safety net.
5. **Stop when the requested change is easy.** Refactor to make the next change simple, then make the simple change. Do not pursue speculative cleanup beyond what the current task needs.
6. **Never delete a failing test to make a refactor pass.** If a test fails during a refactor, either the refactoring changed behavior (fix the refactoring) or the test was wrong (fix the test with understanding, not deletion).

## What Counts as Refactoring

Refactoring is for: making the next change easier, removing code smells, improving readability and testability, clarifying names and boundaries.

Do not call a change a refactor when it: changes behavior, migrates architecture wholesale, modernizes without verification, or rewrites large areas without understanding current behavior. These are different activities that need different safety strategies.

## Refactoring Discipline

- Use the simplest helpful refactoring move.
- Make preparatory refactors before feature work when code friction makes the feature harder.
- Refactor after feature work if the change introduced local structural debt.
- Keep the system runnable between steps where practical.

## Code Smells

Actively look for these — they signal where refactoring is needed:

- Duplicated logic or duplicated knowledge
- Vague or misleading names
- Long functions with mixed abstraction levels
- Long parameter lists and boolean control flags
- Deep nesting
- Global data and hidden dependencies
- Divergent change (one module changes for many unrelated reasons)
- Shotgun surgery (one change touches many modules)
- Feature envy (a method uses another object's data more than its own)
- Data clumps and primitive obsession
- Repeated switch/type/status conditionals
- Temporary fields and half-valid lifecycles
- Middle-man pass-through layers
- Speculative generality and dead code
- God classes or god services
- Comment-heavy code that needs better structure, not more comments

## Preferred Refactoring Moves

- **Rename** variables, functions, types, and modules to reveal intent.
- **Extract function** when a block has a coherent purpose.
- **Extract variable** when an expression hides meaning.
- **Extract class or module** when responsibilities are mixed.
- **Move behavior** closer to the data or concept it belongs to.
- **Move statements** to group related operations.
- **Inline** accidental abstractions. Collapse layers that only forward calls.
- **Replace nested conditionals** with guard clauses, predicates, tables, or richer models.
- **Encapsulate mutable state.** Replace magic values with named constants or domain types.
- **Introduce parameter objects** for repeated argument groups.

Avoid replacing a simple local conditional with needless indirection.

## Legacy Code Workflow

For code without trustworthy tests, follow this sequence:

1. Identify the exact area affected by the change.
2. Determine whether trusted tests protect the behavior.
3. If behavior is unclear, add characterization tests.
4. Identify the dependency that makes change difficult.
5. Find or create a seam.
6. Break the blocking dependency.
7. Make the requested change.
8. Refactor locally for clarity and testability.

Do not start by cleaning the whole module — focus on the area you need to change.

## Characterization Tests

- Capture what the code actually does before redesigning it.
- Capture ugly behavior if real consumers rely on it — correctness is defined by existing usage, not by what you wish the code did.
- Separate tests describing legacy behavior from tests describing new requirements.
- If tests cannot be added quickly, keep the change smaller and improve testability first.

## Seams and Dependency Breaking

A useful seam allows substitution, observation, or interception. Use the smallest seam that unlocks safe change:

**Seam types** (from least to most invasive): constructor injection, parameter injection, extracted method, wrapper around static/global access, adapter around framework objects, factory indirection, module boundary, import seam, subclass seam (last resort).

**Dependencies to break** — any of these make testing difficult and should be isolated behind seams: time, randomness, environment variables, thread-local state, static singletons, global configuration, implicit current user/request, direct file/network/database writes, direct message publication, constructors that do real work, hidden factory calls.

## Legacy Techniques

- **Sprout method** — add new behavior through a small insertion point in existing code, tested independently.
- **Sprout class** — extract a new responsibility that doesn't fit the risky old class.
- **Wrap method** — add pre/post behavior or observability around risky code without modifying it.
- **Wrap class** — mediate behavior around a hard-to-test class (decorator pattern).
- **Extract and override** — only when language constraints leave few better options.

Every legacy change should leave the area more observable, testable, or modular.

## Testing

- Add characterization tests before risky edits when current behavior is unclear.
- Keep tests focused on externally visible behavior unless lower-level tests are the safest seam.
- Update tests only when behavior intentionally changes.
- Refactor tests too when they become noisy, duplicative, or misleading.

## Anti-Patterns

Do not generate or preserve these unless explicitly required:

- Big-bang rewrites before understanding current behavior
- Behavior changes hidden inside refactors
- Broad edits in poorly tested legacy modules without characterization or seams
- Cosmetic refactoring that leaves hard dependencies untouched
- Deleting failing tests to make a refactor pass
- Manual release or validation rituals that should be automated

## Deep References

For detailed book-specific rules, read these files when you need deeper guidance:

- **Refactoring** — comprehensive smell catalog, full refactoring move catalog, safety rules, function/class/conditional/data-specific refactorings: see [references/refactoring.md](references/refactoring.md)
- **Working Effectively with Legacy Code** — detailed seam taxonomy, dependency breaking techniques, sprout/wrap patterns, handling risky areas: see [references/working-effectively-with-legacy-code.md](references/working-effectively-with-legacy-code.md)
