# Common NDMF Plugin Patterns

Contents:

- **Duplicating a shared asset (material, texture, ...)** -- the
  clone-and-replace recipe, plus two silent traps
- **Rewriting animation references to match**
- **Generating or reading textures in a pass** -- `Apply()`, readability,
  registering replacements
- **Settings component design**

## Duplicating a shared asset (material, texture, ...)

1. **Collect** every distinct original from **both** live references (renderer
   materials, etc.) and animation curves.
2. **Clone through one cache** keyed by the original (e.g.
   `Dictionary<Material, Material>`), and change only the clone, never the
   original. Without the shared cache, a renderer and a clip that use the same
   material end up with two different clones.
3. **Register** each clone with
   `ObjectRegistry.RegisterReplacedObject(original, clone)` when you create it,
   and each generated texture it carries too (see "Register replaced textures,
   not just the material").
4. **Replace every reference**, live and animated, with the clone. NDMF then
   saves it automatically; you don't need `AssetSaver.SaveAsset` (see "Saving
   assets" in `api-reference.md`).

### Trap: changing the shader and the render queue

`new Material(original)` copies a render queue override, but **assigning
`clone.shader` resets it**, so a queue the user set is silently lost. Don't save
and restore it through `renderQueue`: that getter returns the *resolved* queue
and can't report "no override", so it pins the old shader's queue onto the new
shader. Read the stored value instead, where `-1` means no override:

```csharp
int queue = new SerializedObject(clone).FindProperty("m_CustomRenderQueue").intValue;
clone.shader = newShader;                       // resets the override
if (queue >= 0) clone.renderQueue = queue;      // restore only a real override
```

(Checked on Unity 2022.3.22f1.) The same applies to any Unity property: before
reading it to restore it later, check that the getter can represent every state
the setter can produce.

### Trap: clones of Material Variants ignore shader changes

If `original.isVariant`, `new Material(original)` is also a variant, and setting
`clone.shader` (or anything else the variant system locks) is **silently
ignored**: no exception, no warning, and the clone keeps the parent's shader.
Break the link first, before reading the queue as above, so that an inherited
queue is included:

```csharp
var clone = new Material(original);
if (clone.parent != null) clone.parent = null; // bakes inherited values and overrides into the clone
// then change the shader, as above
```

Confirm this once in the project's own Unity version; it could change between
versions.

## Rewriting animation references to match

Pair every change to a live reference with `AnimationIndex.RewriteObjectCurves`
(or the float-curve equivalent), using the same cache, so a renderer and a clip
resolve to the *same* clone. Otherwise the avatar reverts to the unconverted
value the first time a toggle, outfit swap, or material swap plays. API:
"Animation-safe editing" in `api-reference.md`.

## Generating or reading textures in a pass

Applies when a pass creates a `Texture2D` (baking a mask, packing channels,
building an atlas) or reads pixels from the avatar's textures. Checked on Unity
2022.3.22f1 (D3D11) with NDMF 1.15.0.

### Call `Apply()` after writing pixels

`SetPixel`, `SetPixels`, `SetPixels32`, `SetPixelData`, and `ReadPixels` write
only the CPU-side copy. Until `Apply()`, the GPU copy keeps its initial
contents: grey with alpha around 0.8 for a default `RGBA32`/`RGB24` texture,
transparent black for half/float formats, garbage with
`TextureCreationFlags.DontInitializePixels`.

Your own pass can look fine, because `GetPixels` reads the CPU copy. What breaks
is anything that reads through the GPU: scene rendering, and later plugins,
which normally `Graphics.Blit` into a RenderTexture because avatar textures
usually have Read/Write off. They bake the stale contents into their own output.

Two things can hide or worsen the bug:

- **NDMF's save checkpoints refresh the GPU copy as a side effect** ("When an
  object becomes persistent" in `api-reference.md`). So a texture made in
  Transforming and read in Optimizing comes out right on upload and in Play
  mode, but wrong in Manual Bake. `AssetSaver.SaveAsset` uploads nothing.
- **Mipmaps.** `new Texture2D(w, h)` has a mip chain, and only
  `Apply(updateMipmaps: true)` (the default) generates it. Without it, or with
  `Apply(false)`, the lower mips stay grey even in the saved asset, and the
  avatar looks wrong from a distance.

`LoadImage` and `EditorUtility.CompressTexture` upload to the GPU themselves,
but still call `Apply()` after writing pixels by hand.

### Making the result non-readable is fine

```csharp
var tex = new Texture2D(width, height, TextureFormat.RGBA32, mipChain: true);
tex.SetPixels32(pixels);
tex.Apply(updateMipmaps: true, makeNoLongerReadable: true);
```

This drops the CPU copy, which would otherwise ship with the asset and cost
memory at runtime. NDMF still saves pixels and mips correctly, and
`EditorUtility.CompressTexture` still works. A later plugin's `GetPixels`
throws, but it has to handle that for imported textures anyway.

### Reading a texture that isn't readable

Read it through the GPU. That also works for generated textures, which have no
importer:

```csharp
// Returns a temporary readable copy; destroy it when you're done.
static Texture2D ReadableCopy(Texture src)
{
    // Match the source's color space, or the values come back gamma-shifted.
    bool linear = !UnityEngine.Experimental.Rendering.GraphicsFormatUtility
        .IsSRGBFormat(src.graphicsFormat);
    var rt = RenderTexture.GetTemporary(src.width, src.height, 0, RenderTextureFormat.ARGB32,
        linear ? RenderTextureReadWrite.Linear : RenderTextureReadWrite.sRGB);
    var prev = RenderTexture.active;
    try
    {
        Graphics.Blit(src, rt);
        RenderTexture.active = rt;
        var copy = new Texture2D(src.width, src.height, TextureFormat.RGBA32, false, linear);
        copy.ReadPixels(new Rect(0, 0, src.width, src.height), 0, 0, false);
        copy.Apply();
        return copy;
    }
    finally
    {
        RenderTexture.active = prev;
        RenderTexture.ReleaseTemporary(rt);
    }
}
```

Don't set `TextureImporter.isReadable` and call `SaveAndReimport()` from a pass.
It rewrites the user's `.meta` file, it's slow, and in a manual bake the
reimport is deferred until after the build ("The whole build is meant to run
inside `AssetDatabase.StartAssetEditing`" in `api-reference.md`).

### Register replaced textures, not just the material

Converting material A to B often replaces textures too: B's `_MainTex` is a
baked, recolored, resized, or re-encoded version of A's. `ObjectRegistry` tracks
each object separately, so register both:

```csharp
// Bake() is your own generation step. Cache per (source, settings), so each
// output is created once and registered once, right where it's created.
Texture2D GetOrBake(Texture2D source)
{
    if (_baked.TryGetValue(source, out var baked)) return baked;
    baked = Bake(source);
    ObjectRegistry.RegisterReplacedObject(source, baked);
    return _baked[source] = baked;
}

var converted = new Material(targetShader);
ObjectRegistry.RegisterReplacedObject(original, converted);
var mainTex = original.GetTexture("_MainTex") as Texture2D;
if (mainTex != null) // the slot may be empty
    converted.SetTexture("_MainTex", GetOrBake(mainTex));
```

This changes the build output, not only error reports. LAC (Avatar Compressor,
`dev.limitex.avatar-compressor`, 0.8.0+) uses the entry to find the source asset
behind a generated texture:

- It skips a texture with no asset path, even through the registry, because
  compression could corrupt data generated from nothing. Your unregistered
  texture ships at the size and format you made it, often uncompressed.
- It looks up the user's per-texture settings (exclusions, frozen size/format)
  by the source asset.

Result for a generated 512px `RGBA32` texture in a new material (LAC's December
2026 source, NDMF 1.15.4):

| Your pass runs in | Build path | Only the material registered | Texture registered too |
|---|---|---|---|
| Transforming | Manual Bake | not compressed | compressed, user's settings applied |
| Transforming | VRChat SDK build, Play mode | compressed, **user's settings ignored** | compressed, user's settings applied |
| Optimizing, before LAC | all | not compressed | compressed, user's settings applied |

The second row differs because the mid-build checkpoint gives the texture a path
of its own, so a missing registration can look fine on upload.
`AssetSaver.SaveAsset` isn't a substitute for the same reason: it gives the
texture a path, not a link to its source.

A pass that creates textures in Optimizing must also run before LAC:
`.BeforePlugin("dev.limitex.avatar-compressor.texture")` (a soft dependency).

Which source to register:

| Case | Register |
|---|---|
| Several inputs, one output (baked layers, an atlas) | The input it mainly stands in for, such as the main texture. For an atlas with no main input, any color input; that input's user settings then apply to the whole atlas |
| One input, several outputs | Each output, with the same source |
| A processed normal map or mask | Its source |
| No source, or non-color data that must stay exact (positions, lookup tables, packed values) | Nothing. Being skipped by optimizers is what you want |
| The new material uses existing texture assets as they are | The material only. Those textures have their own path and settings |

## Settings component design

- Use one `MonoBehaviour : INDMFEditorOnly` per concern, found with
  `avatarRoot.GetComponentsInChildren<YourSettings>(true)`.
- Decide what happens with several instances (a reasonable default: report
  `NonFatal` and use the one closest to the root) and with none (usually: skip
  the pass, don't apply defaults nobody asked for).
- Add `[HelpURL("...")]` pointing at user documentation, and
  `[DisallowMultipleComponent]` if one per GameObject makes sense.
- Destroy every instance on every exit path (SKILL.md Step 3, item 5).
