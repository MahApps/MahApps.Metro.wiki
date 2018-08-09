To build the `MahApps.Metro` solution you need at least the [Visual Studio 2017 (15.6.5) Community Edition](<https://www.visualstudio.com/>) and the .NET Core SDK with at least version 2.0.
You can either include the .NET Core workload when installing Visual Studio 2017 to get the SDK or download the SDK from https://www.microsoft.com/net/download.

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

If this still not works and you get these lines at the output

```
5>C:\Program Files (x86)\MSBuild\14.0\bin\Microsoft.Common.CurrentVersion.targets(1820,5): warning MSB3268: The primary reference "Microsoft.Threading.Tasks" could not be resolved because it has an indirect dependency on the framework assembly "System.Runtime, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" which could not be resolved in the currently targeted framework. ".NETFramework,Version=v4.0". To resolve this problem, either remove the reference "Microsoft.Threading.Tasks" or retarget your application to a framework version which contains "System.Runtime, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
5>C:\Program Files (x86)\MSBuild\14.0\bin\Microsoft.Common.CurrentVersion.targets(1820,5): warning MSB3268: The primary reference "Microsoft.Threading.Tasks.Extensions" could not be resolved because it has an indirect dependency on the framework assembly "System.Runtime, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" which could not be resolved in the currently targeted framework. ".NETFramework,Version=v4.0". To resolve this problem, either remove the reference "Microsoft.Threading.Tasks.Extensions" or retarget your application to a framework version which contains "System.Runtime, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
5>C:\Program Files (x86)\MSBuild\14.0\bin\Microsoft.Common.CurrentVersion.targets(1820,5): warning MSB3268: The primary reference "Microsoft.Threading.Tasks" could not be resolved because it has an indirect dependency on the framework assembly "System.Threading.Tasks, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" which could not be resolved in the currently targeted framework. ".NETFramework,Version=v4.0". To resolve this problem, either remove the reference "Microsoft.Threading.Tasks" or retarget your application to a framework version which contains "System.Threading.Tasks, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
5>C:\Program Files (x86)\MSBuild\14.0\bin\Microsoft.Common.CurrentVersion.targets(1820,5): warning MSB3268: The primary reference "Microsoft.Threading.Tasks.Extensions" could not be resolved because it has an indirect dependency on the framework assembly "System.Threading.Tasks, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" which could not be resolved in the currently targeted framework. ".NETFramework,Version=v4.0". To resolve this problem, either remove the reference "Microsoft.Threading.Tasks.Extensions" or retarget your application to a framework version which contains "System.Threading.Tasks, Version=1.5.11.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
5>d:\projects\git\MahApps.Metro\src\Mahapps.Metro.Tests\Mahapps.Metro.Tests.Shared\Tests\ButtonTest.cs(17,26,17,88): error CS1061: 'Task<ButtonWindow>' does not contain a definition for 'GetAwaiter' and no extension method 'GetAwaiter' accepting a first argument of type 'Task<ButtonWindow>' could be found (are you missing a using directive or an assembly reference?)
5>d:\projects\git\MahApps.Metro\src\Mahapps.Metro.Tests\Mahapps.Metro.Tests.Shared\Tests\ButtonTest.cs(29,26,29,88): error CS1061: 'Task<ButtonWindow>' does not contain a definition for 'GetAwaiter' and no extension method 'GetAwaiter' accepting a first argument of type 'Task<ButtonWindow>' could be found (are you missing a using directive or an assembly reference?)
5>d:\projects\git\MahApps.Metro\src\Mahapps.Metro.Tests\Mahapps.Metro.Tests.Shared\Tests\ButtonTest.cs(32,13,32,66): warning CS0618: 'ButtonHelper.SetPreserveTextCase(UIElement, bool)' is obsolete: 'This property will be deleted in the next release. You should use ContentCharacterCasing attached property located in ControlsHelper.'
5>d:\projects\git\MahApps.Metro\src\Mahapps.Metro.Tests\Mahapps.Metro.Tests.Shared\Tests\AnimatedTabControlTest.cs(17,101,17,115): error CS1061: 'Task<AnimatedTabControlWindow>' does not contain a definition for 'ConfigureAwait' and no extension method 'ConfigureAwait' accepting a first argument of type 'Task<AnimatedTabControlWindow>' could be found (are you missing a using directive or an assembly reference?)
5>d:\projects\git\MahApps.Metro\src\Mahapps.Metro.Tests\Mahapps.Metro.Tests.Shared\Tests\CleanWindowTest.cs(16,26,16,87): error CS1061: 'Task<CleanWindow>' does not contain a definition for 'GetAwaiter' and no extension method 'GetAwaiter' accepting a first argument of type 'Task<CleanWindow>' could be found (are you missing a using directive or an assembly reference?)
...
5>d:\projects\git\MahApps.Metro\src\Mahapps.Metro.Tests\Mahapps.Metro.Tests.Shared\Tests\TextBoxHelperTest.cs(182,100,182,114): error CS1061: 'Task<TextBoxHelperTestWindow>' does not contain a definition for 'ConfigureAwait' and no extension method 'ConfigureAwait' accepting a first argument of type 'Task<TextBoxHelperTestWindow>' could be found (are you missing a using directive or an assembly reference?)
5>d:\projects\git\MahApps.Metro\src\Mahapps.Metro.Tests\Mahapps.Metro.Tests.Shared\Tests\TextBoxHelperTest.cs(222,100,222,114): error CS1061: 'Task<TextBoxHelperTestWindow>' does not contain a definition for 'ConfigureAwait' and no extension method 'ConfigureAwait' accepting a first argument of type 'Task<TextBoxHelperTestWindow>' could be found (are you missing a using directive or an assembly reference?)
```

then build it again. It's a problem with the .Net 4 test project which needs the `Microsoft.Bcl.Async` dlls. It seems that the build process doesn't get notified for the bcl build targets.