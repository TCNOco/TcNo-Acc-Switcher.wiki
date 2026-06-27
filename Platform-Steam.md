# TcNo Account Switcher - Steam

The project started as a Steam account switcher. Steam still has the richest feature set and a dedicated UI (`PlatformSteam`).

**Legacy Steam-only builds:** [Platform Steam Legacy](Platform-Steam-Legacy) (historical).

### On this page

- [How it works](#how-it-works)
- [Why passwords?](#why-passwords)
- [Adding accounts](#adding-accounts)
- [Removing accounts](#removing-accounts)
- [Extra features](#extra-features)
- [Advanced cleaning](#advanced-cleaning)

---

## How it works

### Collecting info (local only)

| Data | Source |
|------|--------|
| Account list | `{Steam}\config\loginusers.vdf` |
| Avatars, VAC, limited status | Steam Web API / community XML (optional; disable with offline mode) |
| Mini profile decorations | Steam community pages (optional) |

### Switching accounts

1. Kill Steam-related processes.
2. Patch `loginusers.vdf` - set `mostrecent` and `RememberPassword` on the target account.
3. Set registry `HKCU\Software\Valve\Steam\AutoLoginUser` to the account username.
4. Apply persona state to `localconfig.vdf` if requested (Invisible, Offline, etc.).
5. Relaunch `Steam.exe`.

Steam does not need to be open beforehand.

### Visual indicators

- **Red border** on avatar: VAC banned, game banned, or limited account.
- **SteamID**, **last login**, **VAC info**, and **mini profile** elements are toggled in Steam → Settings.

---

## Why passwords?

Steam asks for a password on first login. Check **Remember password**. The switcher never stores passwords - only Steam's own remembered-login data.

If switching asks for a password every time, see [FAQ - Steam password](FAQ---More-Info#i-need-to-enter-a-password-every-time-i-switch---steam).

---

## Adding accounts

1. Click **Add New** - do **not** use Steam's sign-out.
2. Steam restarts to the login screen. Sign in with **Remember password** enabled.
3. The account appears in the list on next refresh (usually immediate).

Repeat for each account you want on the list.

---

## Removing accounts

Right-click → **Forget**:

- Removes from the switcher UI.
- Removes from `loginusers.vdf` (may affect Big Picture until you sign in again).

**Restore:** Steam → Settings → Tools → restore from backup if you forgot the wrong account.

---

## Extra features

| Feature | How |
|---------|-----|
| Persona (Invisible, Offline, Away, …) | Right-click account, or CLI `+s:steamId:state` |
| Copy SteamID / profile link | Right-click account |
| Desktop shortcut | Right-click → Create Desktop Shortcut |
| Launch game after swap | Shortcut with `--run-appid=` |
| Game shortcuts bar | Pin shortcuts from scanned Start Menu / library |
| Per-game settings backup | Back up / restore game configs from Settings |
| Account notes & tags | Right-click / action bar |
| `-silent` / `-vgui` launch | Platform settings launch arguments |
| Tray quick-switch | Recent Steam accounts in tray menu |

---

## Advanced cleaning

**Steam → Settings → Advanced Cleaning**

Destructive actions - no undo. Close Steam first (**Kill Steam process**).

### General cleaning

Deletes logs, dumps, `htmlcache`, overlay logs, `appcache`, `httpcache`, `depotcache` under Steam and `%LocalAppData%\Steam`.

### Clear login history

Deletes `loginusers.vdf`, `config.vdf`, `ssfn*` files, and registry values:

- `AutoLoginUser`
- `LastGameNameUsed`
- `PseudoUUID`
- `RememberPassword`

Steam recreates these on next launch. You will need to log into accounts again - use **Add New** in the switcher to keep accounts manageable.

---

## Files reference

| Item | Path |
|------|------|
| Account list | `{Steam}\config\loginusers.vdf` |
| Persona / friends UI | `{Steam}\userdata\{id}\config\localconfig.vdf` |
| Auto login user | `HKCU\Software\Valve\Steam\AutoLoginUser` |
| Switcher cache | `{UserData}\LoginCache\Steam\` |
| VAC cache | `{UserData}\LoginCache\Steam\VACCache\` |

Replace `{Steam}` with your install path (Settings → pick Steam folder).
