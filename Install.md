Stack runs on **macOS**, **Windows**, and **Linux**, with a companion terminal CLI (`@escacs/stack-cli`) for scripts and headless environments.

Download the latest desktop installer from [GitHub Releases](https://github.com/escacs/stack-app/releases/latest).

| Platform | Download | Notes |
| --- | --- | --- |
| **macOS** (Apple Silicon) | `Stack_<version>_aarch64.dmg` | M1 / M2 / M3 / M4 Macs |
| **macOS** (Intel) | `Stack_<version>_x64.dmg` | Intel Macs |
| **Windows** | `Stack_<version>_x64-setup.exe` | One-click per-user installer (no UAC prompt) |
| **Linux** (portable) | `Stack_<version>_amd64.AppImage` | Supports signed in-app updates |
| **Linux** (Debian / Ubuntu) | `stack-app_<version>_amd64.deb` | System package |
| **Linux** (Fedora / RHEL) | `stack-app-<version>-1.x86_64.rpm` | System package |

## Prerequisites

- **Node.js 22 or newer** on `PATH` — both the desktop app and `@escacs/stack-cli` run stack operations through Node.js. Get it from [nodejs.org](https://nodejs.org) or your version manager.
- **Git** on `PATH` — used for Git-backed stack repositories.
- **GitHub CLI (`gh`)** *(optional)* — sign in with `gh auth login` to clone private stacks or publish edits and PRs from the app.

### Linux runtime dependencies

Running the Linux AppImage requires **FUSE 2** and **WebKitGTK 4.1**:

| Distro | FUSE 2 | WebKitGTK 4.1 runtime |
| --- | --- | --- |
| Debian / Ubuntu | `sudo apt install libfuse2` | `sudo apt install libwebkit2gtk-4.1-0` |
| Fedora | `sudo dnf install fuse-libs` | `sudo dnf install webkit2gtk4.1` |
| Arch | `sudo pacman -S fuse2` | `sudo pacman -S webkit2gtk-4.1` |

Release Linux bundles are built on Ubuntu 22.04 and support any distro with **glibc 2.35 or newer** (Debian 12+, Ubuntu 22.04+, Fedora 36+, Arch).

## Desktop installation

- **macOS:** Open the `.dmg` (`aarch64` or `x64`) and drag **Stack** to **Applications**.
- **Windows:** Run `Stack_<version>_x64-setup.exe` for a per-user install with Start Menu and Desktop shortcuts.
- **Linux AppImage:** `chmod +x Stack_*_amd64.AppImage && ./Stack_*_amd64.AppImage` (or run `scripts/install-appimage.sh` from a checkout for desktop menu integration).
- **Linux `.deb` / `.rpm`:** `sudo apt install ./stack-app_*_amd64.deb` or `sudo dnf install ./stack-app-*.x86_64.rpm`.

## Installing the `stack` CLI

```sh
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/escacs/stack-app/main/install.sh | sh

# Windows (PowerShell)
irm https://raw.githubusercontent.com/escacs/stack-app/main/install.ps1 | iex
```

Or install via a package manager (`Node.js >= 22`):

| Channel | Command |
| --- | --- |
| **npm** | `npm install -g @escacs/stack-cli` |
| **pnpm** | `pnpm add -g @escacs/stack-cli` *(run `stack skill install` after)* |
| **bun** | `bun add -g @escacs/stack-cli` *(run `stack skill install` after)* |
| **yarn (v1)** | `yarn global add @escacs/stack-cli` *(run `stack skill install` after)* |
| **npx** *(no install)* | `npx @escacs/stack-cli@0 list` |
| **bunx** *(no install)* | `bunx @escacs/stack-cli list` |
| **Homebrew** *(from checkout)* | `brew install --formula ./Formula/stack-cli.rb` |

If another `stack` binary (such as Haskell Stack) is already on `PATH`, use `stack-cli`.

## Uninstalling

- **macOS:** Move **Stack.app** to Trash.
- **Windows:** Remove **Stack** in **Settings › Apps › Installed apps**.
- **Linux:** `sudo apt remove stack-app`, `sudo dnf remove stack-app`, or run `scripts/uninstall-stack-app.sh [--config]`.

Uninstalling never removes your stack repository or any files imported into your projects.

See also: [[First Run]], [[Updates and Releases]], [[Portability]], [[CLI Overview]].
