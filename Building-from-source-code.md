### Note: Normal users download from [Releases](https://github.com/TcNobo/TcNo-Acc-Switcher/releases).
#### Building a release is only intended for developers. The only official place to get official builds is from the link above.
<hr>

### (3.0 - Latest) Building (Developers only):
#### NuGet packages
- [7-Zip.CommandLine](https://www.nuget.org/packages/7-Zip.CommandLine/) (18.1.0) unzipping stored contents and updates. (This package only downloads `7za.exe` and `License.txt`. Those need to be added to Resources)
- [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/) (12.0.3) for storing/loading persistent data.
- [System.Drawing.Common](https://www.nuget.org/packages/System.Drawing.Common/4.7.0) (4.7.0) Validating profile images are not corrupt (IsValidGdiPlusImage)
- [TaskScheduler](https://www.nuget.org/packages/TaskScheduler/2.8.19) (2.8.19) Creating/Removing Tray autostart. Using Tasks allows it to start as Admin without UAC.

### Building
You can Build, but for releases I use the Publish functionality.
1. Right-click Solution TCNO-Acc-Switcher-CSharp-WPF and hit "Build Solution".
2. Create a new profile for x32 or x64 with the following settings:<br>
  **Configuration:** Release | <x32\x64><br>
  **Target Framework:** Framework 4.8<br>
  **Deployment Mode:** Framework Dependent<br>
  **Target Runtime:** <win-x32\win-x64><br>
  **Target Location:** (Anywhere, but I combine them into: Build\<Release\Debug>\<x86\x64>)
<hr>
<hr>

### (2.0 - .NET Core Branch) Building (Developers only):
#### NuGet packages
- [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/) (12.0.3) for storing/loading persistent data.
- [7-Zip.CommandLine](https://www.nuget.org/packages/7-Zip.CommandLine/) (18.1.0) unzipping stored contents and updates. (This package only downloads `7za.exe` and `License.txt`. Those need to be added to Resources)

### Building
You can Build, but for releases I use the Publish functionality.
1. Right-click TCNO-Acc-Switcher-CSharp-WPF and hit "Publish".
2. Create a new profile for x32 or x64 with the following settings:<br>
  **Configuration:** Release | <x32\x64><br>
  **Target Framework:** netcoreapp3.0<br>
  **Deployment Mode:** Framework Dependent<br>
  **Target Runtime:** <win-x32\win-x64><br>
  **Target Location:** (Anywhere, but I leave it default: bin\<x32\x64>\Release\netcoreapp3.0\publish\)
3. I usually delete `TcNo Account Switcher.runtimeconfig.dev.json` as it seems to not be required.
<hr>

### (1.0 - C++ Branch) Required libraries for building (Developers only):
- Curl (release uses 7.67.0) - [Download](https://curl.haxx.se/download.html), Build guide: https://youtu.be/q_mXVZ6VJs4
- Visual Studio, with .NET Core. Visual Studio will need admin to debug, as TcNo Account Switcher needs admin to run.

The solution `TCNO-Acc-Switcher-CSharp-WPF.sln` is located in ".\TCNO-Acc-Switcher-CSharp-WPF".<br>
"TcNo-Acc-Switcher-Updater" is the auto-updater. Once built, it is 7-Zip'd and a new build replaces the `update32.7z` or `update64.7z` file in Resources.
