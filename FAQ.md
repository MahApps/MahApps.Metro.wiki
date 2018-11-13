## Why is WindowsFormsHost or WebBrowser content annoying me?

- Why is so-and-so WinForms control inside the `WindowsFormsHost` invisible or not rendering?
- Why is the `WebBrowser` (or other control) covering my `Flyout` (or another control)? [AIRSPACE]

What you are facing is an issue colloquially called the Airspace issue. Due to the different underlying graphical engines used in `WinForms` (GDI) and `WPF` (DirectX and such), there are some interop issues. Sometimes, your controls *appear* will be invisible. Sometimes, your `WinForms` control may overlap your `WPF` controls.

It is important to know that this is an `WPF` issue, not a `MahApps.Metro` one.

By default, the vanilla `Window` class and MahApps.Metro's `MetroWindow` has `AllowsTransparency` set to `false`. If you set this in MahApps.Metro's `MetroWindow` initialized event to `true` you will get this issue.

#### Solution

The solution, should for some reason that you need `AllowsTransparency` to be set to `true` or get the rendering issue with `WindowsFormsHost` is:

- Go to https://microsoftdwayneneed.codeplex.com/ or now on GitHub [here](https://github.com/barbeque/DwayneNeed) or [here](https://github.com/Yavari/Microsoft.DwayneNeed)
- Get (compile) the lib and add it as a reference to your project.
- Add `xmlns:interop="clr-namespace:Microsoft.DwayneNeed.Interop;assembly=Microsoft.DwayneNeed"` to your XAML.
- Place your Control in the `AirspaceDecorator`:
```xaml
<interop:AirspaceDecorator AirspaceMode="Redirect"
                           Background="White"
                           IsInputRedirectionEnabled="True"
                           IsOutputRedirectionEnabled="True">
    <!--your winforms control or webbrowser here here-->
</interop:AirspaceDecorator>
```

## Why is my WebBrowser positioned incorrectly?

![img](https://f.cloud.github.com/assets/6658986/2183551/469a983c-97af-11e3-9096-c67f58d8ac35.PNG)
*thanks to [@myCollections](https://github.com/myCollections) for providing this screenshot from [#1038](https://github.com/MahApps/MahApps.Metro/issues/1038)*

Chances are

- your `WebBrowser` is being moved by the `MetroWindow`'s built-in `TransitioningContentControl`. 

#### Solution

The solution for the issue is to set the `WindowTransitionsEnabled` property on your `MetroWindow` to `false` (or use the `AirspaceDecorator` explained above).

## Why is my error template rectangle appearing above another control?

![img](https://f.cloud.github.com/assets/6460270/1963354/6ea3ee70-829a-11e3-9458-f1677c4a49a4.png)

Take a look to this [blog post](http://www.andyfrench.info/2014/03/validation-adorners-not-displaying-in.html) with a nice explanation why this happens.  

#### Solution

Simply wrap your `TextBox` (or the complete container) in an `AdornerDecorator`.

## How do I use Dialogs synchronously?

The short answer is you can't, unless you use `ShowModalDialogExternally`. 

The long answer is because *internal* dialogs (dialogs shown **inside** of a `MetroWindow`) are not real *dialogs*. They are controls shown on top of your `MetroWindow`'s content. That means that it requires that the UI thread/dispatcher be available to work, just like your controls do.

![internal dialog](https://f.cloud.github.com/assets/251501/2201912/de47b0d2-98f6-11e3-88c1-e6bd5b1c9411.PNG)

We use internal dialogs asynchronously so that you can wait for a response from the dialog and keep the UI available for other potential user interactions.

#### External dialogs

![external dialog](https://f.cloud.github.com/assets/251501/2201949/8cfe7160-98f7-11e3-8399-cb4ea1714fab.PNG)

The reason that external dialogs can be used synchronously is because since the dialog has it's own "window", it has its own UI thread that can wait for user input.
