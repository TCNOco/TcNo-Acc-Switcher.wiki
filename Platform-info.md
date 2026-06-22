# TcNo Account Switcher — Supported Platforms

The switcher supports **24 platform entries** defined in [`Platforms.json`](https://github.com/TCNOco/TcNo-Acc-Switcher/blob/master/Platforms.json). New platforms can be added by editing that file — see [Help code a platform](Help-code-a-platform) and [Templated platform guide](Templated-platform-guide).

The names below follow the platform catalog in `Platforms.json`. Some user-facing names use familiar punctuation, for example Battle.net, while the catalog key is `BattleNet`.

**Steam** is the only platform with a fully dedicated code path and UI. **All others**, including Battle.net, use the shared templated engine driven by `Platforms.json`.

---

## Platform list

| Platform | CLI identifier (primary) | Notes |
|----------|-------------------------|--------|
| Steam | `s` | Dedicated switcher; see [Platform Steam](Platform-Steam) |
| Battle.net | `b` | Templated + SQLite username helper |
| Discord | `d` | Stable client |
| Discord Canary | `dc` | Canary client |
| Discord PTB | `dp` | PTB client |
| Epic Games | `e` | |
| EA Desktop | `ea` | Replaces legacy Origin workflow for new EA installs |
| Origin | `o` | Legacy EA launcher |
| Ubisoft Connect | `u` | |
| Riot Games | `r` | Valorant, League, etc. |
| GOG Galaxy | `g` | |
| Rockstar Games Launcher | `rs` | Built-in email resolver |
| GeForce NOW | `gn` | |
| Escape from Tarkov | `eft` | |
| OBS Studio | `obs` | |
| Albion Online | `ao` | |
| Arena Breakout: Infinite | `abi` | |
| Delta Force | `dfho` | |
| Magic: The Gathering Arena | `mtga` | |
| Meta Horizon Link | `mhl` | |
| Oculus | `oc` | |
| PS Remote Play | `psr` | |
| Roblox | `rb` | |
| Jagex Launcher | `jagex` | OSRS / RuneScape |

Full identifier arrays are in each platform block under `"Identifiers"` in `Platforms.json`. The **first** entry is the primary CLI short name.

---

## How platforms are implemented

### Templated (`internal/basic/`)

For each platform, `Platforms.json` defines:

- Processes to close (`ExesToEnd`)
- Files/registry/JSON/LevelDB entries to swap (`LoginFiles`)
- Paths to clear when adding a new account (`PathListToClear`)
- How to detect the logged-in user (`UniqueIdFile`, `UniqueIdMethod`)
- Optional extras: cache paths, backups, shortcuts, profile images

The running app reads **`{UserData}/Platforms.json`**, which is seeded from the embedded catalog and can be updated automatically. Override or extend with **`Platforms.custom.json`**.

### Steam (`internal/steam/`)

Steam uses `loginusers.vdf`, registry `AutoLoginUser`, persona state in `localconfig.vdf`, VAC/limited borders, game shortcuts, and advanced cleaning. The Steam block in `Platforms.json` mainly documents backup folders.

---

## Where to see what files are touched

Open `{UserData}/Platforms.json` (default: `%AppData%\TcNo Account Switcher\Platforms.json`) and find the platform by name. Every path, registry key, and process is listed there.

To reset to defaults: delete `Platforms.json` and restart the app, or use the in-app restore option on the home screen.

---

## Video guides

YouTube playlist: [TcNo Account Switcher guides](https://www.youtube.com/playlist?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6)

Individual platform videos are linked from the [README](https://github.com/TCNOco/TcNo-Acc-Switcher#list-of-all-platforms-click-for-video-guides).

---

## Removed platforms

Genshin Impact and Honkai: Star Rail were in older releases but are **not** in the current catalog. See [Removed features](Removed-Features).
