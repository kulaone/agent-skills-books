# Transition to Skill-Based "Multi-Lens" Knowledge System

This plan describes the transition of the project from a rule-based context enforcement model to a modular, intent-based skill system for Claude Code.

**Key insight:** Rules load into the context window at session start and stay there permanently. Skills have a three-level loading system:
1. **Metadata** (name + description) — always in context, ~100 words per skill
2. **SKILL.md body** — loads only when invoked, stays for the rest of the session
3. **Bundled references** — loaded on-demand when Claude reads them, never automatically

This means thousands of tokens are saved on tasks that don't need engineering guidance. And even when guidance is needed, only the relevant slice loads.

**Skill lifecycle note:** Once a skill is invoked, its SKILL.md content stays in the conversation for the rest of the session. After auto-compaction, Claude Code re-attaches the most recent invocation of each skill (first 5,000 tokens each, 25,000 token combined budget across all skills, prioritized by most recently invoked). This means our SKILL.md files should front-load the most important principles — if compaction truncates to 5,000 tokens, the critical guidance should survive.

---

## 1. Skill Architecture

### 1.1 Specialist Skills

These are **reference-type skills** — they add knowledge Claude applies to the user's current work. They run inline (no `context: fork`) so Claude can use them alongside the conversation context.

| Skill | Source Books | Focus | SKILL.md Target | Reference Material |
|---|---|---|---|---|
| `core-construction` | Clean Code, Code Complete, Pragmatic Programmer, Philosophy of Software Design | Tactical code quality: naming, functions, variables, control flow, complexity, modules, interfaces | ≤300 lines | 4 book-specific reference files |
| `domain-and-architecture` | Clean Architecture, DDD (all three), PEAA | Boundaries, dependency direction, layers, domain modeling, aggregates, enterprise patterns | ≤300 lines | 5 book-specific reference files |
| `refactoring-and-legacy` | Refactoring, Working Effectively with Legacy Code | Safe structural change, code smells, seams, characterization tests, dependency breaking | ≤250 lines | 2 book-specific reference files |
| `production-resilience` | Release It!, Designing Data-Intensive Applications | Timeouts, retries, circuit breakers, consistency, idempotency, observability, data ownership | ≤250 lines | 2 book-specific reference files |

### 1.2 The Meta-Router: `unified-engineering`

A lightweight skill (~80-120 lines) that acts as an index and conflict resolver.

**Contains:**
- The Primary Directive (lines 26-37 of current unified file)
- Conflict Resolution Rules (lines 42-83 of current unified file — 7 conflict pairs)
- Default Work Workflow (lines 86-100 of current unified file)
- A discovery section that describes when to load each specialist skill, with guidance on when Claude should chain to them via the Skill tool
- The Review Checklist (condensed to ~15 lines from the current ~25)

**Does NOT contain:**
- Any of the detailed construction, domain, refactoring, or production rules (those live in the specialists)

**Behavior:** When a user invokes `/unified-engineering` or Claude auto-triggers it, Claude receives the meta-principles and conflict resolution rules. The discovery section tells Claude which specialist skill to invoke next based on the task. Claude can chain skills — invoking `unified-engineering` first, then `core-construction` — and both stay in context for the session.

**Important design constraint:** The router must NOT set `disable-model-invocation: true`, because we want Claude to auto-trigger it when principles conflict. But the specialist skills should also remain auto-triggerable so Claude can go directly to them without routing through `unified-engineering` when the task clearly matches one specialist.

---

## 2. Content Strategy

### 2.1 Two-Layer Approach

