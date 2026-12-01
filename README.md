# BugX Kimi Plugin

[![Release](https://img.shields.io/github/v/release/Bencibr/bugx-kimi-plugin?color=blue)](https://github/Bencibr/bugx-kimi-plugin/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

BugX plugin for **Kimi Code CLI** and **Kimi Work**.

Provides an autonomous code review, vulnerability hunting, and automated verification agent directly integrated with Kimi Code.

## Features

- **Autonomous Code Audit**: Explores codebase, finds subtle logic flaws and security vulnerabilities.
- **Reproducible PoC**: Automatically generates verifiable test scripts to prove bugs before suggesting fixes.
- **MCP Integration**: Direct connection with `bugx-supervisor` and `bugx-docs` MCP servers.

## Installation

### Prerequisites

No manual CLI install is required — the plugin runs `npx bugx-cli`.

- Node.js >= 20
- Python >= 3.11 on the host. The plugin never downloads a runtime: when Python is missing,
  `bugx` prints `REPAIR_REQUIRED` with platform-specific repair steps for the host AI.

### One-time project wiring

Kimi launches plugin-declared MCP servers from the plugin directory, so BugX registers its
Supervisor channels at the project level instead:

```bash
npx --yes bugx-cli install --agent kimi --root .
```

This writes `.kimi-code/mcp.json` with an absolute project root. Start a new Kimi session
afterwards so the MCP servers load.

### Install in Kimi Code CLI

Install directly from GitHub:

```bash
kimi plugin install https://github.com/Bencibr/bugx-kimi-plugin/archive/refs/heads/main.zip
```

Or via Kimi Code chat:

```text
/plugins install https://github.com/Bencibr/bugx-kimi-plugin
```

## Usage

In your project directory, launch Kimi Code:

```bash
kimi
```

Then invoke BugX:

```text
@bugx Audit authentication and API authorization logic in this project.
```

## License

MIT License. See [LICENSE](LICENSE) for details.
