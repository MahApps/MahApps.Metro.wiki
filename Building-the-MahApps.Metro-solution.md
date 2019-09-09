Quick started for developers
----------------------------
* Download the `.NET Core 3.0.0 Preview 9` SDK and Runtime from [here](https://github.com/dotnet/core/blob/master/release-notes/3.0/preview/3.0.0-preview9.md)
  * Make sure you only have this dotnet core 3.0 installed!
* Make sure you have [Visual Studio 2019](https://visualstudio.microsoft.com) installed (this could also be the Community Edition)
* Clone the MahApps.Metro [repository](https://github.com/MahApps/MahApps.Metro)
* Open the solution from the `src` folder in Visual Studio 2019
* Rebuild and you're done... (you might need to rebuild 2x, because we use the very fresh hot dotnet core stuff)

What's in the box
-----------------
* `.NET Core 3.0.0 Preview 9` support (why, read [here](https://blogs.msdn.microsoft.com/dotnet/2018/10/04/update-on-net-core-3-0-and-net-framework-4-8/) )
* Also still targeting .Net 4.5, 4.6 and 4.7

Older build instructions with Paket (obsolete)
----------------------------------------------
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
