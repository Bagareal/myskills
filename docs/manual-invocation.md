# Manual invocation: `disable-model-invocation`

Every skill in this repository has this line in the frontmatter of its `SKILL.md`:

```yaml
disable-model-invocation: true
```

## What it does

By default Claude can start a skill by itself when your request looks like the skill's description. With this line set, Claude does not start the skill on its own: it runs only when you call it, for example `/render-reskin` or by naming the skill in your message.

This keeps long, expensive or multi-step skills (image and video generation, for instance) from starting by accident on a loosely matching request.

## What it does not do

- It does not change what the skill does once it runs.
- It does not hide the skill: it stays installed and listed.
- It is part of the Agent Skills format used by Claude Code. Whether a given Claude app honours it can differ, so check by asking something that matches the description without naming the skill, and see whether it starts.

## Installing the skills

Upload each skill as a zip (see the Installation section of the main [README](../README.md)). Keep the zip as is: tools that save a skill from a card or form keep only `name` and `description` and drop other frontmatter lines, including this one.

## Skills that call other skills

A skill that tells Claude to call another skill cannot do so if the second one has this line set. For that reason `third-party/grill-me` is a single merged skill instead of the original pair.

## Turning it off for one skill

Delete the line from that skill's `SKILL.md`, rebuild the zip and upload it again.
