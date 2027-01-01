# NDMF Preview (`nadena.dev.ndmf.preview`)

Renders a live approximation of a build-time transform in the Scene view,
without running a build or touching the scene objects. It needs NDMF 1.5.0+.
Checked against 1.14.0 and re-checked against 1.15.0's preview changes.

Contents:

- **Registration**
- **The two interfaces you implement** -- `IRenderFilter`, `IRenderFilterNode`
- **Share the conversion logic with the pass** -- and which build-time helpers
  carry over
- **Trap 1: reapply materials every frame in `OnFrame`**
- **Trap 2: exclude unsupported renderer types, duplicates, and empty groups**
- **Trap 3: read everything through `context`** -- what NDMF tracks and what it
  doesn't
- **When preview does nothing** -- checklist
- **Testing preview filters**

The three traps share one symptom, a preview that does nothing or goes stale,
with a clean compile and passing unit tests. To preview a change to a **bone**,
also read `shadow-bones.md` (1.15.0+).

## Registration

Chain `.PreviewingWith(...)` off the `.Run(...)` call that registers the pass:

```csharp
InPhase(BuildPhase.Transforming)
    .AfterPlugin("nadena.dev.modular-avatar")
    .Run(YourPass.Instance)
    .PreviewingWith(YourPreviewFilter.Instance);
```

Use one static filter instance. Each instance may be registered only once.

## The two interfaces you implement

`IRenderFilter` decides *what* to preview:

- `GetTargetGroups(ComputeContext context)` returns the `RenderGroup`s (renderer
  sets) to process. Query only through `context` (trap 3).
- `Instantiate(RenderGroup group, IEnumerable<(Renderer original, Renderer proxy)> proxyPairs, ComputeContext context)`
  builds the `IRenderFilterNode` for a group. Read from `original`, write to
  `proxy`, and clone any Mesh, Material, or Texture you change. NDMF compares
  each original's `sharedMaterials` before and after, and warns and restores
  them if you changed them.

`IRenderFilterNode` is the live instance for one group:

- `Refresh(proxyPairs, context, updatedAspects)` rebuilds when an upstream
  dependency changes. Returning `null` falls back to a fresh `Instantiate`.
- `OnFrame(Renderer original, Renderer proxy)` runs on every camera render (trap
  1).
- `Dispose()` must destroy every Mesh, Material, and Texture you created.

`Instantiate` and `Refresh` return `Task<IRenderFilterNode>`;
`Task.FromResult(...)` is fine.

## Share the conversion logic with the pass

Put the per-object conversion (shader lookup, property copying) in a
`BuildContext`-free function that returns success, or failure with a reason. The
pass and the filter both call it, and each handles saving and errors its own
way:

| Helper | In preview |
|---|---|
| `ObjectRegistry.RegisterReplacedObject` | Works unchanged, so call it from the shared function. NDMF wraps `Instantiate`/`Refresh` in an `ObjectRegistryScope`; outside any scope it's a no-op |
| `context.AssetSaver.SaveAsset` | Never. Preview objects are transient and destroyed in `Dispose()` |
| `ErrorReport.ReportError` | Never. It logs to the Console on every call, so it would spam on every edit. Fall back to the original value instead |

## Trap 1: reapply materials every frame in `OnFrame`

Before each camera render, NDMF resets every proxy to the original's *current*
state (`ProxyObjectController.OnPreFrame()`), and only then calls each node's
`OnFrame`. Anything you set on the proxy renderer only in
`Instantiate`/`Refresh` is gone by the next frame.

Compute the result once, store it, and reapply the reference in `OnFrame`:

```csharp
private readonly Dictionary<Renderer, Material[]> _convertedMaterials;

public void OnFrame(Renderer original, Renderer proxy)
{
    if (_convertedMaterials.TryGetValue(original, out var materials))
    {
        proxy.sharedMaterials = materials;
    }
}
```

