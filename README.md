<p align="center">
  <img src=".github/assets/readme/hero.png" alt="adevcontainer — dev containers on Apple container" width="960">
</p>

<h1 align="center">adevcontainer</h1>

<p align="center">
  <strong>Apple Dev Container CLI</strong> — native Swift CLI for <code>devcontainer.json</code> on Apple <a href="https://github.com/apple/container"><code>container</code></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-8bd5a5" alt="MIT license"></a>
  <a href="https://github.com/wcgomes/apple-devcontainers/actions/workflows/ci.yml"><img src="https://github.com/wcgomes/apple-devcontainers/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/wcgomes/apple-devcontainers"><img src="https://img.shields.io/badge/synthetic%20tests-1279%20passed%2C%200%20skipped-8bd5a5" alt="Synthetic tests: 1279 passed, 0 skipped"></a>
  <a href="https://github.com/wcgomes/apple-devcontainers/releases"><img src="https://img.shields.io/badge/downloads-296%2B-8bd5a5" alt="Downloads: 296+"></a>
  <a href="https://github.com/wcgomes/apple-devcontainers/releases/tag/v0.11.1"><img src="https://img.shields.io/badge/release-v0.11.1-8bd5a5" alt="Latest release: v0.11.1"></a>
</p>

<p align="center">
  Use <code>up</code> with an existing checkout, or <code>clone</code> to keep the repository in a named volume for faster I/O.<br>
  Work from your terminal, an AI agent or VS Code.
</p>

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/assets/readme/up.gif" alt="adevcontainer up resolves the devcontainer config, pulls the base image, and creates and starts a container named hello-dev">
      <h3>From checkout to dev container</h3>
      Resolve <code>devcontainer.json</code>, pull the image, and start a dev container.
    </td>
    <td width="50%" valign="top">
      <img src=".github/assets/readme/exec.gif" alt="adevcontainer exec opens an interactive shell inside hello-dev and runs whoami, pwd and git --version as vscode in /workspaces/hello-dev">
      <h3>A real shell inside the container</h3>
      Open a shell or run a command; workspace and Git credentials are ready.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/assets/readme/plugin.gif" alt="container dev doctor passes and container dev exec --name hello-dev -- uname -sm prints Linux aarch64 through Apple's container CLI">
      <h3>Also an Apple container plugin</h3>
      Every command also works as <code>container dev &lt;command&gt;</code> through Apple's CLI.
    </td>
    <td width="50%" valign="top">
      <img src=".github/assets/readme/lifecycle.gif" alt="adevcontainer stop stops hello-dev and adevcontainer start brings it back to Ready">
      <h3>Stop and resume</h3>
      Keep the container between sessions. <code>start</code> brings it back, ready to use.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/assets/readme/doctor.gif" alt="adevcontainer doctor reports PASS with the container binary path, version 1.8.0, and running status">
      <h3>Know the runtime is ready</h3>
      <code>doctor</code> checks Apple <code>container</code> availability, version, and status.
    </td>
    <td width="50%" valign="top">
      <img src=".github/assets/readme/inspect.gif" alt="adevcontainer inspect prints JSON metadata for hello-dev including config path, container id, name, image and labels">
      <h3>Inspect what is running</h3>
      See identity, state, labels, and workspace details for a managed container.
    </td>
  </tr>
</table>

### Also nice to have

- **Clone into a volume.** `adevcontainer clone <git-url>` keeps the source in a named volume for faster I/O.
- **VS Code when you want it.** `--vscode` opens a new window on the remote workspace and gates `postAttachCommand`.
- **Your Git login.** Automatic host Git credentials, plus SSH agent forwarding for local remotes.
- **Recovery built in.** In a TTY, edit and retry a broken `devcontainer.json` without starting over.

For implementation details and behavior beyond this quick reference, see the [technical documentation](wiki/index.md).

## Requirements

