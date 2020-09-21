## Known issues and solutions
### Why does it ask me for a password?
When you log into Steam with an account, it asks for a password. Click "**Remember password**", and then log in.
When you switch away, and back to that account using the TcNo Account Switcher, it shouldn't ask you for a password.

As long as you check "Remember Password", and Steam remembers your password when you restart your PC, it will work.
TcNo Account Switcher does not directly interact with passwords, nor does it ask you for them.

### Account Switcher window is just a title bar (tiny window)
The save file with the window's last size can sometimes have issues.
- See if you can grab the bottom with your cursor, and expand the window.
- Check `settings.json` in the TcNo Steam Account Switcher's folder. Verify `WindowSize` value is set to a reasonable size. `500,500` would be a good value if you are having this issue.

***

## What to do when it crashes
Navigate to the program's folder and look for `AccSwitcher-Crashlog.txt`. This file will help find out what the issue is. The first line usually gives enough info to see what's wrong. 
### See some solutions below:

* **'...\TcNo Account Switcher\Update_Complete' because it is being used by another...**<br>
  The `Update_Complete` temporary file in the folder above was created, and can't be deleted when the program restarts.<br>
  Fixes:
  - Manually delete the `Update_Complete` file in the folder above
  - Restart your PC (Makes sure all Account Switcher processes and AntiVirus programs leave the file alone, allowing it to be deleted).

* **...System.Windows.Markup.XamlParseException**<br>
  This could be a number of issues. When you get this error will be very useful information. Make sure to include this in your bug report.
  - Check `settings.json` in the TcNo Steam Account Switcher's folder. Verify `SteamFolder` value is set to your Steam's install folder, ie: `C:\\Program Files (x86)\\Steam\\`.

### If your issue is not above, see [this Wiki page](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Bugs-&-Suggestions)