# Single-Step Build Debugger (NDMF 1.14.1+)

Steps through an avatar build one pass at a time on an isolated clone, to show
*where in the pipeline* output goes wrong: your pass, another plugin's, or an
extension-context transition. If you only need the end state, or the project's
NDMF predates 1.14.1, inspect a normal build instead (the last section of
`testing.md`).

It's an interactive window for a person in the Editor, not something to script
or assert against. There is no official documentation for it, so the reference
is `Packages/nadena.dev.ndmf/Editor/UI/SingleStepBuildWindow.cs`.

## Using it

Open `Tools > NDM Framework > Debug Tools > Single-step build`. "Target avatar"
fills in from the Hierarchy selection.

- **Start debugging** creates a clone named `<original name> (NDMF Single-Step)`
  a couple of meters away. The original is never touched, and the clone is
  excluded from NDMF's live preview. The build becomes a flat list of steps: one
  per pass body, and one per extension-context activation or deactivation.
- **Step Forward** runs one step. Double-clicking a step jumps to just before
  it, in either direction.
- **Step Back is not an undo.** It discards the clone and replays every step on
  a fresh one, up to but not including the target. Side effects outside the
  avatar hierarchy (files written, static state) happen again rather than being
  undone, so be careful with a pass that has any.
- **Stop and Keep Clone** ends the session and leaves the clone in the scene at
  its current step for inspection.
- Closing the window or a domain reload discards the session. The window offers
  **Resume debug session** next time, unless the pass list changed so much that
  the step no longer resolves uniquely.
