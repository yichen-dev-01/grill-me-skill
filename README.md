# Grill Me Skill

`grill-me` is a Codex skill for stress-testing plans, designs, proposals, product decisions, architecture changes, and implementation approaches.

It turns Codex into a constructive plan interrogator: one high-leverage question at a time, with a recommended answer and a reason for that recommendation.

## What It Does

- Challenges assumptions before implementation.
- Asks exactly one question at a time.
- Gives a recommended answer for every question.
- Checks available code, docs, tickets, logs, and files before asking the user for facts that can be discovered locally.
- Tracks confirmed decisions, assumptions, risks, and unresolved branches.
- Closes with a compact decision summary.

## Example Prompts

```text
Use $grill-me to stress-test this migration plan.
```

```text
拷问我一下这个技术方案。
```

```text
Play devil's advocate on this product design before I build it.
```

## Install

With the Codex skill installer:

```bash
scripts/install-skill-from-github.py --repo <owner>/<repo> --path grill-me
```

Or copy the `grill-me/` folder into your Codex skills directory:

```text
~/.codex/skills/grill-me
```

Restart Codex after installing so the new skill is picked up.

## Repository Layout

```text
grill-me/
  SKILL.md
  agents/
    openai.yaml
```

## Attribution

Inspired by Matt Pocock's original `grill-me` skill in [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md).

## License

MIT
