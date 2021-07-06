# TcNo Account Switcher - Discord

### On this page:
-   [Why a password?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Discord#why-a-password)
-   [How does it work?](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Discord#how-does-the-program-work)
-   [Managing accounts: Adding accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Discord#adding-accounts-to-the-discord-switcher-list) - **IMPORTANT**
-   [Managing accounts: Signing into new accounts](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Discord#signing-into-new-accounts-in-the-discord-switcher)
-   [Managing accounts: Removing accounts from the list](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Discord#removing-accounts-from-the-list)
    <hr>
### Why a password?
You may have noticed that this account switcher works differently from the others. The most obvious is that it asks you to set and use a password for the account switcher. Why?

Well, to put it simply:
Discord runs on Electron, a Chromium web browser - with some extra back-end and features. Your login or 'session' is stored as cookies, among other items, through means of a "Token". This token is something 'Discord Stealers' and malicious parties go after - granting them access to your account. It's basically a Username/Password combo that authenticates your device. It is stored in plain text in the  `%AppData%\Discord\...` folder.

This program works by swapping out usernames, and other indicators telling a program what account to use, and programs usually take care of remembering the tokens... but not with Discord, as it's just a browser and a website. To swap out this type of account, the TcNo Account Switcher copies files out and swaps them - including ones that have your token in them.

That's what the password is for. The files containing your tokens are encrypted and stored in the `Login Cache` folder. This program cares about not having your sensitive info needlessly in plain text.

**But why don't Discord encrypt it?** Account stealers exist for most, if not all platforms. Everything has to store your details somewhere, and lots of platforms check against your computer details. Discord may have updated to be one of them now since stealing tokens is very common. If your files are encrypted, you either need to enter a password each time, or store it elsewhere... Breaking the chain of security. Don't forget: if someone has full access to your files already, there's likely a lot more they could do.


### How does the program work?

Collecting info (Locally only):
Discord stores all your information in the `%AppData%\Discord` folder. This application swaps out those files, swapping your account.
-   The `Local Storage`, `Session Storage` and `blob_storage` folders from `%AppData%\Discord\` are copied in their entirety to a `Login Cache` folder for your account.
-   Files starting with "data_" and the "index" file from the `Cache` folder, in `%AppData%\Discord` are also copied into a local folder when a 'new user' is added. This will be swapped out later.

Switching accounts:
-   Any process with `Discord` will be killed/closed. [You will need to remember to close normally in order to save an account first].
-   The files mentioned above are swapped out for a local copy from another account.
-   `{DiscordInstallLocation}\{latest_version}\Discord.exe`  is started. Discord does not "need" to be open or closed while switching accounts. Everything is automated.

## Managing accounts

### Adding accounts to the Discord Switcher list:
This is important as it's different to other platforms in the TcNo Account Switcher. **Discord saves data after closing normally.** Take note and follow these steps closely.
1.  Be logged into a discord account. If you just logged in, quit discord fully - not through the task manager. Right-click the task tray icon and select `Quit`.
2. Click the `Save Current`.
3. You'll now notice an unfamiliar box. You now have 2 options.
- Enter a username 
or
- To have the correct username, and your profile picture (including animated ones) automatically:
   1. Click the Copy button on the left.
   2. Open your Discord client. You will need `Developer Mode` turned on in Discord `User Settings` > `Advanced` > `Developer Mode`
   3. Hit `Ctrl+Shift+I` and head to the `Console` tab.
   4. Paste it in, hit enter and you should see a success message. You now have a special bit of text copied.
   5. Paste said special text into the text input box where you would write your username. Your profile image will download after submitting, and your username will be filled out - including your number. In other words `TechNobo#1337`.

**Do not "sign out" via Discord**, this will "forget that accounts password".


### Signing into new accounts in the Discord Switcher

1.  Click the `Add New` button.
2.  Discord will restart, and ask you to input the user/pass. Enter the new details. After login completes, make sure to quit Discord normally by Right-clicking the task tray icon and selecting `Quit`. Then click `Save Current`  in the TcNo Account Switcher - Discord list, next to the login button. You should be able to switch to and from this account.

### Removing accounts from the list:

To remove an account from the list: Right-click on an account and hit "Forget". This will remove the saved, or 'cached' local files and the account will no longer show on the Account Switcher's list.

### Removing accounts manually (forgot password/errors)
Head to `%AppData%\TcNo Account Switcher\LoginCache\Discord` (Just paste that into the Run box - `Start+R` or as the path in Windows explorer. You can now remove entire folders for accounts you want to manually remove.

### Reset Discord Account Switcher password
Because the files are encrypted, and the password is not saved anywhere: You can not reset your password.

You can however remove all of your accounts and reset the password. To do so go to: `%AppData%\TcNo Account Switcher\LoginCache\Discord` , and remove everything in that folder. Including account folders and the "pass" file. Accounts left behind will be 'corrupt' and won't work without the original password set.