# MCP tools

The `ttai` MCP server (`https://api.toughtongueai.com/api/public/mcp`) is the
action surface; its tools are named `verb_resource`. They appear as
`ttai:<name>` (some clients show `mcp__ttai__<name>`). The connected
`tools/list` and each tool's input schema are authoritative; this file is the
map.

## Contents

- Tools
- Reading: workspace
- Reading: resource types
- Read recipes
- Confirm before acting
- Updating a Scenario
- FileBases
- Notebooks
- Phone numbers
- Tool notes
- Errors
- Directory endpoint

## Tools

The workspace is read through one tool, records through two; each write family
keeps its own tools because risk hints are per tool.

| Do               | Tools                                                    |
| ---------------- | -------------------------------------------------------- |
| Guide            | `ttai:read_guide`                                        |
| Read workspace   | `ttai:get_workspace_info` (`sections`)                   |
| Read records     | `ttai:list_resources`, `ttai:get_resource`               |
| Read a schema    | `ttai:get_schema` (`"scenario"`)                         |
| Scenarios        | `ttai:create_scenario`, `ttai:update_scenario`, `ttai:delete_scenario_version` |
| Sessions         | `ttai:analyze_session`, `ttai:set_user_metadata`         |
| FileBases        | `ttai:create_filebase`, `ttai:remix_filebase`, `ttai:write_filebase` |
| Notebooks        | `ttai:write_notebook`                                    |
| Bots             | `ttai:schedule_bot`, `ttai:cancel_bot` (meeting and phone) |
| Phone numbers    | `ttai:buy_phone_number`, `ttai:assign_phone_number`, `ttai:release_phone_number` |
| Access           | `ttai:create_token`, `ttai:authenticate_browser`         |
| Media            | `ttai:transcribe_media`                                  |
| Org branding     | `ttai:update_org` (description, logo, cover image)       |

Skip any tool prefixed `int_` or titled "Internal…": it is not part of the
public API. Every tool except `ttai:read_guide` accepts an optional `org_id`; omit it for the personal
workspace. First calls: `ttai:read_guide`, then `ttai:get_workspace_info`.

## Reading: workspace

`ttai:get_workspace_info(org_id?, sections?, query?, start_date?, end_date?)`
answers who you are and where you work. It returns `scope` (personal |
organization), `org_id`, your `role`, and the sections you ask for (others
`null`):

| Section         | Holds                                                         | Default |
| --------------- | ------------------------------------------------------------- | ------- |
| `me`            | your id, name, email, preferences                             | yes     |
| `organizations` | every membership: `id` (your `org_id`), name, slug, role, `quota_enabled` | yes |
| `plan`          | effective entitlements for the scope (SIP, models, limits)    | yes     |
| `balance`       | personal or org wallet; your quota when quotas are on         | yes     |
| `members`       | org only: id, email, name, role, `quota_available`; `query` filters name/email (max 100, `total`) | no |
| `usage`         | by Scenario; org editors add a daily series + `member_usage`; `start_date` / `end_date` | no |

Roles: `view` < `edit` (Admin in the app) < `owner`; `no_access` = end users. Rate limit: 30 calls per minute per token; respect a live
rate-limit response.

## Reading: resource types

`ttai:list_resources(type, query?, filters?, include_fields?, cursor?, limit?,
include_total?)` lists; `ttai:get_resource(type, id, filters?, include_fields?,
paths?, download?)` reads one record (`id` is required for every type except
`phone-numbers`). The argument is `type`, never `resource_type`. The server's
MCP instructions name every type, and `ttai:read_guide` lists each type's filter
names — read it when unsure. These skills write `ttai:list_resources(sessions)`
as shorthand for `ttai:list_resources` with `type: "sessions"`; extra words in
the parentheses name the argument to set.

