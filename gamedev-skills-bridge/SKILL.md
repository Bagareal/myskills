---
name: gamedev-skills-bridge
description: Use when building or improving a game: load the gamedev-skills/awesome-gamedev-agent-skills repo into the session, read the right skills in full, and apply them. Not for non-game work.
disable-model-invocation: true
---

# Gamedev skills bridge

This skill does not contain game design knowledge itself. It makes sure the public repo `gamedev-skills/awesome-gamedev-agent-skills` is available in the session and that its skills are actually read and followed, not skimmed.

## When to use

- The user asks to make a game, add a mechanic, fix game feel, design levels or maps, or test a browser game.
- The user mentions that repo or its skills by name.

## Steps

1. **Add the repo to the session.** Use the repo-attach tool (`add_repo`, owner `gamedev-skills`, repo `awesome-gamedev-agent-skills`, default read access). It is public, so read access is enough. If the tool is missing or fails, say so plainly and continue without it. Do not answer "from memory" as if the skill had been used.
2. **Clone it once**, following the clone command the tool returns (use `GIT_LFS_SKIP_SMUDGE=1`, a generous timeout, and run `find . -maxdepth 1 -name '*:*'` first if the tool asks for it). Never run two clones at the same time.
3. **Pick the skills that fit.** Read the repo `README.md` and the folder `README.md` files under `skills/` (`disciplines`, `genres`, `web-engines`, `workflows`, plus engine folders). Choose only the ones relevant to the request. Typical picks:
   - level or map design: `skills/disciplines/level-design`
   - feel, feedback, juice: `skills/disciplines/game-feel`
   - camera, input, physics, performance: matching folders in `skills/disciplines`
   - browser games with three.js or Phaser: `skills/web-engines/*`, and `web-game-playtest` for testing
   - project flow: `skills/workflows/*`
4. **Read each chosen `SKILL.md` in full**, including the files it links in `references/`. Do not stop at the first lines.
5. **Say which skills you are using** in one short line, and note when a skill is written for another engine (Godot, Unity) and only the principles apply.
6. **Apply the workflow of the skill**, not just its ideas: measure the real values from the game's code, build or change, run the checks it lists, test with real inputs, then report evidence.
7. **At the end**, state which parts of each skill you followed and which you skipped and why.

## Rules

- Never claim a skill was used if it was only partly read.
- Keep changes to what the user asked for. A skill suggesting extra improvements is a proposal to the user, not something to add silently.
- If the game has its own repo rules (languages, copyright, controls), those win over the skill.
- Do not edit the cloned skills repo. It is read-only reference.
