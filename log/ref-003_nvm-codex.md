# Set up NVM and OpenAI Codex CLI on Linux (Zsh)

A practical setup guide for Zorin OS / Ubuntu-based Linux using **Zsh**.

This guide keeps Node.js/npm user-managed with NVM, avoids routine
`sudo npm` commands, and installs Codex CLI. It also explains that
**Codex no longer requires Node.js when installed with OpenAI's
standalone installer**.

> **Recommended approach:** Install NVM if you use Node.js tools in your
> development workflow. Install Codex with the standalone installer. Use
> the npm installation method only if you specifically prefer managing
> Codex through npm.

## 1. Check your current environment

Open a Zsh terminal and run:

``` zsh
echo "$SHELL"
zsh --version
command -v node
command -v npm
node --version
npm --version
```

If `node` and `npm` currently resolve to `/usr/bin` or another system
directory, that is okay. Do not remove the system installation just to
use NVM.

## 2. Install NVM

NVM is installed per user. It supports Zsh and normally adds its
initialization snippet to `~/.zshrc`.

Install the current NVM release using the official installer:

``` zsh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
```

The installer uses Bash to run the installation script; this does
**not** replace Zsh or change your login shell. It should detect Zsh and
configure `~/.zshrc`.

Reload Zsh:

``` zsh
source ~/.zshrc
```

Verify that NVM is available:

``` zsh
command -v nvm
nvm --version
```

`command -v nvm` should print `nvm`. Do not use `which nvm`: NVM is a
shell function, not a standalone executable.

### If NVM is not found

Check whether `~/.zshrc` contains the NVM initialization lines:

``` zsh
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

If they are missing, add them once to `~/.zshrc`, then reload it:

``` zsh
source ~/.zshrc
```

If the installer edited a different profile file, set
`PROFILE="$HOME/.zshrc"` and rerun the official installer.

## 3. Install Node.js LTS through NVM

Install the latest available Long-Term Support release:

``` zsh
nvm install --lts
```

Set the LTS version as the default for new terminal sessions:

``` zsh
nvm alias default 'lts/*'
```

Verify the active Node.js and npm:

``` zsh
node --version
npm --version
which node
which npm
```

The paths returned by `which` should be inside your home directory,
typically:

``` text
~/.nvm/versions/node/...
```

NVM manages its own Node.js and npm installation. The existing system
Node.js/npm can remain installed; NVM takes precedence in shells where
it is loaded.

### Important: avoid `sudo` with NVM-managed npm

When NVM is active, install global npm packages as your regular user:

``` zsh
npm install -g package-name
```

Do not use `sudo npm install -g ...` for packages managed by NVM. Also
check that `~/.npmrc` does not define a custom `prefix`, since that can
conflict with NVM:

``` zsh
cat ~/.npmrc 2>/dev/null
```

If you see a `prefix=...` setting that you added previously, remove that
setting before continuing. Do not delete unrelated `.npmrc`
configuration.

## 4. Install OpenAI Codex CLI

There are two supported installation approaches. Choose **one**.

### Option A --- Recommended: OpenAI standalone installer

The standalone installer does not require Node.js or npm:

``` zsh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

This is the simplest option and avoids npm global-package permissions
entirely.

After installation, open a new terminal if necessary, then verify:

``` zsh
codex --version
command -v codex
```

If `codex` is not found, follow the installer's PATH guidance or restart
the terminal. The installer may place the executable in a user-level bin
directory; make sure that directory is on your Zsh `PATH`.

### Option B --- Install Codex using NVM-managed npm

Use this if you prefer to manage Codex as a global npm package:

``` zsh
npm install -g @openai/codex
```

Do not add `sudo`.

Verify:

``` zsh
codex --version
command -v codex
```

The npm global executable directory for the active NVM Node version
should be on the PATH automatically when NVM is loaded.

## 5. Sign in with ChatGPT

Start Codex:

``` zsh
codex
```

On first launch, choose **Sign in with ChatGPT** and complete the
browser authentication flow.

You can also check the current authentication status with:

``` zsh
codex login status
```

Codex can also be configured for API-key authentication, but API usage
is billed separately from a ChatGPT subscription. Signing in with
ChatGPT uses the Codex access and limits available under the account's
plan.

## 6. Start Codex in a project

Move into a project directory before launching Codex:

``` zsh
cd ~/Projects/my-project
codex
```

Useful first steps inside Codex include:

-   Ask it to explain the project structure before making changes.
-   Ask it to inspect the repository and identify its build and test
    commands.
-   Use `/init` to create an `AGENTS.md` file with project-specific
    instructions.
-   Review proposed changes and test results before accepting them.

For important work, make a Git commit or other backup before asking an
agent to modify files.

## 7. Troubleshooting

### `nvm: command not found`

1.  Confirm that `~/.nvm/nvm.sh` exists.
2.  Confirm the NVM initialization snippet is in `~/.zshrc`.
3.  Run `source ~/.zshrc`, or close and reopen the terminal.
4.  Verify with `command -v nvm`.

### `npm` still points to `/usr/bin/npm`

NVM may not be loaded, or no NVM-managed Node version may be active:

``` zsh
source ~/.zshrc
nvm use --lts
which node
which npm
```

### npm reports `EACCES`

First check which npm is running:

``` zsh
which npm
npm config get prefix
```

If NVM is installed and active, the npm executable and prefix should
normally be under `~/.nvm`. Do not solve an NVM permission problem by
adding `sudo`; investigate why the system npm is being selected or why
the NVM directory has incorrect ownership.

### Codex command is not found

Check:

``` zsh
command -v codex
echo "$PATH"
```

If using the standalone installer, follow its PATH instructions and
restart the terminal. If using npm, make sure NVM is active and
reinstall the package without `sudo` if needed.

## 8. Quick verification checklist

Run these commands in a fresh Zsh terminal:

``` zsh
echo "$SHELL"
command -v nvm
nvm --version
node --version
npm --version
which node
which npm
codex --version
command -v codex
codex login status
```

Expected results:

-   The shell is Zsh.
-   `nvm` is available.
-   Node.js and npm resolve to the NVM directory if you chose to manage
    Node with NVM.
-   Codex is available on the PATH.
-   Codex reports the expected sign-in status.

## Official references

-   [NVM project and installation
    instructions](https://github.com/nvm-sh/nvm#installing-and-updating)
-   [Codex CLI documentation](https://learn.chatgpt.com/docs/cli)
-   [OpenAI Codex source repository and installation
    options](https://github.com/openai/codex)

------------------------------------------------------------------------

**Maintenance note:** Installation commands and supported versions can
change. Check the official NVM and Codex documentation before repeating
this setup on another machine.
