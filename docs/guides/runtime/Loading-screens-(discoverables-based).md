<!---runtime/Loading-screens-(discoverables-based).md-->
[← Back](Loading-screens.md) | [🏠 Home](../../readme.md)
## Runtime
### Discoverables-based loading screens

Discoverable loading screens are a lightweight alternative to scene-based loading screens. They are implemented entirely in code using UI Toolkit and do not require a dedicated Unity scene.

#### Finding in code

Getting a reference in code to a discoverable loading screen is a little different from scene-based loading screens, but can be done like so:

```csharp
if (SceneManager.discoverables.GetDiscoverable<LoadingMessageViewModel, LoadingScreenAttribute>(out var discoverable))
{
    var loadingScreenReference = (LoadingScreenReference)discoverable;
    ...
}
```

`LoadingMessageViewModel` is the example view model defined below.

The attribute type should be either:
- `LoadingScreenAttribute`
- `SplashScreenAttribute`

depending on the type of loading screen you are looking for.

> In the example above, the discoverable is explicitly cast to `LoadingScreenReference`, but this is often unnecessary. Many ASM APIs, including `LoadingScreenUtility`, accept discoverables directly.

> This API will be improved in future releases. Additional overloads such as `LoadingScreenUtility.OpenLoadingScreen<T>()` are planned.

##### Serialized References

Loading screens can be serialized using `LoadingScreenReference`:

```csharp
[SerializeField] private LoadingScreenReference m_loadingScreen;
```

#### Custom Editors

When building custom editor UI, a `LoadingScreenPicker` can be used to display and edit loading screen references:

```csharp
#if UNITY_EDITOR
void SetupPicker(VisualElement view)
{
    var picker = view.Q<LoadingScreenPicker>();
    picker.BindTo(m_loadingScreen ??= new());

    // Changes are not automatically persisted.
    picker.RegisterValueChangedCallback(_ =>
        EditorUtility.SetDirty(target));
}
#endif
```

> `LoadingScreenPicker` is intended for custom editor UI. A dedicated property drawer will be added in a future release.

#### Creating a discoverable loading screen

Inherit from `LoadingScreenViewModel`, add the `[LoadingScreen]` attribute, and provide the UI through `CreateGUI()` or a UXML template. The attribute name appears in the loading screen picker. Select **Loading Message** on a collection or as the default loading screen in ASM Settings.

```csharp
using AdvancedSceneManager.Loading;
using UnityEngine;
using UnityEngine.UIElements;

[LoadingScreen("Loading Message")]
public class LoadingMessageViewModel : LoadingScreenViewModel
{
    public override VisualElement CreateGUI()
    {
        return new Label("Loading...")
        {
            name = "loading-message",
            style =
            {
                flexGrow = 1,
                backgroundColor = Color.black,
                color = Color.white,
                unityTextAlign = TextAnchor.MiddleCenter
            }
        };
    }
}
```

#### Loading screens with per-use configuration

Use `LoadingScreenViewModel<T>` when the screen needs serialized settings. This example loads a UXML asset from `Assets/Resources/LoadingScreens/LoadingPanel.uxml`.

```csharp
using System;
using AdvancedSceneManager.Loading;
using UnityEngine;
using UnityEngine.UIElements;

[LoadingScreen("Loading Panel")]
public class LoadingPanelViewModel : LoadingScreenViewModel<LoadingPanelViewModel.ConfigBag>
{
    [Serializable]
    public class ConfigBag : LoadingScreenConfigBag
    {
        public string message = "Loading...";
    }

    public override VisualTreeAsset template =>
        Resources.Load<VisualTreeAsset>("LoadingScreens/LoadingPanel");

    protected override void OnAdded()
    {
        if (view.Q<Label>("loading-message") is Label label)
            label.text = configBag.message;
    }
}
```

Add a label named `loading-message` to the UXML to display the configured message. For startup screens, use the `[SplashScreen]` attribute. See [Splash screens](Splash-screens.md).

#### Lifecycle

Discoverable loading screens can use either sync or async lifecycle methods:

```csharp
protected override async Awaitable OnAddedAsync() { }
protected override async Awaitable OnRemovedAsync() { }
```

These methods are called when the loading screen is shown and hidden.

> `OnAdded` and `OnRemoved` are also available when asynchronous behavior is not required.

#### Templates

Loading screens can provide their UI in several ways.

##### VisualTreeAsset (Recommended)

```csharp
public override VisualTreeAsset template =>
    Resources.Load<VisualTreeAsset>("LoadingScreens/MyLoadingScreen");
```

##### CreateGUI

Override `CreateGUI()` to build the visual tree in C#, as shown in the **Loading Message** example above.

##### Template path (Editor Only)
```csharp
public override string templatePath =>
    "Assets/LoadingScreens/MyLoadingScreen.uxml";
```

#### Configuration

Loading screens can define custom configuration by inheriting from `LoadingScreenConfigBag`:

```csharp
[Serializable]
public class ConfigBag : LoadingScreenConfigBag
{
    public Color color = Color.black;
    public float duration = 1f;
}
```

Configuration values are serialized and can be customized via the button next to the loading screen picker. Each usage of a loading screen maintains its own configuration. For example, Collection A and Collection B can use separate values, even if they use the same loading screen.

#### Progress reporting

Implement `ILoadProgressListener` on your view model to receive progress updates. Register the listener when the screen is shown and unregister it when the screen is hidden.

```csharp
using AdvancedSceneManager.Loading;
using AdvancedSceneManager.Utility;
using UnityEngine.UIElements;

[LoadingScreen("Loading Message with Progress")]
public class LoadingProgressViewModel : LoadingMessageViewModel, ILoadProgressListener
{
    protected override void OnAdded() =>
        LoadingScreenUtility.RegisterLoadProgressListener(this);

    protected override void OnRemoved() =>
        LoadingScreenUtility.UnregisterLoadProgressListener(this);

    void ILoadProgressListener.OnProgressChanged(ILoadProgressData progress)
    {
        if (view.Q<Label>("loading-message") is Label label)
            label.text = $"Loading... {progress.value:P0}";
    }
}
```

#### Default loading screens

ASM includes several built-in discoverable loading screens:

- Fade
- Fade Splash Screen
- ASM Logo Splash Screen

### Related pages
[📄 Cross-scene references](Cross-scene-references.md)\
[📄 Loading screens](Loading-screens.md)\
[📄 Loading screens (scene-based)](Loading-screens-(scene-based).md)\
[📄 Loading screens (discoverables-based)](Loading-screens-(discoverables-based).md)\
[📄 Splash screens](Splash-screens.md)\
[📄 Preloading](Preloading.md)\
[📄 Scene loaders](Scene-loaders.md)

[← Back](Loading-screens.md) | [🏠 Home](../../readme.md)
