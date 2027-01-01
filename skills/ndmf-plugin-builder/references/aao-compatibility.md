# Avatar Optimizer (AAO) compatibility beyond removing your components

The default is to destroy build-time components before AAO runs (SKILL.md Step
3, item 5). This file covers two cases that go further:

- **The transform must run after AAO.** See the next section. The component
  usually doesn't need to survive.
- **A component must still exist when AAO runs**, because it does something at
  runtime or AAO must keep objects it references. See "Registering a component".
  VRChat doesn't run custom scripts on uploaded avatars, so the runtime case
  mostly means other targets, such as VRM.

Checked against the AAO 1.9.20 docs and public API source. AAO's guidance can
change, so fetch
`https://vpm.anatawa12.com/avatar-optimizer/en/docs/developers/make-your-components-compatible-with-aao/`
with WebFetch before implementing. The reference for each collector method is
the xmldoc in `API-Editor/ComponentInformation.cs`.

Contents:

- **Running your transform after AAO**
- **Registering a component** -- assembly setup, the class, collector
  cheat-sheet
- **Asset Description** -- rarely right for NDMF tools
- **Verifying**

## Running your transform after AAO

Split the work into two sequences, and carry the settings across in your own
`GetState<T>` class:

```csharp
protected override void Configure()
{
    // 1. Before AAO: read settings into state, then remove every component.
    //    Any earlier phase works too; in Optimizing, BeforePlugin is required.
    InPhase(BuildPhase.Optimizing)
        .BeforePlugin("com.anatawa12.avatar-optimizer")
        .Run(CollectMyFeaturePass.Instance)
        .BeforePass(MyFeaturePass.Instance); // keeps the order without AAO too

    // 2. After AAO: do the work from state only.
    InPhase(BuildPhase.Optimizing)
        .AfterPlugin("com.anatawa12.avatar-optimizer")
        .Run(MyFeaturePass.Instance);
}

internal class CollectMyFeaturePass : Pass<CollectMyFeaturePass>
{
    protected override void Execute(BuildContext ctx)
    {
        var all = ctx.AvatarRootObject.GetComponentsInChildren<MySettings>(true);
        var state = ctx.GetState<MyFeatureState>();
        state.Enabled = all.Length > 0 && all[0].enableFeature;
        state.Strength = all.Length > 0 ? all[0].strength : 0f;
        foreach (var s in all) Object.DestroyImmediate(s);
    }
}

internal class MyFeatureState
{
    public bool Enabled;
    public float Strength;
}
```

`AfterPlugin(name)` orders the sequence after the *last* pass that plugin has in
the phase, so step 2 sees AAO's finished output. Without AAO installed, neither
AAO constraint links the two sequences, and NDMF doesn't guarantee that separate
sequences run in the order you declare them. `.BeforePass` fixes the order.
Leave it out if step 1 is in an earlier phase: NDMF throws on a constraint
between phases.

**Carry plain values**, not references to renderers, meshes, bones, or
GameObjects: AAO may merge, replace, or delete them in between. In step 2, find
the targets again on the avatar as it is now.

**If step 2 needs an object AAO would remove as unused** (a bone, an empty
GameObject to attach things to), state doesn't keep it alive. Keep a component
through AAO and register it so that the component itself survives (see
`MarkEntrypoint` below; AAO garbage-collects registered components too) and it
declares `AddDependency` on every object step 2 needs. Destroy the component
yourself in step 2.

## Registering a component

AAO's Trace and Optimize garbage-collects unused components. For a type it
doesn't know, it assumes the component is needed whenever it can be active and
enabled, assumes it depends on *everything* it references, and logs an "unknown
component" warning. Registering replaces those assumptions with what the
component actually does.

**AAO 1.6.0+**; the API will break in 2.0.0.

### Assembly setup

The API is in `com.anatawa12.avatar-optimizer.api.editor`, an Editor-only
assembly with `autoReferenced: false`. So the registration class goes in your
**Editor** assembly, with an explicit reference. Unity skips the name when AAO
isn't installed, and the version define keeps the code from compiling. Raise the
lower bound if you use a later API (e.g. `[1.7,2.0)`).

