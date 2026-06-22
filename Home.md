
![TcNo Account Switcher Banner](https://github.com/TCNOco/TcNo-Acc-Switcher/blob/master/other/img/Banner.png)

# Welcome to the TcNo Account Switcher Wiki

Super-fast, open-source account switching for Steam, Battle.net, Epic Games, Discord, EA, Riot, Ubisoft, and [many more](Platform-info).

### Looking for the [FAQ](Frequently-Asked-Questions)?

---

## Before we get started

- **Your passwords are never collected.** The switcher swaps local files and registry values; platforms handle authentication.
- **No account information is sent from this application** unless you opt in to anonymous statistics or crash reporting. Everything else stays on your PC.
- **Your account information is safe** — see [Your account is safe](#your-account-is-safe) and the [Privacy Policy](https://github.com/TCNOco/TcNo-Acc-Switcher/blob/master/PRIVACY.md).
- This application is open source. You can [build it yourself](Building-from-source-code) if you do not trust official [Releases](https://github.com/TCNOco/TcNo-Acc-Switcher/releases).
- You can switch accounts whether the target platform is running or closed. Closing, swapping, and restarting is automated.

### What is the `LoginCache` folder?

`LoginCache` stores per-platform account data:

- **Swapped files** — copies of login tokens, configs, and registry exports that get restored when you switch to an account.
- **Account metadata** — `ids.json` (names, tags, last-used times) and `order.json` (drag-and-drop order).

Path: `{UserData}/LoginCache/{PlatformName}/{accountId}/`

All user-customisable data lives in the **user data folder** (default: `%AppData%\TcNo Account Switcher` on Windows). Change it in **Settings → System → User data location**. Portable installs use `{install folder}\TcNo Account Switcher\` when that folder exists.

### Your account is safe

The program swaps files, registry keys, or individual values inside files — the same data your platforms already use to remember logins. Token-based platforms need those token files swapped; copies stay in your `LoginCache` and are never uploaded. See [FAQ — Will this steal my accounts?](FAQ---More-Info#will-this-program-steal-my-accounts).

---

## Your first launch

### 1. Required runtime (Windows)

The app is a **native Go binary** with an embedded UI. Unlike older versions, you do **not** need .NET or `_FIRST_RUN.exe`.

- **WebView2 Runtime** — required on Windows if not already installed. [Download Evergreen WebView2](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

Linux and macOS builds exist for development; **account switching targets Windows game clients** (paths and registry in `Platforms.json` are Windows-oriented).

### 2. Installing

#### Installer (recommended)

1. Download `TcNo.Account.Switcher.Installer...exe` from [Releases](https://github.com/TCNOco/TcNo-Acc-Switcher/releases).
2. Run the installer. The app should launch when finished.
3. Shortcuts point to `TcNo-Acc-Switcher.exe`.

#### Portable (e.g. USB)

1. Download the `.7z` or `.zip` from [Releases](https://github.com/TCNOco/TcNo-Acc-Switcher/releases).
2. Extract **all files** to a folder you will keep (moving breaks shortcuts).
3. Run `TcNo-Acc-Switcher.exe`.
4. For portable user data on the same drive, create or let the app create `{install folder}\TcNo Account Switcher\`, or set a custom path in Settings.

Account login **tokens** are per-computer. Moving the app does not copy platform auth from another PC.

---

## Swapping accounts

### Switch to an account

1. Pick a platform from the home screen (e.g. Steam).
2. Double-click an account, click **Login**, or right-click → **Swap to account**.
3. The platform closes (if running), login data is swapped, and the platform restarts on the chosen account.

### Adding accounts

Platforms fall into two groups:

| Type | Examples | How to add |
|------|----------|------------|
| **Auto-detected** | Steam, Battle.net | Sign in via **Add New**; accounts appear from platform config files |
| **Save required** | Origin, Ubisoft, Discord, most others | **Add New** → sign in → **Save Current** (name the account) |

**For every platform: use Add New instead of signing out in the launcher.** Signing out de-authenticates the PC and breaks switching.

**Steam:** [Platform Steam](Platform-Steam#adding-accounts)<br>
**Other platforms:** [Platform — Everything else](Platform-Everything-else)<br>
**Finding files for new platforms:** [Help code a platform](Help-code-a-platform)

### Removing accounts

Right-click → **Forget** removes an account from the switcher list only — not from the real service.

- **Steam** also removes the entry from `loginusers.vdf` (affects Big Picture until you sign in again).
- Forgotten accounts can be restored from platform **Settings → Tools** when backups exist.

---

## Features overview

| Feature | Where |
|---------|--------|
| Themes (17 built-in) + accents | Settings → Theme |
| Tray icon + quick-switch MRU | Settings → System |
| Desktop / protocol shortcuts | Right-click account → Create shortcut; [CLI & Protocol](CLI-&-Protocol) |
| Game statistics | Account row badges; [Game statistics guide](Game-statistics-guide) |
| Tags & search | Account pages; Ctrl+K search overlay on home |
| Steam advanced cleaning | Steam → Settings → Advanced Cleaning |
| Steam persona (Invisible, Offline, …) | Right-click account or CLI `+s:id:state` |
| Manage / disable platforms | Home → Manage Platforms |
| Custom `Platforms.json` | Settings or `{UserData}/Platforms.custom.json` |
| Updates | Automatic via Wails updater; offline mode disables checks |
| Discord Rich Presence | Settings → System (optional) |
| Localization | Settings → Language; [Crowdin](https://crowdin.com/project/tcno-account-switcher) |

See [Removed & changed features](Removed-Features) for things that existed in older .NET versions but not today.

---

## Advanced usage

### Shortcuts

Right-click an account → **Create Desktop Shortcut**. Double-clicking runs a headless swap (no main window). Arguments are documented in [CLI & Protocol](CLI-&-Protocol).

Steam shortcuts can add `--run-appid=440` to launch a game after swap.

### CLI

```text
TcNo-Acc-Switcher.exe --help
```

Examples:

```text
TcNo-Acc-Switcher.exe +s:76561198064588130
TcNo-Acc-Switcher.exe +s:76561198064588130:3
TcNo-Acc-Switcher.exe battlenet
TcNo-Acc-Switcher.exe --list-accounts=Steam --json
TcNo-Acc-Switcher.exe -tray
```

### Tray icon

Enable **Exit to tray** and optionally **Start with Windows (tray)** in Settings. The tray menu shows recent accounts per platform (count configurable per platform). No separate tray app is needed.

### Protocol

Register `tcno://` in Settings, then use e.g. `tcno://s:76561198064588130` from Run or browser links. Details: [CLI & Protocol](CLI-&-Protocol).

---

## User data layout

```
{UserData}/
  TcNo-Acc-Switcher.settings.json
  Settings/                    Per-platform JSON (+ SteamSettings.json)
  LoginCache/{Platform}/       Account caches + ids.json + order.json
  wwwroot/                     Backgrounds and served assets
  WebViewCache/                WebView2 profile (Windows)
  Platforms.json               Live platform catalog (updated from app)
  Platforms.custom.json        Your additions/overrides (optional)
  GameStats.custom.json        Custom game stat definitions (optional)
  img/profiles/                Cached avatars
  Statistics.json              Local usage stats (optional share)
  Tray_Users.json              Tray MRU list
```

Default `{UserData}`: `%AppData%\TcNo Account Switcher` (install) or next to exe (portable).
