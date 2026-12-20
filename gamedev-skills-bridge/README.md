# gamedev-skills-bridge

A Claude skill that makes sure the public collection [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) is available in every game-making session, and that its skills are actually read and followed.

## Why

That collection holds many focused skills (level design, game feel, physics tuning, browser playtesting, engine guides). Named in a prompt, they are easy to skim or to paraphrase from memory. This skill is a thin layer on top: it contains no game knowledge itself, only the routine that loads the collection and forces a full read before anything is applied. Because it points to the repo instead of copying it, the underlying skills stay up to date on their own.

## What it does

```
game request ──► attach repo ──► clone once ──► pick skills ──► read in full ──► apply their workflow ──► report
```

| Step | What happens |
|---|---|
| 1. Attach | Adds `gamedev-skills/awesome-gamedev-agent-skills` to the session with read access (it is public). If the attach tool is missing or fails, Claude says so and does not pretend to have used the skills |
| 2. Clone | One shallow clone, with Git LFS files skipped and a generous timeout |
| 3. Pick | Reads the repo and folder READMEs under `skills/` and chooses only the skills that fit the request |
| 4. Read | Reads each chosen `SKILL.md` in full, plus the files it links in `references/` |
| 5. Announce | One line saying which skills are used, and which are written for another engine so only the principles apply |
| 6. Apply | Follows the skill's own workflow: measure real values from the game, change, run its checks, test with real inputs, report evidence |
| 7. Report | States which parts of each skill were followed and which were skipped, and why |

## Typical picks

| Request | Skills from the collection |
|---|---|
| Level or map design | `disciplines/level-design` |
| Feel, feedback, juice | `disciplines/game-feel` |
| Camera, input, physics, performance | the matching folders in `disciplines/` |
| Browser game (three.js, Phaser) | `web-engines/*`, and `web-game-playtest` for testing |
| Project flow | `workflows/*` |

## Rules

- A skill is never reported as used if it was only partly read.
- Changes stay limited to what was asked. Extra improvements suggested by a skill are proposals, not silent additions.
- If the game's own repo has rules (language, license, controls), they win over the skill.
- The cloned collection is read-only reference and is never edited.

## What it does not do

- It does not copy or vendor the collection into your repo.
- It does not write game code on its own: it only prepares and enforces the use of the other skills.
- It does not help with non-game work.

## Requirements

- Claude with skills enabled: claude.ai, the Claude desktop app or Claude Code.
- A tool to attach a public GitHub repository to the session, and a shell for the clone. Many of the skills in the collection are written for Godot or Unity; for other engines Claude applies the principles and says so.

## Installation

See the [main README](../README.md#installation). The skill is a single `SKILL.md`, so on claude.ai you can also create it directly from the file's content.