```json
{
  "name": "com.example.my-plugin.editor",
  "references": [
    "com.example.my-plugin.runtime",
    "nadena.dev.ndmf",
    "nadena.dev.ndmf.runtime",
    "com.anatawa12.avatar-optimizer.api.editor"
  ],
  "includePlatforms": ["Editor"],
  "versionDefines": [
    {
      "name": "com.anatawa12.avatar-optimizer",
      "expression": "[1.6,2.0)",
      "define": "AVATAR_OPTIMIZER"
    }
  ]
}
```

### The registration class

```csharp
#if AVATAR_OPTIMIZER && UNITY_EDITOR
using Anatawa12.AvatarOptimizer.API;

[ComponentInformation(typeof(MyRuntimeComponent))]
internal class MyRuntimeComponentInformation : ComponentInformation<MyRuntimeComponent>
{
    protected override void CollectDependency(MyRuntimeComponent component,
        ComponentDependencyCollector collector)
    {
        // what keeps the component alive, and what it keeps alive
    }

    protected override void CollectMutations(MyRuntimeComponent component,
        ComponentMutationsCollector collector)
    {
        // which animatable properties of other components it changes at runtime
    }
}
#endif
```

Only `CollectDependency` is abstract; `CollectMutations` and
`ApplySpecialMapping` are optional. The class needs a parameterless constructor
and must be the *only* `ComponentInformation` for its type, so register only
components you own.

### Collector cheat-sheet

Read the xmldoc before choosing; these feed AAO's mark-and-sweep GC and are easy
to get subtly wrong.

`ComponentDependencyCollector` (in `CollectDependency`):

| Method | Meaning |
|---|---|
| `MarkEntrypoint()` | The component has effects outside the avatar (a renderer, a contact others can touch), so it's a GC root. **Still removed when disabled or on an inactive GameObject.** To keep it regardless, the xmldoc says to make it a dependency of the avatar root instead |
| `AddDependency(dependency)`, `AddDependency(dependant, dependency)` | Returns `ComponentDependencyInfo`; adjust it with `.EvenIfDependantDisabled()` or `.OnlyIfTargetCanBeEnable()`. Don't hold the result across another `AddDependency` call; it may be shared |
| `AddPathDependency(Transform dependency, Transform root)` | For objects referenced by relative path (1.7.0+). Paths can change during optimization, so it's better to resolve them into object references in your own Resolving pass |
| `MarkHeavyBehaviour()` | Has a runtime cost; AAO may toggle `enabled` off when no entrypoint needs it |
| `MarkBehaviour()` | Enabled state is meaningful; AAO must never toggle it (it may still remove the component) |

If the component affects only specific things inside the avatar, *don't* mark it
an entrypoint. Declare dependencies, so AAO can remove it when what it affects
is gone. AAO models PhysBones and constraints this way.

`ComponentMutationsCollector` (in `CollectMutations`):
`ModifyProperties(targetComponent, params string[] properties)` lists every
animatable property (e.g. `"blendShape.Smile"`, `"m_LocalRotation.x"`) the
component writes at runtime. Without it, AAO may treat the property as constant,
or lose track of it when it renames or merges.

`ApplySpecialMapping(component, MappingSource)`: AAO remaps **object
references** automatically, but not strings (blend shape names, property names,
relative paths). Remap those with
`mappingSource.GetMappedComponent(c).TryMapProperty(...)` or
`GetMappedGameObject(...)`. `TryMapProperty` tracks only properties declared
through `ModifyProperties`.

Adding AAO's own components to the avatar is a different API
(`com.anatawa12.avatar-optimizer.runtime`, 1.7.0+); see AAO's "Component
Scripting API" page.

## Asset Description

An Asset Description (`Create > Avatar Optimizer > Asset Description`, 1.7.0+)
lists component scripts for AAO to ignore. It's meant for edit-mode tools whose
components process nothing at build or runtime. AAO's docs tell non-destructive
tools to remove their components in a pass instead: if a listed component *is*
processed at build time and execution order changes, AAO may remove it before
your pass sees it.

## Verifying

This needs a project with AAO installed; if there isn't one, say it wasn't
verified. Add `AAO Trace And Optimize` to the test avatar's root, build or enter
Play mode, and check the NDMF console for warnings naming your component type.
For a registered component, also check that a disabled instance and the objects
it depends on come out the way your `CollectDependency` intends.
