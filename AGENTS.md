# AGENTS.md

## Cursor Cloud specific instructions

This repository (`quick-switch`) is described as a "MacOS quick switch window" utility. As of the initial commit, the repository contains only a `README.md` — no source code, dependencies, build system, or tests exist yet.

### Current state

- **No dependencies** to install (no `package.json`, `Cargo.toml`, `requirements.txt`, etc.).
- **No services** to start.
- **No tests** to run.
- **No build commands** available.

### Notes for future agents

- Once source code is added, update this file with setup instructions, dependency installation, and test/build/run commands.
- The update script (`SetupVmEnvironment`) is currently a no-op (`echo "No dependencies to install"`). Update it when dependencies are introduced.
