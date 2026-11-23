# Workshop Prerequisites

## Common tools

Install the tools needed by your chosen scenario. Only Scenarios 2 and 5 require the workshop repository's starter files.

| Requirement | macOS install command | Windows install command |
|---|---|---|
| VS Code (Scenarios 1–3) | `brew install --cask visual-studio-code` | `winget install -e --id Microsoft.VisualStudioCode` |
| Copilot extensions in VS Code | `code --install-extension GitHub.copilot && code --install-extension GitHub.copilot-chat` | `code --install-extension GitHub.copilot && code --install-extension GitHub.copilot-chat` |
| Node.js 20.19+ (Scenarios 1–4) | `brew install node@20` | `winget install -e --id OpenJS.NodeJS.LTS` |
| Clone workshop repo (Scenarios 2 and 5) | `git clone https://github.com/pascalvanderheiden/sdd-mini-hack.git` | `git clone https://github.com/pascalvanderheiden/sdd-mini-hack.git` |
| Playwright CLI backup (recommended) | `npm install -g playwright && npx playwright install chromium` | `npm install -g playwright; npx playwright install chromium` |

## GitHub Copilot App setup

Scenarios 7 and 8 use the GitHub Copilot App. Follow the [official installation and sign-in guide](https://docs.github.com/en/copilot/get-started/quickstart-copilot-app). You need Git, a GitHub account, and a Copilot plan or your own model provider. Business and Enterprise users also need the GitHub Copilot App policy enabled.

| Platform | Download |
|---|---|
| macOS | [Apple silicon](https://gh.io/copilot-app-mac) · [Intel](https://gh.io/copilot-app-mac-intel) |
| Windows | [x64](https://gh.io/copilot-app-win64) · [ARM64](https://gh.io/copilot-app-win-arm) |
| Linux | [x64](https://gh.io/copilot-app-linux) · [ARM64](https://github.com/github/app/releases/latest/download/GitHub-Copilot-linux-arm64.AppImage) |

## Playwright MCP configuration

The workshop repository includes Playwright MCP configuration for its root workspace. When using a standalone project or opening a starter subfolder as the workspace, configure the client you use:

- **VS Code:** Add the following to the project's `.vscode/mcp.json`, merging it with any existing servers:

  ```json
  {
    "servers": {
      "playwright": {
        "command": "npx",
        "args": ["@playwright/mcp@latest"]
      }
    }
  }
  ```

- **Copilot CLI:** If Playwright is not already configured, run `copilot mcp add playwright -- npx "@playwright/mcp@latest"` once. This adds it to your user configuration; `copilot mcp list` shows configured servers.
- **GitHub Copilot App:** Open **Customize → MCP**, find and install Playwright, or add a custom local server with command `npx` and argument `@playwright/mcp@latest`. See the [App customization guide](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app#configuring-mcp-servers).

Playwright MCP runs on demand. See the [Playwright MCP setup guide](https://github.com/microsoft/playwright-mcp#getting-started) for other clients.

## Requirements per scenario

### Scenario 1: OpenSpec Todo

| Requirement | macOS install command | Windows install command |
|---|---|---|
| OpenSpec CLI | `npm install -g @fission-ai/openspec@latest` | `npm install -g @fission-ai/openspec@latest` |
| VS Code extension (`atman-dev.openspec-for-copilot`) | `code --install-extension atman-dev.openspec-for-copilot` | `code --install-extension atman-dev.openspec-for-copilot` |

### Scenario 2: Plan Mode Bookshelf

| Requirement | macOS install command | Windows install command |
|---|---|---|
| No extra tools | `# none` | `# none` |

### Scenario 3: Spec Kit COBOL

| Requirement | macOS install command | Windows install command |
|---|---|---|
| GnuCOBOL | `brew install gnu-cobol` | `wsl sudo apt-get update && wsl sudo apt-get install -y gnucobol` |
| Python 3.12+ | `brew install python@3.12` | `winget install -e --id Python.Python.3.12` |
| uv | `curl -LsSf https://astral.sh/uv/install.sh \| sh` | `powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://astral.sh/uv/install.ps1 \| iex"` |
| Spec Kit CLI | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` |
| VS Code extension (`alfredoperez.speckit-companion`) | `code --install-extension alfredoperez.speckit-companion` | `code --install-extension alfredoperez.speckit-companion` |

### Scenario 4: Squad Assistant

| Requirement | macOS install command | Windows install command |
|---|---|---|
| Copilot CLI | `brew install --cask copilot-cli` | `npm install -g @github/copilot@latest` |
| Squad CLI | `npm install -g @bradygaster/squad-cli` | `npm install -g @bradygaster/squad-cli` |
| OpenSpec CLI | `npm install -g @fission-ai/openspec@latest` | `npm install -g @fission-ai/openspec@latest` |

### Scenario 5: ETL Pipeline with Squad + Spec Kit

| Requirement | macOS install command | Windows install command |
|---|---|---|
| Node.js 22.20+ (skills installer) | `brew install node` | `winget install -e --id OpenJS.NodeJS.LTS` |
| GitHub Copilot CLI | `brew install --cask copilot-cli` | `npm install -g @github/copilot@latest` |
| Squad CLI | `npm install -g @bradygaster/squad-cli` | `npm install -g @bradygaster/squad-cli` |
| Docker Desktop (recommended) | `brew install --cask docker` | `winget install -e --id Docker.DockerDesktop` |
| colima (optional macOS alternative) | `brew install colima docker` then `colima start` | N/A (use Docker Desktop) |
| Docker Compose | Included with Docker Desktop / colima | Included with Docker Desktop |
| Python 3.12+ | `brew install python@3.12` | `winget install -e --id Python.Python.3.12` |
| uv | `curl -LsSf https://astral.sh/uv/install.sh \| sh` | `powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://astral.sh/uv/install.ps1 \| iex"` |
| Spec Kit CLI | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` |
| psql client (optional) | `brew install postgresql@16` | `winget install -e --id PostgreSQL.PostgreSQL` |

### Scenario 6: Angular → React Modernization with Squad + Spec Kit

| Requirement | macOS install command | Windows install command |
|---|---|---|
| Node.js 22.20+ (skills installer) | `brew install node` | `winget install -e --id OpenJS.NodeJS.LTS` |
| GitHub Copilot CLI | `brew install --cask copilot-cli` | `npm install -g @github/copilot@latest` |
| Squad CLI | `npm install -g @bradygaster/squad-cli` | `npm install -g @bradygaster/squad-cli` |
| Python 3.12+ | `brew install python@3.12` | `winget install -e --id Python.Python.3.12` |
| uv | `curl -LsSf https://astral.sh/uv/install.sh \| sh` | `powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://astral.sh/uv/install.ps1 \| iex"` |
| Spec Kit CLI | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` |
| Playwright CLI (backup) | `npm install -g playwright && npx playwright install chromium` | `npm install -g playwright; npx playwright install chromium` |

### Scenario 7: Shareable Balloon Message with Copilot and Wayfinder SDD

| Requirement | macOS install command | Windows install command |
|---|---|---|
| Issue tracker | GitHub Issues recommended; local files and GitLab are also supported | GitHub Issues recommended; local files and GitLab are also supported |
| Scenario repository | Create or use a GitHub repository with Issues enabled | Create or use a GitHub repository with Issues enabled |
| GitHub Copilot App | [Installation and sign-in](#github-copilot-app-setup) | [Installation and sign-in](#github-copilot-app-setup) |
| Matt Pocock skills | `npx skills@latest add mattpocock/skills --agent github-copilot` | `npx skills@latest add mattpocock/skills --agent github-copilot` |
| GitHub CLI | `brew install gh && gh auth login` | `winget install -e --id GitHub.cli; gh auth login` |
| Node.js 22.20+ (skills installer) | `brew install node` | `winget install -e --id OpenJS.NodeJS.LTS` |
| Playwright CLI (backup) | `npm install -g playwright && npx playwright install chromium` | `npm install -g playwright; npx playwright install chromium` |

### Scenario 8: Spec Kit · Snack Court

| Requirement | macOS install command | Windows install command |
|---|---|---|
| GitHub Copilot App | [Installation and sign-in](#github-copilot-app-setup) | [Installation and sign-in](#github-copilot-app-setup) |
| GitHub Copilot CLI | `brew install --cask copilot-cli` | `npm install -g @github/copilot@latest` |
| uv | `brew install uv` | `winget install -e --id astral-sh.uv` |

Sign in to GitHub Copilot and make sure your account can access the `github/spec-kit-copilot` marketplace. Install Specify CLI and the Spec Kit Canvas plugin using the [scenario guide](scenario-8-speckit-snack-court.md). This scenario does not require VS Code or a clone of the workshop repo.
