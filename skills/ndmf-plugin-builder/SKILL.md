---
name: ndmf-plugin-builder
description: "Use this skill when the user is writing, fixing, or configuring code for an NDMF plugin (nadena.dev.ndmf) -- a Unity Editor pass that modifies a VRChat avatar only in the build-time copy, never the source scene, prefabs, or assets. Covers Plugin<T>/Pass<T>/BuildContext, build phases (Resolving, Generating, Transforming, Optimizing), and ordering a plugin with BeforePlugin/AfterPlugin relative to Modular Avatar, VRCFury, or Avatar Optimizer (AAO). Also covers making a custom component AAO-friendly (no 'unknown component' warnings), rewriting animator and animation-clip references, NDMF Preview (IRenderFilter, ComputeContext) for live Scene-view results, ErrorReport, and tests. Also use it to turn a destructive avatar editor tool into one that applies at build time, even if the user never says 'NDMF'. Don't use it for end-user troubleshooting that needs no code (package version errors, how to set up Modular Avatar components) or for generic Unity editor tools."
---

# NDMF Plugin Builder

An NDMF pass runs on a build-time copy of the avatar; the source scene, prefabs,
and assets stay untouched. One consequence shapes almost every pass: **a value
you change usually has an animated counterpart you must change too** (a
renderer's material *and* the clips that swap it; a component field *and* the
curves that drive it). If you skip the animated side, the avatar looks right
until the first animation plays, then reverts.

If the installed source under `Packages/nadena.dev.ndmf` disagrees with this
skill, trust the source.

| Load | When |
|---|---|
| `references/api-reference.md` | Always, before writing code |
| `references/common-patterns.md` | Always: cloning assets, matching animation, textures, settings components |
| `references/version-compatibility.md` | The installed NDMF might be older than 1.15.x, or is newer than that file's marker |
| `references/expression-parameters.md` | The pass touches Expression Parameters in any way (Step 3) |
| `references/modular-avatar-dependency.md` | The pass generates MA components, the package ships prefabs with them, or it depends on MA |
| `references/aao-compatibility.md` | The transform must run *after* AAO, or a component must still exist when AAO runs |
| `references/preview-api.md` | The user wants to see the effect without building (Step 4) |
| `references/shadow-bones.md` | The preview moves, scales, rotates, or swaps a bone |
| `references/testing.md` | Writing tests, and the final check (Steps 5 and 6) |
| `references/debugging.md` | It's unclear which pass in the pipeline breaks the output |

## Step 1 -- Read the official best practices

Fetch `https://ndmf.nadena.dev/best-practices.html` with WebFetch before
designing. It's short, authoritative, and changes independently of this skill.

## Step 2 -- Settle the design

- **Trigger**: a settings `MonoBehaviour` the user adds, or an unconditional
  pass on every avatar? Most non-trivial plugins want the component, so users
  can opt in and configure per avatar.
- **Phase and ordering**: Resolving, Generating, Transforming, or Optimizing
  (semantics are on the best-practices page), and before or after which plugins,
  most often Modular Avatar (`"nadena.dev.modular-avatar"`). Choose the phase by
  those semantics, not by its name. Don't leave an ordering need implicit: the
  bug only surfaces when the other plugin is installed.
- **VRCFury**: on VRChat avatars it runs *between* Transforming and Optimizing,
  in Play mode too. Read "VRChat build pipeline & VRCFury ordering" in
  `api-reference.md` before debugging a pass that behaves differently between
  build paths.
- **What gets duplicated or rewritten**, and whether a clip could reference it.
  If in doubt, assume yes.
- **Installed NDMF version**: the `version` field of
  `Packages/nadena.dev.ndmf/package.json`. The APIs here arrived between 1.3.0
  and 1.15.0.

## Step 3 -- Implement

Take exact method names from `api-reference.md`, not memory: some near-identical
methods compile and then misbehave.

1. **Plugin, pass, and packages**: see "Plugin & Pass registration" and "Package
   & component conventions" in `api-reference.md`.
2. **The transform**: follow `common-patterns.md`. Two traps there give wrong
   output with no error: changing a clone's shader drops its render queue
   override, and is ignored entirely on a Material Variant.
3. **Textures**, if the pass creates or reads any: call `Apply()` after writing
   pixels, or later plugins read grey or black. If generated textures replace
   the avatar's own, even indirectly through a new material, call
   `ObjectRegistry.RegisterReplacedObject` for each texture as well as the
   material, or texture optimizers such as LAC (Avatar Compressor) leave them
   uncompressed or ignore the user's settings. See "Generating or reading
   textures in a pass" in `common-patterns.md`.
