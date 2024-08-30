


<p align="center">
  <a href="https://tcno.co/">
    <img src="https://raw.githubusercontent.com/TCNOco/TcNo-Acc-Switcher/master/other/img/Banner.png"></a>
</p>
<p align="center">
  <img alt="GitHub All Releases" src="https://img.shields.io/github/downloads/TCNOco/TcNo-Acc-Switcher/total?logo=GitHub&style=flat-square">
  <a href="https://tcno.co/">
    <img alt="Website" src="https://raw.githubusercontent.com/TCNOco/TcNo-Acc-Switcher/master/other/img/web.svg" height=20"></a>
  <a href="https://s.tcno.co/AccSwitcherDiscord">
    <img alt="Discord server" src="https://img.shields.io/discord/217649733915770880?label=Discord&logo=discord&style=flat-square"></a>
  <a href="https://twitter.com/TCNOco">
    <img alt="Twitter" src="https://img.shields.io/twitter/follow/TCNOco?label=Follow%20%40TcNobo&logo=Twitter&style=flat-square"></a>
  <img alt="GitHub last commit" src="https://img.shields.io/github/last-commit/TCNOco/TcNo-Acc-Switcher?logo=GitHub&style=flat-square">
  <img alt="GitHub repo size" src="https://img.shields.io/github/repo-size/TCNOco/TcNo-Acc-Switcher?logo=GitHub&style=flat-square">
																     <a title="Crowdin" target="_blank" href="https://crowdin.com/project/tcno-account-switcher"><img src="https://img.shields.io/badge/Seeking-localisers-blue.svg?style=flat-square"></a>
</p>
<p align="center">
  <a href="https://patreon.com/TroubleChute">
    <img alt="Patreon" src="https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white"></a>
  <a href="https://ko-fi.com/art?=redirect">
    <img alt="Ko-Fi" src="https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white"></a>
</p>

<p align="center"><a target="_blank" href="https://github.com/TCNOco/TcNo-Acc-Switcher/releases/latest">
  <img alt="Download latest" src="https://raw.githubusercontent.com/TCNOco/TcNo-Acc-Switcher/master/other/img/DownloadLatestNEW.png" height=70"></a>
  <a target="_blank" href="https://github.com/TCNOco/TcNo-Acc-Switcher/wiki">
  <img alt="More info" src="https://raw.githubusercontent.com/TCNOco/TcNo-Acc-Switcher/master/other/img/WikiButton.png" height=70"></a>
</p>

# TcNo Account Switcher - Supported Platforms

The TcNo Account Switcher allows you to quickly switch accounts/logins for many platforms. There are so many we ran out of tags on GitHub! This Super-fast account switcher supports many platforms (and can have more added [very easily](https://github.com/TCNOco/TcNo-Acc-Switcher/wiki/Help-code-a-platform)! Just by modifying [some text](https://github.com/TCNOco/TcNo-Acc-Switcher/blob/ad1a0907f09d6a625b11e06bbb4947566e6be6b2/TcNo-Acc-Switcher-Server/Platforms.json)! This also lets you see, and trust what this program does)

The TcNo Account Switcher has an account switcher for:
 - Albion Online
 - Arena Breakout: Infinite
 - [Battle.net](https://youtu.be/cvbo_VY05bo?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6)
 - Delta Force: Hawk Ops
 - Discord (including Discord Canary and Discord PTB)
 - [EA Desktop](https://youtu.be/BxUL27qVgaU?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6)
 - [Epic Games](https://www.youtube.com/watch?v=gd9oS6wiKmU&list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6&index=7&t=26s)
 - Escape from Tarkov
 - GOG Galaxy
 - GeForce Now
 - [Genshin Impact](https://youtu.be/WFt5DvKQ7pc?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6)
 - Honkai StarRail
 - Magic Arena
 - OBS Studio
 - Oculus
 - [Origin](https://youtu.be/qRYra_fQt0I?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6)
 - PS Remote Play
 - Riot Games ([Valorant](https://youtu.be/QyRwR7DbjQs?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6), League of Legends, etc.)
 - Rockstar
 - [Steam](https://youtu.be/rLXGs1Yr3m8?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6)
 - Ubisoft (Uplay/[Ubisoft Connect](https://youtu.be/XKBkIQaJzOA?list=PLsSFD61FiOVmAwChPSrIFkjDLoLsyqcU6))


## More detailed platform information

Previously there were tons of pages talking about the specific files the Discord, Epic Games, Ubisoft and other switchers work with, but since 5.0 this was no longer required. Everything is written in `Platforms.json`. Every process that's killed, every action that is taken by the account switcher is detailed and user-maintainable.

There are still [BattleNet](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-BattleNet) and [Steam](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Platform:-Steam) information pages as these are the only remaining hard-coded platforms - Not user-editable.

If you would like to know which files, registry entries, processes and methods are used or interacted with to swap accounts for a platform; refer to the `Platforms.json` file in the UserData folder (`%AppData%\TcNo Account Switcher`). The other copy of the file in the AppData folder (install folder) is the default and will be restored upon the UserData copy going missing. Playing with adding or editing platforms and need to reset? Either manually copy and replace the file, or delete it and start the TcNo Account Switcher to replace it with a fresh copy.

If you would like to help by learning how to add a platform, see [Help code a platform](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Help-code-a-platform).
If you would like to learn more about the options in `Platforms.json`, see [Templated platform guide](https://github.com/TcNobo/TcNo-Acc-Switcher/wiki/Templated-platform-guide)