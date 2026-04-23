# Craftsmanship Skills

Agent Skills distilled from classic software engineering books. Install once, use across 20+ AI coding agents.

## Install

```bash
npx skills add lifeodyssey/craftsmanship-skills
```

Works with Claude Code, Codex, OpenCode, Cursor, Windsurf, Cline, Roo, Gemini CLI, GitHub Copilot, and [any agentskills-compatible agent](https://agentskills.io).

## Skills

### Clean Code (Robert C. Martin)

| Skill | Use When |
|-------|----------|
| [clean-code](skills/clean-code/) | Router: code review, naming, functions, comments |
| [clean-code-naming](skills/clean-code-naming/) | Choosing names for variables, functions, classes |
| [clean-code-functions](skills/clean-code-functions/) | Designing or reviewing function size and structure |
| [clean-code-comments](skills/clean-code-comments/) | Deciding when/how to write code comments |
| [clean-code-error-handling](skills/clean-code-error-handling/) | Designing exception handling and error boundaries |

### Refactoring (Martin Fowler)

| Skill | Use When |
|-------|----------|
| [refactoring](skills/refactoring/) | Router: code smells, method composition, feature movement, conditionals |
| [refactoring-code-smells](skills/refactoring-code-smells/) | Detecting 22 canonical code smells with fix recommendations |
| [refactoring-composing-methods](skills/refactoring-composing-methods/) | Extract Method, Inline Method, Replace Temp with Query, etc. |
| [refactoring-moving-features](skills/refactoring-moving-features/) | Move Method/Field, Extract/Inline Class, Hide Delegate |
| [refactoring-simplifying-conditionals](skills/refactoring-simplifying-conditionals/) | Decompose Conditional, Guard Clauses, Polymorphism |

## Source Books

- **Clean Code: A Handbook of Agile Software Craftsmanship** -- Robert C. Martin (2008)
- **Refactoring: Improving the Design of Existing Code** -- Martin Fowler (2nd Edition, 2018)

## How It Works

These skills use [Agent Skills](https://agentskills.io) progressive disclosure:

1. **Discovery**: Agents load only skill names and descriptions (~100 tokens each)
2. **Activation**: When a task matches, the agent reads the full SKILL.md
3. **Execution**: The agent follows instructions, referencing bundled examples as needed

No configuration needed -- skills activate automatically when relevant.

## License

MIT
