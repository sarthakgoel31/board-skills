# Board Skills

Claude Code skills for [Board](https://tasks.sarthakgoel.cv) — a personal task dashboard with team collaboration, schedule visualization, and AI-powered automation.

## What's included

| Skill | Description |
|-------|-------------|
| `board-proposals` | Auto-push task proposals from Claude Code to your Board dashboard |

## Quick Setup

1. Sign up at [tasks.sarthakgoel.cv](https://tasks.sarthakgoel.cv)
2. Click **Set up automation** in the Automate tab
3. Paste the command in your terminal

That's it. Your Claude Code skills (`/morning-coffee`, `/pulse-check`, etc.) will now push proposals to your board.

## Manual Setup

```bash
curl -sL https://tasks.sarthakgoel.cv/api/setup-script | API_KEY="YOUR_KEY" BOARD_URL="https://tasks.sarthakgoel.cv" bash
```

## How it works

The setup script installs a Claude Code skill at `~/.claude/skills/board-proposals.md` and a config file. When you run planning commands in Claude Code, they POST proposals to your board's API.

## Features

- Task board with kanban, list, team, and completed views
- Google Calendar ICS sync
- Schedule with drag-to-move time blocks
- Team collaboration with cross-user task sync
- XP, streaks, and gamification
- Dark/light themes

---

Built by [@sarthakgoel31](https://github.com/sarthakgoel31)
