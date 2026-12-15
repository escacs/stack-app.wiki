## Remote hosts (SSH & T3 Connect)

Configure remote targets in **Settings › Integrations › Remote hosts**:

- **T3 Connect** — discovers linked remote environments from T3 Code (`Reachable` / `Not answering`). Click **Attach project…** next to an environment to prefill a remote project entry.
- **Remote projects** — click **Add remote project** to save a label, kind (`SSH` or `T3 Connect`), SSH host (autocompleted from `~/.ssh/config` and T3 environments), remote project path, and optional port.
  - Click **Test** to verify SSH reachability, Node.js, `stack.toml`, and remote OS without storing passwords (uses your local SSH agent in batch mode).
  - Saved remote projects also appear on **Home**.

### Pushing entries over SSH

Open any committed entry in **Browse**, click **`Import ▾` → `Push to remote…`**, select a saved remote project, and push. Stack streams the entry's regular files cleanly over SSH (`BatchMode=yes`) into the remote project folder.

## T3 Code integration

When **T3 Code** (`t3` CLI) is available:

- Check connection status, **Register** the open project, or **Open** T3 Code from **Settings › Integrations** or **Project › Threads**.
- View worktrees and active threads in **Project › Worktrees** and **Project › Threads**, or run **Update all worktrees** to sync `stack.toml` across worktrees.
- In **Browse**, click **`Import ▾` → `Send to T3 thread…`** (`⌘⇧Enter` / `Ctrl+Shift+Enter`) to send an entry to an existing thread or start **+ New thread** (with optional title, provider, model, base branch, branch name, task note, and **Import first** toggle).

See also: [[Project]], [[Browse]], [[Settings and Storage]].
