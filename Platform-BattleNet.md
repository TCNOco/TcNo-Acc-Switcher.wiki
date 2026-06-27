# TcNo Account Switcher - Battle.net

Battle.net support was originally contributed by [iR3turnZ](https://github.com/HoeblingerDaniel). In the current app it uses the **templated platform system** (`Platforms.json`) with a built-in SQLite username helper - not a separate hardcoded switcher.

### On this page

- [How it works](#how-it-works)
- [Overwatch stats](#overwatch-stats)
- [Adding accounts](#adding-accounts)
- [Removing accounts](#removing-accounts)

---

## How it works

### Collecting info (local)

- Account emails from `%AppData%\Battle.net\Battle.net.config` (first saved account name in JSON).
- Usernames can be resolved from Battle.net's local SQLite storage (see `Extras` in `Platforms.json`).

### Switching accounts

1. Close Battle.net processes (`Battle.net.exe`, agents, helpers).
2. Swap cached config files and clear session data per `Platforms.json`.
3. Reorder or replace `Battle.net.config` so the target email is first (remember-password flow).
4. Launch `Battle.net.exe`.

Battle.net does not need to be open beforehand.

---

## Overwatch stats

The old dedicated **BattleTag + Overwatch SR** UI was removed. Overwatch career data is now a **[game statistic](Game-statistics-guide)** entry in `GameStats.json`:

- Game: **Overwatch**
- Platform compatibility: **Battle.net**
- Variable: `BattleTag` (can autofill from account username with `ReplaceLast` transform)

Enable stats on an account via the stats modal on the account row. Requires public career profile on PlayOverwatch.

---

## Adding accounts

1. Click **Add New** (not Battle.net sign-out).
2. Battle.net restarts; sign in with **Remember password**.
3. Account should appear automatically from config detection.

If it does not appear, use **Save Current** after login.

---

## Removing accounts

Right-click → **Forget** - hides from the list and adds to ignore metadata. Does not delete your Battle.net account.

Restore forgotten accounts from platform Settings → Tools when backups exist.

---

## Files reference

See the **BattleNet** block in `{UserData}/Platforms.json` for the live list. Commonly involved:

| Item | Path |
|------|------|
| Saved account names | `%AppData%\Battle.net\Battle.net.config` |
| Local data | `%AppData%\Battle.net\` |
| Switcher cache | `{UserData}\LoginCache\BattleNet\` |

CLI: `TcNo-Acc-Switcher.exe +b:<uniqueId>` - unique ID is typically the account email or internal ID from `ids.json`.
