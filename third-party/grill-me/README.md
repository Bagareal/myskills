# grill-me (third-party)

A relentless interview that stress-tests a plan or design before you build it. Claude asks you rounds of numbered questions, each with a recommended answer, until every branch of the decision tree is settled.

- Author: Matt Pocock
- Original: [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) (`grill-me` and `grilling`)
- License: MIT, see [LICENSE](LICENSE)

## Changes from the original

The original is two skills: `grill-me`, a one-line skill that calls `grilling`, which holds the actual instructions. This copy is a single skill:

- The body of `grilling` is merged into `grill-me`, so there is only one skill to install and no skill-to-skill call.
- `disable-model-invocation: true` is set, so Claude never starts it on its own. You call it by name. See [docs/manual-invocation.md](../../docs/manual-invocation.md).

The instructions themselves are unchanged.

## Usage

Call the skill by name and describe the plan or design to stress-test, for example `/grill-me` followed by the plan.
