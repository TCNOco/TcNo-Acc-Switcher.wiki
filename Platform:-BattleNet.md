
# TcNo Account Switcher - BattleNet
The TcNo Account Switcher now includes a Battle.Net account switcher, largely thanks to contributor [iR3turnZ](https://github.com/HoeblingerDaniel).

### On this page:
- [How does it work?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-BattleNet#how-does-the-program-work)
- [What does the Battle Tag do?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-BattleNet#what-does-setting-a-battle-tag-do)
- [Other features: Overwatch SR](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-BattleNet#overwatch-sr)
- [Managing accounts: Adding accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-BattleNet#adding-accounts-to-the-battlenet-switcher-list)
- [Managing accounts: Signing into new accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-BattleNet#signing-into-new-accounts-in-the-battlenet-switcher)
- [Managing accounts: Removing accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-BattleNet#removing-accounts-from-the-list)
<hr>

### How does the program work?
Collecting info (Locally only):
- Account emails are collected from `%appdata%\Battle.net\Battle.net.config`
- Overwatch info (if BattleNet Tag is set via the Right-Click context menu) is collected from `https://playoverwatch.com/en-us/career/pc/{BattleTag, Eg: Steve-1424}`

Switching accounts:
- Any process with `Battle.net` will be killed/closed.
- The account that is logged into automatically, is the first email on the list of emails you've logged in with through: `%appdata%\Battle.net\Battle.net.config`. Simply moving an email from later to the first spot, and opening BattleNet will log you into that account - provided you had Remember Password checked when starting it.
- `{BattleNetInstallLocation}\Battle.net.exe` is started.
BattleNet does not "need" to be open or closed while switching accounts. Everything is automated.

### What does setting a Battle Tag do?
When you Right-Click an account, you can Set a Battle Tag. By doing this, it will enable the Overwatch checker for that account. If your profile information is public and accessible, your SR, as well as other info, will be displayed in the account switcher. 
By default, your account's name in the account switcher will just be your account's email, as collected earlier.

### Overwatch SR
If you would like to use this feature, make sure that you have `Show Overwatch SR beneath an Account and use the Overwatch profile picture` Checked in the Settings section. As long as an account has a Battle Tag set (Shown above), it should display properly on the list.

## Managing accounts
#### Adding accounts to the BattleNet Switcher list: 
1. Click the `Save Current` button after logging into an account with BattleNet. **Do not "sign out" via BattleNet**, this will forget that accounts password.

#### Signing into new accounts in the BattleNet Switcher:
1. Click the `Add New` button.
2. BattleNet will restart, and ask you to input the user/pass. Enter the new details and make sure "Remember password" is checked.
After login completes, make sure to click `Save Current` in the TcNo Account Switcher - BattleNet list, next to the launch. You should be able to switch to and from this account.

#### Removing accounts from the list:
To remove an account from the list: Right-click on an account and hit "Forget". This will add it to an "ignore" list in the account switcher, and will no longer show on the Account Switcher's list.
If you "forgot" an account you didn't want to remove, you can 'restore' it in the settings window.