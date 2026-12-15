## Global options

| Flag | Description |
| --- | --- |
| `--stack <path>` | Override the stack repository path |
| `--project <dir>` | Target project directory (default: current working directory) |
| `--color=auto\|always\|never` | Control ANSI color output |
| `--json` | Emit machine-readable JSON on `stdout` |
| `--help`, `-h` | Show root or command help |
| `--version`, `-v` | Show CLI version |

## Environment variables

| Variable | Effect |
| --- | --- |
| `STACK_DIR` | Override stack repository path (highest priority after `--stack`) |
| `ESCACS_STACK` | Legacy override for stack repository path |
| `XDG_CONFIG_HOME` | Override config root (`$XDG_CONFIG_HOME/stack/config.json`) |
| `GITHUB_TOKEN` / `GH_TOKEN` | Sent as a bearer token to `api.github.com` and `raw.githubusercontent.com` for marketplace fetches |
| `STACK_NO_AUTO_SKILL=1` | Skip automatic `stack skill install` during package installation |
| `STACK_CLI_VERSION` | Pin a specific version in `install.sh` / `install.ps1` |

See also: [[CLI Output Modes]], [[CLI Overview]].
