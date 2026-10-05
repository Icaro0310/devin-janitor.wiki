# devin-janitor

Session lifecycle janitor: export first, classify in tiers, delete only the safe tiers, retry locked files, vacuum only when Devin is closed — so `sessions.db` and `acp-messages/` never bloat.

## Why it exists

Local stores grow forever unless something prunes them. Janitor does it safely: nothing is deleted before export, nothing is vacuumed while Devin holds the file.

## Install

```bash
pipx install devin-janitor
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-janitor scan` | classify sessions into tiers |
| `devin-janitor run` | export-then-delete the safe tiers |
| `devin-janitor pending` | show what's queued |

## What it touches

**Reads:** `sessions.db`, `acp-messages/`.
**Writes:** exports, then deletes classified-safe tiers. `run --dry` previews everything.

## Limitations

- Deletion is permanent after the safety tiers — keep a `devin-backup` snapshot first.
- Vacuum requires Devin closed; it refuses otherwise.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
