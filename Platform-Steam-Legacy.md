# Steam legacy build

This page documents the Steam-only .NET Framework 4.8 release, v3.0.02. The current app is a Go + Wails build with many platform entries. For current Steam switching, see [Platform Steam](Platform-Steam).

Final legacy release:

- [TcNo Account Switcher v3.0.02](https://github.com/TcNobo/TcNo-Acc-Switcher/releases/tag/3.0.02)
- [.NET Framework 4.8 Runtime web installer](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-web-installer)
- [.NET Framework 4.8 Runtime offline installer](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-offline-installer)
- [Other .NET Framework 4.8 languages](https://dotnet.microsoft.com/download/dotnet-framework/net48)
- [Screenshots](https://imgur.com/prhdlks)

## Run it

Install the legacy installer or extract the portable `.zip`, then run:

```text
TcNo Account Switcher.exe
```

If [HardenTools](https://github.com/securitywithoutborders/hardentools) blocked `cmd.exe`, the legacy app can crash. Re-enable Command Prompt access before running it.

## How the legacy switcher worked

1. Read accounts from `C:\Program Files (x86)\Steam\config\loginusers.vdf`.
2. Set the selected account as latest and set Remember Password to true.
3. Set `HKCU\Software\Valve\Steam\AutoLoginUser`.
4. Close processes starting with `Steam`.
5. Restart `Steam.exe`.

Legacy options included administrator launch, hidden VAC status, SteamID display, and persona state such as Invisible or Offline.

## Support status

The legacy build is historical. Use the current release unless you specifically need the old Steam-only app.
