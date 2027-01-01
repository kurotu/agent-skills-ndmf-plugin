# Adding or changing VRChat Expression Parameters

Applies when a pass changes the avatar's `VRCExpressionParameters`, directly or
by generating a menu or animator whose parameters end up there.

Contents:

- **The rule: identical parameters on every platform** -- why, and the usual
  ways a pass breaks it
- **Declaring the parameters with `IParameterProvider`** -- including narrower
  widths and reading parameters back
- **Writing the asset yourself**
- **Alternative: generate MA Parameters**
- **Checking it**

## The rule: identical parameters on every platform

Given the same avatar, the pass must emit the same Expression Parameters on
every platform build: the same entries, in the same order, with the same `name`,
`valueType`, and `networkSynced`, and on VRChat SDK 3.10.6+ the same bit width,
signedness, and lerp duration.

### Why

A cross-platform avatar is several uploads (PC, Android, optionally iOS) under
one avatar ID. Viewers apply the wearer's synced values to the build *they*
loaded. How a value finds its parameter there depends on the SDK each avatar was
uploaded with:

| Uploaded with | Matched by | Source |
|---|---|---|
| VRChat SDK 3.11.0+ | **Name** | SDK 3.11.0-beta.1 announcement: "parameters representing the same thing must have the same name across builds of the same avatar for different platforms" |
| Older SDKs | **List position and type** | Creator docs, Animator Parameters, "Cross-Platform Parameter Sync": "it has to be in the same position in the parameter list, and have the same parameter type" |

A plugin can't tell which SDK each build will be uploaded with, so satisfy both.
Nothing errors when the lists differ: build and upload succeed, and an author
testing on one platform never sees it. Then a PC wearer flips a toggle, and
Android viewers see nothing, or (by position) see a different parameter change.

Don't reason about which entries are "safe" to vary. These points are
undocumented: whether unsynced entries count toward position, whether name
matching also requires the same type, width, and signedness, how builds uploaded
with different SDKs are matched, and what happens to a name one build lacks. An
identical list is correct under any reading.

Background, as of 2026-11-21:

- VRChat shipped name matching once before (SDK 3.10.6; client 2026.4.1) and
  reverted it, because community packages used different names for the same
  parameter across platforms.
- The matching happens in the client, and the SDK 3.11.0 release notes don't
  mention it. The announcement came with a beta, so check that the stable
  release behaves as described.
- The docs say "PC and Quest"; treat iOS the same way.
- Before basing a design decision on these details, re-check
  `https://creators.vrchat.com/avatars/animator-parameters/`,
  `https://creators.vrchat.com/releases/`, and the client release notes under
  `https://docs.vrchat.com/docs/`.

Your pass controls only its own output. Other tools and per-platform overrides
can still make the lists diverge, and users have tools for that, such as MA's
Sync Parameter Sequence on SDKs before 3.11.0. (It also depends on names: it
records the primary platform's parameters, and a name that differs per build
never matches, and one missing from the primary platform fails the build. From
MA 1.20.0 it does nothing with SDK 3.11.0-beta.1+.) Don't repair other tools'
lists.

### Ways a pass breaks it

1. **Deciding the parameter set from the build target**:
   `EditorUserBuildSettings.activeBuildTarget`,
   `#if UNITY_ANDROID`/`UNITY_IOS`/`UNITY_STANDALONE`, or an "is this mobile?"
   helper that affects whether a parameter exists, its position, or its type. If
   a feature can't work on mobile, skip its renderer and animation work there
   but still emit the parameter. An "enable on Android" setting may gate the
   effect, not the parameter. Don't shrink a parameter on mobile to save bits
   either (Int to Bool, or a narrower width).
2. **Order from object identity or discovery**: `GetInstanceID()`,
   `Object.FindObjectsOfType`, a Unity object's hash, or iteration of a
   `HashSet<T>`/`Dictionary<TKey, TValue>` (stable in practice, not guaranteed).
   Use hierarchy order (`GetComponentsInChildren<T>(true)` on the avatar root),
   or sort by a stable key with `StringComparer.Ordinal`; culture-sensitive
   comparison varies by machine. If the hierarchy can differ between platform
   variants, sort by name.
3. **Non-deterministic names**: `Guid.NewGuid()`, `GetInstanceID()`, a Unity
   object's `GetHashCode()`, a timestamp, or a counter shared across avatars. A
   running counter over the components that survive on this platform
   (`Toggle_1`, `Toggle_2`, ...) is worse: once Android strips one, it pairs the
   *wrong* parameters. Derive names from what the user configured, or from the
   path relative to the avatar root, under a fixed plugin prefix. For a short
   suffix, hash that string with a fixed algorithm such as SHA-1.