| Type                                   | Holds                                                    |
| -------------------------------------- | -------------------------------------------------------- |
| `scenarios` · `scenario-versions`      | agent definitions and their history                      |
| `sessions`                             | runs and results; `include_fields: [transcript]` for text |
| `bots`                                 | meeting bots and phone calls (`kinds`: meeting, phone)   |
| `filebases`                            | app and knowledge FileBases (filter `kind`); `paths` returns file text |
| `notebooks`                            | markdown pages kept with revisions; `paths` returns page text |
| `sip-trunks` · `collections`           | phone trunks, courses                                    |
| `phone-numbers` · `available-numbers`  | numbers bought from Tough Tongue AI, and stock to buy    |
| `knowledge-bases` · `custom-functions` | legacy RAG bases, HTTP tools                             |
| `mcp-servers`                          | remote MCP servers a Scenario's agent can call           |
| `avatar`                               | system faces                                             |

- `filters` is a map of the type's own filter names, e.g.
  `{"scenario_ids": ["…"], "statuses": ["completed"]}`. One value where a list
  is expected is accepted; a list holds at most 50 values.
- `include_fields` works only on types whose guide row names values (`sessions`,
  `bots`, `mcp-servers` get, and the directory types below). Every other read
  returns the whole record and refuses the argument.
- `query` is free text where the type supports it; on `scenarios` it is the
  title search.
- Typed lists return `{items, next_cursor, total?}`; default `limit` 25, max
  100. Pass `next_cursor` back as `cursor`.
- Directory types (`sip-trunks`, `knowledge-bases`, `custom-functions`,
  `avatar`) return common metadata; `data` is empty until you request that
  type's `include_fields`. Secret values come back masked.
- Date filters accept ISO 8601 dates or timestamps; a date-only lower bound
  means 00:00 UTC, an upper bound 23:59:59 UTC. No timezone means UTC.

## Read recipes

- **Exact count** → `list_resources` with `limit: 1, include_total: true`. Never
  page through results to count. For an org-wide Session count pass `org_id`;
  do not list every Scenario and echo its IDs. `bots` has no `include_total`:
  page with `cursor` to count.
- **Scenario by title** → `list_resources(scenarios, query: "…")`, then
  `get_resource(scenarios, id)`.
- **Scenario history** (needs edit access) →
  `list_resources(scenario-versions, filters: {scenario_id})`, then
  `get_resource(scenarios, id, filters: {version_id})` or `{version_name}`.
  Omit the filter for current.
- **Sessions by person, date, or learning result** → `list_resources(sessions,
  filters: {user_email | from_date | to_date | hasLearning | is_org})` — these
  switch to the enriched legacy list (`is_org: true` for the org-wide admin
  view). It takes at most one `scenario_ids` value, no `query` or
  `include_fields`, and `limit` up to 500.
- **Transcript** → `get_resource(sessions, id, include_fields: [transcript])`.
  Several known IDs → `list_resources(sessions, filters: {ids: […]},
  include_fields: [...])`, at most 50 IDs a call.
- **Recording URL** → `get_resource(sessions, id, include_fields:
  [recording_url])`; a list refuses it.
- **Calls and bots** → `list_resources(bots, filters: {kinds: [phone]})`
  (`include_fields: [failure]` for why a call failed).
- **Usage, durations, top Scenarios, member activity** →
  `get_workspace_info(sections: [usage], start_date, end_date)`.
- **Balance and plan limits** → `get_workspace_info(sections: [plan, balance])`.
- **Org members and quotas** → `get_workspace_info(org_id, sections: [members])`.

## Confirm before acting

State the exact target (phone number, meeting URL, Scenario ID, audience,
timing) and get the user's go-ahead before any of these. Never dial or dispatch
a bot from inferred data. The server's tool annotations flag the same risks
as destructive or open world; confirm even when a client hides them. Reads and
`ttai:transcribe_media` (it only reads a public link) need no confirmation.

- `ttai:schedule_bot` — `kind: "phone"` dials real phones (one unscheduled
  entry rings immediately); `kind: "meeting"` sends a visible bot into a real
  meeting.
- `ttai:cancel_bot` — destructive; cancels a call or meeting bot only before it
  starts.
- `ttai:update_scenario` — overwrites the fields you send; changes the live
  agent.
- `ttai:delete_scenario_version` — removes an archived version for good.
- `ttai:write_filebase` — replaces or deletes files in a FileBase.
- `ttai:write_notebook` — changes or trashes notebook pages (revisions are
  kept).
