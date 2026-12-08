# Contributing

Contributions are welcome. This project is a set of Claude Code skills for game design auditing, and contributions should match that scope.

## What belongs here

- New audit skills covering design dimensions not yet represented (audio design, accessibility depth, economy simulation, etc.)
- Improvements to existing skill workflows — additional checks, better heuristics, clearer output formats
- Bug fixes: incorrect advice, broken YAML frontmatter, trigger phrases that fire on the wrong requests
- Documentation improvements

## What doesn't belong here

- Skills unrelated to game development
- Game-engine-specific tooling (Unity, Unreal, Godot plugins) — these skills are engine-agnostic by design
- Generated or placeholder content with no real audit logic

## Skill format

Every skill lives in its own directory under `skills/` and contains a single `SKILL.md` file with this structure:

```markdown
---
metadata:
  version: "1.0"
name: your-skill-name
description: "When to trigger this skill. Be specific about trigger phrases."
---

# Skill Title

Intro paragraph: what this skill does and why it matters.

## Core concepts

The mental models the skill uses. Each concept is a bolded claim followed by its explanation.

## Design review workflow

Numbered steps for auditing a game design document or discussion.

## Repo audit workflow

Numbered steps for auditing a game codebase, with grep targets and file-path expectations.

## Output format

The report structure the skill produces.
```

## Submitting changes

1. Fork the repo and create a branch from `main`.
2. Make your changes. One skill per PR unless changes are tightly coupled.
3. Test the skill in Claude Code against a real or example game project if possible.
4. Open a pull request with a short description of what the skill audits and why the existing set doesn't cover it.

## Style

- Write in direct, specific language. Avoid filler.
- Core concepts should be claims a designer could disagree with, not truisms.
- Workflows should produce findings with file paths and concrete recommendations, not vague guidance.
- Credit sources when adapting published frameworks. Do not reproduce copyrighted text.

## License

By contributing, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE).
