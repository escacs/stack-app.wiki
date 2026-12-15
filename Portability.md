Stack is local-first, plain-file, and portable across machines, operating systems, teams, and AI coding harnesses — with no vendor lock-in.

## Plain Git, no lock-in

- **Any Git host or local folder** — A stack repository is a standard Git repository (`skills/`, `components/`, `styles/`, `presets/`, `workers/`, `templates/`, `libraries/`). Host it on GitHub, self-hosted Git, or purely on local disk.
- **Human-readable `stack.toml`** — Each project tracks imported entry IDs, paths, commit SHAs, and file hashes in `stack.toml` (legacy `stack.lock.json` migrates on `stack init`). Commit `stack.toml` for team consistency or keep it local.
- **Standard project files** — Imported skills, components, and styles are ordinary files on disk. Projects keep working even if you remove Stack.

## Works across AI coding harnesses

- **Per-project:** Skills import to `.agents/skills/<name>` with `.claude/skills/<name>` symlinks.
- **Global skill (`stack skill install`):** `@escacs/stack-cli` installs the Stack `SKILL.md` across detected harnesses while protecting user-edited copies via `.stack-skill-hash`:

| Harness | Skill path |
| --- | --- |
| **Claude Code** | `~/.claude/skills/stack/SKILL.md` |
| **Universal Agents** | `~/.agents/skills/stack/SKILL.md` |
| **Codex** | `~/.codex/skills/stack/SKILL.md` |
| **Cursor** | `~/.cursor/skills/stack/SKILL.md` |
| **OpenCode** | `~/.config/opencode/skills/stack/SKILL.md` |
| **Antigravity / Gemini** | `~/.gemini/antigravity/skills/stack/SKILL.md` |
| **Windsurf** | `~/.codeium/windsurf/skills/stack/SKILL.md` |

## Cross-platform desktop & CLI

- **Desktop:** macOS (`aarch64` & `x86_64` `.dmg`), Windows 10/11 (`x86_64` `.exe`), Linux (`x86_64` AppImage, `.deb`, `.rpm` with glibc 2.35+ and WebKitGTK 4.1 on Debian 12+, Ubuntu 22.04+, Fedora 36+, Arch).
- **CLI:** Zero-dependency Node.js `>=22` package — runs on macOS, Windows, Linux, CI runners, containers, and SSH devboxes.
- **Remotes:** SSH and T3 Connect targets push files using your local SSH agent with no credentials stored on disk.

See also: [[Install]], [[Settings and Storage]], [[CLI Overview]].