Each skill uses a **SKILL.md + references/** structure:

```
skill-name/
├── SKILL.md              # Core principles — the "vibe" (≤250-300 lines)
└── references/
    ├── book-name-1.md    # Full detailed rules from book 1
    ├── book-name-2.md    # Full detailed rules from book 2
    └── ...
```

**SKILL.md** contains the synthesized, deduplicated core principles from all source books in that group. This is what loads into context when the skill is invoked. It should read as a coherent document, not as a patchwork of book excerpts.

**references/** contains the original book-specific rule files (lightly edited for standalone clarity). SKILL.md references them so Claude can load deeper material when needed:

```markdown
## Deep References
- For detailed naming and function rules from Clean Code: see [references/clean-code.md](references/clean-code.md)
- For construction discipline from Code Complete: see [references/code-complete.md](references/code-complete.md)
```

Claude reads reference files on demand — they do NOT load when the skill is invoked.

### 2.2 Content Allocation: Unified File → Skills

The current `unified-software-engineering.md` (1,023 lines) maps to skills as follows:

| Unified File Section | Lines | Target Skill |
|---|---|---|
| Primary Directive | 26-37 | `unified-engineering` (router) |
| Conflict Resolution Rules | 42-83 | `unified-engineering` (router) |
| Default Work Workflow | 86-100 | `unified-engineering` (router) |
| Naming and Language Rules | 104-128 | `core-construction` |
| Communication and Documentation Rules | 130-156 | `core-construction` |
| Construction Rules (Foundational, Functions, Variables, Control Flow, Defensive) | 158-222 | `core-construction` |
| Module, Interface, and Dependency Design | 225-256 | `core-construction` |
| Architecture and Boundary Rules (Dependency Direction, Layers, Use Cases, Pattern Selection, Enterprise Boundaries) | 259-332 | `domain-and-architecture` |
| Domain Modeling Rules (all subsections) | 335-466 | `domain-and-architecture` |
| Data-Intensive System Rules | 469-548 | `production-resilience` |
| Production Readiness Rules | 551-639 | `production-resilience` |
| Refactoring Rules | 642-706 | `refactoring-and-legacy` |
| Legacy Code Rules | 709-775 | `refactoring-and-legacy` |
| Testing and Verification Rules | 778-835 | Split across all four (each skill gets its relevant testing subsection) |
| Pragmatic Engineering Rules | 838-878 | `core-construction` |
| Forbidden Patterns | 880-934 | Split across all four (each skill gets its relevant anti-patterns) |
| Code Generation Rules | 936-958 | `unified-engineering` (router) — condensed |
| Review Checklist | 960-993 | `unified-engineering` (router) — condensed |
| Output Expectations | 995-1010 | `unified-engineering` (router) |
| Final Instruction | 1012-1023 | `unified-engineering` (router) |

### 2.3 SKILL.md Content Principles

When synthesizing SKILL.md from multiple books:

1. **Deduplicate.** Clean Code and Code Complete both cover naming — write one section, not two.
2. **Resolve conflicts.** Where books disagree (e.g., "small functions" vs. "deep modules"), apply the conflict resolution rules from the unified file and present the reconciled guidance.
3. **Stay operational.** Every line should be an instruction Claude can act on. No theory, no summaries, no "this book says..."
4. **Cross-reference, don't repeat.** If a principle belongs to another skill, point to it: "For production resilience concerns in this area, see the `production-resilience` skill."
5. **Front-load the critical principles.** After auto-compaction, Claude Code keeps only the first ~5,000 tokens of each re-attached skill. Structure SKILL.md so the most important guidance comes first — put the core rules at the top, detailed elaborations and reference pointers at the bottom.
6. **Explain the why, not just the what.** Rather than heavy-handed MUSTs, explain *why* a principle matters. Claude follows reasoning-backed guidance more reliably than bare commands. For example: "Keep aggregates small — large aggregates cause contention under concurrent writes and make transactions expensive" is better than "Aggregates MUST be small."
7. **Use imperative form.** Write instructions as directives: "Validate input at trust boundaries" not "Input should be validated at trust boundaries."
8. **Reference files need clear pointers.** Each SKILL.md should have a "Deep References" section at the bottom with one line per reference file explaining *what's in it and when Claude should read it*. Without clear guidance, Claude may not know when to reach for the deeper material.

---

## 3. Frontmatter Specification

Descriptions need to be slightly "pushy" — Claude tends to under-trigger skills, so the description should explicitly call out concrete scenarios. The `description` and `when_to_use` are concatenated and truncated at 1,536 chars, so front-load the most important triggers.

### 3.1 `core-construction`

```yaml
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
```

### 3.2 `domain-and-architecture`

```yaml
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
```

### 3.3 `refactoring-and-legacy`

```yaml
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
```

### 3.4 `production-resilience`

```yaml
---
name: production-resilience
description: >-
  Engineering principles for production survivability: timeouts, retries,
  circuit breakers, backpressure, idempotency, data consistency, observability,
  schema evolution, and deployment safety. Synthesized from Release It! and
  Designing Data-Intensive Applications. Use this skill whenever building
  systems that call external services, handle failures, process queues or
  background jobs, manage data replication or consistency, or need to run
  reliably in production — even for tasks like "add error handling" or
  "set up logging".
when_to_use: >-
  Trigger when: adding error handling for external calls; designing retry,
  timeout, or circuit breaker logic; working with queues, streams, or
  background jobs; defining data consistency, replication, or partitioning
  strategy; adding observability, metrics, or health checks; designing for
  deployment, rollback, or graceful degradation; handling idempotency or
  schema evolution.
---
```

### 3.5 `unified-engineering`

```yaml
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
```

---

## 4. Directory Structure

Skills are distributed as a **project-level** directory that users copy into their own projects:

```
agent-rules-books/
├── README.md                              # Updated for skill-based usage
├── Docs/
│   └── skill-based-transition-plan.md     # This plan
│
├── skills/                                # The distributable skill set
│   ├── core-construction/
│   │   ├── SKILL.md                       # ≤300 lines, synthesized principles
│   │   └── references/
│   │       ├── clean-code.md              # Full Clean Code rules
│   │       ├── code-complete.md           # Full Code Complete rules
│   │       ├── the-pragmatic-programmer.md
│   │       └── a-philosophy-of-software-design.md
│   │
│   ├── domain-and-architecture/
│   │   ├── SKILL.md                       # ≤300 lines, synthesized principles
│   │   └── references/
│   │       ├── clean-architecture.md
│   │       ├── domain-driven-design.md
│   │       ├── domain-driven-design-distilled.md
│   │       ├── implementing-domain-driven-design.md
│   │       └── patterns-of-enterprise-application-architecture.md
│   │
│   ├── refactoring-and-legacy/
│   │   ├── SKILL.md                       # ≤250 lines, synthesized principles
│   │   └── references/
│   │       ├── refactoring.md
│   │       └── working-effectively-with-legacy-code.md
│   │
│   ├── production-resilience/
│   │   ├── SKILL.md                       # ≤250 lines, synthesized principles
│   │   └── references/
│   │       ├── release-it.md
│   │       └── designing-data-intensive-applications.md
│   │
│   └── unified-engineering/
│       └── SKILL.md                       # ≤120 lines, router + conflict resolution
│
└── legacy/                                # Old rule-based format (kept for reference)
    ├── clean-code/
    │   ├── claude/.claude/rules/clean-code.md
    │   ├── cursor/.cursor/rules/clean-code.mdc
    │   └── codex/AGENTS.md
    ├── ...                                # All 14 book directories
    └── unified-software-engineering/
```

### 4.1 Installation

Users copy the skills they want into their project:

```bash
# All skills
cp -r skills/ my-project/.claude/skills/

# Or just one
cp -r skills/core-construction/ my-project/.claude/skills/core-construction/
```

Or for personal (cross-project) use:

```bash
cp -r skills/ ~/.claude/skills/
```

### 4.2 What Happens to Old Files

The existing 14 book directories with `claude/`, `cursor/`, and `codex/` subdirectories move to a `legacy/` directory. They are kept for:
- Users of Cursor and Codex who still need the rule format
- Reference and historical purposes

The README is updated to present skills as the primary Claude Code distribution, with a note pointing to `legacy/` for other tools.

---

## 5. Implementation Steps

### Phase 1: Skeleton Setup
1. Create the `skills/` directory structure (5 skill directories with `SKILL.md` stubs and `references/` subdirectories).
2. Move existing book directories into `legacy/`.

### Phase 2: Reference Files
3. Copy the 13 individual book rule files into the appropriate `references/` directories. Light edits only — remove Claude-specific output expectations (those go in the router) and ensure each file works as a standalone reference.

### Phase 3: SKILL.md Synthesis
4. Write `core-construction/SKILL.md` — synthesize from the unified file sections (Naming, Communication, Construction, Modules, Pragmatic) + source books. Target: ≤300 lines.
5. Write `domain-and-architecture/SKILL.md` — synthesize from unified file sections (Architecture, Domain Modeling) + source books. Target: ≤300 lines.
6. Write `refactoring-and-legacy/SKILL.md` — synthesize from unified file sections (Refactoring, Legacy) + source books. Target: ≤250 lines.
7. Write `production-resilience/SKILL.md` — synthesize from unified file sections (Data-Intensive, Production Readiness) + source books. Target: ≤250 lines.

### Phase 4: Router
8. Write `unified-engineering/SKILL.md` — extract conflict resolution, primary directive, work workflow, condensed review checklist, and specialist skill discovery guidance. Target: ≤120 lines.

### Phase 5: Validation
9. Verify each SKILL.md is within its line target.
10. Verify each SKILL.md correctly references its `references/` files.
11. Verify frontmatter descriptions are under 1,536 chars (description + when_to_use combined).
12. Verify the most critical principles in each SKILL.md appear in the first ~5,000 tokens (compaction survival).

### Phase 6: Trigger Testing
13. Test auto-triggering with realistic prompts. For each skill, verify it triggers correctly on 2-3 should-trigger prompts and does NOT trigger on 2-3 near-miss prompts:

**core-construction:**
- Should trigger: "write a function that parses user input", "clean up this class, the naming is terrible", "this module is too complex, simplify it"
- Should not trigger: "set up the database schema for orders", "add retry logic to the API call", "deploy to staging"

**domain-and-architecture:**
- Should trigger: "where should the payment validation logic live?", "model the order lifecycle with aggregates", "set up the project layer structure"
- Should not trigger: "rename this variable", "add a timeout to this HTTP call", "refactor this switch statement"

**refactoring-and-legacy:**
- Should trigger: "refactor this function, it's doing too much", "I need to change this code but there are no tests", "make this legacy class testable"
- Should not trigger: "write a new user registration flow", "design the event schema", "add circuit breakers"

**production-resilience:**
- Should trigger: "add error handling for this external API call", "this background job sometimes processes duplicates", "set up health checks and metrics"
- Should not trigger: "extract this method", "name this class better", "model the domain for shipping"

**unified-engineering:**
- Should trigger: "should I use small functions or keep this as one deep module?", "review this PR before I merge", "how should I approach building this feature?"
- Should not trigger: (less critical — over-triggering the router is acceptable since it's lightweight)

### Phase 7: Documentation
14. Update `README.md` to reflect skill-based usage, installation instructions, and the legacy note.

---

## 6. SKILL.md Structure Template

Each specialist SKILL.md should follow this general structure to ensure consistency and compaction survival:

```markdown
---
name: skill-name
description: >-
  [Description — see frontmatter spec]
when_to_use: >-
  [Trigger guidance — see frontmatter spec]
---

# [Skill Name]

[1-2 sentence purpose statement — what this skill enables]

## Core Principles

[The 5-10 most important rules from this group. These MUST appear in the
first ~5,000 tokens because they survive compaction. Write them as
concise imperatives with brief rationale.]

## [Topic Section 1]

[Grouped rules by topic — e.g., "Naming", "Functions", "Control Flow"]

## [Topic Section 2]

[More grouped rules]

## Testing Rules

[Testing guidance specific to this skill's domain]

## Anti-Patterns

[Forbidden patterns specific to this skill's domain — what NOT to do]

## Deep References

[One line per reference file — what it contains and when to read it]
- For [topic]: see [references/book-name.md](references/book-name.md)
```

The router (`unified-engineering`) follows a different structure:

```markdown
---
name: unified-engineering
description: >-
  [Description]
when_to_use: >-
  [Trigger guidance]
---

# Unified Engineering

[Primary Directive — the north star]

## Conflict Resolution

[The 7 conflict pairs from the unified file]

## Default Work Workflow

[The 9-step workflow for non-trivial tasks]

## Specialist Skills

[When to invoke each specialist — clear guidance so Claude can chain]
- **core-construction**: invoke when [scenarios]
- **domain-and-architecture**: invoke when [scenarios]
- **refactoring-and-legacy**: invoke when [scenarios]
- **production-resilience**: invoke when [scenarios]

## Review Checklist

[Condensed checklist — ~15 lines]
```

---

## 7. Overlap and Multi-Skill Interaction

### Skills That May Co-Trigger

Some tasks legitimately span multiple skills. For example, "refactor this service to use proper domain modeling" touches both `refactoring-and-legacy` and `domain-and-architecture`. This is fine — Claude can invoke multiple skills and both stay in context.

However, to avoid redundancy across SKILL.md files:
- **Testing rules** are split by domain. `core-construction` covers unit test quality. `domain-and-architecture` covers domain and adapter tests. `production-resilience` covers operational tests. `refactoring-and-legacy` covers characterization tests.
- **Anti-patterns** are split by domain. Each skill owns only the forbidden patterns relevant to its concern.
- **The review checklist lives only in the router.** Specialist skills do NOT duplicate it.
- **Output expectations for Claude live only in the router.** ("When implementing, briefly state what changed...")

### Compaction Budget Math

After auto-compaction, re-attached skills share a 25,000 token combined budget (first 5,000 tokens of each, prioritized by most recently invoked). With 5 skills, that's exactly 5 × 5,000 = 25,000 — so all five fit if all are invoked. In practice, most sessions will invoke 1-2 skills, so budget pressure is unlikely.

---

## 8. Size Budget

| Artifact | Target | Max | Notes |
|---|---|---|---|
| Each SKILL.md | 200-300 lines | 500 lines | Claude docs recommend ≤500 for SKILL.md |
| `unified-engineering` SKILL.md | 80-120 lines | 150 lines | Must be lightweight — it's the router |
| Each reference file | Preserve original | No limit | These load on-demand, not at invocation |
| description + when_to_use | ≤800 chars | 1,536 chars | Hard cap from Claude Code runtime |

### Context Cost Comparison

**Before (rules):**
- Unified rule as `.claude/rules/`: **1,023 lines loaded at every session start**
- Or individual books: 250-986 lines each, all loaded at start

**After (skills):**
- Idle: **~5 description entries in skill listing** (~1,000-1,600 chars total)
- Active: Only the invoked skill's SKILL.md loads (~200-300 lines)
- Deep dive: Reference file loads on-demand for specific book detail

**Estimated token savings:** ~80-90% reduction in baseline context consumption for typical sessions where engineering rules are not needed.

---

## 9. Design Decisions

| Decision | Rationale | Trade-off |
|---|---|---|
| 4 specialist skills + 1 router (not 13 per-book skills) | Keeps description budget manageable; developers think in concerns, not books | Some book-specific nuance is blended in synthesis |
| Synthesized SKILL.md (not concatenated book excerpts) | Deduplicates, resolves conflicts, reads as coherent guidance | Requires careful authoring; risk of losing book-specific insight |
| Reference files preserve original book rules | Deep material available on-demand without bloating SKILL.md | Claude must decide to read them; may not always do so |
| Skills distributed as copyable directories (not a plugin) | Simple, no tooling dependency, works with any project | Users must manually copy/update; no automatic versioning |
| Old rule files moved to `legacy/` (not deleted) | Cursor/Codex users still need them; preserves project history | Repo has two formats to maintain |
| Both auto-trigger and manual invoke enabled | Lowest friction; Claude loads relevant skill automatically | May occasionally trigger when not wanted (acceptable) |

---

## 10. Post-Launch: Description Optimization

After the skills are written and manually validated, the descriptions can be further optimized using systematic trigger testing. This is optional but recommended for an open-source project where many users will rely on auto-triggering.

For each skill:
1. Create 16-20 realistic test prompts (8-10 should-trigger, 8-10 should-not-trigger)
2. The should-not-trigger prompts should be **near-misses** — prompts that share keywords but belong to a different skill
3. Test whether Claude correctly triggers the skill for each prompt
4. Iterate on the description until trigger accuracy is high

This can be done incrementally after launch — shipping the skills with good-enough descriptions first, then refining based on real usage feedback.

---

**Ready for execution.**
