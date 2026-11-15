# Changelog

## 2026-11-15 — v1.2.0

- Added the lineage & archive policy to README (keep every copy; root file =
  lineage frontier; deterministic `←`/`↔` source tags for merged sections;
  merges are owner-gated and snapshot-first). No mandate content changed.

## 2026-11-15 — v1.1.0

- Docs only; `AGENTS.md` content unchanged since import.
- Added README (roles, not-wired status, lineage, change protocol) and the
  `archive/` dated-snapshot convention (`archive/AGENTS.<device>-<YYYY-MM-DD>.md`),
  mirroring `stussysenik/GEMINI.md` and `stussysenik/CLAUDE.md`.
- Recorded: this file is not in any load path. OpenCode on
  seniks-MacBook-Air rides `~/.gemini/GEMINI.md` (now a symlink into the
  `stussysenik/GEMINI.md` clone at `~/Desktop/gemini-md`).
- Kept for later mining, not deletion. The April mandate still carries:
  Fail-Closed on missing paths (vs the later Robust Path Recovery),
  95%-confidence-before-code interview, first-principles + read-the-actual-lines
  discovery, `rg`/static-analysis/LSP tooling with mechanical proof
  preferred over intuition, terminal-verified success claims, red/green repro
  for bug fixes, build/typecheck/lint/tests before handoff, doc-update duty
  when a change invalidates agent-facing docs.

## 2026-04-22 — v1.0.0

- Initial `AGENTS.md` mandate imported (3,437 bytes).