Do the same for a replacement mesh, blend-shape weights, or any other proxy
renderer property. The `OnFrame` doc comment ("generally, you should not modify
the mesh or materials in this method") is about expensive work such as creating
Materials, not about reassigning a reference.

What is reset depends on the version; materials always are:

- **1.14.2+**: the whole serialized renderer component
  (`EditorUtility.CopySerializedIfDifferent`), plus a `MeshRenderer`'s
  `MeshFilter` mesh. On 1.15.0+, NDMF's shadow-bone system sometimes replays
  bone references (`bones`, `rootBone`, `probeAnchor`, the proxy's parent) that
  a filter wrote directly, but not reliably across rebuilds. Use `ReplaceBone`
  (`shadow-bones.md`) instead.
- **1.14.1 and earlier** (checked on 1.14.1; older releases may differ in
  detail): a fixed list of materials, mesh, bones, bounds, blend-shape weights,
  and shadow/probe settings. Properties outside it (e.g. `sortingOrder`,
  `updateWhenOffscreen`) stuck when set once, and stop working after an upgrade.
  Reapplying in `OnFrame` works on both.

## Trap 2: exclude unsupported renderer types, duplicates, and empty groups

NDMF can proxy only `MeshRenderer` and `SkinnedMeshRenderer`. If even one
renderer in one group is another type (`ParticleSystemRenderer`,
`TrailRenderer`, `LineRenderer`, ...), `TargetSet.ComputeGroupsForFilter`
discards **every group your filter returned, for every avatar in the scene**.
The only trace is a repeating `Debug.LogError`,
`[<filter>] Unsupported renderer ...`. Other filters aren't affected.

The same happens if one renderer appears in two of the filter's groups
(`Duplicate renderer ...`).

Filter before building the groups:

```csharp
var renderers = context.GetComponentsInChildren<Renderer>(avatarRoot, true)
    // One unsupported type makes NDMF discard this filter's ENTIRE group set.
    .Where(r => r is SkinnedMeshRenderer or MeshRenderer)
    .ToArray();
if (renderers.Length == 0) continue;

groups.Add(RenderGroup.For(renderers).WithData(settings, ReferenceEquals));
```

Keep the empty check: before 1.15.4, an empty group next to other groups makes
NDMF throw while sorting them
(`InvalidOperationException: Failed to compare two elements in the array`,
checked on 1.15.1). 1.15.4+ drops empty groups.

Also guard `proxy == null` in `Instantiate`/`Refresh`. The discard above makes
it unreachable today, but NDMF's own `NodeController.OnFrame` guards it, and a
later version could exclude only the offending renderer.

This limit is preview-only. The build converts a `ParticleSystemRenderer`
correctly even though preview can't show it.

## Trap 3: read everything through `context`

### What `GetTargetGroups` must query through `context`

Only `context.*` calls register a watcher: `context.GetAvatarRoots()`,
`context.GetComponent<T>(obj)`,
`context.GetComponentsInChildren<T>(root, includeInactive)`,
`context.Observe(obj)`. A plain `GetComponent<T>()` is invisible to NDMF, so
later changes never trigger a recompute.

- **`GetAvatarRoots()` alone isn't enough.** It propagates only when the *list
  of roots* changes, by design. Adding your settings component to an existing
  avatar doesn't change that list. Locate the component with
  `context.GetComponentsInChildren<YourSettings>(root, true)` or
  `context.GetComponent<YourSettings>(root)`, which watch on their own.
- **Query every component type the result depends on.** From 1.15.0 (#847), a
  query invalidates only when *its own result* changes. Before, any component
  added or removed on the watched object (or below it, for `InChildren`)
  invalidated it, so a missing query could go unnoticed.
- `context.GetComponent<T>` follows only the *first* match, so adding a second
  `T` doesn't invalidate it.

### `Observe(obj)` or `Observe(obj, extract)`

- `Observe(obj)` reacts to Unity's Undo and hierarchy events. That covers
  Inspector edits, so it's the default.
- `Observe(obj, extract)` also re-checks the object every frame while the Editor
  is focused (or in animation mode). Use it only for values that change without
  an Undo event, such as a script writing a field directly. For a `GameObject`
  itself it stays event-driven.

### What NDMF already tracks

For renderers in a returned group, NDMF watches the renderer, its
`sharedMaterials` and their textures, and its mesh. A change reaches `Refresh`
as `updatedAspects` (`RenderAspects.Mesh`, `Material`, `Texture`, `Shapes`).
Calling `context.Observe(original)` as well is redundant.

Source, under `Packages/nadena.dev.ndmf/Editor/`:
`PreviewSystem/ComputeContext/` (`SingleObjectQueries.cs`, `GlobalQueries.cs`,
`PropCache.cs`), `PreviewSystem/Rendering/` (`ProxyObjectController.cs`,
`TargetSet.cs`), and `ChangeStream/` (`ObjectWatcher.cs`, `PropertyMonitor.cs`).

## When preview does nothing

Check in this order:

1. Is NDMF Preview enabled? (The toggle under `Tools > NDM Framework`.)
2. Is your plugin enabled in `Tools > NDM Framework > Configure Previews`? (It's
   listed once a pass calls `.PreviewingWith`.)
3. Console errors:
   - `Unsupported renderer` or `Duplicate renderer`: trap 2.
   - `Preview filter <YourFilterType> failed in GetTargetGroups` (or
     `Instantiate` / `Refresh`), 1.15.0+: your filter threw, and the inner
     exception is the real error. A failed `GetTargetGroups` yields no groups at
     all. A failed `Instantiate`/`Refresh`, or `Instantiate` returning `null`,
     leaves that group unmodified. Before 1.15.0 the pipeline rebuilt and
     repeated the error continuously.
4. Does `GetTargetGroups` find your settings component and avatar? Call it
   directly, as in the next section.
5. Does the conversion itself succeed? A missing target shader (`Shader.Find`
   returning null) is silent here.
6. Never appears, or reverts at once: trap 1. Appears but ignores later edits,
   or never appears for a component added to an open scene: trap 3.

## Testing preview filters

`ComputeContext` has a public constructor, and a completed task's `.Result` is
safe to read. Filters that use shadow bones also need a `PreviewContext`; see
"Testing" in `shadow-bones.md`.

**`GetAvatarRoots()` and other scene-wide queries return a stale cache in a
test**, because the hierarchy event that refreshes it never fires inside one
synchronous `[Test]`. Invalidate it after creating objects:

```csharp
_builder.AddSettings();               // _builder: your own test-avatar builder (testing.md)
PropCacheDebug.InvalidateAllCaches(); // nadena.dev.ndmf.preview; without it the avatar may not be found
var groups = YourPreviewFilter.Instance.GetTargetGroups(new ComputeContext("test"));
```

Worth asserting, beyond the right material on the proxy:

- `Instantiate` leaves the original renderer and materials unchanged.
- Renderers that share an original share the converted instance
  (`ReferenceEquals`).
- **`OnFrame` reapplies** (trap 1): after `Instantiate`, set the proxy's
  materials back to the original's, call `node.OnFrame(original, proxy)`, and
  check that the converted ones return. A test that looks only right after
  `Instantiate` passes even with the bug.
- **Registration**: wrap `Instantiate` in
  `using (new ObjectRegistryScope(new ObjectRegistry(null)))` and check
  `ObjectRegistry.GetReference(convertedObject).Object == original`.
- **Unsupported types are excluded** (trap 2), as below.

Trap 3 can't be asserted this way, because a plain `GetComponent` passes every
synchronous test. Check in review that every lookup in `GetTargetGroups` goes
through `context`.

`FindOwnGroup` below is your own helper: it invalidates the caches, calls
`GetTargetGroups`, and picks this filter's group for the test avatar.

```csharp
[Test]
public void GetTargetGroups_ExcludesUnsupportedRendererTypes()
{
    _builder.SetBodyMaterials(_builder.CreateMaterial(_shader));
    var particleRenderer = _builder.AddParticleRenderer("Fx", _builder.CreateMaterial(_shader));
    _builder.AddSettings();

    var group = FindOwnGroup(new ComputeContext("test"));

    Assert.That(group, Is.Not.Null);
    Assert.That(group.Renderers, Does.Contain(_builder.BodyRenderer));
    Assert.That(group.Renderers.Contains(particleRenderer), Is.False);
}
```

`AddComponent<ParticleSystem>()` attaches a `ParticleSystemRenderer`
automatically:

```csharp
public ParticleSystemRenderer AddParticleRenderer(string name, Material material)
{
    var go = new GameObject(name);
    go.transform.SetParent(Root.transform, false);
    go.AddComponent<ParticleSystem>();
    var renderer = go.GetComponent<ParticleSystemRenderer>();
    renderer.sharedMaterial = material;
    return renderer;
}
```

NUnit trap: `Does.Contain(x)` compiles for a `ParticleSystemRenderer`, but
`Does.Not.Contain(x)` can resolve to a `string` overload and fail to compile.
Assert on `.Contains(x)` with `Is.False` instead.

Then open a real scene and watch the preview update. A filter can pass all of
this and still show nothing, for example because its target shader isn't
imported.
