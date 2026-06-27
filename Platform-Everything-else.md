# TcNo Account Switcher - Templated platforms

Everything except **Steam's dedicated UI** uses the templated engine in `internal/basic/`, driven by [`Platforms.json`](https://github.com/TCNOco/TcNo-Acc-Switcher/blob/master/Platforms.json).

This includes Battle.net, Discord, Epic, Ubisoft, Riot, and all other catalog platforms.

### On this page

- [How it works](#how-it-works)
- [Managing accounts](#managing-accounts)
- [Where to read file lists](#where-to-read-file-lists)
- [Per-platform settings](#per-platform-settings)

---

## How it works

1. **Detect current user** - read `UniqueIdFile` using `UniqueIdMethod` (file, registry, JSON, LevelDB, etc.).
2. **Save account** - copy `LoginFiles` from the live system into `{UserData}/LoginCache/{Platform}/{accountId}/`.
3. **Switch account** - close processes (`ExesToEnd`), optionally clear paths (`PathListToClear`), restore cached files, launch exe.
4. **Add new account** - clear login paths, launch exe, user signs in, then **Save Current**.

No platform exe needs to be open when you start a swap.

---

## Managing accounts

### Signing into new accounts

1. **Add New** - never the platform's sign-out button.
2. Platform restarts; sign in with **Remember password** / stay logged in.
3. For most platforms: **Save Current** and enter a display name.
4. **Auto-detected** platforms (Battle.net, some others) may skip step 3.

### Removing accounts

Right-click → **Forget**. Cached files under `LoginCache` for that account are removed. Your real account is untouched.

---

## Where to read file lists

**Do not rely on old per-platform wiki file lists.** Open:

```
%AppData%\TcNo Account Switcher\Platforms.json
```

(or your custom user data path). Each platform object lists every file, registry key, JSON key, and process.

To contribute fixes: edit the repo-root `Platforms.json` and open a PR, or use `Platforms.custom.json` locally.

Schema reference: [Templated platform guide](Templated-platform-guide).

---

## Per-platform settings

Open **{Platform} → Settings**:

| Section | Options |
|---------|---------|
| **General** | Run as admin, auto-start after swap, forget enabled, tray MRU count, launch arguments |
| **Process** | Close method (Combined / Close / TaskKill), start method |
| **Tools** | Pick exe folder, reset platform, clear cache, backup / restore |
| **Shortcuts** | Scan folders, pin game shortcuts to action bar |

Steam-specific options live on the [Steam](Platform-Steam) page instead.

---

## Platforms that need extra care

| Platform | Note |
|----------|------|
| Discord | Quit normally before Save; see [Platform Discord](Platform-Discord) |
| Epic Games | May need cache clears; see `Extras.CachePaths` in JSON |
| GOG Galaxy | `ExitBeforeInteract`; many webcache files |
| Rockstar | Built-in email resolver (`BUILTIN` unique id) |
| EA Desktop / Origin | Save after each new login |

---

## Adding a new platform

See [Help code a platform](Help-code-a-platform) for research methods (WinMerge, Procmon, registry snapshots) and [Templated platform guide](Templated-platform-guide) for JSON keys.

Icons: SVG in `frontend/public/img/platform/{Platform Name}.svg` - single path, `id="FG"`, 500×500 viewBox.
