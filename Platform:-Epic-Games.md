
# TcNo Account Switcher - Epic Games
### On this page:
- [How does it work?]()
- [Managing accounts: Adding accounts]()
- [Managing accounts: Signing into new accounts]()
- [Managing accounts: Removing accounts]()
<hr>

### How does the program work?
Collecting info (Locally only):
- `GameUserSettings.ini` from `%LocalAppData%\EpicGamesLauncher\Saved\Config\Windows` into your accounts `LoginCache` folder, and swapped on account 'swap'. These are very finicky and need to be updated every time the account is switched, hence the "Saved" message for the last account you were logged into.
- `AccountId` from `HKEY_CURRENT_USER\Software\Epic Games\Unreal Engine\Identifiers` is read and stored in a file, in the aforementioned `LoginCache`, and stored in the `LoginCache\Epic\ids.json` file.

Switching accounts:
- Any process with `EpicGamesLauncher` will be killed/closed.
- The file mentioned earlier is swapped out in int it's directory, just after saving the previous account login. The registry value is also swapped out. Small important changes are made each time an account is used.
- `{EpicInstallLocation}Launcher\Portal\Binaries\Win32\EpicGamesLauncher.exe` is started.
The Epic Games Launcher does not "need" to be open or closed while switching accounts. Everything is automated.

## Managing accounts
#### Adding accounts to the Epic Games Switcher list: 
1. Click the `Save Current` button after logging into an account with Epic Games. **Do not "sign out" via Epic Games**, this will forget that accounts password.

#### Signing into new accounts in the Epic Games Switcher:
1. Click the `Add New` button.
2. Epic Games will restart, and ask you to input the user/pass. Enter the new details and make sure "Remember password" is checked.
After login completes, make sure to click `Save Current` in the TcNo Account Switcher - Epic Games list, next to the launch. You should be able to switch to and from this account.

#### Removing accounts from the list:
To remove an account from the list: Right-click on an account and hit "Forget". This will add it to an "ignore" list in the account switcher, and will no longer show on the Account Switcher's list.