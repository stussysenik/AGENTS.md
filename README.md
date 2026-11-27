# agents-md

Dated snapshots of an April 2026 agent mandate, kept after the rule file stopped loading anywhere.

**Reviewed 2026-11-27** · 2026-04-22 → 2026-11-15 · 3 commits

- **What it is** — A frozen copy of the first Artisan-MTS instruction file, with a change ledger and dated device forks
- **Focus** — Keeping an obsolete rule set readable for provenance after newer mandates replaced it
- **Learning outcome** — Trace which rule survived three rewrites by reading one file and its archive
- **Innovation** — The root stays the moving frontier while `archive/` never advances; merges snapshot first, then edit
- **Build** — 207 days, 3 commits

## Screenshots / evidence

No captured visual surface — a Markdown archive with no renderer, UI, or executable surface

## Run

Trial only — repoints the OpenCode load path:

```sh
ln -sfn ~/Desktop/agents-md/AGENTS.md ~/.config/opencode/AGENTS.md
```

## Details

- Wiring today resolves to `~/.gemini/GEMINI.md` through the `~/.config/opencode/AGENTS.md` symlink
- Lineage: AGENTS.md (2026-04) → GEMINI.md (2026-08) → consolidation in opencode-setup and CLAUDE.md
- Change protocol: propose, quote the exact diff, wait for yes, edit, commit