- `ttai:buy_phone_number` — spends wallet minutes now and on every renewal.
  Show the exact number and its rent, and get an explicit yes for each
  purchase; an earlier yes never covers another number.
- `ttai:assign_phone_number` — replaces who answers the number; `null` stops it
  answering.
- `ttai:release_phone_number` — gives the number up for good, with no refund.
- `ttai:analyze_session` — fills only missing results (never re-scores); may
  fire the Scenario's post-session hooks.
- `ttai:authenticate_browser` — opens a live browser on the Scenario's browser
  profile.
- `ttai:create_token` — grants access by link; a `scenario_access` email can
  create or reuse a user record.

## Updating a Scenario

- Fetch the field schema once: `ttai:get_schema("scenario")`. Both
  write tools take one `scenario` object with those fields.
- `ttai:create_scenario` rejects `id`; requires `name` and `ai_instructions`.
  Omitting `tools_config` installs a broad default tool set — send it
  explicitly.
- `ttai:update_scenario` requires `id`. Omitted fields stay unchanged; sent
  fields replace stored values, with these merge rules:
  - `strategy`, `appearance`, `memory`, `session_analysis`, `transcribe_config`,
    `meeting_config`, `access` merge one level: each key you send replaces that
    key (sending `strategy.silence` keeps `strategy.conductor`; sending
    `strategy.conductor` replaces all its `messages`).
  - `tools_config.tools.<tool>` merges `should_register`,
    `add_to_system_prompt`, and `tool_settings` per tool; `tool_settings` is
    replaced whole. Read it, merge, and write the full object, or you drop keys
    such as the browser tool's saved `contextId` and recorded `steps`.
  - Everything else is replaced whole: `ai_model_config` (resend `tts_voice_id`
    and the rest of the stamp), `stages`, `rubrik`, `processed_rubrik`,
    `auto_update_config`, ID lists, `user_metadata`.
  - `save_as_version` (1–100 characters) archives the prior state, then
    applies the change. The label names the new version you are saving; the
    archived copy keeps its own earlier label ("Initial version" if it had
    none).
- `ttai:delete_scenario_version(scenario_id, version_id)` removes an archive. The
  current version is never deleted, and an archive a live session or active bot
  runs is refused. Finished sessions on it then read the current version.
- `get_resource(scenarios, id)` omits linked-resource IDs
  (`knowledge_base_ids`, `knowledge_filebase_ids`, `custom_function_ids`,
  `pre_connect`); the create/update response returns the full authoring state.
- Type rules: `default` is the normal agent; `super` needs `stages` with a
  non-empty first stage and flows, and a Landmass model (a flow's `ai_model`
  may be the standby pair `{provider: "standby", model: "standby"}`); `video`
  needs `media.video` in the same write
  ([../recipes/video-qa.md](../recipes/video-qa.md)); `quiz` and `meet_assist`
  need their schema-defined configuration. Never send `super_agent`.
- Plan checks run on write: Scenario count limits, Ocean model access, and
  `multimodal_analysis` can return `403`.
- Edits apply to new sessions only.

## FileBases

A FileBase is a folder of files with a `kind`: `app` (an Agent Desktop app) or
`knowledge` (plain files an agent reads). Read them as type `filebases`.

- `ttai:create_filebase(kind: app | knowledge, title, description?, visibility?)`
  → an empty FileBase in the current org or personal space. Its `id` is how
  you reference it everywhere; `title` is a label. Leave `storage` out.
- Templates: list rows with `template: true` are public, read-only apps to
  start from. `ttai:remix_filebase(id)` copies any readable FileBase into the
  workspace under a new `id`.
- Access: an org FileBase is visible to every member; its creator and role
  EDIT+ edit it. `visibility: "private"` keeps it to its creator; set it at
  create (no MCP tool changes it). Featured FileBases are read-only (`403`).
  List rows carry `visibility`, `featured`, `org_id` and `editable`; check
  `editable` before writing.
