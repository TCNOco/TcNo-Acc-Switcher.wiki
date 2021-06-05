# TcNo Account Switcher - Origin

### On this page:

-   [How does it work?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Origin#how-does-the-program-work)
-   [Managing accounts: Adding accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Origin#adding-accounts-to-the-origin-switcher-list)
-   [Managing accounts: Signing into new accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Origin#signing-into-new-accounts-in-the-origin-switcher)
-   [Managing accounts: Removing accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Origin#removing-accounts-from-the-list)
    <hr>

### How does the program work?

Collecting info (Locally only):

-   Unlike other account switchers in this program, this one can not collect usernames from your files, so you will be asked to add a username for the account when adding it to the list.
-   Multiple files and folders from `%appdata%\Origin` are copied into your accounts `LoginCache` folder, and swapped on account 'swap'. These are very finicky and need to be updated every time the account is switched, hence the "Saved" message for the last account you were logged into.
-   The cached profile picture Origin creates can be found using "UserAvatarCacheURL" in the `local.xml` file, in your Roaming folder, mentioned above. This is copied into the program's folder as well.

Switching accounts:

-   Any process with `origin` will be killed/closed.
-   The files mentioned earlier are swapped out in their relative directories, just after saving the previous account login. Small important changes are made each time an account is used.
-   `{OriginInstallLocation}\Origin.exe` is started.
    Origin does not "need" to be open or closed while switching accounts. Everything is automated.

## Managing accounts

#### Adding accounts to the Origin Switcher list:

1.  Click the `Save Current` button after logging into an account with Origin. **Do not "sign out" via Origin**, this will forget that accounts password.

#### Signing into new accounts in the Origin Switcher:

1.  Click the `Add New` button.
2.  Origin will restart, and ask you to input the user/pass. Enter the new details and make sure "Remember password" is checked.
    After login completes, make sure to click `Save Current` in the TcNo Account Switcher - Origin list, next to the launch. You should be able to switch to and from this account.

#### Removing accounts from the list:

To remove an account from the list: Right-click on an account and hit "Forget". This will add it to an "ignore" list in the account switcher, and will no longer show on the Account Switcher's list.
If you "forgot" an account you didn't want to remove, you can 'restore' it in the settings window.
