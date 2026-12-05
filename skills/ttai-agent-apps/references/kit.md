# Motion kit (optional)

The host can supply a shared kit to an app: the Tough Tongue look (Space Mono,
the app's colours in light and dark), answer chips, quick checks, celebrations,
sound cues, lesson screens and a 3D stage. An app that uses it carries no kit
files; the host mounts the kit when the app runs.

Use it for lessons, drills and games that should look like the Tough Tongue
app. Skip it for a plain board or checklist.

## Declare it

- `package.json`: `"kit": "motion@1"` (the name and the major version). Do not
  list `three`: the host adds it when the app imports `@tt/kit/three`. React is
  never listed.
- Import by entry only:

| Entry            | Holds                                                                           |
| ---------------- | ------------------------------------------------------------------------------- |
| `@tt/kit/core`   | `KIT_CSS`, tokens, chips, `QuickCheck`, `PredictChips`, `Takeaway`, confetti and streaks, `cue`, `useSound`, `SoundToggle`, `useReleaseFocus` |
| `@tt/kit/lesson` | `LESSON_CSS`, `TopBar`, `Intro`, `QuickRead`, `Walkthrough`, `Finale`           |
| `@tt/kit/three`  | A three.js stage, camera, light, labels, drag, and a flat fallback for phones   |

- `src/tt-kit/**` is where the host mounts the kit. Never write files there:
  they are replaced.

## Configure it

`src/kit.config.ts` holds the app's settings:

```ts
import type { KitSettings } from "@tt/kit/core";

export const KIT = {
  slug: "idea-board", // storage prefix for the app
  theme: "tt", // or a brand: { name, scheme, fontImport, sans, dark, light }
  loudness: "teach", // quiet | calm | teach | game
  coach: "Maya", // the agent's name in "Tap or tell Maya" cues
  signals: [{ id: "clarity", label: "Clarity" }], // skills the app grades, or []
} as const satisfies KitSettings;
```

| Loudness | For                         | Confetti      | Sound cues                                |
| -------- | --------------------------- | ------------- | ----------------------------------------- |
| `quiet`  | Live companions             | None          | right, streak                             |
| `calm`   | Guided practice             | None          | finale                                    |
| `teach`  | Lessons                     | Finale only   | tick, pop, right, streak, finale, miss    |
| `game`   | Drills and games            | Every win     | All                                       |

## Use it

- Render `<style>{KIT_CSS + LESSON_CSS + APP_CSS}</style>` (`LESSON_CSS` only
  when the app imports `@tt/kit/lesson`), then call `useReleaseFocus()` and
  `useSound()` once in `App`.
- The kit's meanings stay fixed in every theme: purple is the learner's guess,
  a dashed outline is unknown, a green tick with a word is right, gold is a
  win, and a red outline with a cross is wrong (never a red fill).
- Sound starts only after the learner's first tap. Place `<SoundToggle />` away
  from the top-right corner, where write notices appear.
- After a change to `src/**` or `package.json`, compile again (SKILL.md, step
  5).
