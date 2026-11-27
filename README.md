# AGENTS.md

The April 2026 agent mandate, retained as a provenance exhibit after the symlink moved elsewhere.

**Reviewed 2026-11-27** · 2026-04-22 → 2026-11-15 · 3 commits

- **What it is** — One unchanged rules file, a change ledger, and empty slots for device-specific forks
- **Focus** — Showing where house rules came from once the maintained base moved to GEMINI.md and opencode-setup
- **Learning outcome** — Verify borrowed rules mechanically with `grep -E '^## .* [←↔] '` instead of trusting memory
- **Innovation** — Every adapted heading carries `←` or `↔` with a section number, so borrowings stay auditable after merges
- **Build** — 207 days, 3 commits

## Screenshots / evidence

No captured visual surface — the repository stores prose only; nothing here renders or runs

## Run

Trial only — repoints the OpenCode load path:

```sh
ln -sfn ~/Desktop/agents-md/AGENTS.md ~/.config/opencode/AGENTS.md
```

## Details

- Fork naming is `<ROOT>.<device>-<YYYY-MM-DD>.md`; `archive/` starts empty
- Every lineage copy stays byte-identical in its own repo; this clone fronts the April line
- Merges are owner-gated and snapshot-first, so no source lineage is erased
