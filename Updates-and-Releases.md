Stack checks [GitHub Releases](https://github.com/escacs/stack-app/releases/latest) at startup and verifies every download with a cryptographic signature before installing.

## In-app desktop updates

- When a new release is available, a dot appears on the **Account** avatar in the header with **Install update…** in the menu, or open **Settings › General** → **App update available**.
- Click **Check for app updates** in **Settings › General** anytime to check manually.
- After downloading and verifying the signature, click **Relaunch**.

| Platform / Package | In-app updates | Notes |
| --- | --- | --- |
| **macOS** (`.dmg` / `.app`) | Yes | Updates the app bundle and relaunches |
| **Windows** (`.exe`) | Yes | Updates per-user in place and relaunches |
| **Linux** (AppImage) | Yes | Replaces the AppImage in place and relaunches |
| **Linux** (`.deb` / `.rpm`) | Manual | Download the new package from GitHub Releases and install with `apt` / `dnf` |

## Stable vs. Nightly builds

- **Stable releases** (e.g. `v0.4.1`) follow the `releases/latest` feed.
- **Nightly builds** (`vX.Y.Z+nightly.N`) are published as GitHub pre-releases, show a `nightly` badge in the header and `Stack Nightly` as the window title, and automatically update to the next stable release once published.

## Updating the `stack` CLI

```sh
npm update -g @escacs/stack-cli
# or re-run the installer script:
curl -fsSL https://raw.githubusercontent.com/escacs/stack-app/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/escacs/stack-app/main/install.ps1 | iex
```

See also: [[Install]], [[Development]].
