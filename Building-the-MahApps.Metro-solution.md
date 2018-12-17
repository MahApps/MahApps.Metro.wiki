Quick started for developers
----------------------------
* Download the latest (!!!) dotnet core 3.0.x SDK from here: [https://github.com/dotnet/core-sdk](https://github.com/dotnet/core-sdk) ([quick-link to download](https://dotnetcli.blob.core.windows.net/dotnet/Sdk/master/dotnet-sdk-latest-win-x64.exe))
  * Make sure you only have the latest dotnet core 3.0 installed!
* Install the latest [Visual Studio 2017 15.9.x (Community Edition)](https://visualstudio.microsoft.com) (no need for previews) and enable [Use previews of the .NET Core SDK](https://blogs.msdn.microsoft.com/dotnet/2018/11/13/net-core-tooling-update-for-visual-studio-2017-version-15-9/)
  * **NOTE:** Since .NET Core Preview 009827 you need VS 2019 Preview
* Clone the [repository](https://github.com/MahApps/MahApps.Metro)
* Open the solution from the src directory in Visual Studio 2017
* Rebuild and start... (you might need to rebuild 2x, because we use the very fresh hot dotnet core stuff)

What's in the box
-----------------
* dotnet core 3.0 (preview) support (why, read here: https://blogs.msdn.microsoft.com/dotnet/2018/10/04/update-on-net-core-3-0-and-net-framework-4-8/ )
* targeting also .Net 4.5, 4.6 and 4.7

Older build instructions with Paket
-----------------------------------
With [3213](https://github.com/MahApps/MahApps.Metro/pull/3213) we use now the [`MSBuild.Sdk.Extras`](https://github.com/onovotny/MSBuildSdkExtras) which allows us to avoid boiler plate project files and better multi targeting. If you use R# then you must have 2017.3.5 installed.

MahApps uses [Paket](https://fsprojects.github.io/Paket/) to restore nested references. Normally this works automatically during the build.

If this doesn't work and you still see these lines

```
[Failure] Could not find a part of the path 'd:\projects\git\MahApps.Metro\src\paket-files\ControlzEx\ControlzEx\src\ControlzEx\BadgedEx.cs'.
[Failure] Could not find a part of the path 'd:\projects\git\MahApps.Metro\src\paket-files\ControlzEx\ControlzEx\src\ControlzEx\KeyboardNavigationEx.cs'.
[Failure] Could not find a part of the path 'd:\projects\git\MahApps.Metro\src\paket-files\ControlzEx\ControlzEx\src\ControlzEx\BadgedEx.cs'.
[Failure] Could not find a part of the path 'd:\projects\git\MahApps.Metro\src\paket-files\ControlzEx\ControlzEx\src\ControlzEx\KeyboardNavigationEx.cs'.
```

then open a command line, go to your cloned directory and step in to the `src` folder. Now execute the following command

```bash
.paket\paket restore
```

Now it should be possible to build the MahApps solution.