4. **Removing "unused" parameters per platform.** This shifts every later entry
   on that platform. Keep the entry; it costs synced bits but stays aligned.

## Declaring the parameters with `IParameterProvider`

Do this by default (NDMF 1.4.0+), not only when asked. Without it, usage
displays such as Modular Avatar's show a synced-bit total that omits your
parameters until after the build, and tools that remap names can't see them.

Declaring does **not** write the asset; the pass still does that. Call one
shared, pure method from both the provider and the pass, so the estimate matches
the build.

```csharp
using System.Collections.Generic;
using nadena.dev.ndmf;
using UnityEngine;

internal static class GlowToggleParameters
{
    // Pure and deterministic: no build target, no instance IDs.
    // The pass calls this too, so the build matches what usage UIs show.
    public static string NameFor(GlowToggle c) => "GlowToggle/" + c.parameterName;
}

[ParameterProviderFor(typeof(GlowToggle))]
internal class GlowToggleParameterProvider : IParameterProvider
{
    private readonly GlowToggle _component;

    // Required: a public constructor taking the ForType component.
    public GlowToggleParameterProvider(GlowToggle component) => _component = component;

    public IEnumerable<ProvidedParameter> GetSuppliedParameters(BuildContext context = null)
    {
        // Return NEW objects on every call; NDMF mutates them (e.g. EffectiveName on remap).
        yield return new ProvidedParameter(
            GlowToggleParameters.NameFor(_component),
            ParameterNamespace.Animator,
            _component,
            GlowTogglePlugin.Instance,         // Plugin<T>.Instance
            AnimatorControllerParameterType.Bool)
        {
            WantSynced = true,
            DefaultValue = 0,                  // NDMF 1.5.0+
        };
    }

    // RemapParameters has a default no-op body on Unity 2021+; override it only
    // if your component renames parameters for its children.
    // ObserveDependencies (NDMF 1.15.0+) also has a no-op default; see below.
}
```

- The types are in the `nadena.dev.ndmf` namespace but the
  **`nadena.dev.ndmf.vrchat`** assembly. Add it to the Editor asmdef's
  `references`.
- Without a public constructor that takes the component, NDMF logs one error
  after a domain reload (easy to miss) and treats the component as providing
  nothing.
- The attribute also matches subclasses and implemented interfaces, so one
  provider can cover a base type.
- `GetSuppliedParameters` also runs **outside** builds, with `context == null`.
  Don't vary the number or type of synced parameters with the context or the
  build target.
- Flags: `IsAnimatorOnly = true` for parameters that must not go into the asset,
  `WantSynced = false` for local-only ones, `IsHidden = true` for internal ones
  that usage displays shouldn't list.
- Providers see only components that still exist. If the pass destroys its
  settings component, compute what you need first.

### Observing other objects

NDMF observes the source component, and nothing else. If the provider reads
anything more (a preset asset, another component, a child), implement
`ObserveDependencies` (1.15.0+), or `ParameterInfo.ForPreview` consumers keep
showing old parameters after that object is edited:

```csharp
public void ObserveDependencies(nadena.dev.ndmf.preview.ComputeContext context)
{
    if (_component.preset != null) context.Observe(_component.preset);
}
```

NDMF calls it before every query, including from builds and `ForUI` with a no-op
`ComputeContext.NullContext`. So keep it cheap and side-effect free, and don't
read a call as "preview is running". It compiles on NDMF down to 1.5.0, which
just never calls it.

### Narrower Int/Float parameters (NDMF 1.15.0+)

| `ProvidedParameter` property | Meaning |
|---|---|
| `NumericBitWidth` | 2-8, clamped. `null` means the default, 8 |
| `Signedness` | Not nullable: leave it unset for the type's default (Int unsigned, Float signed) |
| `LerpDuration` | Seconds, clamped to 0-300 |

`BitUsage`, which usage displays add up, follows `NumericBitWidth` for a synced
Int/Float. If the pass writes a narrower entry into the asset, declare the same
width here, and use it on every platform. If you don't narrow, leave it `null`
rather than setting 8.

**Conflicts.** With `com.vrchat.avatars` 3.10.6+, NDMF also reports these
options for entries already in the user's asset. When declarations of one name
disagree, the first declarer wins (the avatar descriptor, for a name already in
the asset), and `ParameterInfo` reports `BitWidthMismatch`,
`SignednessMismatch`, or `LerpDurationMismatch` to the `onConflict` callback. An
option left unset never conflicts; it takes the other declaration's value.

