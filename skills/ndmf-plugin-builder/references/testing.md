# Testing NDMF Plugins (EditMode)

The distributed `nadena.dev.ndmf` package ships **no general test helpers**:
`TestBase` and `AvatarBuilder` exist only in its GitHub repo. Build a minimal
avatar in code and drive NDMF's public API from Unity Test Framework (NUnit)
EditMode tests. For preview filters, also read the testing section of
`preview-api.md`.

Contents:

- **Wiring up the test assembly**
- **Driving a pass without a full build**
- **Building a minimal test avatar**
- **After tests pass: verify by hand, then review**

## Wiring up the test assembly

Add `Tests/Editor/<your-package>.tests.asmdef`, set up as an ordinary Unity test
assembly. Reference your Runtime and Editor asmdefs, `nadena.dev.ndmf`,
`nadena.dev.ndmf.runtime`, and, for VRChat components,
`VRC.SDKBase`/`VRC.SDK3A`.

## Driving a pass without a full build

```csharp
var context = new BuildContext(avatarRoot, null); // null asset path: AssetSaver.SaveAsset becomes a no-op
context.ActivateExtensionContextRecursive<AnimatorServicesContext>();
YourPass.Instance.RunForTest(context);            // your own shim, see below -- not an NDMF API
context.DeactivateAllExtensionContexts();         // commits controllers to the avatar; read results after this
```

- **Use the `Recursive` variant.** Plain `ActivateExtensionContext<T>()` doesn't
  activate the context's own dependency (`VirtualControllerContext`) and throws
  "Extension ... not active". In a real build `[DependsOnContext]` handles this.
- **Add a shim to the pass.** `Pass<T>.Execute` is `protected`, and the
  interface NDMF calls it through is `internal`:

  ```csharp
  // in YourPass
  internal void RunForTest(BuildContext context) => Execute(context);

  // in any file of the Editor assembly
  [assembly: InternalsVisibleTo("com.example.my-plugin.tests")] // the test asmdef's name
  ```

  This skips NDMF's per-pass wrapper, so an exception reaches the test directly
  instead of becoming an error report entry.
- `avatarRoot` must be a plain scene `GameObject`. `BuildContext` rejects prefab
  instances.

To exercise plugin discovery, ordering, and every registered pass, call
`AvatarProcessor.ProcessAvatar(avatarRoot)` instead.

Neither route runs inside the build-wide `AssetDatabase.StartAssetEditing`
scope, so a passing test proves nothing about code that touches `AssetDatabase`.
Check that with a manual bake (see `api-reference.md`).

## Building a minimal test avatar

- A root `GameObject` with a `VRCAvatarDescriptor`. Its layer arrays are `null`
  after a bare `AddComponent`, so set them yourself:
  - `customizeAnimationLayers = true`, and `baseAnimationLayers` with all 5
    elements (Base, Additive, Gesture, Action, FX).
  - `specialAnimationLayers` to a non-null array (empty is fine). If it's
    `null`, the pass runs, and then `DeactivateAllExtensionContexts()` throws
    `NullReferenceException` inside NDMF's
    `VRChatPlatformAnimatorBindings.CommitControllers`. It looks like an NDMF
    bug but is an incomplete test avatar.
- A child with a `SkinnedMeshRenderer` and the materials or blend shapes you
  need.
- For animation tests, an in-memory `AnimatorController`
  (`new AnimatorController()`, `.AddLayer("...")`, a state whose `motion` is an
  `AnimationClip`), assigned to the FX slot of `baseAnimationLayers` before the
  pass runs.

## After tests pass: verify by hand, then review

Tests check only what you *assumed* the API does. So for any nontrivial pass:

1. **Run a real build and inspect the result.** Add your settings component to a
   real avatar in a real scene, then enter Play Mode or use NDMF's "Manual bake
   avatar". If the pass touches `AssetDatabase`, include the manual bake. To see
   state between passes, use the single-step debugger (`debugging.md`, NDMF
   1.14.1+).
2. **Review the whole diff line by line**, not only the parts you doubt.
   Silently ignored Unity calls are found this way, not by the first test run.
