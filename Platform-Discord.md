# TcNo Account Switcher — Discord

Discord, **Discord Canary**, and **Discord PTB** are separate entries in `Platforms.json` with nearly identical file layouts.

### On this page

- [How it works](#how-it-works)
- [Adding accounts](#adding-accounts) — **read this**
- [Switching accounts](#switching-accounts)
- [Removing accounts](#removing-accounts)

---

## How it works

Discord stores session data under `%AppData%\discord` (or `DiscordCanary` / `DiscordPTB`).

### Swapped data (see `Platforms.json` for full list)

- `Local Storage\leveldb\` — includes multi-account store (used for user ID / avatar vars)
- `Session Storage`, `blob_storage`, `Network`, cache folders, `settings.json`, etc.

### Unique user ID

`UniqueIdMethod: LEVELDB` reads the active user id from LevelDB (`MultiAccountStore`).

### Profile picture & username

`Extras.variables` in `Platforms.json` resolve username and avatar URL from LevelDB automatically — no manual console JS paste required in the current app.

### Switching

1. Close Discord (`ExitBeforeInteract` / Electron close method).
2. Replace AppData files with the cached copy for the target account.
3. Launch via `%LocalAppData%\Discord\Update.exe --processStart Discord.exe` (paths vary per variant).

---

## Adding accounts

Discord only persists some data on **normal quit** — not force-kill.

1. Log into the account in Discord.
2. **Quit Discord properly** — tray icon → Quit Discord (not Task Manager).
3. In the switcher: **Save Current** and name the account (or accept auto-detected name/avatar).
4. To add another account: **Add New** → sign in in Discord → quit normally → **Save Current**.

**Never use Discord's log out** if you want switching to keep working — that invalidates tokens.

---

## Switching accounts

Double-click or **Login**. The app closes Discord, swaps files, and restarts.

If swap fails, ensure Discord was fully closed before the last save (`ExitBeforeSave` is enabled for Discord).

---

## Removing accounts

Right-click → **Forget** removes the cached folder and list entry. Your Discord account is unchanged.

---

## Tips

| Issue | Fix |
|-------|-----|
| Wrong avatar after switch | Re-save account after a clean Discord quit |
| Switch does nothing | Enable different **close method** in platform Settings |
| Multiple Discord installs | Pick the correct variant (Stable / PTB / Canary) on the home screen |

---

## Files reference

| Variant | AppData folder |
|---------|----------------|
| Discord | `%AppData%\discord` |
| Canary | `%AppData%\discordcanary` |
| PTB | `%AppData%\discordptb` |

Full `LoginFiles` keys: `{UserData}/Platforms.json` → `"Discord"` (or Canary / PTB).
