<!---runtime/Loading-screens-(scene-based).md-->
[← Back](Loading-screens.md) | [🏠 Home](../../readme.md)
## Runtime
### Scene-based loading screens

Scene-based loading screens (often referred to as **loading scenes**) are the original loading screen system in ASM. They are implemented as Unity scenes and are ideal when you want to build your loading screen using standard GameObjects, canvases, animations, and components.

#### Finding in code

Scene-based loading screens are regular ASM scenes and can be found like any other scene:

```csharp
var scene = SceneManager.assets.scenes
    .FirstOrDefault(s => s.isLoadingScreen && s.name == "MyLoadingScreen");
```

Or otherwise, simply like this in a script:

```csharp
[SerializeField] private Scene loadingScene;
```

#### Custom scene based loading screens

To create a custom loading screen, inherit from `AdvancedSceneManager.Loading.LoadingScreen`:

```csharp
using System.Collections;
using AdvancedSceneManager.Loading;
using AdvancedSceneManager.Utility;
using UnityEngine;
using UnityEngine.UI;

public class MyLoadingScreen : LoadingScreen
{
    [SerializeField] private Slider slider;
    [SerializeField] private CanvasGroup fadeGroup;
    [SerializeField] private float fadeDuration = 0.5f;

    public override IEnumerator OnOpen() => fadeGroup.Fade(1, fadeDuration);

    public override IEnumerator OnClose() => fadeGroup.Fade(0, fadeDuration);

    public override void OnProgressChanged(ILoadProgressData progress)
    {
        if (slider)
            slider.value = progress.value;
    }
}
```

Add the component to a dedicated scene. Assign the canvas group and slider in the Inspector, and set the canvas group's initial alpha to `0` so it fades in when the scene opens. Save the scene, then select it as either:

- A collection-specific loading screen
- The default loading screen in ASM Settings

#### Progress reporting

Loading screens can receive progress updates by overriding:
```csharp
public override void OnProgressChanged(ILoadProgressData progress)
{ }
```

This can be used to update progress bars, status text, or other loading indicators.

### Troubleshooting
#### My loading screen does not appear in loading screen pickers

ASM identifies loading screen scenes using an internal serialized flag written to the scene file.

If your loading screen does not appear:

1. Open the loading screen scene.
2. Ensure your `LoadingScreen` component is added to the scene.
3. Make a small change if necessary (scene must be dirty to be re-saved).
4. Save the scene.

This ensures the loading screen metadata is written to disk.

#### My loading screen is still missing

ASM caches loading screen metadata internally. In rare cases this cache can become outdated.

Use the reload button in the loading screen picker dropdown to force ASM to rescan all scene metadata.

### Related pages
[📄 Cross-scene references](Cross-scene-references.md)\
[📄 Loading screens](Loading-screens.md)\
[📄 Loading screens (scene-based)](Loading-screens-(scene-based).md)\
[📄 Loading screens (discoverables-based)](Loading-screens-(discoverables-based).md)\
[📄 Splash screens](Splash-screens.md)\
[📄 Preloading](Preloading.md)\
[📄 Scene loaders](Scene-loaders.md)

[← Back](Loading-screens.md) | [🏠 Home](../../readme.md)
