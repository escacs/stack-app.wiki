Project import commands read and update `stack.toml` inside `--project <dir>` (default: current working directory).

## Commands

| Command | Description |
| --- | --- |
| `stack init` | Create `stack.toml` and the managed `# >>> stack managed >>>` block in `.gitignore` (migrates legacy `stack.lock.json`) |
| `stack import <id> [--to <dir>] [--ref <git-ref>]` | Import an entry (`--dry-run` previews without writing; `--force` overwrites collisions) |
| `stack status` | Report each tracked import (`up-to-date`, `update-available`, `edited`, `missing`, `gone`) |
| `stack update [id]` | Three-way merge upstream updates (`--dry-run`, `--keep-mine`, `--take-upstream`, `--force`) |
| `stack remove <id> [--force]` | Remove an entry from `stack.toml` and delete unedited files (preserves local edits unless `--force`) |
| `stack sync [--restore] [--dry-run]` | Sync and restore missing imported files from `stack.toml` |
| `stack restore [id] [--dry-run]` | Restore missing imported files without overwriting edits |
| `stack gitignore` | Refresh the managed `.gitignore` block |

## Default destinations

| Kind | Default path in project |
| --- | --- |
| `skill` | `.agents/skills/<name>` *(plus `.claude/skills/<name>` symlink)* |
| `component` | `src/components/<name>` |
| `style` | `src/styles/<name>` |
| `worker` | `.agents/workers/<name>` |
| `template` | `<name>` |
| `library` | `src/lib/<name>` |

All destination paths are strictly confined inside the project directory; path traversal and escaping symlinks are rejected.

See also: [[CLI Presets]], [[CLI Output Modes]].
