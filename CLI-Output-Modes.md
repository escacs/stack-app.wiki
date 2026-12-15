## `--json` contract

Every `@escacs/stack-cli` command accepts `--json` and writes a single JSON object to `stdout`.

When a command fails with `--json`, `stdout` receives:

```json
{
  "ok": false,
  "error": "Human-readable error message",
  "code": 1
}
```

## Colour & terminal safety

- Control ANSI color output with `--color=auto|always|never` (also respects `NO_COLOR`).
- Human-readable output strips terminal escape sequences and control characters from catalog, marketplace, and git strings. `--json` preserves raw structured data.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | General runtime or command error |
| `2` | Invalid arguments or usage error |
| `3` | File collision or merge conflict |
| `4` | Entry, preset, marketplace, or target not found |
| `77` | Insufficient repository permissions (`Forbidden`) |

See also: [[CLI Environment and Flags]], [[CLI Overview]].