4. **Problems go through `ErrorReport`, not exceptions.** A thrown exception
   cuts the pass off halfway, shows a raw stack trace, and blocks the upload.
   `NonFatal` warns and lets the upload proceed; `Error` blocks it with a
   readable message. It needs a `Localizer`; see "ErrorReport" in
   `api-reference.md`.
5. **Leave no component of yours for Avatar Optimizer (AAO) to find**, whether
   or not the user mentions AAO. It's installed alongside many NDMF tools, and
   its Optimizing-phase pass keeps any component type it doesn't know, keeps
   everything that component references, and warns on every build. Users read
   that as "this tool is incompatible with AAO". For a build-time settings
   component:
   - Destroy it (`Object.DestroyImmediate`) on **every** exit path, including
     the "disabled / nothing to do" early return, which is the usual leak.
     `try`/`finally` makes it unconditional.
   - Find it with `GetComponentsInChildren<T>(true)` and destroy *every*
     instance, including inactive and duplicate ones.
   - If the pass runs in **Optimizing**, declare
     `.BeforePlugin("com.anatawa12.avatar-optimizer")` (a soft dependency, safe
     without AAO). If AAO runs first, it has already flagged the component and
     kept what it references. Declare it even if your pass happens to run first
     today: without a constraint the order is an NDMF implementation detail.
     Earlier phases always run before AAO.
   - `INDMFEditorOnly` does **not** hide the component. VRCSDK strips
     `IEditorOnly` components only after the Optimizing phase.

   Needing to run after AAO doesn't mean the component must survive it:
   `aao-compatibility.md` shows how to split the pass, and how to register a
   component that really has to stay.
6. **Expression Parameters**: if the pass adds, removes, renames, reorders, or
   retypes them, load `expression-parameters.md` first. VRChat matches synced
   parameters between an avatar's PC, Android, and iOS builds by name (uploads
   from VRChat SDK 3.11.0+) or by list position and type (older uploads), and
   the pass can't know which. So emit an identical list with deterministic names
   on every build target. A mismatch passes every build and upload, and only
   breaks sync between viewers on different platforms. Also declare the
   parameters with `IParameterProvider` (1.4.0+) by default, so usage tools
   count them before the build.
7. **Modular Avatar**: ordering against its name string needs no extra reading.
   Anything more does (`modular-avatar-dependency.md`), because generated MA
   components fail silently: fields don't get the Inspector's defaults (a Menu
   Item with only a parameter name becomes a Button, not a toggle), and some,
   such as MA Platform Filter, are ignored when generated in Generating.

## Step 4 -- Add NDMF Preview (only if asked)

Skip this unless the user wants to *see* the effect without building ("preview",
"live", `IRenderFilter`, `ComputeContext`). Preview is a separate API on top of
the pass. Read all of `preview-api.md` before writing the filter. Its main
failures look identical, a preview that silently does nothing or goes stale:

- Materials must be reapplied every frame in `IRenderFilterNode.OnFrame`.
- One unsupported renderer type (e.g. `ParticleSystemRenderer`) returned from
  `GetTargetGroups` blanks the whole filter, for every avatar in the scene.
- Anything `GetTargetGroups` reads without going through `context.*`, including
  your own settings component, never triggers a recompute. The preview goes
  stale, or never appears if the component was added later.

## Step 5 -- Test

Write EditMode tests as `testing.md` describes; NDMF ships no test helpers.
Activate extension contexts with `ActivateExtensionContextRecursive<T>`, not
`ActivateExtensionContext<T>`. Preview filters need the extra setup in
`preview-api.md`'s testing section.

Compile and run tests through this project's own Unity tooling: check its skills
and CLAUDE.md first. `dotnet test` doesn't work for a Unity package.

## Step 6 -- Verify for real, then review

Passing tests don't settle it: Unity API mistakes here tend to compile and pass.
Before calling the plugin done, do both checks in the last section of
`testing.md`: a real build in the Editor, and a code review of the diff.

If AAO is installed, run that build with `AAO Trace And Optimize` on the avatar,
once with your feature enabled and once disabled, and confirm no warning names
your component types. If it isn't, say the AAO check wasn't run; don't claim
compatibility.

If the output is wrong and you can't tell which pass is at fault, use the
single-step build debugger (NDMF 1.14.1+, `debugging.md`).
