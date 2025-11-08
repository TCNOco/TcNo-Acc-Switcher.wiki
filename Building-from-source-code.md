### Note: Normal users download from [Releases](https://github.com/TcNobo/TcNo-Acc-Switcher/releases).

#### Building a release is only intended for developers. The only official place to get official builds is from the link above.

<hr>

### (4.0+ - Latest) Building (Developers only):

Do note that all of the project's NuGet packages will be downloaded upon the first build or when the project is opened (Depending on your IDE). This list will likely not be updated with the project, until the odd time that I remember. So do keep in mind that this list is likely out-of-date.

#### NuGet packages (Client):

-   [Microsoft.Web.WebView2](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.818.41?_src=template) used for displaying contents from the server.

#### NuGet packages (Server):

-   [Gameloop.Vdf](https://www.nuget.org/packages/Gameloop.Vdf/0.6.1) used for working with Steam.
-   [Gameloop.Vdf.JsonConverter](https://www.nuget.org/packages/Gameloop.Vdf.JsonConverter/0.2.1) same as above.
-   [HtmlAgilityPack](https://www.nuget.org/packages/HtmlAgilityPack/1.11.33) used for collecting info from Overwatch for the BattleNet account switcher.
-   [Magick.NET-Q8-AnyCPU](https://www.nuget.org/packages/Magick.NET-Q8-AnyCPU/7.23.3) used for creating icons for Desktop Shortcuts.
-   [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/13.0.1) used for LOTS throughout the project.
-   [Svg.Skia](https://www.nuget.org/packages/Svg.Skia/0.5.0) used for creating icons for Desktop Shortcuts.
-   [System.Drawing.Common](https://www.nuget.org/packages/System.Drawing.Common/5.0.2) used in multiple places throughout the project.

#### NuGet packages (Updater):

-   [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/13.0.1) used for LOTS throughout the project.
-   [SevenZipExtractor](https://www.nuget.org/packages/SevenZipExtractor/1.0.15) for extracting update patches.
-   [VCDiff](https://www.nuget.org/packages/VCDiff/3.3.2) for applying and creating update patches.

#### NuGet packages (Globals and Tray):

-   [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/13.0.1) used for LOTS throughout the project.

### For the C++ installer/wrapper:
Use vcpkg, and install curl: `vcpkg install curl:x64-windows-static curl:x64-windows curl:x86-windows-static curl:x86-windows`.

### Building

You can Build using both Debug and Release. Just make sure x64 is selected.

Building `TcNo-Acc-Switcher-Client` should build everything.

If you're not sure, or it's not working as expected: Build the C++ binaries first (`_First_Run_Installer`, `_Wrapper`) then `Globals`, `Tray` & `Updater`, `Server` then finally `Client`.

The compiled files will be found in: `TcNo-Acc-Switcher-Client\bin\x64\Debug` or `TcNo-Acc-Switcher-Client\bin\x64\Release`


<hr>

### (3.0 - .NET Core 3) Building (Developers only):

#### NuGet packages

-   [7-Zip.CommandLine](https://www.nuget.org/packages/7-Zip.CommandLine/) (18.1.0) unzipping stored contents and updates. (This package only downloads `7za.exe` and `License.txt`. Those need to be added to Resources)
-   [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/) (12.0.3) for storing/loading persistent data.
-   [System.Drawing.Common](https://www.nuget.org/packages/System.Drawing.Common/4.7.0) (4.7.0) Validating profile images are not corrupt (IsValidGdiPlusImage)
-   [TaskScheduler](https://www.nuget.org/packages/TaskScheduler/2.8.19) (2.8.19) Creating/Removing Tray autostart. Using Tasks allows it to start as Admin without UAC.

### Building

You can Build, but for releases I use the Publish functionality.
1\. Right-click Solution TCNO-Acc-Switcher-CSharp-WPF and hit "Build Solution".
2\. Create a new profile for x32 or x64 with the following settings:<br>
  **Configuration:** Release | &lt;x32\\x64><br>
  **Target Framework:** Framework 4.8<br>
  **Deployment Mode:** Framework Dependent<br>
  **Target Runtime:** &lt;win-x32\\win-x64><br>
  **Target Location:** (Anywhere, but I combine them into: Build\\&lt;Release\\Debug>\\&lt;x86\\x64>)

<hr>

### (2.0 - .NET Core Branch) Building (Developers only):

#### NuGet packages

-   [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/) (12.0.3) for storing/loading persistent data.
-   [7-Zip.CommandLine](https://www.nuget.org/packages/7-Zip.CommandLine/) (18.1.0) unzipping stored contents and updates. (This package only downloads `7za.exe` and `License.txt`. Those need to be added to Resources)

### Building

You can Build, but for releases I use the Publish functionality.
1\. Right-click TCNO-Acc-Switcher-CSharp-WPF and hit "Publish".
2\. Create a new profile for x32 or x64 with the following settings:<br>
  **Configuration:** Release | &lt;x32\\x64><br>
  **Target Framework:** netcoreapp3.0<br>
  **Deployment Mode:** Framework Dependent<br>
  **Target Runtime:** &lt;win-x32\\win-x64><br>
  **Target Location:** (Anywhere, but I leave it default: bin\\&lt;x32\\x64>\\Release\\netcoreapp3.0\\publish)
3\. I usually delete `TcNo Account Switcher.runtimeconfig.dev.json` as it seems to not be required.

<hr>

### (1.0 - C++ Branch) Required libraries for building (Developers only):

-   Curl (release uses 7.67.0) - Use vcpkg. `vcpkg install curl:x64-windows-static curl:x64-windows curl:x86-windows-static curl:x86-windows`. Old method: [Download](https://curl.haxx.se/download.html), Build guide: <https://youtu.be/q_mXVZ6VJs4>
-   Visual Studio, with .NET Core. Visual Studio will need admin to debug, as TcNo Account Switcher needs admin to run.

The solution `TCNO-Acc-Switcher-CSharp-WPF.sln` is located in ".\\TCNO-Acc-Switcher-CSharp-WPF".<br>
"TcNo-Acc-Switcher-Updater" is the auto-updater. Once built, it is 7-Zip'd and a new build replaces the `update32.7z` or `update64.7z` file in Resources.
