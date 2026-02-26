# AGENTS.md

## Cursor Cloud specific instructions

This repository is currently an empty scaffold (single `README.md`, no source code or dependencies). There are no services to start, no tests to run, and no build steps.

### Available tools in the environment

- **Git**: 2.43.0
- **Node.js**: v22 (managed via nvm)
- **Python**: 3.12
- **npm / pnpm**: available via nvm

### Notes for future agents

- When source code and dependencies are added, update the VM setup script (`SetupVmEnvironment`) accordingly to install them.
- If a `package.json`, `requirements.txt`, `pyproject.toml`, or similar is added, the update script should run the corresponding install command (`npm install`, `pip install -r requirements.txt`, etc.).
- No lint, test, or build commands exist yet — add instructions here when they are introduced.
