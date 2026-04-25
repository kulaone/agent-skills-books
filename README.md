# AGENTS Book Rules

![AGENTS Book Rules](books-ai-rules.png)

MIT licensed engineering skills and rules for AI coding agents, based on well-known books about software design, architecture, refactoring, legacy code, reliability, and data-intensive systems.

Each set is a practical interpretation of a book's principles as instructions for AI coding tools. The goal is not to replace the books or copy their content. The goal is to make their most important engineering decisions easy to apply during everyday agent-assisted development.

## Skills (Claude Code)

Skills are the recommended format for Claude Code. Unlike rules (which load into the context window at session start and stay there permanently), skills load only their name and description at startup. The full instructions load only when relevant to your task — saving thousands of tokens on sessions that don't need engineering guidance.

### Quick Start

Copy skills into your project or personal directory:

```bash
# All skills — project-level
cp -r skills/ my-project/.claude/skills/

# All skills — personal (available across all projects)
cp -r skills/ ~/.claude/skills/

# Or just the ones you need
cp -r skills/core-construction/ my-project/.claude/skills/core-construction/
```

### Available Skills

| Skill | Focus | Source Books |
|---|---|---|
| `core-construction` | Naming, functions, variables, control flow, complexity, modules, interfaces | Clean Code, Code Complete, The Pragmatic Programmer, A Philosophy of Software Design |
| `domain-and-architecture` | Boundaries, dependency direction, layers, domain modeling, aggregates, enterprise patterns | Clean Architecture, DDD (all three), Patterns of Enterprise Application Architecture |
| `refactoring-and-legacy` | Code smells, refactoring moves, seams, characterization tests, dependency breaking | Refactoring, Working Effectively with Legacy Code |
| `production-resilience` | Timeouts, retries, circuit breakers, consistency, idempotency, observability | Release It!, Designing Data-Intensive Applications |
| `unified-engineering` | Conflict resolution between principles, default workflow, review checklist | Meta-skill that ties the four above together |

### How Skills Work

- **Idle cost:** Only the skill name and a short description sit in your context (~100 words each). Five skills add roughly 1,500 characters.
- **Active cost:** When you invoke a skill or Claude determines it's relevant, the full SKILL.md loads (~150-180 lines). Only the skills you need load.
- **Deep dive:** Each specialist skill includes `references/` files with the complete book-specific rules. Claude reads these on demand when it needs deeper guidance — they never load automatically.

### Choosing Skills

You can invoke skills manually (`/core-construction`) or let Claude load them automatically based on your task:

- **Writing new code or reviewing quality?** Claude loads `core-construction`.
- **Designing architecture or modeling a domain?** Claude loads `domain-and-architecture`.
- **Refactoring or working with untested code?** Claude loads `refactoring-and-legacy`.
- **Building for production, adding error handling, or working with data systems?** Claude loads `production-resilience`.
- **Principles seem to conflict, or starting a broad task?** Claude loads `unified-engineering`.

Multiple skills can be active at once. For most tasks, one or two skills is sufficient.

### Skill Structure

```
skills/
  core-construction/
    SKILL.md                                  # Synthesized principles (~150 lines)
    references/
      clean-code.md                           # Full book-specific rules
      code-complete.md
      the-pragmatic-programmer.md
      a-philosophy-of-software-design.md
  domain-and-architecture/
    SKILL.md
    references/
      clean-architecture.md
      domain-driven-design.md
      domain-driven-design-distilled.md
      implementing-domain-driven-design.md
      patterns-of-enterprise-application-architecture.md
  refactoring-and-legacy/
    SKILL.md
    references/
      refactoring.md
      working-effectively-with-legacy-code.md
  production-resilience/
    SKILL.md
    references/
      release-it.md
      designing-data-intensive-applications.md
  unified-engineering/
    SKILL.md                                  # Lightweight router (~110 lines)
```

## Legacy Rules (Codex, Cursor, Claude Code rules format)

The original rule-based format is preserved in the `legacy/` directory for users of Codex, Cursor, or Claude Code's `.claude/rules/` mechanism.

### Repository Layout

```
legacy/<book>/
  codex/AGENTS.md
  cursor/.cursor/rules/<book>.mdc
  claude/.claude/rules/<book>.md
```

### Supported Tools

**Codex** — `AGENTS.md`

```bash
cp legacy/clean-code/codex/AGENTS.md /path/to/project/AGENTS.md
```

**Cursor** — `.cursor/rules/*.mdc`

```bash
mkdir -p /path/to/project/.cursor/rules
cp legacy/refactoring/cursor/.cursor/rules/refactoring.mdc /path/to/project/.cursor/rules/
```

**Claude Code (rules)** — `.claude/rules/*.md`

```bash
mkdir -p /path/to/project/.claude/rules
cp legacy/clean-code/claude/.claude/rules/clean-code.md /path/to/project/.claude/rules/
```

Note: Rules load into the context window at session start and stay there permanently. If using rules instead of skills, choose carefully — do not enable all rules at once.

### Choosing Rules

Choose based on the task:

- Broad default: `unified-software-engineering`
- Everyday code quality: `clean-code`, `code-complete`
- Architecture and boundaries: `clean-architecture`, `domain-driven-design`
- Refactoring: `refactoring`, `a-philosophy-of-software-design`
- Legacy code: `working-effectively-with-legacy-code`
- Production systems: `release-it`
- Data systems: `designing-data-intensive-applications`

Start with one rule set. Add a second only when it materially changes the agent's decisions.

## Books

| Book | Author |
|---|---|
| A Philosophy of Software Design | John Ousterhout |
| Clean Architecture | Robert C. Martin |
| Clean Code | Robert C. Martin |
| Code Complete | Steve McConnell |
| Designing Data-Intensive Applications | Martin Kleppmann |
| Domain-Driven Design | Eric Evans |
| Domain-Driven Design Distilled | Vaughn Vernon |
| Implementing Domain-Driven Design | Vaughn Vernon |
| Patterns of Enterprise Application Architecture | Martin Fowler |
| Refactoring | Martin Fowler |
| Release It! | Michael T. Nygard |
| The Pragmatic Programmer | Andrew Hunt, David Thomas |
| Working Effectively with Legacy Code | Michael Feathers |

## Important Note

These rules and skills are inspired by the books listed above. They are not official materials from the authors or publishers, and they are not a substitute for reading the books.

The files in this repository are practical engineering instructions written for AI coding tools. They intentionally avoid reproducing book text. Use them as lightweight working agreements, not as summaries or study notes.

## Adding a Book

When adding a new book, add its rules to the appropriate skill's `references/` directory and update the corresponding `SKILL.md` synthesis. For the legacy format:

```
legacy/new-book-title/
  codex/AGENTS.md
  cursor/.cursor/rules/new-book-title.mdc
  claude/.claude/rules/new-book-title.md
```

Guidelines:

- Use lowercase kebab-case for directory and file names
- Keep rules operational and specific, not descriptive summaries
- Avoid copying book text
- Add the book to the Books table

## License

The code and rules in this repository are released under the MIT License.

See [LICENSE](LICENSE) for details.

## Author

[Maciej Ciemborowicz](https://maciej-ciemborowicz.eu)
