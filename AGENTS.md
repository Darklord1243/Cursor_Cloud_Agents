# AGENTS.md

## Cursor Cloud specific instructions

This is an empty bootstrap repository (`Darklord1243/Cursor_Cloud_Agents`). It contains only a `README.md` — no application code, dependencies, services, or build configuration exist yet.

### Environment

- **Node.js**: v22 (via system install)
- **Python**: 3.12
- **Git**: 2.43

### Current state

- No package manager lockfiles, no `package.json`, no `requirements.txt`, no `Makefile`.
- No lint, test, or build commands are available.
- No services to start.

### When code is added

Once application code is added to this repo, future agents should:

1. Re-assess the tech stack from lockfiles and config (e.g. `package.json`, `pyproject.toml`, `Cargo.toml`).
2. Update the VM update script via `SetupVmEnvironment` to install the appropriate dependencies.
3. Update this file with service startup instructions, lint/test/build commands, and any non-obvious caveats.
