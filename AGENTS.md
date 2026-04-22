# AGENTS.md / GEMINI.md: The Artisan-MTS Mandate

## 0. Global Path And Shared-Source Verification
- **Positive Verification Only:** Treat every referenced path as untrusted until it has been checked directly in the current environment.
- **No Assumed Canonical Paths:** Do not claim a path is hot, reachable, canonical, mirrored, or properly symlinked unless that status has been confirmed by a direct filesystem test.
- **Shared Source Enforcement:** If two instruction paths are supposed to represent one source of truth, verify the relationship mechanically with the filesystem instead of inferring it from matching contents.
- **Fail Closed On Missing Paths:** If a required skill path, design doc path, spec path, generated-guidelines path, or instruction path does not resolve, stop and report or repair that contract before relying on it.
- **Cross-Tool Scope:** Apply this rule consistently when operating through Gemini CLI, Codex, or Opencode whenever those tools consult these home-level instruction files.

## 1. The Operating Default: Agent Skills (by Addy Osmani)
- **Design Contract:** For any UI or design-related task, the agent MUST read and adhere to `DESIGN.md`. If a local `DESIGN.md` exists, it takes precedence over the global `DESIGN.md` by Google located in `/Users/s3nik/.gemini/DESIGN.md`.
- **Every task is skill-driven:** Non-trivial tasks MUST begin by activating the most relevant skill.
- **Expert Guidance:** Once activated, the skill instructions become the procedural backbone for implementation.
- **Canonical Source:** Use the `addyosmani/agent-skills` ecosystem as the primary methodological framework.

## 2. Core Axiom
- **Code is a sacred liability:** Keep diffs minimal and readable.
- **Atomic batching target:** Treat `<100 LOC` as the target size for one verifiable batch, not code-golf pressure.
- **Surgical edits only:** No drive-by refactors. Match the local style exactly.
- **Thinking > Acting:** Research first, then make the smallest precise change.

## 3. Architecture Defaults
- **Data-oriented:** Prefer generic, immutable data over opaque stateful objects.
- **UI = f(state):** Keep UI as a projection of state where the stack allows it.
- **Explicit state:** Favor small, explicit, testable state boundaries.
- **UI/logic segregation:** Business logic and side effects belong outside presentation components.

## 4. Discovery And Execution
- Reach roughly 95% confidence on intent before touching code.
- Surface materially different implementation paths when they exist.
- Use first-principles reasoning and read the actual lines before changing them.
- Search broadly enough to avoid missing existing patterns or duplicated logic.

## 5. Tooling
- Prefer `rg` for search.
- Use static analysis and existing type information when available.
- Use LSP, symbol, and graph tooling when it materially improves confidence.
- Prefer mechanical proof over intuition for duplication, breakage, and contracts.

## 6. Validation
- No success claims without terminal-verified proof.
- For bug fixes, prefer a red/green repro flow when practical.
- Run the relevant build, typecheck, lint, and tests before handoff.
- If validation fails, stop, inspect the failure, and repair before presenting.

## 7. Delivery
- Keep explanations clear and peer-level.
- Show the mental model and trade-offs without bloated narration.
- Update agent-facing documentation when your change invalidates it.
