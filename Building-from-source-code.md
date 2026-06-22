### Note: Normal users should download from [Releases](https://github.com/TCNOco/TcNo-Acc-Switcher/releases).

Building from source is for developers. Official signed builds come from GitHub Releases only.

---

## Stack

| Component | Technology |
|-----------|------------|
| Backend | Go (match `go.mod`; currently 1.26.4) |
| Desktop shell | [Wails v3](https://v3.wails.io/) |
| Frontend | Svelte + Vite + TypeScript |
| Task runner | [Task](https://taskfile.dev/) (`Taskfile.yml`) |

The app embeds `frontend/dist` and ships as a single executable (plus installer assets on Windows).

---

## Prerequisites

### All platforms (dev)

- [Go](https://go.dev/dl/) (match `go.mod`; currently 1.26.4)
- [Node.js](https://nodejs.org/) LTS
- [pnpm](https://pnpm.io/) — `corepack enable` or `npm i -g pnpm`
- [Task](https://taskfile.dev/installation/) — `go install github.com/go-task/task/v3/cmd/task@latest`
- Wails v3 CLI — `go install github.com/wailsapp/wails/v3/cmd/wails3@latest`

### Windows (native build)

- WebView2 Runtime (for running the built app)
- Optional: Visual Studio Build Tools (if using CGO features)

### Cross-compile Windows from Linux/macOS

```bash
task setup:docker    # once — Docker image for CGO cross-builds
task windows:build
```

---

## Quick start (development)

From the repository root:

```bash
# Install frontend dependencies
cd frontend && pnpm install && cd ..

# Live reload dev mode
task dev
```

`task dev` runs `wails3 dev` with the Vite dev server on port `9245` by default. Override `WAILS_VITE_PORT` if you need a different port.

---

## Build commands

| Command | Description |
|---------|-------------|
| `task build` | Production build for current OS |
| `task windows:build` | Windows `.exe` |
| `task linux:build` | Linux binary |
| `task darwin:build` | macOS binary |
| `task package` | Platform installer/package (see `build/windows`, `build/linux`, `build/darwin`) |
| `task test` | Go tests + frontend tests |

Output binary: `bin/TcNo-Acc-Switcher.exe` (Windows) or `bin/TcNo-Acc-Switcher` (Unix).

### Production flags

Release builds use `-tags production -trimpath` and embed the compiled frontend. The Windows taskfile adds `-H windowsgui` to hide the console.

---

## Project layout (developer)

```
main.go                 Entry point, Wails app wiring
Platforms.json          Platform catalog (embedded + user copy)
GameStats.json          Game statistics definitions (embedded)
internal/
  platform/             Settings, Platforms.json, updates, user data
  steam/                Steam-specific switcher
  basic/                Templated platform switcher
  cli/                  Command-line parsing
  shortcuts/            Game/platform shortcut scanning
  tray/                 System tray
frontend/
  src/pages/            Svelte UI pages
  src/styles/themes/    Built-in themes
build/                  Per-OS Wails build config, NSIS, nfpm, etc.
```

---

## Embedded data files

At build time, Go embeds:

- `frontend/dist` — compiled UI
- `Platforms.json` — copied/merged into user data on first run
- `GameStats.json` — game stat templates
- `build/appicon.png` — tray icon
- `updater-key.pub` — update signature verification

Edit `Platforms.json` or `GameStats.json` in the repo root, rebuild, or test live via `{UserData}/Platforms.custom.json` without rebuilding.

---

## Tests

```bash
task test
# or separately:
go test -race -count=1 ./internal/... ./cmd/...
cd frontend && pnpm run test
```

The frontend type check is separate:

```bash
cd frontend && pnpm run check
```

---

## Obsolete instructions

Previous wiki versions described:

- Visual Studio multi-project solutions (`TcNo-Acc-Switcher-Client`, `Server`, `Tray`, `Updater`)
- NuGet packages (Gameloop.Vdf, Magick.NET, Newtonsoft.Json, WebView2 NuGet, etc.)
- `_FIRST_RUN.exe` and C++ wrapper builds
- .NET 3.0 / 4.8 / 8.0 publish profiles

**None of that applies to the current codebase.** If you see those references in old issues or videos, use this page instead.

---

## Code signing (releases)

Official Windows builds are signed via [SignPath](https://signpath.io/) (see README). Local dev builds are unsigned.
