# CLI & Protocol

The same executable runs the GUI, headless swaps, and protocol handlers. No separate CLI binary.

```text
TcNo-Acc-Switcher.exe --help
```

---

## Quick reference

| Action | Example |
|--------|---------|
| Steam swap | `TcNo-Acc-Switcher.exe +s:76561198064588130` |
| Steam swap + persona | `TcNo-Acc-Switcher.exe +s:76561198064588130:3` |
| Other platform swap | `TcNo-Acc-Switcher.exe +b:email@example.com` |
| Open GUI to platform | `TcNo-Acc-Switcher.exe Steam` or `--page=Steam` |
| Logout / add new | `TcNo-Acc-Switcher.exe logout:Steam` |
| List platforms | `TcNo-Acc-Switcher.exe --list-platforms` |
| List accounts | `TcNo-Acc-Switcher.exe --list-accounts` |
| JSON output | add `--json` to list commands |
| Start hidden (tray) | `TcNo-Acc-Switcher.exe -tray` |
| Verbose logs | `-v` or `--log-level=debug` |

**Platform short name** = first entry in `"Identifiers"` for that platform in `Platforms.json` (e.g. Steam → `s`, Battle.net → `b`).

---

## Swap syntax

```text
+<platformShort>:<uniqueId>[:optionalArg]
```

- **Steam optional arg:** persona state integer (`0` Offline … `7` Invisible). Example Away: `+s:76561198064588130:3`.
- **Other platforms:** usually only `+<id>:<uniqueId>` unless documented in `Platforms.json`.

### Passthrough launch arguments

Arguments after the swap token that are not TcNo flags are passed to the platform executable:

```text
TcNo-Acc-Switcher.exe +s:76561198064588130 -silent
```

---

## Shortcut / game launch modifiers

Used by desktop shortcuts and game tiles:

| Flag | Description |
|------|-------------|
| `--run-appid=<id>` | After Steam swap, run `steam://rungameid/<id>` |
| `--run-shortcut=<url-encoded-shortcut>` | After swap, launch a `.lnk` or `.url`. The value is URL-decoded, reduced to a basename, then searched in `LoginCache/Shortcuts`, Desktop, and Start Menu. |

Example shortcut target:

```text
"C:\Program Files\TcNo Account Switcher\TcNo-Acc-Switcher.exe" +s:76561198064588130 --run-appid=730
```

Create shortcuts from the UI: right-click account → **Create Desktop Shortcut**.

---

## Logout

Clears login data so you can sign into a **new** account (same as **Add New** in the GUI):

```text
TcNo-Acc-Switcher.exe logout
TcNo-Acc-Switcher.exe logout:Discord
TcNo-Acc-Switcher.exe logout:Steam
```

A third `:accountId` segment is parsed for protocol compatibility and reserved future use, but the current logout flow clears the platform login state rather than a specific account.

---

## Open GUI to a page

```text
TcNo-Acc-Switcher.exe Steam
TcNo-Acc-Switcher.exe --page="Epic Games"
```

Useful after **Restart as administrator** (`--page=` preserves navigation).

---

## List commands (headless)

```text
TcNo-Acc-Switcher.exe --list-platforms
TcNo-Acc-Switcher.exe --list-accounts
TcNo-Acc-Switcher.exe --list-accounts=Steam --json
```

---

## Second instance (Windows)

If the app is already running, a second launch **forwards arguments** to the running instance via a named pipe (e.g. tray already open, shortcut triggers swap in existing process).

---

## Protocol handler (`tcno://`)

Enable in **Settings → System → Protocol handler**.

Syntax mirrors CLI swaps:

```text
tcno://s:76561198064588130
tcno://s:76561198064588130:3
tcno://d:123456789012345678
```

Use in Win+R, browser links, or automation tools.

---

## Platform identifiers

Primary identifiers (first in each `Identifiers` array):

| Platform | IDs |
|----------|-----|
| Steam | `s`, `steam`, `valve` |
| Battle.net | `b`, `bnet`, `battlenet`, `blizzard` |
| Discord | `d`, `discord` |
| Discord Canary | `dc`, `discordcanary`, `canary` |
| Discord PTB | `dp`, `discordptb`, `ptb` |
| Epic Games | `e`, `epg`, `epic`, `epicgames` |
| EA Desktop | `ea`, `eadesktop` |
| Origin | `o`, `origin` |
| Ubisoft | `u`, `ubi`, `ubisoft`, `uplay` |
| Riot | `r`, `riot`, `riotgames` |
| GOG | `g`, `gog`, `gog2` |
| Rockstar | `rs`, `rockstar`, `socialclub` |
| GeForce NOW | `gn`, `geforce`, `geforcenow` |
| Escape from Tarkov | `eft`, `bsg`, `tarkov` |
| OBS | `obs` |
| Albion | `ao`, `albion`, `albiononline` |
| Arena Breakout | `abi`, `arenabreakout` |
| Delta Force | `dfho`, `deltaforce`, `hawkops` |
| MTG Arena | `mtga`, `magicarena` |
| Meta Horizon | `mhl`, `metahorizon`, `metalink` |
| Oculus | `oc`, `oculus` |
| PS Remote Play | `psr`, `psrp`, `psremote` |
| Roblox | `rb`, `roblox`, `rblx` |
| Jagex | `jagex`, `osrs`, `runescape` |

Always check [`Platforms.json`](https://github.com/TCNOco/TcNo-Acc-Switcher/blob/master/Platforms.json) for the authoritative list.

---

## User-data move (advanced)

When relocating user data through Settings, the app may restart with:

```text
--userdata-move-from=<old> --userdata-move-to=<new>
```

Normally handled automatically; documented for troubleshooting.
