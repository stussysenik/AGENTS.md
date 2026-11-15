# AGENTS.md

The original Artisan-MTS mandate for agent sessions (April 2026), versioned.
Kept for its good bones — sections that didn't survive the rewrites — and for
provenance. It is not a load path anymore.

## Roles

- `AGENTS.md` — the April 2026 mandate, unchanged since import.
- `CHANGELOG.md` — what changed and when.
- `archive/` — dated full snapshots of device-specific forks
  (`AGENTS.<device>-<YYYY-MM-DD>.md`). Same convention as the sibling repos;
  empty until a device needs its own whole file.

## Wiring (nothing loads this file today)

On seniks-MacBook-Air, OpenCode loads `~/.gemini/GEMINI.md` via the
`~/.config/opencode/AGENTS.md` symlink; Gemini sessions load the same file.
`stussysenik/GEMINI.md` (August 2026 mandate) is the maintained canonical
base; `stussysenik/opencode-setup` holds the OpenCode-native Rules base and
the machinery (goal plugin, skills sync, per-device docs).

To trial this ancestor in OpenCode anyway: repoint the symlink
(`ln -sfn ~/Desktop/agents-md/AGENTS.md ~/.config/opencode/AGENTS.md`) — but
it is a behavior change, so trial it per project first, not globally.

## Change protocol

Owner-controlled. Propose, quote the exact diff, wait for yes, edit, commit.
An uncommitted change is stale, not saved.

## Status — archival (2026-11-15)

Ancestor lineage: `AGENTS.md` (2026-04) → `GEMINI.md` (2026-08) →
consolidation candidates in `stussysenik/opencode-setup` and
`stussysenik/CLAUDE.md` (2026-11). Content here is intentionally frozen;
port anything good out of it by proposal into the maintained base, never by
editing this file in place.
