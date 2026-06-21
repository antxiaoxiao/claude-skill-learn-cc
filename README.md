# learn-cc — Claude Code Advanced Learning Guide

An interactive Claude Code coaching skill: **32 progressive lessons** with hands-on
exercises and per-user progress tracking. Learn the advanced features of Claude Code
step by step — context management, plan mode, sub-agents, hooks, skills, worktrees,
workflows, and more.

## Install (one command)

```bash
git clone https://github.com/antxiaoxiao/claude-skill-learn-cc.git ~/.claude/skills/learn-cc
```

Then restart / reopen Claude Code and run:

```
/learn-cc
```

> If you don't use git, just download `SKILL.md` and place it at
> `~/.claude/skills/learn-cc/SKILL.md`.

## Usage

| Command            | What it does                  |
| ------------------ | ----------------------------- |
| `/learn-cc`        | Continue to the next lesson   |
| `/learn-cc status` | View overall progress         |
| `/learn-cc N`      | Jump to lesson N              |
| `/learn-cc reset`  | Reset progress                |

Your progress is stored privately on your own machine at
`~/.claude/learn-cc-progress.json` and is **not** part of this repo — everyone
starts fresh from Lesson 1.

## Updating

When the skill is updated, pull the latest version:

```bash
cd ~/.claude/skills/learn-cc && git pull
```

Your learning progress is untouched by updates.

## What's inside

A single self-contained `SKILL.md` — no scripts, no dependencies.

## License

MIT — share freely.
