## 1. Connect a stack repository

If Stack does not find a stack repository automatically (via saved settings, `STACK_DIR` / `ESCACS_STACK`, or an upward search), the setup screen lets you:

1. **Create new local stack repository…** — scaffolds a new standalone Git stack repo in any folder you pick (with a starter skill, starter preset, and initial commit).
2. **Clone repository** — enter an `owner/repo` slug or Git URL (`https://…`, `ssh://…`, `git@…`). Uses your existing `gh` login or SSH agent; Stack never stores passwords.
3. **Pick existing folder…** — point Stack at a checkout already on disk.

You can switch or reset this anytime in **Settings › Stack**.

## 2. Choose a worker & project

- **Who is working?** *(shown only if your stack defines worker profiles)* — Pick a worker with `↑`/`↓`, `j`/`k`, `1`–`9`, and `Enter`, or click **Continue without a worker**.
- **Choose a project** — Click **Browse folder** to open a project directory, pick from **Recent** (up to 10), or click **Scan for projects** to scan your configured workspace roots.

Stack remembers your choices and opens straight into the calm shell on future launches.

## 3. The 48px header & Home

Every screen shares a single 48px header:

- **Brand mark (`stack`)** — returns to **Home**.
- **Scope switcher (`my-app · main ▾`)** — shows the open project and Git/T3 worktree; click to switch worktrees, jump to recent projects, or open another folder (`⌘O` / `Ctrl+O`).
- **Destinations** — **Project** | **Browse** | **Marketplaces** | **Repo** (**Project** shows an attention count badge when imports need you).
- **Status, Settings, Account** — shows active operations or `node missing`, opens **Settings** (`⌘,` / `Ctrl+,`), and opens the **Account menu** (GitHub role, Command palette, `Install update…` when available, and Worker switcher).

**Home** displays your open and recent projects (with import and attention counts), saved remote projects, and your connected stack repository card.

See also: [[Project]], [[Browse]], [[Settings and Storage]].