- `ttai:write_filebase(id, …)` by relative path (no leading `/`): `files`
  (path → full text, for new files without a shell), `edits` (`[{path, old,
  new}]`, `old` matching once, for a small change; never retry one that
  succeeded), `upload` (paths on disk → a ticket whose `script` you run, then
  `commit: upload_id`), and `delete`.
  Caps per call: 200 paths, 20 MB a file, 30 MB in total.
  They combine in one call; a path appears once. The receipt has `kind`,
  `written`, `deleted`, `files` (the tree after), `revision`, an advisory
  `warning`, and `missing`: convention files still to add. Write the entry
  file in the first call: `README.md` for an app, `index.md` for knowledge.
- List: `list_resources(filebases, filters: {kind}, query?)`. Read before
  rewriting: `get_resource(filebases, id, paths: [...])` (≤ 20 files) returns
  `{filebase, files}`. With a shell, `download: true` returns a URL per file (≤
  64) to fetch with `curl` instead.
- Apps: `README.md` (the agent's manual), `src/App.tsx`, and `data/**` the
  live agent rewrites; no `spec.json`. Results carry `view_url`, the preview
  page. Attach by id:
  `tools_config.tools.agent_desktop.tool_settings.app_ids: ["<filebase id>"]`
  (the old `apps` name map is refused). The ttai-agent-apps skill covers
  building, checking, and attaching apps.

### Knowledge FileBases

Not the legacy Knowledge Base (`knowledge-bases`, `knowledge_base_ids`, tool
`knowledge_base_search`), which is created in the web app only.

- Entry: root `index.md`, not `README.md`: what the base covers and which file
  answers what, linking every other file. Keep it under 4 KB; a short index is
  inlined in the agent's prompt.
- Workflow: the user attaches PDFs or docs → distill them into focused
  markdown files plus `index.md` → `create_filebase(kind: knowledge)` →
  `write_filebase` (index first) → confirm, then link the id on the Scenario.
- Link: `knowledge_filebase_ids` on `create_scenario` / `update_scenario`
  replaces the whole list, and a Scenario read omits it. Keep the ids the last
  create/update response showed. Current list unknown → say linking replaces
  any attached knowledge and get a go-ahead. Each id must be visible to you
  (yours, your org's, public, or featured; else `400`). Find featured bases
  with `list_resources(filebases, filters: {kind: knowledge})`.
- Sharing: the Scenario link is the grant. Anyone who can run the Scenario has
  the agent read the base, whatever its visibility. No `view_url` or
  `filebase_view` link.
- Runtime: no `tools_config` entry needed. The prompt names each linked base;
  the agent gets two tools:
  - `getKnowledgeBite(filepath, start?, lines?)` reads a line window of
    `<filebase id>/<path>`, such as `<filebase id>/index.md`.
  - `listKnowledgeBites(base)` lists the files of one base id with sizes.

## Notebooks

A notebook is a folder of markdown pages that people and agents both write.
Every write keeps a revision. Each user has a Private notebook (id `private`). A
Scenario with an Agentic Coach also keeps a teaching notebook
(`managed/<scenario_id>`, for people who can edit the Scenario) and one per
learner (`managed/<scenario_id>/<learner_id>`).

- Find: `list_resources(notebooks, query?)`. Read:
  `get_resource(notebooks, id)` for the page tree, with `paths: [...]` (≤ 20) for
  text. `filters`: `find` searches the text, `history` lists a page's revisions,
  and `rev` with `history` reads one.
- Write: `ttai:write_notebook(id, append? | edits? | pages? + if_revs?,
  delete?)`. Prefer `append` and `edits`. Replacing a whole page needs `if_revs`
  with the `rev` you read, so a newer edit is never lost.
- Open the Private notebook only when the user asks for it. Learner notebooks
  hold personal progress: do not share one outside the Scenario's editors.

## Phone numbers

Give an agent its own line, without a carrier account. The numbers come from
Tough Tongue AI (US and India) and rent renews from the wallet until released.
If these tools are missing from `tools/list`, the user buys numbers in the web app
under **Settings > Integrations > Phone Calls**.

1. **Offer** — `get_resource(phone-numbers)` with no `id`: `enabled`, `limit`,
   the rent (`monthly_minutes` for US numbers, `india.monthly_minutes` for
   Indian ones) per `period_days`, and the numbers already owned. Indian numbers
   need business verification, which the user submits in the web app. `enabled:
   false` means the plan or deployment does not sell numbers: stop and say so.
2. **Search** — `list_resources(available-numbers, filters: {country: "US",
   code: "415"})`. Both filters are required. `IN` takes an STD code without the
   leading 0, such as `80`.
3. **Confirm, then buy** — `ttai:buy_phone_number(request: {e164, locality,
   region})` with the values from the search row. Buy one number per yes.
4. **Answer calls** — `ttai:assign_phone_number(number_sid, request:
   {scenario_id})`. The Scenario must be public. `scenario_id: null` stops
   answering.
5. **Dial out** — pass the number's own `sip_trunk_id` to `ttai:schedule_bot`.
6. **Release** — `ttai:release_phone_number(number_sid)`.

Searching, buying, assigning and releasing need the edit role; searching and
buying also need a plan that sells numbers.

## Tool notes

- `ttai:read_guide` returns the server's usage guide, the same text as the
  `ttai://guide/mcp-agent` resource. Call it once at the first action in a
  conversation unless the guide is already in context.
- On connect the server also sends MCP `instructions`: a short index of this
  map. `tools/list` is ordered by importance (the guide first, `int_` tools
  last).
- System avatars:
  `list_resources(avatar, filters: {type: static | hybrid | live, provider})`.
- `get_workspace_info` `balance` is personal minutes, or the org wallet plus
  the caller's quota when quotas are on; `plan` is role, tier identity/status,
  effective limits — no price or billing history.
- `ttai:schedule_bot` takes one `bot` object with `kind`:
  - `kind: "phone"` — `scenario_id`, `sip_trunk_id` (an outbound trunk from
    `list_resources(sip-trunks)`), `entries` of E.164 `phone_number` + optional
    `user_name` and per-entry `dynamic_vars`, optional `scheduled_ts` and
    `scenario_version_id`. One entry dials directly; several form a batch the
    dialer works through within minutes, inside `office_hours` when set. Needs
    a SIP-enabled plan and enough balance. Optional `call_policy` covers every
    call in the batch: `office_hours` (IANA `timezone`, `weekdays`, one
    `start`–`end` window in `HH:MM`) and `retry` (`max_retries` 1–5, one
    `delays_minutes` entry per retry, `retry_on_failed` default `true`,
    `extraction_conditions` that must all match, `check_recent_calls`,
    `retry_at_callback_time`).
    Needs edit access to the Scenario; private Scenarios are allowed.
    Procedure:
    [../entities/scenario-engine.md](../entities/scenario-engine.md#calling-campaigns).
  - `kind: "meeting"` — joins Google Meet, Zoom, or Teams visibly. Required:
    `scenario_id`, `meeting_url`, `meeting_provider`
    (`google-meet`|`zoom`|`teams`), and an AI-identifying `bot_name`. Optional:
    `scheduled_ts`, `scenario_version_id`, `dynamic_vars` (sent as `t_*`),
    `embed_overrides` (iframe controls such as `speed`, `bg`, `theme`; no `t_`
    prefix), `artifact_screenshare` (default `true`: screenshares supported
    artifacts), `login_required` (a signed-in Google Meet bot). `meeting_url`
    may hold several URLs, one per line. Needs a paid plan and edit access to
    the Scenario.
- Follow a bot: `ttai:schedule_bot` returns `bots[].bot_id` (meeting),
  `call_id` (one phone entry), or `batch_id` (several entries). Read status
  with `get_resource(bots, id)` or
  `list_resources(bots, filters: {batch_ids: [batch_id]})`; the bot's
  `session_id` is the conversation, readable once it ends.
- `ttai:cancel_bot(id)` cancels either kind only before it starts; a bot
  already in its meeting or a ringing call cannot be stopped here.
- `session_credentials: "bot_uc"` is a server-side setting: the session belongs
  to the deploying Tough Tongue AI user and the agent gets that user's MCP
  tools. Omitted, it runs as an anonymous guest with no MCP tools. Nothing is
  read from the user's machine. A meeting bot for a private Scenario needs it;
  without it the server rejects the bot. Otherwise omit it unless requested.
- No MCP tool ingests calls held elsewhere (dialer, Gong, Zoom); that is the
  REST API's
  [Create session](https://app.toughtongueai.com/docs/api-reference/sessions/create).
- `ttai:analyze_session(session_id)` queues the missing analysis/extraction
  configured on the Scenario. Poll
  `get_resource(sessions, id, include_fields: [processing])` until
  `post_session_status.state` leaves `running` (`idle` = done, `failed` =
  error), then read the results. A 429 "Analysis limit reached for this
  session." is final; any other 429 is a rate limit: wait, then retry.
- `ttai:set_user_metadata(type: "sessions", id, set?, unset?)` labels a session
  with your own keys (deal stage, disposition, follow-up owner): `set` writes
  string, number, or boolean values; `unset` removes keys. Needs EDIT on the
  Scenario. Reads return them as `user_metadata`; MCP list filters cannot
  match on them, so filter after fetching.
- `ttai:create_token` takes one `request` with a `type` and returns `{type,
  token, expires_at, url}`:
  - `type: "scenario_access"` — `scenario_id`, `valid_for_hours` (1–168),
    optional `email` or `self_billed: true` (runs and bills as you; omit
    `email`). `url` is an iframe embed.
  - `type: "filebase_view"` — an app `filebase_id`, `valid_for_hours`
    (≤ 24). `url` opens the app without a sign-in.
- `ttai:authenticate_browser(request)` needs edit access and a Scenario whose
  `browser` tool is registered. It returns a single-use `embed_url` (about 20
  minutes) where a human signs in to the Scenario's browser profile, then clicks
  **Save & close session** so the profile stays signed in.
  `enable_recording_tool: true` adds a tab for recording replayable steps. Hand
  the link to the user; the agent cannot log in for them.
- `ttai:transcribe_media(request)` takes `url` (a YouTube link, or a direct
  public mp4, mov, webm, mp3, m4a or wav link ≤ 100 MB) and optional
  `language` (default `en`). It returns `{title, duration_s, transcript}`;
  every transcript line starts with `[M:SS]`. Ten calls per 10 minutes. Use it
  for a video Q&A Scenario ([../recipes/video-qa.md](../recipes/video-qa.md)).
- `ttai:update_org(settings, org_id)` changes an organization's `description`,
  `logo_url` or `cover_image_url` and nothing else. An omitted field stays and
  `""` clears it. Needs the edit role. Current values:
  `get_workspace_info(sections: [organizations])`, under `editable`.
- `mcp-servers` rows show the tools each server listed at its last Test. Attach
  one by `id` in `mcp_server_ids`; keys and header values are never returned.
- Collections, Knowledge Bases, Custom Functions, MCP servers, SIP trunks and
  avatars are read-only through MCP. The user changes them in the web app.

## Errors

Read the error text before acting; it names the field or the limit.

| Error      | Means                                        | Do                                             |
| ---------- | -------------------------------------------- | ---------------------------------------------- |
| 400 / 422  | an input broke a rule                        | fix that field; never resend the call unchanged |
| 401        | the sign-in expired                          | have the user reconnect the server             |
| 402        | a wallet or quota is empty                   | show `balance`; the user tops up               |
| 403        | the role or plan does not allow it           | check `role` and `plan`, and say which         |
| 404        | wrong id, or the record is in another scope  | check `org_id`                                 |
| 409        | the record changed or is in use              | read it again, then decide                     |
| 429        | too many calls, or a session's analysis limit | wait and retry; stop at an analysis limit     |

## Directory endpoint

`https://api.toughtongueai.com/api/public/mcp/directory` is a policy-limited
surface for connector directories. It has the same tools, but its
`ttai:schedule_bot` accepts only `kind: "meeting"` (no outbound dialing). Inspect
`tools/list` before inferring what it can do. Place calls from a full MCP
client.

## Key Files

- [clients.md](clients.md) — connect a client, OAuth, troubleshooting
- [../operating-model.md](../operating-model.md) — scope and action loop
- [../entities/scenario-engine.md](../entities/scenario-engine.md) — channels
  and results
