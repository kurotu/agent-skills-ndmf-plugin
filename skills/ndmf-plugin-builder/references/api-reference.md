# NDMF API Reference

Checked against `nadena.dev.ndmf` 1.14.0, with API names re-checked against
1.15.0. Versions in parentheses are the minimum NDMF version; fallbacks for
older projects are in `version-compatibility.md`. If the installed source
disagrees, trust the source.

Contents:

- **Plugin & Pass registration** -- phases, ordering, platforms
- **BuildContext** -- `Extension<T>`, `GetState<T>`, VRChat descriptor
- **Saving assets** -- automatic persistence, `AssetSaver`, the
  `StartAssetEditing` scope
- **ObjectRegistry**
- **ErrorReport** -- severity, `Localizer`
- **Animation-safe editing** -- `AnimatorServicesContext`, object and float
  curves, moved and removed objects
- **VRChat build pipeline & VRCFury ordering**
- **Package & component conventions** -- `INDMFEditorOnly`, assembly layout

## Plugin & Pass registration

`Plugin<T> where T : Plugin<T>, new()`:

- Override `QualifiedName` (a unique reverse-DNS id such as
  `"com.example.my-plugin"`), `DisplayName`, and
  `protected override void Configure()` (the only required method).
- Put `[assembly: ExportsPlugin(typeof(YourPlugin))]` in one file of the
  assembly. That is the whole registration.

`Pass<T> where T : Pass<T>, new()`:

- Override `protected abstract void Execute(BuildContext context)`. The
  singleton is `Pass<T>.Instance`. `QualifiedName` defaults to the C# type's
  full name.
- `[DependsOnContext(typeof(SomeExtensionContext))]` on the class (1.6.0+) makes
  NDMF activate that context before the pass and deactivate it afterward. It has
  no effect when a test calls the pass directly (see `testing.md`).

In `Configure()`, `InPhase(BuildPhase.X)` starts a `Sequence`. Phases run
`Resolving` -> `Generating` -> `Transforming` -> `Optimizing`. Register passes
with `sequence.Run(YourPass.Instance)`, or
`sequence.Run("display name", ctx => { ... })` for a short inline pass.

**Ordering.** Plugin and pass constraints both apply within one phase.

- `.BeforePlugin("qualified.name")` / `.AfterPlugin("qualified.name")` are soft
  dependencies: they work, and are safe to declare, when the other plugin isn't
  referenced or installed. The generic `.AfterPlugin<T>()` needs a compile-time
  reference, so prefer the string.
- Names you'll need: Modular Avatar `"nadena.dev.modular-avatar"`; Avatar
  Optimizer `"com.anatawa12.avatar-optimizer"` (works in Optimizing; see
  SKILL.md Step 3, item 5).
- Against a single pass: `.WaitFor(pass)` puts the next pass after it, and
  `.Run(...).BeforePass(pass)` puts the declared pass before it. Avoid
  `.AfterPass(...)`: it adds the constraint the wrong way round, so your pass
  runs *before* the named one (checked on 1.15.4). Your own passes need no
  constraint if you register them in order on one sequence:
  `.Run(A.Instance).Then.Run(B.Instance)`.

**Platforms (1.8.0+).** By default a plugin's passes run only when building for
VRChat (`WellKnownPlatforms.VRChatAvatar30`). On any other NDMF platform (e.g.
Resonite) they become empty stubs, with no warning, only an info line like
`Processed pass Incompatible: <pass name>` (checked on 1.15.0). To run
elsewhere, mark the plugin class `[RunsOnAllPlatforms]` or
`[RunsOnPlatforms(...)]`, or override one sequence with
`Sequence.OnPlatforms(...)`/`OnAllPlatforms(...)`.
`context.PlatformProvider.QualifiedName` names the platform being built.

## BuildContext

- `GameObject AvatarRootObject` / `Transform AvatarRootTransform`.
- `T Extension<T>()` returns an active extension context and throws if it isn't
  active, so pair it with `[DependsOnContext]`.
- `T GetState<T>()` / `GetState<T>(Func<BuildContext, T> init)` lazily creates
  one instance of `T` per build. Use it to pass data between your passes, not a
  static, instance field, or lambda capture: a plugin instance can be reused
  across builds. State is keyed by type, so define your own class rather than
  using a `Dictionary` that could collide with another plugin's.
