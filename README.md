# Game Development Audit Skills

Game Development Audit is a set of 11 "skills" (instruction files) for Claude Code. After you install them, you can ask Claude questions like "Why is my game boring?" or "Is my loot system unfair?" and it reviews your game design, or your game's code, from one specific angle and gives you a list of findings with advice.

**Core or optional?** It is one of the core tools in the AI Game Studio suite, but your first sample game does not need it. Add it when you want a second opinion on a game design.

## What you need

- Claude Code, installed and logged in. The skills are for Claude Code. (Codex does not read them from this folder.)
- A game folder to review. Any engine works.

## Your first steps

1. **Copy the skills into your game.**
   Run this in a terminal, from your game's folder. Change the first path to where this download's `game-design-audit` folder is:
   `mkdir -p .claude/skills && cp -r /path/to/game-design-audit/skills/* .claude/skills/`
   What happens: 11 small folders are copied into `.claude/skills` inside your game. Nothing else in your game changes. No AI is used and it costs nothing.
   Undo: delete those folders from `.claude/skills` (each is named like `emotion-engine-audit`).
   Tip: if you use the studio's version history (git), these files show up as new files. Commit them or leave them out, as you like.

2. **Ask a question in Claude Code.**
   Open Claude Code in your game folder and type, for example: `Run a full design audit` or `Why do players quit at level 3?`
   What happens: Claude loads the matching skill and reads your design notes or code. It writes its findings in the chat. This uses your Claude plan like any other chat (or costs money if you log in with an API key). Your text and the files Claude reads are sent to Claude, as in any Claude Code session. An audit is a review: nothing in the skills tells Claude to change your game, and Claude Code asks before it edits files unless you have switched that off.
   Undo: nothing to undo. If you did let Claude edit files, use version history (git) to go back.

3. **Pick a specific lens if you know the problem.** See the table below.

## The skills

| Skill | What it audits |
|---|---|
| **game-design-director** | Orchestrator. Routes broad requests to the right specialist skills, sequences multi-lens audits, and merges findings into one report. Start here for full reviews. |
| **emotion-engine-audit** | Whether mechanics produce feelings players care about. Traces the chain from rules to play events to emotional response. Foundation lens, run first when the problem is vague. |
| **elegance-audit** | Whether mechanics earn their complexity. Interaction matrices, cut candidates, degenerate strategies, and exploit surfaces in code. |
| **skill-curve-audit** | Difficulty, learning curves, failure states. Hunts softlocks, failure traps, missing resource floors, and checkpoint bugs. |
| **decision-flow-audit** | Whether decisions are interesting or just present. Information balance, cognitive load over time, randomness placement, AI readability. |
| **reward-psychology-audit** | Progression, loot, retention loops. Includes a mandatory ethics check for manipulative patterns (streak punishment, FOMO timers, purchase-adjacent variable-ratio schedules). |
| **game-narrative-tools** | Story structure, dialogue systems, environmental storytelling, emergent narrative, and LLM-driven narration with constraint auditing. |
| **game-interface-audit** | HUD clarity, input latency, control feel, player guidance, notification stacking, and accessibility hooks. |
| **game-feel-audit** | The feedback layer: screenshake, hitstop, camera feel, impact particles, audio layering, permanence. Adapted from Jan Willem Nijman's "The Art of Screenshake" talk. |
| **multiplayer-dynamics-audit** | PvP/co-op strategic depth, counter structures, grief surfaces, goal alignment, matchmaking, and information leaks to clients. |
| **playtest-protocol** | Development process: what to test next, dependency stacking, graybox hygiene, feedback interpretation, and iteration friction in the repo. |

Nine of the specialist skills adapt concepts from Tynan Sylvester's *Designing Games* (O'Reilly, 2013). The game-feel-audit adapts Jan Willem Nijman's "The Art of Screenshake" (Vlambeer, 2013). Neither source's text is reproduced; ideas are rewritten in original language.

## More example questions

Ask Claude Code any game design question and the matching skill activates:

- "Why is my game boring?" &rarr; emotion-engine-audit
- "Full design audit" &rarr; game-design-director (orchestrates multiple lenses)
- "Players rage quit at level 3" &rarr; skill-curve-audit
- "Add juice (satisfying feedback) to my combat" &rarr; game-feel-audit
- "Is my loot system predatory?" &rarr; reward-psychology-audit (with mandatory ethics check)

Each skill has two workflows: **design review** (for documents and discussions) and **repo audit** (for codebases, with file paths in findings).

## License

[Apache License 2.0](LICENSE). See also [NOTICE](NOTICE).

## For developers and AI agents

- Each skill is one folder under `skills/` holding a `SKILL.md` file with YAML front matter (`name`, `description` with trigger phrases) and the audit method. Claude Code finds skills at `.claude/skills/<name>/SKILL.md`, one folder level deep, so copy the skill folders themselves, not this whole repository.
- The **game-design-director** skill is the router: it picks and orders the specialist skills for broad requests and merges their findings into one report.
- Each specialist has two workflows: design review (documents and discussion) and repo audit (code, with file paths in findings).
- To add or change a skill, see [CONTRIBUTING.md](CONTRIBUTING.md).
