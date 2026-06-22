# Templated platform guide (`Platforms.json`)

Since version 5.0 (2022), most platforms are defined in **`Platforms.json`** instead of C# code. The Go rewrite uses the same schema (see `internal/platform/descriptor.go`).

#### Video guide

<p align="center">
  <a href="https://youtu.be/xS7v-O5bmZw">
    <img alt="Adding platforms video" src="https://i.imgur.com/JCxZrCu.png" height="300">
  </a>
</p>

---

## File locations

| File | Purpose |
|------|---------|
| Repo `Platforms.json` | Source of truth in git; embedded at build |
| `{UserData}/Platforms.json` | Live catalog on your PC; auto-updated |
| `{UserData}/Platforms.custom.json` | Your overrides without replacing the whole file |

Set a custom catalog path in **Settings → System** (`platformsJsonPath`).

---

## Top-level layout

```json
{
  "Platforms": {
    "Escape from Tarkov": { ... },
    "Steam": { ... }
  },
  "Platform-WIP": { }
}
```

Platform **object key** = display name (must match icon filename in `frontend/public/img/platform/`).

---

## Required keys

### `Identifiers` (array of strings)

Short names for CLI/protocol. **First entry = primary** (`+s:`, `+b:`, etc.). Must be unique across all platforms.

### `ExeLocationDefault` (string or array)

Default path to the launcher `.exe`. Can list fallbacks. Supports `%ProgramFiles%`, `%LocalAppData%`, etc.

### `ExesToEnd` (array)

Process names to terminate on swap. Prefix with `SERVICE:` for Windows services.

### `PathListToClear` (array)

Files/folders/registry keys to remove when **adding a new account** (logout flow). Use `"SAME_AS_LOGIN_FILES"` alone to mirror all `LoginFiles` keys.

### `LoginFiles` (object)

Maps **live system path** → **relative path inside** `LoginCache/{Platform}/{accountId}/`.

**Key formats:**

| Prefix / form | Meaning |
|---------------|---------|
| `%AppData%\file` | Regular file or folder |
| `path\*` | Recursive copy/delete |
| `path\data_*` | Wildcard (non-recursive) |
| `REG:HKCU\Path:ValueName` | Registry string value |
| `JSON:file::query` | JSON file field |
| `JSON_SELECT_FIRST,:` | First segment of delimited string |
| `JSON_EMPTY_VALUE::file::query` | Clear JSON field on switch |
| `SQLITE:file::query` | SQLite scalar |
| `leveldb:path:key` | LevelDB value (Discord) |

If `AllFilesRequired` is `true`, missing entries abort the swap (with logged warnings).

---

## Unique account ID

Each platform needs a stable id for the logged-in user.

| Key | Description |
|-----|-------------|
| `UniqueIdFile` | Path, registry key, or leveldb reference |
| `UniqueIdMethod` | `REGKEY`, `CREATE_ID_FILE`, `FILE_MD5`, `LEVELDB`, `BUILTIN`, `STEAM`, JSON_SELECT variants |
| `UniqueIdRegex` | Optional regex on file contents; `EMAIL_REGEX` is a built-in preset |

`UniqueIdFile` entries that are files/registry must also appear in `LoginFiles` so swaps include them.

### Methods (Go implementation)

- **CREATE_ID_FILE** — writes `TcNoAccSwitcher-ID.instance` on first save
- **REGKEY** — read/write registry string
- **LEVELDB** — read key from Chromium LevelDB (Windows snapshot copy)
- **BUILTIN** — platform-specific Go resolver (Rockstar, EA, GeForce NOW)
- **STEAM** — delegated to Steam service (not for generic platforms)
- **JSON_SELECT / JSON_SELECT_FIRST / JSON_SELECT_LAST** — parse JSON config files

---

## Optional keys

| Key | Purpose |
|-----|---------|
| `ExitBeforeInteract` | Kill platform before reading files for save |
| `ExitBeforeSave` | Kill platform before writing cache (Discord) |
| `RegDeleteOnClear` | Delete registry values instead of clearing |
| `ExeExtraArgs` | Args for launcher (e.g. Discord `Update.exe --processStart`) |
| `GetPathFromShortcutNamed` | Resolve install dir from Start Menu `.lnk` name (`\|` for alternates) |

### `Extras` object

| Key | Purpose |
|-----|---------|
| `CachePaths` | Enables **Clear cache** button |
| `BackupFolders` | Folder backup/restore in settings |
| `BackupFileTypesInclude` / `Ignore` | Filter extensions for partial backup |
| `ShortcutFolders` | Scan for `.lnk` / `.url` game shortcuts |
| `ShortcutIgnore` | Substring filter for shortcuts |
| `ShortcutIncludeMainExe` | Show/hide launch-platform button (default true) |
| `SearchStartMenuForIcon` | Resolve tray/button icon from Start Menu |
| `ClosingMethod` | `Combined`, `Close`, or `TaskKill` |
| `ForceClosingMethod` | Skip combined fallback |
| `ProfilePicPath` / `ProfilePicFromFile` / `ProfilePicRegex` | Avatar resolution |
| `BuiltInUsernameFile` / `BuiltInProfileImageFile` / `BuiltInUserId` | Template strings with `%variables%` |
| `variables` | Named resolvers (often `leveldb:...`) |

---

## Environment variables

| Variable | Expands to |
|----------|------------|
| `%AppData%`, `%LocalAppData%`, `%ProgramFiles%`, … | Standard Windows folders |
| `%Platform_Folder%` | Directory containing platform exe |
| `%TCNO_UserData%` | User data root |
| `%TCNO_AppData%` | Install directory |
| `%Documents%`, `%Music%`, `%Pictures%`, `%Videos%` | User folders |
| `%StartMenu%`, `%StartMenuAppData%`, `%StartMenuProgramData%` | Start menu paths |
| `%UniqueId%` | Current account id in templates |
| `%LARGEST%` | Largest file in folder (profile pics) |

If `LoginFiles` touches `%TCNO_AppData%`, the app may prompt to restart as administrator.

---

## Special username JSON (profile image)

When saving/renaming, usernames may embed JSON for custom avatars:

```text
MyName:{"image":"https://example.com/avatar.png"}
```

Parsed in `internal/basic` account name handling. Used when automatic profile pic detection is insufficient.

---

## Customisation workflow

1. Copy an existing platform block in `Platforms.json`.
2. Adjust paths using [Help code a platform](Help-code-a-platform) research.
3. Test locally via `Platforms.custom.json` or by editing user data copy.
4. Submit a PR with JSON + SVG icon.

---

## Future: plugin DLLs

A plugin folder for `.dll` hooks was planned but **is not implemented**. See [Removed features](Removed-Features).

---

## Code references

| Topic | Go package |
|-------|------------|
| Descriptor parsing | `internal/platform/descriptor.go` |
| Swap/save flow | `internal/basic/flow.go` |
| Unique ID readers | `internal/basic/unique_id.go` |
| Variable transforms | `internal/basic/var_transforms.go` |
| Regex helpers | `internal/basic/helpers.go` |

Old wiki links to `Globals.cs` and `BasicSwitcherFuncs.cs` refer to the deprecated C# codebase.
