# Help code a platform

You can help even without writing Go - finding which files and registry keys change between logins is the hard part. Since version 5.0, that research maps directly into **`Platforms.json`**.

**Video walkthrough:**

<p align="center">
  <a href="https://youtu.be/xS7v-O5bmZw">
    <img alt="Platform guide video" src="https://i.imgur.com/JCxZrCu.png" height="300">
  </a>
</p>

---

## What is required?

Account switchers swap **saved login state** - files, folders, and registry values a platform writes after you sign in with "remember me" enabled. Your job is to find which paths differ between Account A and Account B.

---

## Method 1: Compare folder snapshots

Best for AppData / LocalAppData configs.

1. Sign in as Account A.
2. Copy relevant folders (e.g. `%AppData%\Spotify`, `%LocalAppData%\Spotify`) to a backup folder.
3. Sign out in the platform (or use a second Windows user) and sign in as Account B.
4. Compare live vs backup with [WinMerge](https://winmerge.org/):
   - Left: live `%AppData%\...`
   - Right: your snapshot
5. Note every file that **differs** or exists only on one side.

Common locations: `%AppData%`, `%LocalAppData%`, `%ProgramData%`, `Documents`.

---

## Method 2: Compare registry snapshots

1. Sign in as Account A.
2. [RegistryChangesView](https://www.nirsoft.net/utils/registry_changes_view.html) → create snapshot (exclude SAM/Security).
3. Sign in as Account B.
4. Compare snapshot vs current registry.
5. Filter by vendor name (e.g. `GOG`, `Epic`, `Riot`).

Export value names and data types for keys that store account ids or tokens.

---

## Method 3: Monitor live (Process Monitor)

[Process Monitor](https://learn.microsoft.com/sysinternals/downloads/procmon) logs file and registry I/O.

**Example filters:**

| Rule | Action |
|------|--------|
| Process Name is `GameLauncher.exe` | Include |
| Operation is `TCP Receive` / `TCP Send` | Exclude |

Log in and out 2–3 times. Look for `.json`, `.cfg`, `.vdf`, `.db`, `leveldb`, and registry under `HKCU\Software\{Vendor}`.

---

## Test your file list manually

1. With Account A logged in, copy candidate files to `BackupA\`.
2. Close the platform completely (Task Manager if needed).
3. Delete or rename those files on the live system (simulates logout without clicking logout).
4. Start platform → log in as Account B → copy to `BackupB\`.
5. Close platform, restore `BackupA` files, start → you should be Account A again.

If it works, those files are swap candidates. Mark which are **required** vs optional cache.

---

## Find a unique account ID

The switcher needs to know which cache folder belongs to which account without manual save every swap.

Search changed files for:

- Email, username, numeric id, JWT fragments
- "last user", `accountId`, `userId`, etc.

Tools: [Notepad++](https://notepad-plus-plus.org/), [HxD](https://mh-nexus.de/en/hxd/) for binary.

Document the file path and regex if needed - maps to `UniqueIdFile` + `UniqueIdRegex` in JSON.

---

## Fix a broken platform

Platforms change layouts in updates (e.g. Ubisoft `user.dat` → `users.dat`).

1. Check `{UserData}/Platforms.json` for the platform - do listed paths still exist?
2. Re-run Procmon / WinMerge on login.
3. Open a [GitHub issue](https://github.com/TCNOco/TcNo-Acc-Switcher/issues/new) with:
   - Clear title (`Epic Games: GameUserSettings.ini moved`)
   - Old vs new paths
   - Which files are required for a successful swap
   - Unique id location if known

---

## Add it yourself (JSON PR)

1. Copy a similar platform in [`Platforms.json`](https://github.com/TCNOco/TcNo-Acc-Switcher/blob/master/Platforms.json).
2. Edit names, paths, `ExesToEnd`, `LoginFiles`, unique id method.
3. Read [Templated platform guide](Templated-platform-guide) for key syntax.
4. Add SVG icon - see below.
5. Open a pull request.

Test locally with `Platforms.custom.json` before submitting.

---

## Platform icons (SVG)

Path: `frontend/public/img/platform/{Platform Name}.svg` (exact platform key name).

Requirements:

- Single combined path, `id="FG"`
- No `fill` on path (theme sets color)
- `viewBox="0 0 500 500"`
- Outlines expanded and merged (no stroke-only icons)

---

## Go extensions (advanced)

Most platforms need **only JSON**. Code hooks exist for special cases:

| Platform | File |
|----------|------|
| Rockstar | `internal/basic/platforms/rockstar.go` |
| EA Desktop | `internal/basic/platforms/ea_desktop.go` |
| GeForce NOW | `internal/basic/platforms/geforce_now.go` |

Only add Go code when JSON expressions cannot express the resolver.

---

## Submitting research only

No PR? Open an issue with file/registry lists - contributors can convert them to JSON.

Thank you for helping - platform research is the slowest part of maintenance.