**Choosing a width for a generated selector or counter.** Use the smallest width
that holds every value the pass assigns (menu values, transition conditions,
parameter drivers) and the default. An unsigned `n`-bit Int holds `0..2^n-1`, so
`k` options need `max(2, ceil(log2(k)))` bits. Per VRChat's docs, signed lowers
the maximum in exchange for negative numbers; narrowing a Float costs precision,
and unsigned limits it to 0 to 1 instead of -1 to 1. What happens to an
out-of-range value is undocumented. Compute the width from the component's
settings only, never from the build target.

**Exposing the options to users.** Give each one a "not set" state (width `0`, a
`Default` choice, "custom lerp" off). When it's not set, don't assign the
`ProvidedParameter` property or the asset entry's field, so the user's own
settings apply without a reported conflict.

### Reading parameters back with `ParameterInfo`

`ParameterInfo.ForContext(context).GetParametersForObject(avatarRoot)` returns
what every provider declares, including NDMF's built-in ones for the
descriptor's asset entries, PhysBones, and contacts. The order is each object's
components, then its children in hierarchy order, skipping `EditorOnly`-tagged
objects. Use `ParameterInfo.ForUI` from editor UI and
`ParameterInfo.ForPreview(computeContext)` from preview code.

It **merges** declarations by name: only the first declarer's
`ProvidedParameter` survives, and later ones are folded into it (types
reconciled, sync flags combined).

- **Don't use it to enumerate your own parameters** by filtering on `p.Plugin`
  or `p.Source`. A name already in the user's asset belongs to the avatar
  descriptor, and two of your components sharing a name come back as one entry,
  so the pass silently skips some. Enumerate your components and call the shared
  method.
- **Use it to find a parameter's effective name**: the entry whose
  `OriginalName` is yours, then `EffectiveName`. They differ only under a
  remapping tool, such as an MA Parameters rename on an ancestor, and only while
  that tool's components exist. To honor remaps, run before it
  (`.BeforePlugin("nadena.dev.modular-avatar")`).

Whatever name you settle on, use the same string for the asset entry, the
animator parameter, and the menu control, or they silently stop matching.

## Writing the asset yourself

1. **Set `VRCAvatarDescriptor.customExpressions = true`.** If it's `false`,
   VRChat ignores the descriptor's assets.
2. **If `expressionParameters` (or `expressionsMenu`) is `null`, don't start
   empty.** That drops the defaults (`VRCEmote`, `VRCFaceBlendH`,
   `VRCFaceBlendV`) that the default menu and playable layers use. Copy the
   SDK's `DefaultExpressionParameters` (under
   `Packages/com.vrchat.avatars/Samples/AV3 Demo Assets/Expressions Menu/`), or
   create those entries.
3. **Otherwise clone the asset** (`Object.Instantiate`), assign the clone, and
   call `ObjectRegistry.RegisterReplacedObject(original, clone)`. Do it
   unconditionally; don't try to detect an earlier clone.
4. **Build a new `parameters` array that reuses the clone's existing `Parameter`
   objects.** Don't rebuild them field by field
   (`new Parameter { name = p.name, ... }`): SDK 3.10.6 added `bitWidth`,
   `flippedRepresentation`, `useCustomLerpDuration`, and `customLerpDuration`,
   and a hand-written copy silently resets the user's narrowed parameters to 8
   bits. Code from before 3.10.6 still compiles, so nothing warns you.
5. **If an entry with your name exists, reuse it** rather than appending a
   duplicate. If its type differs, report it through `ErrorReport`; don't retype
   it silently.

**Setting the 3.10.6 options on an entry you add** (checked against SDK 3.10.6):

- Setting nothing is safe: a new `Parameter`, or one saved before 3.10.6, is 8
  bits with the type's usual sign (Int unsigned, Float signed) and no custom
  lerp.
- `bitWidth` (a `byte`) applies to Int and Float; Bool is always 1 bit.
  `GetBitWidthByType()` clamps it to 2-8, so `0` means 2 bits, not "default".
- `flippedRepresentation` is *relative to the type*: `true` makes an Int signed
  and a Float unsigned. Read it back with `GetRepresentationByType()`.
- `customLerpDuration` needs `useCustomLerpDuration = true`.
  `GetCustomLerpDuration()` returns `null` otherwise, and clamps to 0-300
  seconds.
- `VRCExpressionParameters.CalcTotalCost()` counts the narrowed width.
- To support older SDKs, wrap this code in `#if` with your own `versionDefines`
  entry
  (`{"name": "com.vrchat.avatars", "expression": "3.10.6", "define": "YOURPLUGIN_VRCSDK_PARAM_OPTIONS"}`).
  NDMF's own define isn't visible in your assembly.

