
# TcNo Account Switcher - Everything else

The TcNo Account Switcher supports a ton of platforms using it's new [templated system](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Templated-platform-guide). Every platform made using this (everything but Steam and BattleNet) works similarly in the same way.

### On this page:

-   [How does it work?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Everything-else#how-does-the-program-work)
-   [Managing accounts: Signing into new accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Everything-else#signing-into-new-accounts)
-   [Managing accounts: Removing accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Everything-else#removing-accounts-from-the-list)
    <hr>

### How does the program work?

Every platform works differently, and you'd need to check `Platforms.json` if you're interested in knowing exactly what this program does. Put simply platforms can:

-   Collect and cache certain files or registry entries to replace to swap accounts, or delete to sign into new accounts.

When Switching accounts:

-   Any process with specific names will be killed/closed.
-   Files and registry entries are swapped around to 'swap accounts'.
-   Finally, the program's specific exe will run, starting the platform - Now signed into another account. You don't need to close or open the platform when switching accounts. Everything is automated.

## Managing accounts

#### Signing into new accounts:

1.  Click the `Add New` button.
2.  The platform will restart, and ask you to input the user/pass. Enter the new details and make sure "Remember password" is checked. You should be able to switch to and from this account.
3. Click Save Current in the account switcher to save the account you just logged into.

#### Removing accounts from the list:

To remove an account from the list: Right-click on an account and hit "Forget". The account and it's cached files will be removed from the TcNo Account Switcher. Don't worry, your actual account isn't touched - jus the TcNo Account Switcher.
