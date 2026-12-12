# Video Q&A Agent

A short, one-question agent that sits behind a video. The learner pauses, asks
about what is on screen, gets a grounded answer, and the call ends on its own
so the video can resume. The Scenario is `type: video` and the video lives on
it (`media.video`): Tough Tongue AI plays it with the agent beside it as the tutor
(the Scenario's run page, a course, the Video embed), and **Raise hand** calls this
Scenario.

## Contents

- Contract
- Get the transcript
- ai_instructions
- Controls
- Attach the video
- Quality checks

## Contract

- **One question per call.** Greet with only "What's your question?", answer,
  allow one short follow-up, then end.
- **Grounded in the video.** Answer from the transcript. If the video does not
  cover it, say so in one sentence and offer the closest thing it does cover.
- **Time-aware.** Each run receives `{{ video_ts }}` (`M:SS`, where the learner
  paused). "This", "here" and "that part" mean the transcript around
  `video_ts`. Name the video in plain text: one Scenario has one video.
- **Silent exit.** Never announce the end, never say goodbye, never ask "anything
  else?". The call simply ends.
- **Short.** Answers of two to four spoken sentences. The learner came back to
  watch, not to talk.

## Get the transcript

Every transcript line starts with `[M:SS]`, the time from the start of the
video, under a header with the duration. Get it one of three ways:

- **`ttai:transcribe_media`** with `url`: a YouTube link, or a direct video or
  audio link (≤ 100 MB, about 60 minutes). It returns
  `{title, duration_s, transcript}`. Ten calls per 10 minutes, so call it once
  per video and keep the result.
- **Inside Tough Tongue AI Studio (Edit with AI)** — an uploaded video (mp4,
  mov, webm; audio works too) arrives as a resource file holding its name, size
  and a download link, not its words. Call `ttai:transcribe_media` with that
  link. A pasted YouTube link arrives as a resource already holding its
  timestamped captions; read it there.
- **Pasted** — the user pastes a transcript. If it has no timestamps, say that
  `video_ts` grounding will be weaker and continue.

Never invent timestamps or content the transcript lacks.

## ai_instructions

Build it in this order. Keep the **full** transcript: a 30-minute video is
about 25,000 characters, which fits comfortably and needs no knowledge base
(a search per answer adds speaking delay).

```text
# ROLE
You are the question helper for the video "<video title>".
A learner paused at {{ video_ts | default: "0:00" }} to ask one question.

# OPENING
Say only: "What's your question?" Then STOP and wait.

# ANSWERING
- Answer from the TRANSCRIPT below. "This", "here", "that part" mean the lines
  just before {{ video_ts | default: "0:00" }}; look there first, then the
  whole video.
- Two to four spoken sentences. Plain words, no lists, no timestamps read aloud
  unless the learner asks where something is ("around four minutes in").
- Not covered by the video: say so in one sentence, then give the closest point
  it does make.
- One short follow-up is fine. A new topic: answer briefly, then end.

# ENDING (silent)
- After your answer, if the learner acknowledges ("got it", "thanks", "okay",
  "makes sense") or says nothing, call endSession at once.
- NEVER say goodbye, "I'll end the call", "enjoy the video", or "anything
  else?". Ending is silent.

# CHAPTERS
0:00–2:15  <chapter title>
2:15–6:40  <chapter title>
...

# TRANSCRIPT (duration <M:SS>)
[0:00] ...
[0:21] ...
```

- Write the CHAPTERS list yourself from the transcript: five to twelve ranges
  with short titles. It lets the model jump to the right moment fast.
- Paste the transcript lines exactly; drop speaker labels only when a single
  speaker talks throughout.
- Write the video's real title in ROLE. `video_ts` comes from the video player on
  every Raise hand and is never asked of the learner; keep its `default:` so any
  other run still renders.

## Controls

```json
{
  "strategy": {
    "skip_auto_start": false,
    "max_duration_seconds": 120,
    "silence": { "silence_threshold": 6000, "end_session": true }
  },
  "tools_config": {
    "tools": {
      "end_session": {
        "should_register": true,
        "add_to_system_prompt": false,
        "tool_settings": { "disconnectDelaySeconds": 1, "minCallSeconds": 0 }
      }
    }
  }
}
```

- `disconnectDelaySeconds` under 3 makes the end silent in the app: no "Stay
  in the call" countdown, no toast. `minCallSeconds: 0` lets a 15-second
  answer end.
- `add_to_system_prompt: false` — the ENDING block owns the timing; the default
  tool guidance asks for a goodbye.
- Silence with `end_session: true` hangs up when the learner goes quiet after
  the answer. This is the one Scenario type where that is right.
- `max_duration_seconds: 120` is the safety cap. No `conductor` wrap-up message:
  it would make the agent say goodbye.
- Register no other tools (cards, quizzes, images): voice only.
- Model: Galaxy Super by default, the low-latency realtime model
  (`{"provider": "Galaxy", "model": "medium-super"}` in `ai_model_config`; no
  `tts_*` / `llm_*` / `stt_*`). Change it only when the user asks
  ([../scenario/model-selection.md](../scenario/model-selection.md)).
- Analysis never runs for interactive-video sessions: leave the house default,
  add no rubric.
- `is_public: true`, so every course learner and embed visitor can open it.

## Attach the video

Set `type: video` and `media.video` together so the Scenario plays as an
interactive video:

```yaml
type: video
media:
  video:
    s3_key: scenario-media/<user_id>/<file>   # exactly as the resource file says
    file_name: lesson.mp4
```

- **Edit with AI:** the uploaded video's resource file ends with the exact
  `media.video` value to save; put it and `type: video` in `scenario.yml`. Use
  mp4, mov or webm.
- **MCP:** `update_scenario` with both `type: "video"` and `media.video`.
  Uploads are not possible over MCP: ask the user to upload the video in Edit
  with AI, or leave `type` and `media` unset.
- Sounds: every Raise hand starts and ends a call, so use the minimal sound. Set
  `appearance.start_sound: click` and `appearance.end_sound: click`; unset keeps the
  countdown and end blip.
- `type: video` without `media.video` is rejected; `media.video` without
  `type: video` is kept but plays as a normal Scenario.
- Then: run it like any Scenario; the run page shows the tutor on the left and
  the video on the right. In a course, add it like any other: its row reads
  **Watch** and opens it in the course player. To embed it, use
  **Integrate → Video Player** (unlocked once the Scenario is `type: video`).
  To remove it: `type: default`, `media: null`.
- Each signed-in learner keeps one session per video Scenario: it pauses
  between Asks and each Ask appends to its transcript. After an hour quiet it
  completes and bills once; the next Ask starts a new session.
- The video streams from a public CDN link (hard to guess, never expires), so
  only attach videos that may be public.

## Quality checks

Test on the Scenario's run page: play to about 3:10, then Raise hand (the player
sends `video_ts`):

- The agent's first words are only "What's your question?"
- "What does this mean?" is answered from the lines just before 3:10.
- An off-video question gets one honest sentence plus the nearest covered point.
- "Got it, thanks" ends the call with no goodbye.
- Silence after the answer ends the call in about 6 seconds.
