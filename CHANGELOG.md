# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Register generated textures with `ObjectRegistry`, not just the material
  that carries them (`references/common-patterns.md`). When a material swap
  also replaces textures, registering only the material makes LAC (Avatar
  Compressor) leave the new textures uncompressed, or compress them without
  the user's exclusion and freeze settings. Also covers which source to
  register for baked layers and atlases, and when not to register.
- When `ObjectRegistry.RegisterReplacedObject` throws: registering the same
  new object twice, or passing null (`references/api-reference.md`).

### Changed

- Rewrote `SKILL.md` and all reference files to be shorter and easier to
  navigate, about 40% fewer words in total. `SKILL.md` now opens with a table
  of which reference to load when, version gates are tables, and each fact is
  explained in one place.
- Verified against Modular Avatar 1.20.2. No guidance changed.

### Removed

- Advice on general Unity behavior that isn't specific to NDMF: render queues,
  Material Variants, how `Texture2D.Apply()` and mipmaps work, reading
  non-readable textures, and Unity Test Framework setup. What NDMF itself does
  with generated textures is still covered.

### Fixed

- `.AfterPass(...)` was listed as a normal ordering API. In NDMF 1.15.4 it runs
  your pass *before* the named one, so the skill now says to use
  `.WaitFor(...)`.
- The sample that splits work around Avatar Optimizer didn't guarantee the order
  of its two passes when Avatar Optimizer isn't installed.
- The MA Parameters sample generated a Menu Item that never appeared in the
  menu, because it had no Menu Installer.
- The fallback for `INDMFEditorOnly` before NDMF 1.7.0 used a define that
  exists only inside NDMF's own assemblies. Define your own symbol instead.
- `ProvidedParameter.Signedness` can't be set to `null`; leave it unset.
- A preview filter also loses all its groups when one renderer appears in two
  of them.
- A texture written without `Apply()` in Transforming and read in Optimizing
  goes wrong in Manual Bake, not in Play mode as the skill said: NDMF saves
  generated assets between the two phases in Play mode too.

## [0.3.0] - 2026-12-28

### Added

- Guidance for passes that create textures or read texture pixels
  (`references/common-patterns.md`). Call `Apply()` after writing pixels:
  without it, later plugins that read the texture through the GPU get grey or
  black instead of your pixels, and the saved texture's mipmaps stay
  ungenerated. Making the texture non-readable afterwards is fine. To read a
  texture that isn't readable, copy it through a RenderTexture (example
  included) rather than reimporting it through its `TextureImporter` during
  the build.
- Where to set a generated toggle's starting value: on the MA Parameters
  declaration, not on the Menu Item's `isDefault`, which Modular Avatar
  1.19.5+ ignores for a declared Bool.
- NDMF Preview: don't return an empty `RenderGroup` from `GetTargetGroups`. It
  breaks the preview on NDMF versions before 1.15.4.

### Changed

- Verified against NDMF 1.15.4 and Modular Avatar 1.20.1. The Modular Avatar
  version notes now cover MA Native Facial Tracking, minimum-width Int
  parameters created from Menu Items, and Sync Parameter Sequence, which does
  nothing with VRChat SDK 3.11.0-beta.1 or newer.

## [0.2.0] - 2026-12-10

### Added

- Guidance for plugins that depend on Modular Avatar
  (`references/modular-avatar-dependency.md`): what in Modular Avatar is
  stable to build on, `vpmDependencies` and asmdef setup, generating Modular
  Avatar components from a pass, and prefabs that are part of the plugin.
  Verified against Modular Avatar 1.19.3.
- Platform declarations (`[RunsOnAllPlatforms]`, `[RunsOnPlatforms]`, NDMF
  1.8.0+): a plugin's passes run only for VRChat builds unless the plugin
  declares other platforms.

### Changed

- The MA Parameters example now configures the generated Menu Item through
  the `PortableControl` API instead of the `Control` field that Modular Avatar
  plans to remove in 2.0.

## [0.1.0] - 2026-11-23

Initial release.
