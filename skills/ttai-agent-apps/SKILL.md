---
name: ttai-agent-apps
description: >-
  Creates and maintains Agent Desktop apps for Tough Tongue AI voice agents:
  small React packages (a README.md manual, src/App.tsx, and data files) that
  the agent opens and updates beside a live session, such as a board,
  checklist, scorecard, lesson, game, or slide deck. Finds, remixes, creates,
  writes, verifies, and previews apps with ttai:list_resources,
  ttai:remix_filebase, ttai:create_filebase, ttai:write_filebase,
  ttai:get_resource, and ttai:create_token, then attaches one by id to a
  Scenario's agent_desktop tool with ttai:update_scenario. Use when the user
  says "build an app my voice agent can edit", "make a board the agent updates
  during the call", "a deck the agent presents", "make it look like a slide",
  "fix it on mobile", "use the Doodle theme", "attach this app to my
  scenario", or "preview my app". Not for designing the Scenario's
  conversation (ttai-agent) or analyzing sessions (ttai-session-analyst).
when_to_use: >-
  Also when the user asks to change what an existing app shows, how it looks
  on a phone, or how the agent operates it.
---

# Tough Tongue AI Agent Apps

Design → create → write → check → attach. An app is a FileBase of kind `app`:
a React view shown beside a live voice call, laid out like a slide. The agent
reads the app's README, then rewrites small files under `data/` with five
`desktop_*` tools; the app re-renders in place. The app tells the agent what
the learner did with `emit`. Everything refers to an app by its FileBase `id`.

## Contents

- Prerequisites
- Tool map
- Workflow
- Rules
- Checklist
- Key Files

## Prerequisites

- Scope: omit `org_id` for the personal workspace. For an organization, call
  `ttai:get_workspace_info` and pass the chosen `organizations[].id` as
  `org_id`.
- Visibility (org apps, set at create): `org` (default) lets every member list
  and read the app; its creator and editors (role EDIT+) edit it. `private`
  keeps it to its creator. Featured apps are read-only. Explain this when a
  write is refused.
- Share an app by attaching it to a Scenario: whoever can open the Scenario
  runs the app, whatever its visibility.
- Load each tool's input schema before calling; the live `tools/list` wins.
- Read [references/app-structure.md](references/app-structure.md),
  [references/runtime.md](references/runtime.md) and
  [references/layout.md](references/layout.md) before writing any file.

## Tool map

| Intent               | Call                                                                      |
| -------------------- | ------------------------------------------------------------------------- |
| Discover             | `ttai:list_resources(type: filebases, filters: {kind: app}, query?)`      |
| Inspect / read files | `ttai:get_resource(type: filebases, id, paths?: [...])` (≤ 20 files)      |
| Start from a template | `ttai:remix_filebase(id)`: copies a readable app into the workspace      |
| Create               | `ttai:create_filebase(kind: app, title, description?, visibility?)`       |
| Write / delete files | `ttai:write_filebase(id, files? \| edits? \| upload → commit, delete?)`: confirm |
| Check it runs        | `view_url` on the create, write and get results and on list rows          |
| Share a link         | `ttai:create_token(request: {type: filebase_view, filebase_id, valid_for_hours})` |
| Attach               | `ttai:update_scenario` (`tools_config.tools.agent_desktop`)               |

Changing visibility after create, and deleting an app, happen in the web app's
app editor, not over MCP.

## Workflow

### 1. Design

One round of questions; skip what is stated: what the app shows, what the agent
changes mid-call (a slide, a status, a list item), what the learner can do in
it, who keeps time (the voice, or the app: a timer, a paced exercise, media),
and which Scenario uses it. Split before writing:

- **Code**: `src/**`, fixed; the agent never edits it.
- **Data**: small flat JSON or YAML files under `data/` that the agent
  rewrites whole. `src/App.tsx` reads them only through
  `import files from "./desktop-files"`, never as a module import.
- **Learner actions**: the agent sees a click only if the app calls
  `emit` (`import { emit } from "./desktop-events"`). Prefer state the voice
  drives; emit only what the agent must react to.
