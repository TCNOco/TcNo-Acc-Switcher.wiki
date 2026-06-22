# FAQ — More info

Expanded answers for [FAQ — Index](Frequently-Asked-Questions).

---

# TcNo Account Switcher

## Will this program steal my accounts?

No — assuming you download from [official releases](https://github.com/TCNOco/TcNo-Acc-Switcher/releases). The app swaps local login state; it does not collect passwords. Token files copied to `LoginCache` stay on your machine unless **you** share them or other malware reads them.

Open source means you can audit the code or [build it yourself](Building-from-source-code).

## Does Microsoft Edge WebView2 install the Microsoft Edge browser?

No. WebView2 is a shared runtime component. The app UI renders inside WebView2; you do not need the full Edge browser installed separately for that.

## Can I put this program on a USB (portable)?

Yes.

1. Extract the portable `.zip` / `.7z` to the USB.
2. Run `TcNo-Acc-Switcher.exe`.
3. Optional: **Settings → System → User data location** → point to a folder on the USB so accounts travel with the drive.

**Caveats:**

- Platform login tokens are still per-machine; another PC may ask for passwords again.
- Keep the drive letter consistent if paths are absolute in settings.
- WebView2 must exist on each host Windows PC.

Portable auto-detect: if `{exe folder}\TcNo Account Switcher\` exists, it is used as user data.

## The TcNo Account Switcher is blue on launch. Can't interact.

WebView2 is missing or broken.

1. Install [WebView2 Evergreen](https://go.microsoft.com/fwlink/p/?LinkId=2124703).
2. Or repair Edge/WebView2: Settings → Apps → Microsoft Edge → Modify → Repair.

**Note:** CEF is no longer an option. See [Removed features](Removed-Features).

## How do I completely reset / wipe / clear cache for the switcher?

Go to your user data folder (default `%AppData%\TcNo Account Switcher`):

| Path | Effect |
|------|--------|
| `LoginCache/` | Saved accounts and swapped files |
| `Settings/` | Per-platform settings |
| `TcNo-Acc-Switcher.settings.json` | App settings (theme, tray, language, …) |
| `wwwroot/` | Custom backgrounds |
| `WebViewCache/` | WebView2 cache |
| `Platforms.json` | Reset platform catalog (re-downloaded on launch) |
| `Platforms.custom.json` | Local platform overrides |
| `GameStats.custom.json` | Local game statistics overrides |
| `CrashDump.json` | Last recorded crash context, if present |
| `Statistics.json` | Local usage stats |
| `Tray_Users.json` | Tray MRU list |
| `img/profiles/` | Cached avatars |

Delete what you need; keep the exe install folder separate.

## How do I clean reinstall the TcNo Account Switcher?

1. Uninstall via Windows Settings (if you used the installer).
2. Delete install folder (default `C:\Program Files\TcNo Account Switcher`).
3. Delete user data folder (default `%AppData%\TcNo Account Switcher`).
4. Reinstall from [Releases](https://github.com/TCNOco/TcNo-Acc-Switcher/releases).

No `_FIRST_RUN.exe` or .NET runtimes required on the new version.

---

# Platforms

## I need to enter a password every time I switch

**Universal rule:** Use **Add New** in the switcher — never the platform's sign-out.

**Steam & Battle.net** auto-list accounts but still need Remember Password on each login.

**Other platforms:** Add New → login → **Save Current** for each account.

Also check: VPNs, HWID spoofers, and disk cleaners can invalidate remembered logins.

## My accounts aren't switching

1. Confirm the platform **closes** during swap (Task Manager).
2. Try closing the platform manually before swapping.
3. **Platform → Settings →** change **close method** (Combined / Close / TaskKill). Save and retry.
4. Verify exe path in settings.
5. Check [Common errors](Common-errors) for toast messages.
6. Inspect `{UserData}/Platforms.json` — paths may be outdated after a launcher update.

## How do I manually remove accounts from the TcNo Account Switcher?

`{UserData}/LoginCache/{Platform}/`:

- Delete account subfolders for templated platforms.
- Edit `ids.json` / `order.json` if you need surgical removal.

Steam: use **Forget** (edits `loginusers.vdf`) or edit VDF manually.

This does not log you out on the service — only removes switcher entries.

---

# Steam

## Failed to load loginusers.vdf

1. **Steam → Settings** — confirm install path (**Pick Steam Folder**).
2. Inspect `{Steam}\config\loginusers.vdf` for corruption (stray quotes, broken syntax).
3. Try restoring from `loginusers.vdf_last` in the same folder.
4. Last resort: delete VDF and re-login via **Add New** for each account.

Example valid structure:

```
"users"
{
  "76561198064588130"
  {
    "AccountName"    "login_username"
    "PersonaName"    "DisplayName"
    "RememberPassword"    "1"
    "mostrecent"    "1"
    ...
  }
}
```

## I need to enter a password every time I switch — Steam

Same as general password advice, plus:

- Uncheck "Don't save account credentials" in Steam → Settings → Account.
- Avoid VPN / cleaner tools that touch Steam login files.
- Clear login data only via [Advanced Cleaning](Platform-Steam#advanced-cleaning) if you intend to re-auth everything.

See [Steam's interfering programs list](https://help.steampowered.com/en/faqs/view/1F39-DCB4-FF28-5748).

---

# Obsolete FAQ topics

These applied to old .NET builds only — see [Removed features](Removed-Features):

- CEF vs WebView switching (`WindowSettings.json`, `ActiveBrowser`)
- .NET 8 / ASP.NET runtime installation
- `_FIRST_RUN.exe`
- Separate Tray executable
- `userdata_path.txt`
