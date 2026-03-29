# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an educational project teaching **harness engineering for AI agents** through 12 progressive Python sessions and an interactive Next.js web platform. The core thesis: "The agent is the model. The harness is the code."

Harness = Tools + Knowledge + Observation + Action Interfaces + Permissions

## Commands

### Python Agents

```bash
pip install -r requirements.txt          # Install dependencies (anthropic, python-dotenv)
cp .env.example .env                     # Set ANTHROPIC_API_KEY
python agents/s01_agent_loop.py          # Run any session interactively
python agents/s_full.py                  # Run capstone (all mechanisms combined)
```

### Web Platform

All commands run from `web/`:

```bash
npm install           # Install dependencies
npm run dev           # Dev server at localhost:3000 (auto-runs extract first)
npm run build         # Production build (auto-runs extract first)
npx tsc --noEmit      # Type check only
```

The `extract` script (`web/scripts/extract-content.ts`) must run before dev/build — it parses `agents/*.py` and `docs/` to generate `web/src/data/generated/versions.json`, which feeds all frontend components.

## Architecture

### Python Sessions (agents/)

Each file (`s01`–`s12`, `s_full`) adds exactly one harness mechanism to the previous session:

| Session | Mechanism |
|---------|-----------|
| s01 | Core agent loop (`while stop_reason == "tool_use"`) |
| s02 | Multi-tool dispatch map + path sandboxing |
| s03 | TodoManager — planning with `.tasks/` JSON files |
| s04 | Subagent spawning with isolated `messages[]` context |
| s05 | On-demand skill loading from `skills/*/SKILL.md` |
| s06 | 3-layer context compression (micro, auto, archival) |
| s07 | Persistent task graph with dependency ordering |
| s08 | Background threads + notification queue |
| s09 | Named teammate agents with JSONL inboxes (`.team/inbox/`) |
| s10 | FSM-based team communication protocols |
| s11 | Autonomous task claiming (idle scan loop) |
| s12 | Git worktree isolation per task + event stream |
| s_full | All mechanisms composed together |

### Web Platform (web/)

Next.js 13+ App Router with multi-locale support (`src/app/[locale]/`). Three languages: `en`, `zh`, `ja`.

**Data flow:** `agents/*.py` + `docs/` → `extract-content.ts` → `versions.json` → React components

Key component directories:
- `src/components/simulator/` — Interactive agent loop simulator
- `src/components/diff/` — Session-to-session diff visualization
- `src/components/architecture/` — Message flow diagrams
- `src/components/timeline/` — Progression visualization

### Skills (skills/)

Skill definitions for s05 demonstrations. Each skill has a `SKILL.md` with injected content.

## CI

GitHub Actions (`.github/workflows/ci.yml`) runs `tsc --noEmit` + `npm run build` on the `web/` directory only. No Python test runner is configured.