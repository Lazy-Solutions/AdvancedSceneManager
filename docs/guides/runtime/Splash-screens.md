<!---runtime/Splash-screens.md-->
[← Back](readme.md) | [🏠 Home](../../readme.md)
## Runtime
### Splash Screens

Splash screens in ASM are loading screens that appear and cover startup. They use the same system as regular loading screens but are shown during startup, while collections or standalone startup scenes load.

Splash scenes can be assigned in the **ASM Startup Settings**.

### Default splash scenes

ASM includes **two default splash screens**:
- **Splash ASM** – Displays a logo and background
- **Splash Fade** – An empty scene that simply fades in/out.

These default splash screens are included via ASM package samples. You can import them from the **Package Manager** window or via the **Import** button in the ASM defaults collection UI, just like the default loading screens.

## Creating a Custom Splash Screen

Custom splash screens are created by inheriting from `AdvancedSceneManager.Callbacks.SplashScreen`.

```csharp
public class MySplashScreen : SplashScreen
{
    public CanvasGroup fadeGroup;
    public float fadeDuration = 1f;

    public override IEnumerator OnOpen() => FadeIn();

    public override IEnumerator OnClose() => FadeOut();

    protected IEnumerator FadeIn()
    {
        if (fadeDuration > 0)
            yield return fadeGroup.Fade(1, fadeDuration);
        else
            fadeGroup.alpha = 1;
    }

    protected IEnumerator FadeOut()
    {
        yield return fadeGroup.Fade(0, fadeDuration);
    }

    // Optional: You can override OnProgressChanged as well, just like loading screens
}
```

Once your script is ready:

1. Place it in a dedicated scene.
2. Assign the scene as the splash screen under **ASM Settings > Startup**.
    
> **Note:** Splash screens and loading screens cannot coexist in the same scene.

> **Note:** For a scene to be recognized as a splash screen, ASM relies on a serialized flag inside the scene file. This flag is set by the `SplashScreen` base class:
> ```csharp
> [SerializeField]
> private bool isSplashScreen = true;
> 
> public virtual void OnValidate()
> {
>     if (!isSplashScreen)
>         isSplashScreen = true;
> }
> ```
> This flag (`isSplashScreen: 1`) must be written into the scene file on disk. That only happens if the scene is marked as dirty and saved afterward. So if your custom splash screen doesn't show up in splash scene pickers, try modifying and saving the scene again.
> 
> Additionally, ASM maintains a cached `isSplashScreen` flag on its internal Scene Scriptable Objects. This cache may become outdated. You can manually refresh all scene metadata by pressing the **reload** button next to the loading scene pickers in the UI. This forces ASM to scan scene files on disk and update flags accordingly.

---

## Creating a Discoverable Splash Screen

Both APIs are supported. The scene-based API uses a `SplashScreen` component in a Unity scene. The discoverable API uses the same UI Toolkit `LoadingScreenViewModel` as discoverable loading screens. The `[SplashScreen]` attribute makes it available in the splash screen picker under **ASM Settings > Startup**, with no dedicated scene required.

```csharp
using AdvancedSceneManager.Loading;
using UnityEngine;
using UnityEngine.UIElements;

[SplashScreen("Studio Splash")]
public class StudioSplashViewModel : LoadingScreenViewModel
{
    public override VisualElement CreateGUI()
    {
        return new Label("My Studio")
        {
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

## Progress Feedback (Optional)

Splash screens may optionally display progress using the same `ILoadProgressData` interface as loading screens:

```csharp
public override void OnProgressChanged(ILoadProgressData progress)
{
    // Example: update slider or UI element
    mySlider.value = progress.value;
}
```

ASM will automatically send progress updates if the splash screen remains open during early operations.

## Accessing Default Splash Screens via Code

ASM exposes references to the default splash screens:

```csharp
SceneManager.assets.defaults.splashASMScene
SceneManager.assets.defaults.splashFadeScene
```

### Related pages
[📄 Cross-scene references](Cross-scene-references.md)\
[📄 Loading screens](Loading-screens.md)\
[📄 Splash screens](Splash-screens.md)\
[📄 Preloading](Preloading.md)\
[📄 Scene loaders](Scene-loaders.md)

[← Back](readme.md) | [🏠 Home](../../readme.md)
