# Building from source

Normal users should install signed builds from [Releases](https://github.com/TCNOco/TcNo-Acc-Switcher/releases). Build from source if you are developing, auditing, or testing local changes.

## Stack

| Area | Tooling |
|------|---------|
| Backend | Go, version from `go.mod` |
| Desktop shell | [Wails v3](https://v3.wails.io/) |
| Frontend | Svelte, Vite, TypeScript |
| Task runner | [Task](https://taskfile.dev/) |

The production build embeds `frontend/dist`, `Platforms.json`, `GameStats.json`, the app icon, and `updater-key.pub`.

## Prerequisites

- [Go](https://go.dev/dl/), matching `go.mod`
- [Node.js](https://nodejs.org/) LTS
- [pnpm](https://pnpm.io/), via Corepack or `npm i -g pnpm`
- [Task](https://taskfile.dev/installation/), via `go install github.com/go-task/task/v3/cmd/task@latest`
- Wails v3 CLI, via `go install github.com/wailsapp/wails/v3/cmd/wails3@latest`

Windows builds also need WebView2 Runtime to run. Visual Studio Build Tools may be needed for CGO paths.

## Development

From the repo root:

```bash
cd frontend
pnpm install
cd ..
task dev
```

`task dev` runs `wails3 dev -config ./build/config.yml -port 9245`. Set `WAILS_VITE_PORT` to use another port.

## Build commands

| Command | What it does |
|---------|--------------|
| `task build` | Production build for the current OS |
| `task windows:build` | Windows exe |
| `task linux:build` | Linux binary |
| `task darwin:build` | macOS binary |
| `task package` | OS package or installer |
| `task test` | Go tests and frontend tests |

Windows output: `bin/TcNo-Acc-Switcher.exe`.

Unix output: `bin/TcNo-Acc-Switcher`.

Cross-compile Windows from Linux/macOS:

```bash
task setup:docker
task windows:build
```

## Project layout

```text
main.go                 Wails app setup
Platforms.json          Platform catalog
GameStats.json          Game-stat definitions
internal/platform/      Settings, catalog updates, user data
internal/steam/         Steam switcher
internal/basic/         Templated platform switcher
internal/cli/           CLI and protocol parsing
internal/shortcuts/     Shortcut scanning
internal/tray/          System tray
frontend/src/pages/     Svelte pages
frontend/src/styles/    Themes and shared styles
build/                  Wails, NSIS, nfpm, and OS build config
```

## Test commands

```bash
task test
go test -race -count=1 ./internal/... ./cmd/...
cd frontend && pnpm run test
cd frontend && pnpm run check
```

## Local platform and stat edits

Edit the repo files and rebuild, or test without rebuilding through user data overlays:

- `{UserData}/Platforms.custom.json`
- `{UserData}/GameStats.custom.json`

## Release signing

Official Windows releases are signed through [SignPath](https://signpath.io/). Local builds are unsigned unless you configure your own signing flow.