- `context.VRChatAvatarDescriptor()` (extension method, assembly
  `nadena.dev.ndmf.vrchat`) returns the `VRCAvatarDescriptor`. The older
  `context.AvatarDescriptor` property is obsolete.

## Saving assets

### New objects are saved automatically

At the end of the build, `BuildContext.Finish()` walks everything reachable from
the avatar root (component references, material texture slots, object-reference
curves, animator-graph structure) and persists whatever isn't persistent yet. A
clone wired into a live reference or an animation curve needs no extra call.

`context.AssetSaver.SaveAsset(obj)` (`IAssetSaver`, 1.6.0+) is only for an
object that:

- must be persistent *before* the build finishes;
- must ship but is deliberately unreachable from the avatar root (rare); or
- is reachable only through an edge the walk skips for performance, such as an
  `AnimationEvent`'s object parameter or a `Material`'s shader or parent.

Don't call it "just in case". An object that isn't wired to anything is a wiring
bug, and `SaveAsset` only persists the orphan.

### When an object becomes persistent

- **Automatic saving** happens at checkpoints (`BuildContext.Serialize()`):
  always at the very end, and in the VRChat pipeline (SDK build or Play mode)
  also between Transforming and Optimizing, before VRCFury. Other builds,
  including a manual bake, have only the final one. So don't rely on
  `AssetDatabase.GetAssetPath`/`LoadAssetAtPath` for an object your pass just
  created.
- **After `SaveAsset`**, `EditorUtility.IsPersistent` and `GetAssetPath` are
  valid at once, because it adds the object to an existing container with no
  import. `LoadAssetAtPath` on that path still returns `null`, on every build
  path, until the next checkpoint. Keep using the reference you hold.

### The whole build is meant to run inside `AssetDatabase.StartAssetEditing`

