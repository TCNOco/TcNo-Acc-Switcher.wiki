# Removed & Changed Features

This page documents features that existed in older versions of the TcNo Account Switcher (primarily the .NET / C# era) but are **removed, replaced, or not yet re-implemented** in the current Go + Wails rewrite.

If something you remember from an old guide or video no longer works, check here first.

---

## Removed entirely

### .NET 8 Desktop Runtime & ASP.NET Core Runtime
Older installers required Microsoft .NET 8 Desktop Runtime and ASP.NET Core 8.0 Hosting Bundle. The current app is a **single native Go binary** with an embedded web UI. No .NET runtimes are needed.

### `_FIRST_RUN.exe` runtime installer
The first-run helper that downloaded and installed .NET and other dependencies is **gone**. Install or run `TcNo-Acc-Switcher.exe` directly. On Windows, [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) is the only common prerequisite (usually already installed).

### Separate Tray application
The old project shipped a **separate Tray executable**. Tray functionality is now **built into the main app** via Wails system tray integration. Use **Settings → System → Exit to tray** and **Start with Windows (tray)**.

### Separate Client / Server / Updater / Globals projects
The old architecture split the app across multiple executables and an ASP.NET server. Everything is now **one application** with an embedded Svelte frontend.

### CEF (Chrome Embedded Framework) browser option
You could previously switch between WebView2 and CEF in `WindowSettings.json`. The Go rewrite uses **WebView2 only** (on Windows). There is no CEF download, no `ActiveBrowser` setting, and no `TcNo-Acc-Switcher_and_CEF` release variant.

### `userdata_path.txt`
Portable/custom data paths were once set by placing a `userdata_path.txt` file next to the executable. Use **Settings → System → User data location** instead. The path is stored in `TcNo-Acc-Switcher.settings.json`.

### `WindowSettings.json`
Replaced by `TcNo-Acc-Switcher.settings.json` in the user data folder, plus per-platform files under `Settings/`.

### VCDiff / 7-Zip patch updater
The standalone updater applied binary patches via VCDiff. Updates now use the **Wails built-in updater** with signed GitHub release assets.

### Genshin Impact & Honkai: Star Rail platforms
These platforms were previously in `Platforms.json` but are **not in the current catalog**. They may return if file layouts are re-verified and contributed.

---

## Changed significantly

### Battle.net Overwatch SR (hardcoded)
The old Battle.net switcher had a built-in Overwatch SR scraper and BattleTag context-menu option. **Overwatch stats are now part of the Game Statistics system** (`GameStats.json`). Enable stats for Battle.net accounts via the game-stats modal; BattleTags can be derived from account usernames.

### Battle.net as a "hardcoded" platform
Battle.net is now defined in `Platforms.json` like most other platforms. It still has special built-in username resolution (SQLite), but the swap logic uses the shared templated flow.

### Platform-specific wiki file lists
Individual wiki pages listing exact files for Epic, Ubisoft, Discord, etc. were retired when templating landed. **All file/registry/process definitions live in `Platforms.json`** (in your user data folder). See [Templated platform guide](Templated-platform-guide).

### Themes count & location
Five built-in themes grew to **17 in-tree themes** (Catppuccin, Kanagawa, Ayu, Gruvbox, and more). Themes ship inside the app; the external [TcNo-Acc-Switcher-Themes](https://github.com/TCNOco/TcNo-Acc-Switcher-Themes) repo is legacy for the old stack.

### Game statistics format
Stats definitions now support **JSON API responses** (not only HTML XPath scraping). See [Game statistics guide](Game-statistics-guide). Apex Legends and Counter-Strike 2 use API endpoints; Overwatch still uses HTML collection.

### Profile image storage
Cached avatars live under `{UserData}/img/profiles/` (not only `wwwroot/img/profiles/`).

### WebView cache folder
WebView2 user data is stored in `{UserData}/WebViewCache/` (not `EBWebView` at the data root).

### CLI list commands
New headless commands: `--list-platforms`, `--list-accounts`, `--json`. Second-instance argument forwarding uses a **named pipe** on Windows.

### Shortcut launch extras
Desktop shortcuts can include `--run-appid=` (Steam games) and `--run-shortcut=` (launch a `.lnk` after swap).

---

## Not yet re-implemented (partial / planned)

### Streamer mode (OBS / XSplit auto-detect)
The README and i18n strings still mention streamer mode. In the Go rewrite, `streamerCensor` CSS hooks exist on Steam account rows, but there is **no settings toggle, no OBS detection, and no censor styling wired up**. Treat this as **not functional** until a future release.

### Plugin `.dll` system
The templated platform guide mentioned a future plugin folder for custom `.dll` extensions. **Not implemented.**

### PeacefulExit platform option
Documented in the old templated guide but **not present** in the current Go descriptor model.

### Username modal copy helpers (`UsernameModalCopyText`, `UserModalHintText`)
Discord's old "paste JS in console" flow for usernames is **largely replaced** by automatic LevelDB variable resolution in `Platforms.json` (`BuiltInUsernameFile`, `variables`, etc.). The manual copy-button modal flow is not in the current UI.

---

## Platforms added since the old wiki

These are in the current `Platforms.json` but were missing or not documented in older wiki revisions:

- Arena Breakout: Infinite
- Delta Force
- Jagex (OSRS / RuneScape launcher)
- Meta Horizon Link
- Roblox

---

## Building from source (old instructions obsolete)

Wiki sections referencing Visual Studio, NuGet packages (`Gameloop.Vdf`, `Magick.NET`, etc.), and multi-project build order are **obsolete**. See [Building from source code](Building-from-source-code) for Go, Wails v3, and Taskfile instructions.

---

*Last updated for the Go + Wails rewrite. If you find outdated wiki links elsewhere, please open an issue or PR.*
