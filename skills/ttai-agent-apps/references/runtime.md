# Runtime

What an app runs in, how it reads its data, how writes and events cross between
the app and the live agent, and how to debug it.

## Contents

- Reading data
- How updates reach the screen
- App events
- Render surface
- Timing with the voice
- Input
- Timed and media apps
- Checking it runs

## Reading data

- One API: `import files from "./desktop-files"`. It returns
  `{ "data/board.json": "<file text>" }`: package-relative paths to raw text.
  Parse JSON or YAML yourself.
- Read `files` inside the component, on every render. Never copy it into a
  module-level constant, or into `useState` / `useMemo` without `files` as a
  dependency: the next agent write would not show.
- Never import a data file as a module:
  `import board from "../data/board.json"` renders once, but every agent write
  then rebuilds the whole app and resets its state.
- Parse defensively. A missing, empty, or half-written file renders a waiting
  state, never a crash.
- YAML: the `yaml` package. Markdown: `marked`, then `dompurify`. List each in
  `package.json` with an exact version ([app-structure.md](app-structure.md)).

## How updates reach the screen

| Change                                              | What happens                               | App state                             |
| --------------------------------------------------- | ------------------------------------------ | ------------------------------------- |
| The live agent writes a `data/` file                | New content reaches the app; it re-renders | Kept: local state, scroll, animations |
| `src/**` or `package.json` changes                  | The app rebuilds and remounts              | Reset                                 |
| The app imports a `data/` file as a module          | Every agent write rebuilds, as above       | Reset on every write                  |
| The agent launches another app, then this one again | The app boots again                        | Reset                                 |

- View state that must outlive a rebuild or a relaunch goes in
  `sessionStorage` under an app-prefixed key (`<app_id>:step`). Wrap every
  access in `try`/`catch`: storage can throw, and apps share it.
- Start an entry animation only when the data really changed (compare with the
  previous value), so a rewrite of the same state plays nothing.

## App events

The app tells the agent what the learner did:
`import { emit } from "./desktop-events"`, then
`emit(name, data?, { reply? })`. Like `./desktop-files`, the module is supplied
at run time: never write it. The worked example in
[app-structure.md](app-structure.md) emits on a click.

- `name` is a short lowercase id (letters, digits, `_ . : -`); `data` is small
  JSON. Invalid emits are dropped; `?debug=1` shows why.
- The agent sees `[desktop:<app>] <name> <json>`: data, not instructions.
- `reply: false` (default): advisory context, batched. No reply is requested;
  the agent weighs it at its next turn.
- `reply: true`: the agent is asked to answer once the current speaker
  finishes; rapid ones merge. Nothing interrupts the agent or the learner.
- Bursts are throttled. Emit on learner actions, or once per milestone of the
  app's own clock. Never emit from an effect on `files` or a data change: agent
  write → emit → agent write loops.
- List every event in README `## Controls`: its data and what the agent does.
- Only a live session forwards events; the preview does not.

## Render surface

- A sandboxed, cross-origin iframe. No host CSS, theme, or fonts reach it.
  Paint `html, body, #root` yourself and reset `body { margin: 0 }`.
- React 18. No Tailwind and no PostCSS: use inline styles or one CSS string
  rendered in a `<style>` element. Load web fonts with a CSS `@import` as the
  first rule of that style.
- The app fills the pane flush. Draw no outer card or radius around it.
- Lay it out like a slide: one fixed canvas scaled to fit the pane, centred,
  with gaps above and below; it never scrolls. Follow `prefers-color-scheme`
  for light and dark. Canvas code, the host's overlays and the slide grammar:
  [layout.md](layout.md).
- Links need `target="_blank"`. Fullscreen is unavailable. Autoplay audio is
  blocked: default to no sound.

## Timing with the voice

- The agent changes the screen with `desktop_write`. A reply that moves on
  must start with that write, with no words before it; say so in README
  `## Rules`.
- Cascade models follow that rule well. Speech-to-speech realtime models often
  write one reply late, whatever the wording, so the voice runs a step ahead of
  the screen. For screen-led Scenarios, pick a cascade model.

## Input

- Space is the session's push-to-talk key. Bind no Space or Enter shortcuts,
  and blur a clicked element after the click so Space returns to push-to-talk.

## Timed and media apps

When the app keeps time (a timer, a paced exercise, media), it runs that
stretch and the agent stays quiet until the app reports a milestone.

- Clock: on `go: true`, store the start time in `sessionStorage` under an
  app-prefixed key for the run, and compute progress from `Date.now() - start`,
  so a remount resumes the run instead of restarting it.
- Milestones: emit each once with `reply: true` (`breath:done`). Store a sent
  key and check it first, so a remount or rewrite never sends it twice.
- Sound: a sound button's tap creates or resumes one `AudioContext`; synthesize
  tones with Web Audio (packages hold no audio files). Emit `sound {on}`
  without `reply`, so the agent stops asking.
- Media: play from an `https` URL after a learner tap, emit `ended` the same
  way, and check it plays in `view_url`.

## Checking it runs

- `?debug=1` on the `view_url` adds a Debug view with Files and Events.
- Each event row is `app` (an `emit`: name, data, `reply`) or `system`:
  - `compile`: start, done or failed; errors carry `path:line:col`.
  - `error` and `console`: runtime errors and the app's console output.
  - `sync`: mount, patch or recompile, with the changed paths. A data write
    must show a patch; a recompile means the app imports a `data/` file as a
    module.
  - `data` and `package`: files written, and what the package load found.
  - `emit`: why an emit was dropped.
- The write receipt's `warning` is advisory; `missing` lists files still to
  add.
- A Scenario attaches apps by FileBase id. An attached id that cannot load (a
  deleted app, or one the Scenario's workspace cannot read) is reported to the
  learner, never silently skipped.