- **App-paced**: when the app keeps time, it runs the clock or media and emits
  milestones while the agent stays quiet
  ([runtime.md](references/runtime.md#timed-and-media-apps)).

Screen rules ([references/layout.md](references/layout.md)):

- A slide, not a page: one fixed canvas (1120×630 wide, 400×780 tall) scaled
  to fit the pane, centred, never scrolling.
- Keep the host's overlays clear: write notices top-right, and on a phone the
  subtitles and hints just above the call controls. Keep a gap above and below
  the canvas.
- Each screen: kicker, a full-width title, a hairline, then one idea.
- Light and dark follow `prefers-color-scheme`. Text reads at 14 px or more on
  screen.
- The Doodle theme only when the user asks
  ([references/doodle-theme.md](references/doodle-theme.md)). The host Motion
  kit for lessons and games ([references/kit.md](references/kit.md)).

### 2. Create

Start from a template when one fits: `ttai:list_resources(filebases)` rows
with `template: true` are public, read-only apps. `ttai:remix_filebase(id)`
copies one into the workspace with a new `id`; leave `storage` out.

Otherwise `ttai:create_filebase` with `kind: app`, `title`, optional
`description` and `visibility`. Leave `storage` out (private is the default).

- Keep the returned `id`: every later call, the Scenario's `app_ids` and the
  agent's `desktop_*` tools all take it. `title` is a label.
- `title` and the first line of `description` reach the agent's prompt.

### 3. Write files

`ttai:write_filebase` with `id`, and paths relative to the app root
(`README.md`, `src/App.tsx`, `data/board.json`). Pick by what you have:

- Files on disk and a shell: `upload: [paths]` returns a ticket; run its
  `script` from the folder that holds the files, then call again with
  `commit: <upload_id>`. File bytes skip the conversation.
- A small change to an existing file: `edits: [{path, old, new}]`; `old` must
  match exactly once. Never repeat an `edits` call that succeeded.
- No shell: `files: {path: contents}` replaces each file whole.
- `files`, `edits`, `commit` and `delete` combine in one call; a path appears
  once.
- First write: `README.md`, `src/App.tsx`, and the data files. The receipt's
  `missing` must be empty.
- `README.md` is the agent's manual: `# Title`, one line, `## Data`,
  `## Controls`, `## Rules`. The first rule is screen first: a reply that
  changes the view starts with the write, with no words before it. Layout and
  examples: [references/app-structure.md](references/app-structure.md).

### 4. Verify

`ttai:get_resource(type: filebases, id, paths: ["README.md", "src/App.tsx", ...])`
and check:

- `README.md` has all three sections; `## Controls` names the exact `data/`
  file, its fields and allowed values, and each emitted event.
- The tree has every app file `src/App.tsx` imports (`./desktop-files` and
  `./desktop-events` are supplied at run time, never written).
- No `src/` file imports a data file as a module (`from "../data/…"`).
- `package.json`, if present, lists each dependency with an exact version
  (`"yaml": "2.9.1"`, not `"^2.6.0"`), no lockfile, and no `react` (see
  app-structure.md).

### 5. Check it runs

Open the result's `view_url` in a browser, signed in: the app must compile and
render. Add `?debug=1` for the Files and Events log
([references/runtime.md](references/runtime.md)). To share it with someone
signed out, or when a result has no `view_url`: `ttai:create_token` with
`type: "filebase_view"` (`url` opens the app without signing in;
`valid_for_hours` ≤ 24, default 1). Mint a fresh link each time; it carries an
access token, so give it only to the user. To see the agent drive the app, run
a Scenario that attaches it.

Compile after any `src/**` or `package.json` change: open `view_url` with
`?debug=1`, signed in as an editor, and click **Compile**. Viewers then boot in
about 0.2 s instead of 1–4 s. Data and README writes keep the build;
`ttai:get_resource(filebases, id)` shows `build.state`.

### 6. Attach to a Scenario

Fetch the Scenario first. `ttai:update_scenario` merges `tools_config.tools` per
tool, so other tools stay as they are, but it replaces `tool_settings` whole:
copy the existing `agent_desktop.tool_settings` keys into your write, and keep
any ids already in `app_ids`. Send one `scenario` object:

```json
{
  "scenario": {
    "id": "<scenario id>",
    "tools_config": {
      "tools": {
        "agent_desktop": {
          "should_register": true,
          "add_to_system_prompt": true,
          "tool_settings": { "app_ids": ["<filebase id>"] }
        }
      }
    }
  }
}
```

`app_ids` lists the FileBase ids the agent may launch: apps in the Scenario's
own workspace, templates and public apps. The old `apps` name map is refused;
when an older Scenario still carries one, drop it and send `app_ids`.
`add_to_system_prompt: true` adds the desktop workflow, one line per app, and
the `[desktop:<app>]` event note to the prompt. `ai_instructions` then only
needs the when (which phase shows which app), not the how, plus the
screen-first rule once near its top (a new step opens with the write, with no
words before it). The change applies to new sessions. For an app-paced app, set
`strategy.silence` with `silence_threshold` longer than the longest run and
`force_agent_to_speak: false`, so the agent is not nudged to talk over it.

### 7. Iterate

Data or README change → `ttai:write_filebase` on that file only, with `edits`
for a small change. Code change → write the changed `src/` files, then check it
runs at every pane size ([references/layout.md](references/layout.md)) and
compile again. Open sessions keep the files they loaded: relaunch the app or
reload the page.

## Rules

- Confirm before `ttai:write_filebase` on an app a Scenario already uses: every
  session that launches it after the write gets the new files. Confirm before
  `ttai:update_scenario`.
- No secrets, tokens, or personal data in app files.
- The agent's edits during a session stay in that session. Every new session
  starts from the stored files.
- Agent guidance lives in `README.md` only.

## Checklist

- [ ] `README.md` has `## Data`, `## Controls`, `## Rules`; `missing` empty;
      tree has every file `src/App.tsx` imports
- [ ] Data read via `import files from "./desktop-files"` inside the
      component; no `../data/` import
- [ ] Data files live under `data/`; `package.json` deps exact, no lockfile
- [ ] `## Controls` name the exact file, its fields, allowed values, and each
      `emit`ted event; `## Rules` opens with screen first
- [ ] One scaled canvas, no scrolling; the top-right corner and the phone's
      bottom gap hold nothing the learner must read; text 14 px or more on
      screen at laptop, large and phone sizes
- [ ] `view_url` opened (or a `create_token` link given); the app renders
- [ ] Compiled after the last `src/**` or `package.json` write (`build.state`)
- [ ] `agent_desktop.tool_settings.app_ids` holds the FileBase id, other keys
      kept; `add_to_system_prompt: true`
- [ ] App-paced: start flag, resumable clock, each milestone emitted once, no
      sound before a tap

## Key Files

- [references/app-structure.md](references/app-structure.md): package layout,
  required files, the README manual, worked example
- [references/runtime.md](references/runtime.md): reading data, how updates
  reach the screen, app events, render surface, timing with the voice, input,
  timed and media apps, debugging
- [references/layout.md](references/layout.md): the slide canvas, the host's
  overlays and safe gaps, slide grammar, theme and type, pane-size checks
- [references/doodle-theme.md](references/doodle-theme.md): the opt-in Doodle
  look: six moves, scene pairs, tokens, recipes
- [references/kit.md](references/kit.md): the optional host Motion kit:
  declaring, configuring and using it