NDMF intends the entire pipeline to run in one
`StartAssetEditing()`/`StopAssetEditing()` pair. In practice (checked in 1.14.8
and 1.15.4) only the manual bake does ("Manual bake avatar",
`AvatarProcessor.ManualProcessAvatar`). Play Mode, the VRChat SDK build, and
`AvatarProcessor.ProcessAvatar` run passes outside any such scope. The
maintainers treat that as a bug in those paths, not a second supported mode
([ndmf#816](https://github.com/bdunderscore/ndmf/issues/816),
[#817](https://github.com/bdunderscore/ndmf/issues/817), both open at the time
of writing). To see what the installed version does, search its source for
`StartAssetEditing` outside `ManualProcessAvatar`.

So write passes to be correct inside the scope, and treat the manual bake as the
reference run. If a pass touches `AssetDatabase`, "it works in Play Mode" proves
nothing.

- **Inside the scope Unity defers imports** until the outermost
  `StopAssetEditing()`, after your pass returns. `CopyAsset` then
  `LoadAssetAtPath`, or `File.WriteAllBytes` + `ImportAsset` then
  `LoadAssetAtPath`, can return `null`.
- **Don't call asset-modifying `AssetDatabase` APIs from a pass.** The
  best-practices page rules out `SaveAssets`, `Refresh`, and anything else that
  triggers saving, because temporary assets may still reference non-persisted
  objects and get corrupted. A contributor's comment on #816 extends that to
  calls such as `CopyAsset`.
- **Work on in-memory copies instead:**
  - Self-contained asset (`Material`, `VRCExpressionParameters`):
    `Object.Instantiate` it and wire in the clone.
  - Graph asset (`AnimatorController`, `BlendTree`): use the NDMF animator API
    ("Animation-safe editing" below). `Instantiate` copies only the top-level
    object, so editing the "copy" edits the template's shared states and blend
    trees. `CopyAsset` is no substitute: a controller on the avatar may be
    non-persistent, a sub-asset, or share its file with others.

**You rarely need your own scope.** It affects speed, never correctness, and
NDMF already batches its own saving. The one candidate is a pass that calls
`SaveAsset` for many objects on a path without the build-wide scope, where each
call breaks up NDMF's batching (the cost is #817's claim, not measured here).
Then wrap the loop in `using (context.OpenSerializationScope()) { ... }`
(1.6.0+), as NDMF's animator-services commit does. Scopes nest. Don't use the
raw `StartAssetEditing` pair: one missed `StopAssetEditing` can stall asset
importing for the rest of the Editor session.

## ObjectRegistry

Call the static `ObjectRegistry.RegisterReplacedObject(oldObj, newObj)` (1.3.0+)
whenever you swap one object for another, so NDMF, its error UI, and other
plugins can trace it to what the user authored.

- **Every object needs its own call.** Registering a material doesn't cover its
  textures; see "Register replaced textures, not just the material" in
  `common-patterns.md`.
- **Register once, where you create the object**, not where you assign it. It
  throws `ArgumentException` if `newObj` is already known to the registry
  (registered before, even with the same `oldObj`, or passed to `GetReference`
  first). A cached texture used by two materials would throw on the second. For
  the same reason, don't register an object as its own replacement.
- It throws `NullReferenceException` if either argument is null, so check for
  empty texture slots.
- Chains resolve by themselves: after A -> B, registering B -> C traces C back
  to A.

## ErrorReport

Report user-facing problems with
`ErrorReport.ReportError(localizer, severity, key, ...args)` (1.3.0+).

**Why not throw:** NDMF catches an exception from a pass body, reports it as an
`InternalError` with a raw stack trace, and moves on to the next pass. The rest
of your pass, including cleanup that isn't in a `finally`, never runs, and the
upload is blocked. Exceptions from an extension context's
`OnActivate`/`OnDeactivate` are rethrown and abort the build.

**Severity** (`ErrorSeverity`):

| Value | Effect | Use for |
|---|---|---|
| `Information`, `NonFatal` | Shown, blocks nothing | "Skipped this material, the rest is fine" |
| `Error`, `InternalError` | `BuildContext.Successful` becomes false; the VRChat upload is blocked | `Error`: a configuration the user must fix |

**`Localizer`**: create one per plugin and keep it in a static field.

```csharp
using System;
using System.Collections.Generic;
using nadena.dev.ndmf.localization;

internal static class MyLocalization
{
    private static readonly Dictionary<string, string> En = new Dictionary<string, string>
    {
        ["MyPlugin:ShaderMissing"] = "Shader {0} was not found",
        ["MyPlugin:ShaderMissing:description"] = "Material {1} was left unconverted.",
        ["MyPlugin:ShaderMissing:hint"] = "Import the shader package, then rebuild.",
    };

    public static readonly Localizer L = new Localizer("en-US",
        () => new List<(string, Func<string, string>)>
        {
            ("en-US", key => En.TryGetValue(key, out var s) ? s : null),
        });
}

// in a pass:
ErrorReport.ReportError(MyLocalization.L, ErrorSeverity.NonFatal,
    "MyPlugin:ShaderMissing", "MyToonOutlineVariant", material);
```

- `key` is the title. `key + ":description"` and `key + ":hint"` are optional.
- `args` fill `{0}`, `{1}`, ... in order. A `UnityEngine.Object` among them also
  becomes a clickable reference.
- A missing translation shows as `<key>` and nothing else complains, so check
  the text once in the Editor.
- To ship translations, use `Localizer(string, Func<List<LocalizationAsset>>)`,
  which loads `.po` files.

## Animation-safe editing

Any pass that changes something an animation *could* drive must go through this
layer (`nadena.dev.ndmf.animator`, 1.7.0+), or it fixes only the default state.

Get `context.Extension<AnimatorServicesContext>()` after activating it with
`[DependsOnContext(typeof(AnimatorServicesContext))]` on the pass, or
`sequence.WithRequiredExtension(typeof(AnimatorServicesContext), ...)` in
`Configure()`.

### Object-reference curves (materials, textures, other objects)

`.AnimationIndex.RewriteObjectCurves(Func<Object, Object> mapping)` maps every
keyframe value in every controller NDMF has virtualized.

- The mapping must not return `null` (it throws `InvalidOperationException`).
  Values that are already `null` are skipped before your mapping runs (1.7.10+;
  before that, a `null` keyframe broke the call).
- It covers every layer of every controller, which is usually what you want. To
  narrow it, `VirtualControllerContext.Controllers` is a dictionary keyed by
  layer type (e.g. `VRCAvatarDescriptor.AnimLayerType`), and `AnimationIndex`
  has a constructor that takes a subset of virtual nodes.

### Float curves (blend shapes, shader and component fields, collider radii)

`RewriteObjectCurves` doesn't touch numeric properties. If you set a value that
a float curve drives, change or remove that curve too, or the animator overrides
you at runtime. On `VirtualClip`, use `GetFloatCurveBindings()`,
`GetFloatCurve`, and `SetFloatCurve`. Find the clips through the context's
index, or by walking `VirtualControllerContext`'s controllers, and match on path
and property.

From 1.15.0, `SetFloatCurve` and `SetObjectCurve` throw `ArgumentException` when
the binding's `type` is unset. Build bindings with
`EditorCurveBinding.FloatCurve(path, type, property)`.

### Moved, replaced, added, and removed objects

`AnimatorServicesContext.ObjectPathRemapper` keeps animation *paths* resolving
while the context is active:

| Change | What to do |
|---|---|
| Move, rename, or reparent | Nothing. Paths are tracked by `Transform` reference |
| Remove, with a replacement | `ReplaceObject(old, new)` before the removal |
| Add an object that animations will target | `GetVirtualPathForObject(transform)`, or `RecordObjectTree(subtree)` for a hierarchy, before authoring curves |
| Remove, no replacement | Its paths map to `null` in `GetVirtualToRealPathMap()` and its curves dangle. Whether that is silent or logs a warning is unverified: check in the Editor, and if it isn't clean, prune them (find them with `GetObjectCurveBindings()`/`GetFloatCurveBindings()`) |

## VRChat build pipeline & VRCFury ordering

Applies when building for VRChat. NDMF registers two
`IVRCSDKPreprocessAvatarCallback` hooks
(`Editor/VRChat/BuildFrameworkPreprocessHook.cs`):

| Order | What runs |
|---|---|
| `-11000` | NDMF `BuildFrameworkPreprocessHook`: `First` to `Transforming`, then a save checkpoint |
| about `-10000` | VRCFury, if installed (per a comment in NDMF's source) |
| `-1025` | NDMF `BuildFrameworkOptimizeHook`: `Optimizing` to `Last` |
| later | VRCSDK strips `IEditorOnly` components |

Passes in `Transforming` or earlier can't see VRCFury's output. Passes in
`Optimizing` see the merged avatar. `INDMFEditorOnly` components are still
present there.

**Play mode uses the same chain.** For a VRChat avatar, `Editor/ApplyOnPlay.cs`
calls `VRCBuildPipelineCallbacks.OnPreprocessAvatar`, not
`AvatarProcessor.ProcessAvatar`, so VRCFury and other VRCSDK preprocessors take
part. It temporarily renames the avatar with a `(Clone)` suffix and creates a
short-lived fake original, because hooks such as VRCFury rely on that naming.
Non-VRChat avatars, or projects without VRCSDK, call NDMF directly.

**`AvatarProcessor.ProcessAvatar` depends on its caller.** NDMF detects VRCFury
calling it, by stack trace (`IsVRCFuryHack`/`InHookExecution` in
`Editor/AvatarProcessor.cs`). Inside VRCSDK build hooks it ignores the call; in
Play mode outside them it stops after `Transforming`, so optimizers don't run
before VRCFury. Keep this in mind when a custom build script or test sees phases
missing.

## Package & component conventions

- **Settings components implement `INDMFEditorOnly`** (namespace
  `nadena.dev.ndmf`, 1.7.0+) instead of an `#if` around VRChat's `IEditorOnly`.
  It derives from `IEditorOnly` when VRCSDK is installed and is an empty
  interface otherwise, so one source compiles in both.
- **Assemblies**:
  - `Runtime`: component definitions only. References `nadena.dev.ndmf.runtime`.
  - `Editor`: plugin and passes. References `Runtime`, `nadena.dev.ndmf`, and
    `nadena.dev.ndmf.runtime`, with `includePlatforms: ["Editor"]`.
  - `Tests/Editor`: see `testing.md`.
- **Destroy a settings component once the pass has read it**, on every exit path
  (SKILL.md Step 3, item 5). A component with a genuine runtime purpose stays
  and is registered with AAO (`aao-compatibility.md`).
