# OpenClaw Guide

**Guide for OpenClaw setup, config, commands, routing, and troubleshooting.**

`openclaw-guide` is a lean operational skill for diagnosing how OpenClaw behaves in the real world:
- config questions
- gateway health
- channel routing issues
- session / agent / cron behavior
- delivery vs routing vs authorization failures

It is designed to answer the practical question:

> **Why is OpenClaw doing this, and what is the smallest correct fix?**

## What it does

- routes OpenClaw-specific questions into the right lane
- prefers local docs before guesswork
- checks the relevant config subtree instead of dumping whole configs
- separates ingress, routing, authorization, runtime/provider, and delivery failures
- prefers minimal changes over broad rewrites

## Included files

- `openclaw-guide/SKILL.md`
- `openclaw-guide/references/triage-checklist.md`
- `openclaw-guide/references/skill-design-notes.md`

## Installation

### ClawHub

```bash
clawhub install openclaw-guide
```

### Manual

Copy the `openclaw-guide/` folder into your skills directory.

## License

MIT
