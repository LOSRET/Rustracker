# CLAUDE.md

Claude Code entry point for Rustracker. All repository rules, commands, module responsibilities, benchmarks, CLI flags, API/MCP endpoints, and CI workflows are maintained in a single source of truth:

- **Development instructions:** [AGENTS.md](./AGENTS.md)
- **Linux production install runbook:** [agent-install.md](./agent-install.md)

## Quick Non-Negotiables

Read [AGENTS.md](./AGENTS.md) before making non-trivial edits. Key rules:

- No `.unwrap()`, `.expect()`, or panicking shortcuts in `src/` outside `#[cfg(test)]`.
- Run `cargo fmt --check`, `cargo clippy --lib --tests -- -D warnings`, and `cargo test` (+ `--no-default-features`) before committing Rust changes; run frontend lint/typecheck/format/build before committing `frontend/` changes.
- Keep edits surgical; never guess library/crate APIs from memory.
- `.githooks/post-commit` auto-pushes after commit (enable with `git config core.hooksPath .githooks`). Small changes commit directly; large changes go on a branch + `gh pr create`.
- Never print or commit `RUSTRACKER_ADMIN_TOKEN`.
