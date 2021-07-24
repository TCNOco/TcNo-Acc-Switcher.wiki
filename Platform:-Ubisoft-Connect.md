# TcNo Account Switcher - Ubisoft Connect

### On this page:

-   [How does it work?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Ubisoft-Connect#how-does-the-program-work)
-   [Managing accounts: Adding accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Ubisoft-Connect#adding-accounts-to-the-ubisoft-connect-switcher-list)
-   [Managing accounts: Signing into new accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Ubisoft-Connect#signing-into-new-accounts-in-the-ubisoft-connect-switcher)
-   [Managing accounts: Removing accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Ubisoft-Connect#removing-accounts-from-the-list)
    <hr>

### How does the program work?

Collecting info (Locally only):

-   Your Ubisoft Connect UserID is collected from `{UbiInstallLocation}\logs\launcher_log.txt`. This file logs a bunch of info from the program, as well as userIDs. The last one will be the last account logged into, your one.
-   `Settings.yml` and `users.dat` are copied from `%appdata%\Ubisoft Game Launcher\users.dat` into your accounts' `LoginCache` folder, and swapped on account 'swap'. These are very finicky and need to be updated every time the account is switched, hence the "Saved" message for the last account you were logged into.
-   Your username used to be foudn in `users.dat`, but since 2021-07-24, this is no longer possible. You will be aksed for a username the first time you save your account.
-   The cached profile picture Ubisoft Connect creates can be found in the `{UbiInsallLocation}\cache\avatars` folder, as the UserID mentioned earlier. This is also copied in.

Switching accounts:

-   Any process with `upc` will be killed/closed.
-   The files mentioned earlier are swapped out in their relative directories, just after saving the previous account login. Small important changes are made each time an account is used.
-   `{UbiInstallLocation}\upc.exe` is started.
    Ubisoft Connect does not "need" to be open or closed while switching accounts. Everything is automated.

## Managing accounts

#### Adding accounts to the Ubisoft Connect Switcher list:

1.  Click the `Save Current` button after logging into an account with Ubisoft Connect. **Do not "sign out" via Ubisoft Connect**, this will forget that accounts password.

#### Signing into new accounts in the Ubisoft Connect Switcher:

1.  Click the `Add New` button.
2.  Ubisoft Connect will restart, and ask you to input the user/pass. Enter the new details and make sure "Remember password" is checked.
    After login completes, make sure to click `Save Current` in the TcNo Account Switcher - Ubisoft Connect list, next to the launch. You should be able to switch to and from this account.

#### Removing accounts from the list:

To remove an account from the list: Right-click on an account and hit "Forget". This will add it to an "ignore" list in the account switcher, and will no longer show on the Account Switcher's list.
If you "forgot" an account you didn't want to remove, you can 'restore' it in the settings window.
