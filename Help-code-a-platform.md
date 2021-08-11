Want to help with the account switcher and have some tech knowledge? Great! Even if you have little experience coding, but a good hold understanding of Windows and filesystems, you can help!

### What is required?

The account switcher works by swapping registry keys and files out for files it has previously saved. The ability to add a new platform is finding what files/registry keys are edited, and then building the "swapper". Finding out what files are edited is half the battle. This is where most people can help, especially when a platform is acting up or unreliable is being switched.

After collecting info, create an issue with your info so I or another contributor can begin work.

## Collecting info on a platform
Think you can help collect file names and locations for a switcher? Awesome! I suggest you use [Process Monitor from SysInternals (Microsoft)](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) to collect file names/registry keys that processes interact with. You will need to look up a guide for this, but to put it simply: Filter captured file changes by adding the following rules:
1. `Process Name` `is` `steam.exe` then `Include`  <  This makes sure that only changes made by certain processes are monitored, for example; Steam.
2. If it has multiple processes, add them all, so add say: `Process Name` `is` `steamservice.exe` then `Include`
3. If you see a lot of other info we don't need, then don't be afraid to exclude it. For example: `Operation` `is` `TCP Recieve` then `Exclude`  <  to hide all incoming TCP network traffic. Exclude `TCP Send` and `TCPCopy` as well, for example.

You will be looking for files such as configuration/storage files like `.cfg`, `.json`, `.yaml`, `.yml`. `.vdf` and any changes in Steam's `config` directory for example. For the registry, look out for anything in the platform's 'subfolder', include the platform's name or odd keys it interacts with.
You will need to log in and out 2-3 times to collect reliable info on what files it edits. When you're certain a file is or is not related, don't be afraid to exclude it to make searching easier using the filters.

### Testing your file list
Once you have a list of files, you can take an extra step: Testing whether a switcher would work. Odds are, it would. As long as you don't click "Log out" those 'saved tokens' should be active until they expire. Swapping them in allows you to 'switch accounts'. You can copy all of these files you have collected into a new folder, and make a simple text file for all the registry keys (if any) and their values. Once you have a backup, deleting the files is usually enough to "log out" (without actually clicking log out). After logging into another account, backup these new files again. Kill (end the process) through Task Manager completely, swap the files and registry keys, then start it again to see if you have successfully switched accounts. Oftentimes platforms will modify the files on each new start and need to be backed up again. Without these small changes being saved again, the 'backup' won't work.

If you can, take the extra step and see which files are REQUIRED to be changed, and which are optional (or just "storing info" rather than "storing info for immediate use" - such as a cache vs a database, for example).

### Taking the extra step
If files need to be saved each time an account is switched, a unique ID or username found in one of the files is important to save the file without the user needing to save it manually while swapping accounts. Usually, a unique ID or username is stored in a file and can be read. Look in each of the modified files for a "last logged into", "unique ID", or something of the sort. Good software to use would be [Notepad++](https://notepad-plus-plus.org/downloads/) for text files and [HxD](https://mh-nexus.de/en/hxd/) for binary files. The latter is usually much more difficult to use, but if you notice a username in a bunch of 'nonsense' then do make sure to take note of it and its location. Absolutely do include this info in your issue.

## Help updating a broken platform
Sometimes platforms change file names or the ways they store things, breaking the account switcher. For example, Ubisoft changed their Ubisoft Connect filesystem for accounts and broke the account switcher temporarily. Usernames could no longer be grabbed from a log file using an accounts ID, collected from one of the files. the `user.dat` folder was changed to `users.dat` in an update, and annoyingly the contents are encrypted as well, stopping the user ID collection as well. This small file change broke the switcher for a short while, as it was difficult to find the culprit. Other account switchers may become unreliable as new files are used, and if they're not swapped it won't work 100% of the time.

Check the platform's Wiki (on this project's Wiki) to see what files it interacts with, and start by making sure those still exist (exact file names). Then, a good start is the above monitoring system: Check for file changes and see what files are edited while logging into an account. The more info you can find, the better. After doing so, create an issue.

## Submitting your lists
After you have a solid list of what needs to be done to swap an account on X platform or have information on a platform that is not switching reliably or has updated, create a new issue [HERE](https://github.com/TcNobo/TcNo-Acc-Switcher/issues/new).

- Make sure to include a clear title like `Filesystem changes for Steam`, or `New platform request: GOG`.
- Make sure to be clear in describing what needs to be added or changed. If you're fixing an issue, let me know what files are being used that aren't listed, renamed files etc. This is usually more difficult unless you have the expertise to look into the code and see how it works from the inside.
- Make sure to list files and registry entries you swapped to successfully swap accounts, and which are REQUIRED.
- If you dug a little deeper and found a username saved, or other identifiable data using something like [Notepad++](https://notepad-plus-plus.org/downloads/) or [HxD](https://mh-nexus.de/en/hxd/), include it here.
- Include any other information you feel important to make swapping accounts on this platform possible.

Finally, if you do go through with this much effort and information collection take a personal thank you from me, as this is something that takes time to complete and understand.