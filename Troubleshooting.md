| Symptom | What to do |
| --- | --- |
| **`node missing` / Node 22+ required** | Install Node.js 22 or newer from [nodejs.org](https://nodejs.org) and relaunch Stack. Ensure `node` is on `PATH` for GUI launches. |
| **Linux AppImage won't start (FUSE / WebKitGTK)** | Install FUSE 2 and WebKitGTK 4.1 runtime packages for your distro (see [[Install]]). |
| **Stack repository not found** | On the setup screen, create a new local stack repo, clone an `owner/repo` or URL, or pick an existing folder. Check **Settings › Stack** anytime. |
| **Clone fails during setup** | Run `gh auth status` or verify your SSH agent (`ssh-add -l`), then click **Re-check** or **Clone repository**. |
| **Repo editing is disabled ("Read-only")** | Sign in with `gh auth login`, click **Recheck** in **Settings › Stack** (or the **Repo** role popover), and confirm you have push or fork-PR access. |
| **Entry says "Not in stack"** | The entry exists in the stack repo's working tree but is not committed to `HEAD`. Commit it in the stack repo and press `r` to refresh. |
| **Collision (`!`) in Import plan** | A file already exists at the destination with different content. Pick another **Destination folder** or move/remove the conflicting file. |
| **Remote SSH test fails** | Ensure `ssh -o BatchMode=yes <host> true` succeeds non-interactively using your SSH agent/keys, and confirm the remote project folder exists. |
| **Update check fails** | Check network access to GitHub Releases. Note that `.deb` and `.rpm` Linux installs update via `apt`/`dnf` or manual download rather than in-app updates. |

See also: [[Install]], [[First Run]], [[Updates and Releases]].
