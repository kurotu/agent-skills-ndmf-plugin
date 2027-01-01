# Common NDMF Plugin Patterns

Contents:

- **Duplicating a shared asset (material, texture, ...)** -- the
  clone-and-replace recipe
- **Rewriting animation references to match**
- **Generating or reading textures in a pass** -- what NDMF's saving hides,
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

## Rewriting animation references to match

Pair every change to a live reference with `AnimationIndex.RewriteObjectCurves`
(or the float-curve equivalent), using the same cache, so a renderer and a clip
resolve to the *same* clone. Otherwise the avatar reverts to the unconverted
value the first time a toggle, outfit swap, or material swap plays. API:
"Animation-safe editing" in `api-reference.md`.

## Generating or reading textures in a pass

Applies when a pass creates a `Texture2D` (baking a mask, packing channels,
building an atlas) or reads pixels from the avatar's textures.

- **Call `Texture2D.Apply()` after writing pixels, even if the result looks fine
  without it.** NDMF's save checkpoints refresh the GPU copy as a side effect
  ("When an object becomes persistent" in `api-reference.md`). So a texture
  written in Transforming and read through the GPU in Optimizing comes out right
  on upload and in Play mode, but wrong in Manual Bake. The checkpoints don't
  generate mipmaps, and `AssetSaver.SaveAsset` uploads nothing.
- **`makeNoLongerReadable: true` is safe.** NDMF still saves the pixels and mips
  correctly.
- **Don't reimport a texture to make it readable.** Setting
  `TextureImporter.isReadable` and calling `SaveAndReimport()` changes the
  user's asset, and in a manual bake the reimport is deferred until after the
  build ("The whole build is meant to run inside
  `AssetDatabase.StartAssetEditing`" in `api-reference.md`). Read it through the
  GPU instead.

(Checked on NDMF 1.15.0.)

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
- Destroy every instance on every exit path (SKILL.md Step 3, item 5).
