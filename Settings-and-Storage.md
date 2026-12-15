Open **Settings** (`⌘,` / `Ctrl+,`) from the gear icon in the header.

| Tab | Contents |
| --- | --- |
| **General** | Light / Dark theme toggle; app version and **Check for app updates**. |
| **Stack** | GitHub access & role details; Stack checkout path (`Change…`, automatic lookup, setup); Custom repository URL; Project scan roots. |
| **Integrations** | Global `stack` CLI link status (**Install CLI link**); T3 Code connection (**Check**, **Register**, **Open**); **Remote hosts** (T3 Connect & SSH remote projects). |
| **Shortcuts** | Rebindable shortcuts for Command palette, Toggle details pane, Focus catalog search, and Refresh view, plus **Reset defaults**. |

## Where files are stored

### Desktop app config (`config.json`)

Stored in your platform's config folder:

- **macOS:** `~/Library/Application Support/codes.escacs.stack/config.json`
- **Windows:** `%APPDATA%\codes.escacs.stack\config.json`
- **Linux:** `~/.config/codes.escacs.stack/config.json` (or `$XDG_CONFIG_HOME/codes.escacs.stack/config.json`)

Holds recent projects (up to 10), active project, worker, `stackPath`, `stackRepo`, `scanRoot`/`scanRoots`, `marketplaces`, and `remotes`. Never stores passwords, tokens, or SSH keys.

### Project files

Inside each project folder, Stack creates/updates:

- `stack.toml` — import lock manifest (entry IDs, paths, source commits, file hashes).
- `.gitignore` — managed `# >>> stack managed >>>` block.
- Imported entry files, plus `.claude/skills/<name>` symlinks for `.agents/skills/<name>` skills.

Stack never runs `git commit` or `git push` inside your project.

### CLI config

`@escacs/stack-cli` stores its own `config.json` at `~/.config/stack/config.json` (or `$XDG_CONFIG_HOME/stack/config.json`).

See also: [[First Run]], [[Remote Hosts and T3 Code]], [[Portability]].
