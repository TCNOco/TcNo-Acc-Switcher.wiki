# Common errors

Toast notifications explain many failures before a crash. Use `Ctrl+F` to find your message.

Placeholders: `<platform>` = platform name, `<account>` = account id.

---

# General

### Could not change username

**Cause:** Files under `{UserData}\LoginCache\<platform>` are locked or permissions deny write.

**Fix:** Close the target platform, run as admin if data is in a protected path, check antivirus locks.

### Could not locate logged in user

**Cause:** Required login files from `Platforms.json` are missing on disk.

**Fix:** Log into the platform normally, quit cleanly, **Save Current**. Compare live paths to `{UserData}/Platforms.json`. See [Help code a platform](Help-code-a-platform) if the launcher updated.

### WebView browser process has crashed

**Cause:** WebView2 runtime issue.

**Fix:** Repair Microsoft Edge / WebView2 (Settings → Apps → Edge → Modify → Repair) or reinstall [WebView2](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

### Another instance is running; IPC forward failed

**Cause:** Second launch could not pass arguments to the running app (Windows named pipe).

**Fix:** Close the existing instance from tray, or swap from the open window. Restart if the process is stuck.

---

# Tray

### No tray users saved / empty tray menu

**Cause:** No account has been swapped since install, or tray MRU was cleared.

**Fix:** Swap to any account once. Configure per-platform tray count in platform Settings.

**Note:** There is no separate tray app — tray is built into `TcNo-Acc-Switcher.exe`.

---

# Platform specific

## Battle.net

### BattleTag did not match naming policy

**Cause:** Legacy validation when setting BattleTag for Overwatch stats.

**Fix:** Use format `Name#1234` (4–7 char name, `#`, digits). Overwatch stats now use [Game statistics](Game-statistics-guide) with username transforms.

## Epic Games

### SU-MD-HSH: Failed to asynchronously deserialize a manifest

**Fix:** Per Epic support, add to `%LocalAppData%\EpicGamesLauncher\Saved\Config\Windows\Engine.ini`:

```ini
[Launcher]
ForceNonSslCdn=false
```

## Riot Games

### More than one install found

**Cause:** Multiple paths in `%ProgramData%\Riot Games\RiotClientInstalls.json`.

**Fix:** Remove stale install lines for games you uninstalled.

## Steam

### Failed to load steam/config/loginusers.vdf

**Fix:** See [FAQ — loginusers.vdf](FAQ---More-Info#failed-to-load-loginusersvdf).

### Could not swap. User ID is missing.

**Cause:** SteamID not in `loginusers.vdf` — account never logged in on this PC.

**Fix:** **Add New** → sign in with Remember Password.

## Discord

### Swap fails / wrong account

**Cause:** Saved while Discord was force-killed, or logout was used in Discord.

**Fix:** Quit Discord from tray → **Save Current** again. See [Platform Discord](Platform-Discord).

---

# Removed error topics

### CEF issues

CEF builds are discontinued. Install WebView2 instead. [Removed features](Removed-Features)

### Paths under `Documents\TcNo Account Switcher`

Default user data is `%AppData%\TcNo Account Switcher` (or portable folder next to exe). Update old guides accordingly.

---

# Still stuck?

1. Run with `--log-level=debug` or `-v` from CLI.
2. Note exact toast text and platform version.
3. Use the in-app feedback form with **Send log** enabled, or open a [GitHub issue](https://github.com/TCNOco/TcNo-Acc-Switcher/issues) with steps to reproduce.
4. Include the action log, whether you were running as administrator, and `CrashDump.json` if one was created.

Never paste raw tokens, cookies, account IDs, or private paths into a public issue.
