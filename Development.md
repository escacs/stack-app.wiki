For contributors working on `escacs/stack-app`. See [CONTRIBUTING.md](https://github.com/escacs/stack-app/blob/main/CONTRIBUTING.md) and [docs/ARCHITECTURE.md](https://github.com/escacs/stack-app/blob/main/docs/ARCHITECTURE.md) in the repo for the full guide.

## Prerequisites

- **Node.js 22+** (CI uses Node 24)
- **Rust stable** (`rustup`, `cargo`)
- **Tauri 2 system prerequisites** (Xcode Command Line Tools on macOS; MSVC build tools + WebView2 on Windows; WebKitGTK 4.1 dev packages on Linux — see [[Install]])

## Commands

```sh
npm ci
npm run dev:app      # native Tauri window + Vite on :1430
npm run dev          # renderer only (use with mock bridge)
npm run check        # tsc --noEmit
npm run test:ui      # vitest (src and dev)
npm run build        # tsc + vite build
npm test             # Rust unit tests (cargo test --lib)
npm run test:cli     # @escacs/stack-cli tests
```

## Architecture & design rules

- **Calm shell ADR:** Read [docs/adr/0001-calm-shell.md](https://github.com/escacs/stack-app/blob/main/docs/adr/0001-calm-shell.md) before modifying screens. One 48px header, list pane + optional details pane, borderless surfaces, and tokens in `src/styles/stack-alabaster/tokens.css` / `tokens-dark.css` + `src/styles/calm.css`.
- **Security contract:** Stack operations shell out from Rust (`src-tauri/src/stack.rs`) under a strict allowlist. Paths are canonicalized and confined to the selected project; the app never commits/pushes in your project and never executes project code.
- **Mock bridge:** `dev/mock-app-bridge.js` lets you verify the UI in a browser without the native shell (e.g. `#conflicts,/project`, `#populated+t3,/browse`).

See also: [[Updates and Releases]], [[Portability]].
