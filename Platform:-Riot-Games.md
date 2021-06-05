# TcNo Account Switcher - Riot Games

### On this page:

-   [How does it work?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Riot-Games#how-does-the-program-work)
-   [Managing accounts: Adding accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Riot-Games#adding-accounts-to-the-riot-games-switcher-list)
-   [Managing accounts: Signing into new accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Riot-Games#signing-into-new-accounts-in-the-riot-games-switcher)
-   [Managing accounts: Removing accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Riot-Games#removing-accounts-from-the-list)
    <hr>

### How does the program work?

Collecting info (Locally only):

-   `RiotClientInstalls.json` from `%ProgramData%\Riot Games\` to see what games are currently installed, and where, as well as what `RiotClientServices.exe` to launch to run them properly. No idea why? See a shortcut for one of their games for how they launch. A little odd.
-   `RiotClientPrivateSettings.yaml` from `%LocalAppData%\Riot Games\Riot Client\Data` is copied out into a local folder when a 'new user' is added. This will be swapped out later.

Switching accounts:

-   Any process in the following list will be killed/closed: `LeagueClient.exe`, `LoR.exe`, `VALORANT.exe`, `RiotClientServices.exe`, `RiotClientUx.exe`, `RiotClientUxRender.exe`.
-   `RiotClientPrivateSettings.yaml` is swapped out for a local copy from another account.
    The Riot Games Launcher and any of the games do not "need" to be open or closed while switching accounts. Everything is automated. They should be closed by the program if running.

## Managing accounts

#### Adding accounts to the Riot Games Switcher list:

1.  Click the `Save Current` button after logging into an account with Riot Games (Or one of the game clients, as it is shared). **Do not "sign out" via Riot Games or any game**, this will forget that accounts password.

#### Signing into new accounts in the Riot Games Switcher:

1.  Click the `Add New` button.
2.  Riot Game launchers, and games will close. Make sure to start one yourself, or click the buttons ingame, then they will ask you to input your user/pass. Enter the new details and make sure "Remember password" is checked.
    After login completes, make sure to click `Save Current` in the TcNo Account Switcher - Riot Games list, next to the launch. You should be able to switch to and from this account.

#### Removing accounts from the list:

To remove an account from the list: Right-click on an account and hit "Forget". This will remove the saved, or 'cached' local files and the account will no longer show on the Account Switcher's list.