## Alternative: generate MA Parameters

If the plugin already depends on Modular Avatar, or can reasonably require it,
generate an MA Parameters component
(`nadena.dev.modular_avatar.core.ModularAvatarParameters`) on the build copy and
leave the asset to MA. MA then writes the entries, merges and reports
conflicting declarations, and handles renames, including "Auto rename"
(`internalParameter = true`) for a unique name. NDMF's `IParameterProvider`
documentation suggests this route for plugins that need remapping.

```csharp
using nadena.dev.modular_avatar.core;

// One generated object holds everything that must see MA's renames.
var holder = new GameObject("GlowToggle");
holder.transform.SetParent(toggle.transform, false);

var maParams = holder.AddComponent<ModularAvatarParameters>();
maParams.parameters.Add(new ParameterConfig
{
    nameOrPrefix = GlowToggleParameters.NameFor(toggle),  // still deterministic
    syncType = ParameterSyncType.Bool,     // the type; NotSynced means animator-only
    localOnly = false,                     // true = in the asset but not network-synced
    saved = true,
    defaultValue = 0,                      // 1 starts the toggle on; the Menu Item's isDefault doesn't
    hasExplicitDefaultValue = true,
});

// The animator and the menu go on the same holder (or below it), so a rename reaches them too.
var merge = holder.AddComponent<ModularAvatarMergeAnimator>();
merge.animator = generatedFxController;    // uses the same parameter name
holder.AddComponent<ModularAvatarMenuInstaller>(); // binds the item; an unbound Menu Item does nothing
var item = holder.AddComponent<ModularAvatarMenuItem>();
item.PortableControl.Type = PortableControlType.Toggle; // AddComponent default is Button
item.PortableControl.Parameter = GlowToggleParameters.NameFor(toggle);
```

- **It's a hard dependency.** Without MA the parameters never reach the asset.
  If MA is optional, keep the direct-asset path as the fallback. Read
  `modular-avatar-dependency.md` for package setup, the phase to generate in,
  and the fields that code-added components leave uninitialized.
- **Use a generated GameObject.** MA Parameters is
  `[DisallowMultipleComponent]`, and the target object may already have the
  user's own.
- **Renames reach only what MA processes, on that object and below**: Merge
  Animator controllers, Menu Items and Installers, and PhysBone/Contact
  parameters. A layer written straight into the FX controller, a menu you edit
  directly, or a component on the *parent* keeps the original name and silently
  stops matching.
- **The cross-platform rule still applies.** MA appends parameters in hierarchy
  order, so generate them on every platform. Auto rename derives its names from
  the object path (MA 1.12.0+ changelog; MA's docs don't specify it), so a
  hierarchy that differs between platform variants gives different names. Give
  synced parameters an explicit deterministic name instead.
- **Keep your own `IParameterProvider`.** Usage displays query the edit-time
  scene, where the generated component doesn't exist.

**Narrower parameters (MA 1.19.0+).** `ParameterConfig` also carries the SDK
3.10.6 options:

```csharp
new ParameterConfig
{
    nameOrPrefix = OutfitParameters.NameFor(selector),
    syncType = ParameterSyncType.Int,
    bitWidth = 3,                                     // 0 = not set (8 bits)
    representation = ParameterRepresentation.Default, // or Unsigned / Signed
    useCustomLerpDuration = false,                    // with customLerpDuration (seconds)
    defaultValue = 0,
    hasExplicitDefaultValue = true,
};
```

Require `>=1.19.0` in the package's MA dependency, or set these fields behind a
version define. MA writes them only with VRChat SDK 3.10.6+. It clamps the
default into the narrowed range (a 3-bit Int with a default of 20 becomes 7,
checked with MA 1.19.0), which hides the mistake, so compute the width from the
values you assign. Keep your provider's `NumericBitWidth` in step.

## Checking it

- Grep the code that builds the list for `activeBuildTarget`, `UNITY_ANDROID`,
  `UNITY_IOS`, `UNITY_STANDALONE`, `NewGuid`, `GetInstanceID`, and
  `FindObjectsOfType`.
- In an EditMode test (`testing.md`), run the pass on two identical avatars and
  compare the `(name, valueType, networkSynced)` lists index by index, plus
  `GetBitWidthByType()` and `GetRepresentationByType()` on SDK 3.10.6+. This
  catches identity-based names. To also catch identity-based *order*, create the
  second avatar's objects in a different order, then set the same sibling order;
  otherwise instance IDs tend to come out in the same relative order.
- For a real check, build for Windows and Android and diff the two lists the
  same way.
