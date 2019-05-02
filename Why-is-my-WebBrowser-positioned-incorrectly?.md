![img](https://f.cloud.github.com/assets/6658986/2183551/469a983c-97af-11e3-9096-c67f58d8ac35.PNG)
*thanks to [@myCollections](https://github.com/myCollections) for providing this screenshot from [#1038](https://github.com/MahApps/MahApps.Metro/issues/1038)*

Chances are

- your `WebBrowser` is being moved by the `MetroWindow`'s built-in `TransitioningContentControl`. 

#### Solution

The solution for the issue is to set the `WindowTransitionsEnabled` property on your `MetroWindow` to `false` (or use the `AirspaceDecorator` explained [[here|Why is WindowsFormsHost or WebBrowser content annoying me?]]).
