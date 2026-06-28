# Steam

Steam has the most custom code in TcNo Account Switcher. It uses `internal/steam/` and the `PlatformSteam` UI instead of the templated engine.

Historical Steam-only builds are covered on [Platform Steam Legacy](Platform-Steam-Legacy).

## Local data

| Data | Source |
|------|--------|
| Account list | `{Steam}\config\loginusers.vdf` |
| Auto-login username | `HKCU\Software\Valve\Steam\AutoLoginUser` |
| Persona state | `{Steam}\userdata\{id}\config\localconfig.vdf` |
| Avatars and profile flags | Steam Web API / community pages, unless offline mode is enabled |

## Switching

1. Close Steam-related processes.
2. Edit `loginusers.vdf` so the target account is most recent and remembers its password.
3. Set `AutoLoginUser` in the registry.
4. Apply persona state if requested.
5. Relaunch `Steam.exe`.

Steam does not need to be open before a swap.

## Password prompts

Steam asks for a password the first time an account logs in on a PC. Enable **Remember password**.

The switcher does not store Steam passwords. It uses Steam's own remembered-login data.

If Steam asks every time, see [FAQ details](FAQ---More-Info#i-need-to-enter-a-password-every-time-i-switch---steam).

## Add accounts

1. Click **Add New** in the switcher.
2. Sign in through Steam with **Remember password** enabled.
3. Return to the switcher. The account should appear after refresh.

Do not use Steam's sign-out button for account setup.

## Remove accounts

Right-click an account and choose **Forget**.

This removes the entry from the switcher and `loginusers.vdf`. It can affect Big Picture until you sign in again.

Use **Steam -> Settings -> Tools** to restore from backup when available.

## Features

| Feature | Where |
|---------|-------|
| Persona state | Right-click account or CLI `+s:steamId:state` |
| Copy SteamID/profile link | Right-click account |
| Desktop shortcut | Right-click account -> Create Desktop Shortcut |
| Launch game after swap | Shortcut with `--run-appid=` |
| Game shortcuts bar | Scanned and pinned shortcuts |
| Per-game settings backup | Steam settings |
| Account notes and tags | Account actions |
| `-silent` / `-vgui` launch args | Steam platform settings |
| Tray quick-switch | Tray menu |

## Advanced cleaning

Open **Steam -> Settings -> Advanced Cleaning**.

These actions are destructive. Close Steam first.

### General cleaning

Deletes Steam logs, dumps, `htmlcache`, overlay logs, `appcache`, `httpcache`, and `depotcache` under Steam and `%LocalAppData%\Steam`.

### Clear login history

Deletes `loginusers.vdf`, `config.vdf`, `ssfn*` files, and registry values:

- `AutoLoginUser`
- `LastGameNameUsed`
- `PseudoUUID`
- `RememberPassword`

Steam recreates these on next launch. You will need to add accounts again.

## File reference

| Item | Path |
|------|------|
| Account list | `{Steam}\config\loginusers.vdf` |
| Persona state | `{Steam}\userdata\{id}\config\localconfig.vdf` |
| Auto-login user | `HKCU\Software\Valve\Steam\AutoLoginUser` |
| Switcher cache | `{UserData}\LoginCache\Steam\` |
| VAC cache | `{UserData}\LoginCache\Steam\VACCache\` |

Set `{Steam}` in Steam settings with **Pick Steam Folder**.
