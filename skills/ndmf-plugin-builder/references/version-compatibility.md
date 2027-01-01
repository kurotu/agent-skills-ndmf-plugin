# NDMF API Version Compatibility (1.3.0 -> 1.15.4)

Use this when the project's NDMF may be older or newer than what the other files
assume.

**Last verified: 1.15.4 (2026-12-27).**

Version numbers come from reading NDMF's changelog
(`Packages/nadena.dev.ndmf/CHANGELOG.md`, or
`https://github.com/bdunderscore/ndmf/blob/main/CHANGELOG.md`) up to that
release, not from testing each API on each version. Treat them as strong leads;
the installed source wins. If the installed NDMF is newer, skim the changelog
entries in between. If it's within a patch release or two of a version named
here, check the source directly, because new APIs have been changed or pulled
that quickly.

Contents:

- **Checking the installed version**
- **Feature availability** -- minimum version and fallback for each API
- **Breaking and behavior changes** -- by version

## Checking the installed version

Read `version` in `Packages/nadena.dev.ndmf/package.json`, or find "NDM
Framework" in Unity's Package Manager. Do this especially when a build error
looks like a missing type or member.

## Feature availability

This skill assumes 1.3.0 or later throughout.

| API | Since | On an older project |
|---|---|---|
| `ErrorReport`, `ObjectRegistry.RegisterReplacedObject` | 1.3.0 | No equivalent. A pass can only log to the Console or throw |
| `IParameterProvider`, `[ParameterProviderFor]` (including matching through base classes and interfaces), `ProvidedParameter`, `ParameterInfo` | 1.4.0 (#184, #198) | Skip the provider; the pass still writes the asset itself |
| `ProvidedParameter.DefaultValue` | 1.5.0 (#312) | Leave it out |
| `ParameterInfo.ForPreview(ComputeContext)` | 1.5.0, presumably (#312 added `ComputeContext` support) | -- |
| NDMF Preview: `IRenderFilter`, `IRenderFilterNode`, `RenderGroup`, `ComputeContext`, `.PreviewingWith(...)` | 1.5.0 | No preview mechanism; build-time path only |
| `IAssetSaver`/`AssetSaver.SaveAsset`, `SerializationScope`/`OpenSerializationScope()` | 1.6.0 (#479) | Direct `AssetContainer` access; check the installed source for what that version has |
| `[DependsOnContext]` | 1.6.0 | -- |
| `AnimatorServicesContext` and its layer (`AnimationIndex`, `VirtualClip`, `ObjectPathRemapper`) | 1.7.0 (#467) | See "Animation layer" below |
| `INDMFEditorOnly` | 1.7.0 (#541) | See "`INDMFEditorOnly`" below |
| `[RunsOnPlatforms]`, `[RunsOnAllPlatforms]`, `Sequence.OnPlatforms`, `WellKnownPlatforms`, `BuildContext.PlatformProvider` | 1.8.0 (#572) | Nothing to declare |
| `AvatarProcessor.ManualProcessAvatar()` | 1.10.0 (#719) | There may be an older manual-bake path without the build-wide `StartAssetEditing` scope; check the source and menu items |
| Public `PropCache` | 1.10.0 (#734) | -- |
| `PropCacheDebug.InvalidateAllCaches()` | Unverified, possibly 1.10.0 with `PropCache`; the changelog doesn't name it | Check the installed `Editor/PreviewSystem` |
| `ObjectPathRemapper.GetAllPathsForObject` | 1.11.0 (#757) | -- |
| Single-step build debugger | 1.14.1 | Verify by hand (`testing.md`) |
| Shadow bones: `PreviewContext`, `IShadowBoneManagerHandle`, `ShadowBoneTestFixture` | 1.15.0 (#839) | No way to preview a bone change; the earlier class was internal |
| `IParameterProvider.ObserveDependencies(ComputeContext)` | 1.15.0 | A no-op default member: declaring it compiles down to 1.5.0 and is never called |
| `ProvidedParameter.NumericBitWidth`/`Signedness`/`LerpDuration`, `ParameterSignedness`, and matching `ParameterInfo.ConflictType` values | 1.15.0 (#861) | Leave them out |

**Animation layer.** Before 1.7.0 there is no clean equivalent: a pass has to
walk and rewrite `AnimatorController`/`AnimationClip` data with plain Unity
APIs, which is more error-prone and not covered here. Confirm the version before
promising this approach. Members were also added after 1.7.0, so between 1.7.0
and the current release, check the installed member list.
`ActivateExtensionContextRecursive<T>()` isn't in the changelog: it's confirmed
in 1.14.0's source, and 1.7.0 is a floor, not an exact version.

**`INDMFEditorOnly`.** The changelog calls it `INDMFEditorOnlyComponent`; the
shipped name is `INDMFEditorOnly`. Before 1.7.0, implement VRChat's
`IEditorOnly` behind an `#if`. Use a symbol from your own asmdef's
`versionDefines` (resource `com.vrchat.avatars`): `NDMF_VRCSDK3_AVATARS` is
defined only inside NDMF's asmdefs.

**Parameter width options and the VRChat SDK.** NDMF's built-in
avatar-descriptor provider fills `NumericBitWidth` and the rest from the user's
asset only with `com.vrchat.avatars` 3.10.6+ (NDMF's internal define
`NDMF_VRCSDK3_AVATARS_PARAMETER_ADVANCED_FEATURES`). That SDK release also makes
field-by-field copies of a `Parameter` lossy; see "Writing the asset yourself"
in `expression-parameters.md`.

## Breaking and behavior changes

| Version | Change | What to do |
|---|---|---|
| 1.6.1 | `IExtensionContext.Owner`, added in 1.6.0, removed "due to compatibility issues" | Don't use it |
| 1.7.2 | `IVirtualizedMotion` moved to `nadena.dev.ndmf.animator` | Update the `using` |
| 1.14.2 | Preview's per-frame proxy reset copies the whole serialized renderer, not a fixed field list. A property set only in `Instantiate`/`Refresh` is now reverted | Reapply it in `OnFrame` (`preview-api.md`) |
| 1.14.7 | `ChangeNotifier.NotifyObjectUpdate(int)` became `NotifyObjectUpdate(EntityId)` (not in the changelog). Before Unity 6000.2, `EntityId` is NDMF's own struct, with an implicit conversion *to* `int` but not *from* it, so passing an `int` stops compiling | Use `NotifyObjectUpdate(Object)`, which exists on both sides |
| 1.15.0 | `ComputeContext.GetComponent*`/`GetComponentsInChildren` invalidate only when the query's own result changes (#847), so filters that updated by accident go stale | Query every dependency through `context` (`preview-api.md`) |
| 1.15.0 | Exceptions from `GetTargetGroups`, `Instantiate`, or `Refresh` are caught and logged as `Preview filter <type> failed in ...` (#849). Before, the pipeline rebuilt continuously, repeating the error | See the checklist in `preview-api.md` |
| 1.15.0 | `VirtualClip.SetFloatCurve`/`SetObjectCurve` throw `ArgumentException` when `binding.type` is `null` or not a `UnityEngine.Object` type (not in the changelog) | Always set `type`, e.g. `EditorCurveBinding.FloatCurve(path, typeof(SkinnedMeshRenderer), "blendShape.X")` |
| 1.15.4 | An empty `RenderGroup` next to other groups no longer makes preview throw (#888) | Don't return empty groups; users may have an older NDMF |
