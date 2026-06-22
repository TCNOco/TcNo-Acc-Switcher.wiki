# Game statistics guide (`GameStats.json`)

Game stats show badges under accounts (rank, level, etc.) by fetching public data from websites or APIs.

Definitions live in **`GameStats.json`** (embedded + `{UserData}/GameStats.custom.json` overlay).

---

## Layout

```json
{
  "StatsDefinitions": {
    "Counter-Strike 2": { ... }
  },
  "PlatformCompatibilities": {
    "Steam": [ "Counter-Strike 2", "Apex Legends" ],
    "BattleNet": [ "Overwatch" ]
  }
}
```

- **StatsDefinitions** — one object per game
- **PlatformCompatibilities** — which games appear on which platform's accounts

---

## Per-game keys

| Key | Description |
|-----|-------------|
| `UniqueId` | Short internal id |
| `Indicator` | Superscript label before stats (e.g. `APEX`) |
| `ProcessName` | If set, refresh stats while this exe is running |
| `Url` | Request URL; `{VarName}` placeholders from `Vars` |
| `RequestCookies` | Optional cookie header |
| `Attribution` | Provider image/link shown in UI |
| `Vars` | User-prompted or autofilled variables |
| `Collect` | Named stat blocks |

### `Vars` object

Each variable:

```json
"SteamId": {
  "Autofill": "%ACCOUNTID%",
  "Display": "Steam Account ID",
  "Placeholder": "7656119xxxxxxxxxx"
}
```

- **`Autofill`** — `%ACCOUNTID%` fills from the account's unique id; supports transform pipelines (`%ACCOUNTUSERNAME%|ReplaceLast('_','-')` for BattleTags).
- **`Display`** — label in the configuration modal.

### `Collect` object

Each stat:

| Key | Description |
|-----|-------------|
| `Source` | `json` or `html` |
| `Path` | JSON path (`gjson`) or XPath (`htmlquery`) |
| `Reducer` | Optional post-processing (`firstMatchInArray`, etc.) |
| `DisplayAs` | HTML template; `%x%` = value, `%x_fmt%` = formatted |
| `DisplayFormat` | e.g. `commaNumber` |
| `DisplayPlaceholders` | Dynamic colors from numeric ranges |
| `ImageFromPath` / `ImageCacheDir` | Download and cache stat images |
| `NoDisplayIf` | Hide when value matches |
| `ToggleText` | Label in per-account stat toggles |
| `GameRunningTTL` | Refresh interval while game process active |

---

## JSON vs HTML collection

### JSON (preferred)

```json
"LVL": {
  "Source": "json",
  "Path": "level",
  "DisplayAs": "LVL %x%",
  "NoDisplayIf": "0"
}
```

Used by Apex Legends (proxy API) and Counter-Strike 2 (Leetify API).

### HTML

```json
"SR": {
  "Source": "html",
  "Path": "//div[@class='rating']",
  "Select": "innerText",
  "DisplayAs": "SR %x%"
}
```

Used when no stable API exists (e.g. Overwatch career pages).

---

## User workflow

1. Open a compatible platform (e.g. Steam).
2. Click the stats icon on an account row.
3. Fill required vars (or accept autofill).
4. Toggle which stats display.
5. Stats refresh on timer or while game process runs.

Disable categories globally in platform Settings.

---

## Custom definitions

Add or override games in:

```
{UserData}/GameStats.custom.json
```

Same schema as `StatsDefinitions` entries. Merged at runtime — useful for private stats or testing.

---

## Responsible use

Scraping/API use can burden third-party services. Built-in definitions use permitted endpoints or proxies where possible. Before submitting new public scrapers, contact maintainers so hosts can be notified.

See disclaimer in [Home](Home) and `_Footer`.

---

## Code references

| File | Role |
|------|------|
| `internal/basic/game_stats.go` | Fetch, parse, cache |
| `internal/basic/game_stats_live.go` | Live refresh while game runs |
| `internal/basic/var_transforms.go` | `%ACCOUNTID%`, BattleTag transforms |
| `embed_gamestats.go` | Embed default JSON |

---

## Removed / changed vs old wiki

- XPath-only design — **JSON `Source` added** for APIs
- `Vars` values were plain strings — now objects with `Display`, `Autofill`, `Placeholder`
- Attribution block added for provider branding
- Live refresh tied to `ProcessName` + `GameRunningTTL`

Old C# `HtmlAgilityPack` references in build docs are obsolete.
