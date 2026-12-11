---
type: Note
created_at:
updated_at: 2026-12-01T20:32:21-06:00
ai_contribution: ai-assisted
tags:
  - Linux
  - Neovim
  - LazyVim
  - OpenCode
  - Codex
  - Development
status: active
---

# Portable Neovim, LazyVim, Codex, and OpenCode Setup (Linux)

A repeatable setup for a Zorin OS laptop and Linux tablet. Run the **machine-specific** steps once on each device. Keep the **shared configuration** in a Git repository so the editor setup stays consistent.

> **Version target (checked 1 December 2026):** install Neovim **0.12.7 or newer**. LazyVim currently requires Neovim 0.11.2+, but current CodeCompanion.nvim requires Neovim 0.12+. Ubuntu/Zorin's apt package can lag behind upstream, so this guide installs the official Neovim release archive directly. Verify the latest stable version on [Neovim's install page](https://neovim.io/doc/install/) before repeating this later.

## What belongs where

| Install/configure on each machine | Share through your dotfiles repository |
| --- | --- |
| Neovim binary, Git, curl, compiler and CLI tools | `~/.config/nvim/` (LazyVim plus CodeCompanion config) |
| LazyGit, Node.js/npm, Codex ACP, OpenCode | Optional shared editor preferences and keymaps |
| Sign-ins and API credentials | **Do not** commit tokens, `~/.codex/auth.json`, or machine-specific caches |

A synchronized Neovim config does not synchronize installed programs, credentials, plugin downloads, or project files. Install those separately on the laptop and tablet. Avoid syncing `~/.local/share/nvim`, `~/.cache/nvim`, or `~/.local/state/nvim` between different CPU architectures.

## 1. Machine setup: base packages

On each Zorin/Ubuntu-based device:

```bash
sudo apt update
sudo apt install -y git curl ca-certificates build-essential unzip xz-utils ripgrep fd-find fzf
```

Zorin/Ubuntu names the `fd` package `fd-find`, and the binary may be called `fdfind`. Check it with `command -v fdfind || command -v fd`. If your terminal says `fd` is missing but `fdfind` exists, add a user-local compatibility link:

```bash
mkdir -p "$HOME/.local/bin"
ln -sf "$(command -v fdfind)" "$HOME/.local/bin/fd"
```

Ensure `~/.local/bin` is on `PATH` (usually already true on recent Ubuntu/Zorin). Start a new terminal after changing shell startup files.

LazyVim also benefits from a [Nerd Font v3+](https://www.nerdfonts.com/) and a terminal with true-color and undercurl support. These are display recommendations, not hard requirements. A C compiler and `tree-sitter` CLI are used by current Treesitter parser installation; LazyVim may install the CLI through Mason if missing, but installing it through your preferred package manager or [Tree-sitter's official instructions](https://github.com/tree-sitter/tree-sitter/blob/master/cli/README.md) can avoid first-run delays.

## 2. Install official Neovim (not the old apt build)

First check architecture:

```bash
uname -m
```

Neovim publishes separate Linux archives for `x86_64` and `arm64`. The following uses the official **latest stable release** archive, sets the architecture from the machine, and installs it under `/opt`:

```bash
case "$(uname -m)" in
  x86_64) NVIM_ARCH=x86_64 ;;
  aarch64|arm64) NVIM_ARCH=arm64 ;;
  *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;;
esac

curl -LO "https://github.com/neovim/neovim/releases/latest/download/nvim-linux-${NVIM_ARCH}.tar.gz"
sudo rm -rf "/opt/nvim-linux-${NVIM_ARCH}"
sudo tar -C /opt -xzf "nvim-linux-${NVIM_ARCH}.tar.gz"
```

Add the matching binary directory to `PATH` (use `~/.zshrc` or `~/.bashrc` for your shell):

```bash
printf '\nexport PATH="/opt/nvim-linux-%s/bin:$PATH"\n' "$NVIM_ARCH" >> "$HOME/.zshrc"
```

If using Bash, change `.zshrc` above to `.bashrc`. Open a new terminal, then verify:

```bash
nvim --version | head -n 3
command -v nvim
```

Confirm the version is 0.12.7 or newer. If `nvim` still resolves to `/usr/bin/nvim`, correct `PATH` ordering or remove the old distro package only if you no longer need it. The official archive installation does not require removing apt's package.

For a stricter repeatable install, replace `latest` in the URL with a specific release tag after checking the [official releases](https://github.com/neovim/neovim/releases). Using `latest` intentionally installs the newest stable build on each machine, so two machines installed at different times can have different patch versions.

## 3. Install LazyGit (per machine)

This is the official GitHub release download approach you supplied. Run it on each machine. It detects the current release and maps ARM's `aarch64` name to GitHub's `arm64` asset name:

```bash
LAZYGIT_VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" | grep -Po '"tag_name": *"v\K[^"]*')
LAZYGIT_ARCH=$(uname -m | sed -e 's/aarch64/arm64/')
curl -Lo lazygit.tar.gz "https://github.com/jesseduffield/lazygit/releases/download/v${LAZYGIT_VERSION}/lazygit_${LAZYGIT_VERSION}_Linux_${LAZYGIT_ARCH}.tar.gz"
tar xf lazygit.tar.gz lazygit
sudo install lazygit -D -t /usr/local/bin/
rm -f lazygit lazygit.tar.gz
```

Check `lazygit --version`. The last installation command uses `sudo` to put it in `/usr/local/bin`, as in the supplied instructions. If the laptop/tablet is ARM 32-bit or another unsupported architecture, check the [LazyGit releases page](https://github.com/jesseduffield/lazygit/releases) for an asset that matches; this command assumes x86_64 or aarch64/arm64 Linux.

## 4. Install LazyVim

If you already have Neovim configuration, back it up rather than overwriting it. The commands below use the official starter path and preserve backups:

```bash
[ ! -d "$HOME/.config/nvim" ] || mv "$HOME/.config/nvim" "$HOME/.config/nvim.backup.$(date +%Y%m%d-%H%M%S)"
[ ! -d "$HOME/.local/share/nvim" ] || mv "$HOME/.local/share/nvim" "$HOME/.local/share/nvim.backup.$(date +%Y%m%d-%H%M%S)"
[ ! -d "$HOME/.local/state/nvim" ] || mv "$HOME/.local/state/nvim" "$HOME/.local/state/nvim.backup.$(date +%Y%m%d-%H%M%S)"
[ ! -d "$HOME/.cache/nvim" ] || mv "$HOME/.cache/nvim" "$HOME/.cache/nvim.backup.$(date +%Y%m%d-%H%M%S)"

git clone https://github.com/LazyVim/starter "$HOME/.config/nvim"
rm -rf "$HOME/.config/nvim/.git"
nvim
```

Wait for the first plugin installation to finish, then run `:LazyHealth` inside Neovim. The LazyVim starter is the base configuration; later you will put the CodeCompanion plugin spec in `~/.config/nvim/lua/plugins/`.

## 5. Install Node.js/npm (per machine, for Codex ACP)

The official `codex-acp` distribution is an npm package. Install a supported Node.js LTS release and npm on each machine using the [official Node.js download instructions](https://nodejs.org/en/download/package-manager/). On Ubuntu-based distributions, distro `nodejs` packages may be old, so use the official Node.js instructions or a version manager rather than assuming `apt install nodejs npm` is recent enough.

Verify:

```bash
node --version
npm --version
```

If you use npm global packages without root, configure an npm user prefix as described in [npm's official EACCES guidance](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally/). Ensure that prefix's `bin` directory is on `PATH` before proceeding.

## 6. Install the agents (per machine)

### OpenAI Codex ACP adapter

Install the ACP server package from the Agent Client Protocol project:

```bash
npm install --global @agentclientprotocol/codex-acp
```

Verify it is discoverable by Neovim:

```bash
command -v codex-acp
codex-acp --help
```

The adapter starts Codex through ACP; it is not the same as launching the normal `codex` terminal UI. Follow the adapter's prompt to authenticate, or use an existing Codex sign-in if supported. See the [codex-acp repository README](https://github.com/agentclientprotocol/codex-acp) for current authentication requirements and options. Keep credentials local and private.

### OpenCode

Use OpenCode's official installer, separately on each device:

```bash
curl -fsSL https://opencode.ai/install | bash
```

Open a new terminal and verify:

```bash
opencode --version
command -v opencode
```

Launch `opencode` once and configure a provider using `/connect` in its TUI. OpenCode has its own config and credentials under `~/.config/opencode/`; treat those as machine-local unless you intentionally manage a safe shared config. See [OpenCode's installation and provider docs](https://opencode.ai/docs/).

For CodeCompanion, the ACP command is `opencode acp`; you do not need a separate OpenCode ACP bridge. Confirm the command works with `opencode acp` (it waits for the ACP client, so stop it with Ctrl-C if testing interactively).

## 7. Shared configuration: add CodeCompanion to LazyVim

Create `~/.config/nvim/lua/plugins/codecompanion.lua` with this plugin specification:

```lua
return {
  {
    "olimorris/codecompanion.nvim",
    version = "v20.4.0",
    dependencies = {
      "nvim-lua/plenary.nvim",
      "nvim-treesitter/nvim-treesitter",
    },
    opts = {
      interactions = {
        chat = {
          adapter = "codex", -- switch to "opencode" when desired
        },
      },
      adapters = {
        acp = {
          codex = function()
            return require("codecompanion.adapters").extend("codex", {
              defaults = {
                auth_method = "chat-gpt",
              },
            })
          end,
        },
      },
    },
  },
}
```

This pins CodeCompanion to v20.4.0 and sets the Codex ACP adapter's `auth_method` to `chat-gpt`, so Codex uses ChatGPT account authentication. The built-in ACP adapters launch `codex-acp` and `opencode acp`; both executables must be on Neovim's `PATH`. If changing the version pin, consult the [installation and ACP adapter docs](https://codecompanion.olimorris.dev/configuration/adapters-acp) and review the release notes, since newer releases may change requirements or configuration.

Restart Neovim and let Lazy install the plugin. Run `:checkhealth codecompanion`. To choose the other agent, change `adapter` to `"opencode"` and restart, or use CodeCompanion's adapter selection UI/commands documented in its [getting started guide](https://codecompanion.olimorris.dev/getting-started).

The example explicitly selects `chat-gpt` for ChatGPT sign-in. To use `OPENAI_API_KEY` instead, change `auth_method` to `api-key`; do not put a real API key in this tracked file. Check the live [Codex ACP adapter instructions](https://codecompanion.olimorris.dev/configuration/adapters-acp#setup-codex) if auth options change with a later adapter version.

## 8. Make configuration portable between laptop and tablet

Choose one of these approaches:

1. **Private Git repository (recommended):** commit only `~/.config/nvim` and sync it to each device. Keep secrets and machine caches out.
2. **Dotfile manager:** use GNU Stow or a similar tool to link a tracked Neovim config into `~/.config/nvim`.

After the initial LazyVim install on the second device, replace its config directory with a clone of your own dotfiles repository (back up any existing one first). Then run `nvim` and let plugins install locally. Repeat the per-device tool and agent install sections above.

Do not commit credentials. Codex authentication is stored in the local Codex account/config area; OpenCode stores provider credentials separately. Prefer each agent's built-in browser/account sign-in where available. If using API keys, use a local secret manager or shell environment configured outside the shared repository. Never paste a key into this guide or a Lua config committed to Git.

## 9. Verification checklist

On **each** machine, check the programs are visible in the same terminal session that launches Neovim:

```bash
nvim --version | head -n 1
lazygit --version
rg --version | head -n 1
fd --version
node --version
npm --version
codex-acp --help
opencode --version
```

Then:

1. Run `nvim` and `:LazyHealth`.
2. Run `:checkhealth codecompanion`.
3. Open a project directory **and a file** (for example `nvim .` then select a file, or `nvim path/to/file`). Starting in an empty directory can leave project-aware tools without useful context.
4. Start a CodeCompanion chat with the Codex adapter. Confirm it authenticates and responds.
5. Change the configured adapter to `opencode`, restart, and confirm OpenCode responds after `/connect` has configured a provider.
6. Open LazyGit from a Git repository using your configured LazyVim key binding (default LazyVim Git UI keymaps may change; `:LazyGit` is available when the plugin integration is loaded).

## 10. Troubleshooting

- **`nvim --version` is still 0.9.x:** run `command -v nvim`; put `/opt/nvim-linux-ARCH/bin` before `/usr/bin` in your shell `PATH`, start a fresh terminal, then check again.
- **A device downloads the wrong Neovim archive:** `uname -m` should be `x86_64` or `aarch64`/`arm64`. Use the matching official asset.
- **`fd` missing although `fd-find` is installed:** on Ubuntu/Zorin, create the `fd` symlink shown above and ensure `~/.local/bin` is on `PATH`.
- **`codex-acp` or `opencode` not found from Neovim:** the app may have been launched from a desktop icon with a different `PATH`. Launch Neovim from a terminal to compare; update the desktop environment's path or use a full command path in a custom adapter.
- **Codex ACP authentication fails:** verify `codex-acp --help`, use the latest CodeCompanion ACP docs for the supported auth method (`chat-gpt` spelling may matter), and authenticate each device independently. Never copy the laptop's auth file to the tablet.
- **OpenCode starts but has no model:** run `opencode`, use `/connect`, and complete provider setup. OpenCode and Codex have separate authentication.
- **Plugin doesn't appear:** confirm the spec is at `~/.config/nvim/lua/plugins/codecompanion.lua`, run `:Lazy`, sync/update, restart, and check `:messages`.
- **Treesitter parser compilation fails:** confirm `build-essential` is installed and consult `:checkhealth nvim-treesitter`; install the required `tree-sitter` CLI if the health output requests it.
- **CodeCompanion reports an unsupported Neovim:** upgrade Neovim first. Current CodeCompanion requires 0.12 or later.
- **Agent works in terminal but not in CodeCompanion:** verify the binary is on the launch environment's `PATH`, then inspect `:checkhealth codecompanion` and CodeCompanion's ACP logs/debug output.

## Official references

- [Neovim installation](https://neovim.io/doc/install/)
- [Neovim stable releases](https://github.com/neovim/neovim/releases)
- [LazyVim requirements](https://www.lazyvim.org/)
- [LazyVim installation](https://www.lazyvim.org/installation)
- [CodeCompanion installation](https://codecompanion.olimorris.dev/installation)
- [CodeCompanion ACP adapters](https://codecompanion.olimorris.dev/configuration/adapters-acp)
- [Codex ACP source and README](https://github.com/agentclientprotocol/codex-acp)
- [OpenCode installation and docs](https://opencode.ai/docs/)
- [OpenCode ACP protocol](https://opencode.ai/docs/cli/acp/)
- [LazyGit releases](https://github.com/jesseduffield/lazygit/releases)