- macOS 26+ on Apple Silicon
- Apple [`container`](https://github.com/apple/container), installed separately

## Install

### Homebrew (recommended)

```bash
brew install wcgomes/tap/adevcontainer
sudo adevcontainer plugin --install
```

Run `sudo adevcontainer plugin --install` once after install, and again only after upgrading Apple `container`. `brew upgrade adevcontainer` does not require `plugin --install` again when the plugin symlink already targets `$(brew --prefix)/opt/adevcontainer/bin/adevcontainer`.

### Release binary

Download `adevcontainer-macos-arm64.tar.gz` and `adevcontainer-macos-arm64.tar.gz.sha256` from [GitHub Releases](https://github.com/wcgomes/apple-devcontainers/releases), then run:

```bash
shasum -a 256 -c adevcontainer-macos-arm64.tar.gz.sha256
tar xzf adevcontainer-macos-arm64.tar.gz
sudo mv adevcontainer /usr/local/bin/ # or move it to another directory on PATH
sudo adevcontainer plugin --install    # sudo when the plugin destination requires elevation
```

Verify the installation and Apple `container` setup:

```bash
adevcontainer doctor
```

To build from source, follow [CONTRIBUTING.md](CONTRIBUTING.md).

## Quick start

Your project must contain `.devcontainer/devcontainer.json` or `.devcontainer.json`.

### Use a local checkout

From the project directory:

```bash
adevcontainer up
adevcontainer exec
```

> **Tip:** Apple Containers works differently from other container runtimes: it uses a lightweight VM per container instead of sharing one super VM, but its default resources can be low or insufficient for dev containers; if a container is unresponsive, consider setting `hostRequirements` in `devcontainer.json`.

To use another local directory, run `adevcontainer up -w <path>`.

### Clone into a named volume

You do not need a local checkout. Use an HTTPS or SSH Git URL:

```bash
adevcontainer clone https://github.com/org/repo.git
adevcontainer exec
```

The cloned source remains in a named volume. You can work, commit, and push from inside the container.
If bring-up fails after the config-only fetch, the CLI retains that checkout for recovery. On a
TTY it offers to open and retry the config; in automation, edit the printed path and run the exact
`adevcontainer clone <git-url> --resume <config-dir>` command.

## Apple container plugin

After `adevcontainer plugin --install`, every command also works as `container dev <subcommand>`. PATH `adevcontainer` remains valid. `plugin --uninstall` removes only the plugin `bin/dev` link and `config.toml`.

Apple must be running to dispatch plugins:

```bash
container system start
```

Examples:

```bash
container dev up
container dev exec
container dev list
container dev doctor
```

Apple upgrades wipe the plugin directory. PATH `adevcontainer` survives. Restage with PATH `adevcontainer plugin --install` (`sudo` when the destination requires elevation), again only after upgrading Apple `container`. `brew upgrade adevcontainer` does not require restage when the symlink already targets the Homebrew opt path.

## Commands

### Interactive picker

The `start`, `exec`, `stop`, `delete`, `purge`, `rebuild`, and `inspect` commands open an interactive picker (picklist) in an interactive TTY when `--name` is not provided and multiple managed containers exist. In a non-interactive terminal, `--name <name>` is required in this case. When `--name` is not provided and exactly one managed container exists, it is selected automatically (selection is not scoped to the current directory); `delete` and `rebuild` then ask for confirmation in an interactive TTY (default no). `rebuild --json`, non-interactive runs, and `--name` skip that prompt. `purge` always confirms in an interactive TTY, including with `--name`; non-interactive runs proceed without a prompt.

| Command | Purpose |
| --- | --- |
| `adevcontainer doctor` | Check Apple `container` readiness |
| `adevcontainer plugin --install` | Link the Apple CLI plugin (`bin/dev` absolute symlink and `config.toml`) |
| `adevcontainer plugin --uninstall` | Remove plugin `bin/dev` and `config.toml` only |
| `adevcontainer up [-w <path>] [--vscode]` | Create or start a dev container from a local folder |
| `adevcontainer clone <git-url> [--vscode] [--resume <config-dir>]` | Clone a repository into a named volume and start its dev container |
| `adevcontainer exec [-it] [--name <name>] [--] [cmd…]` | Open a shell or run a command in a running managed container |
| `adevcontainer list [--json]` | List managed dev containers |
| `adevcontainer start [--name <name>] [--vscode] [--json]` | Start a managed container; prepare or repair automatic Git credentials, including running reuse |
| `adevcontainer stop [--name <name>]` | Stop a container by name or with the interactive picker |
| `adevcontainer inspect [--name <name>]` | Inspect a container by name or with the interactive picker |
| `adevcontainer delete [--name <name>]` | Remove a container, keeping its managed volumes |
| `adevcontainer purge [--name <name>]` | Remove a container, its managed volumes, and the image; confirms on an interactive TTY |
| `adevcontainer rebuild [--name <name>] [--vscode]` | Rebuild a managed container from its current configuration |
| `adevcontainer help [<command>]` | Show main usage or per-command help |
| `adevcontainer version [--version]` | Print the CLI version |

### Automatic Git credentials

Use your existing host Git login for HTTP(S) repositories inside your dev
container, without a separate container login. Setup is automatic during `up`,
`clone`, `start`, and `rebuild`, before the in-container clone or lifecycle hooks.

Keep your host login valid. If authentication stops working, sign in again on
the host and run `adevcontainer up` or `adevcontainer start` to repair the
connection—even when the container is already running.

For local SSH Git remotes, fresh `up` and bind-mode `rebuild` automatically forward
your host SSH agent when `SSH_AUTH_SOCK` points to a socket; HTTPS-only workspaces
do not automatically expose it. If forwarding is unavailable in an existing
container, run `adevcontainer rebuild --name <name>` to apply create-time settings.

See the [Git credential implementation notes](wiki/conventions/cli-runtime-boundary.md#automatic-git-credentials)
for technical details and troubleshooting.

### Source builds

On macOS 26+ Apple Silicon with Swift/CLT, curl, tar/xz and SHA-256 tools:

```sh
sh scripts/build-guest-credential-relay.sh
swift build -c release --product adevcontainer
```

Preparation downloads only the official checksum-pinned Zig 0.15.2 toolchain into
`.build/toolchains/zig-0.15.2/` (initial HTTPS access to ziglang.org is required).
Every use verifies the archive and extracts a fresh private compiler/sysroot;
installed Zig is not consulted. Both static linux/arm64 and linux/amd64 helpers
are verified and embedded in generated, gitignored Swift source. Build outputs
and toolchains are not runtime dependencies. Source/CI builds must prepare these
assets first; releases remain one relocatable CLI plus license notices.

## Bring-up recovery

When `up` or `clone` cannot bring up a container after an editable `devcontainer.json` exists,
interactive TTY mode prints the structured failure, asks `Open the recovery editor now? [Y/n]`,
and retries the complete create path after a valid edit. Declining or EOF returns the original
failure. Non-TTY and `--json` never prompt or edit; `up` prints a host-config retry hint, while
`clone` retains its config checkout and prints an exact `clone --resume` command.

If `start` cannot start a selected managed container, TTY recovery asks the same question and
delegates to `rebuild --name <name>`; it never re-runs `start` or opens an editor. Non-TTY,
`--json`, decline, and EOF return the original start failure with the rebuild hint.

## Visual Studio Code integration

`up`, `clone`, and `rebuild` apply supported `customizations.vscode.settings` and `customizations.vscode.extensions` from `devcontainer.json` by default (soft-fail; not full Dev Containers extension parity). `start` does not apply settings or extensions.

`--vscode` only opens a new VS Code window on the remote workspace and gates `postAttachCommand`. Install the [Remote - Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) and make sure the `code` CLI is available:

```bash
adevcontainer up --vscode
```

<img src="assets/vscode-integration.png" alt="VSCode integration">

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for prerequisites, source builds, tests, fixtures, and the repository development workflow.

Technical design and project decisions are documented in the [wiki](wiki/index.md).

## License

This project is available under the [MIT License](LICENSE).
