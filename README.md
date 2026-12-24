# Game Development Audit

Find out why your game isn't working yet. These 11 free Claude Code skills review your design or your codebase and tell you what to fix.

Ask "Why is my game boring?" and the emotion audit traces your rules through to what players feel. Ask "Why do players quit at level 3?" and the skill curve audit looks for difficulty spikes, softlocks and checkpoint bugs.

Made by James Swift (RedPando) for [AI Game Collective](https://aigamecollective.com/?utm_source=github&utm_medium=readme&utm_campaign=audit), a home for developers making games with AI somewhere in the process.

## Install

Run this from the folder that contains your game project, and change `your-game-project` to its name:

```bash
git clone https://github.com/Lagunaswift/GameDevelopmentAudit.git
mkdir -p your-game-project/.claude/skills
cp -r GameDevelopmentAudit/skills/* your-game-project/.claude/skills/
```

To use the skills in every project, copy them to `~/.claude/skills/` instead.

Each skill must sit directly inside `.claude/skills/`, for example `.claude/skills/game-feel-audit/SKILL.md`.

## Try it

Open Claude Code in your project and ask one of these:

| Ask | Skill that answers |
|---|---|
| "Run a full design audit" | game-design-director |
| "Why is my game boring?" | emotion-engine-audit |
| "Players rage quit at level 3" | skill-curve-audit |
| "Add juice to my combat" | game-feel-audit |
| "Is my loot system predatory?" | reward-psychology-audit |

Not sure where to start? Ask for a full design audit. The director picks the right skills, runs them in order and merges the findings into one report.

## The 11 skills

| Skill | What it checks |
|---|---|
| game-design-director | Chooses and orders the other skills, then combines their findings |
| emotion-engine-audit | Whether your mechanics make players feel something |
| elegance-audit | Whether each mechanic earns its complexity, plus dominant strategies and exploits |
| skill-curve-audit | Difficulty, learning, failure states, softlocks and checkpoints |
| decision-flow-audit | Whether choices are interesting and players have the right information |
| reward-psychology-audit | Progression, loot and retention, with a required ethics check |
| game-narrative-tools | Story structure, dialogue, environmental storytelling and LLM narration |
| game-interface-audit | HUD clarity, input delay, controls, guidance and accessibility |
| game-feel-audit | Screenshake, hitstop, camera, particles, sound and other feedback |
| multiplayer-dynamics-audit | Counterplay, griefing, matchmaking and information leaked to clients |
| playtest-protocol | What to test next and how to read the feedback |

Every skill can review a design document or a codebase. Codebase reviews include file paths with the findings.

## Then put it in front of people

An audit can tell you where to look. It can't tell you how a stranger will play. With a free AI Game Collective account you can:

- add a project page and request [human playtests](https://aigamecollective.com/playtesting/?utm_source=github&utm_medium=readme&utm_campaign=audit)
- download [AI Game Studio](https://aigamecollective.com/toolkits/ai-game-studio/?utm_source=github&utm_medium=readme&utm_campaign=audit), which includes these skills and works with Claude Code and Codex
- join a [game jam](https://aigamecollective.com/jams/?utm_source=github&utm_medium=readme&utm_campaign=audit)

Come and say hello on [Discord](https://discord.gg/Yu5taBUjfg).

## Credits

Nine of the specialist skills adapt ideas from Tynan Sylvester's *Designing Games* (O'Reilly, 2013). The game feel audit adapts Jan Willem Nijman's talk "The Art of Screenshake" (Vlambeer, 2013). The ideas are explained in original wording, and neither source's text is included.

## Contributing and licence

Improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Released under the [MIT licence](LICENSE).
