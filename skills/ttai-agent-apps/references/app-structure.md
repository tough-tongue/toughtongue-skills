# App structure

How an Agent Desktop app package is laid out, what each file holds, and how its
README briefs the live agent. How the app reads data, emits events and updates
on screen: [runtime.md](runtime.md).

## Contents

- Package layout
- Files
- README.md
- Worked example: idea board

## Package layout

```text
<app>/
├── README.md        # the agent's manual
├── package.json     # optional: npm packages (exact versions), the host kit
├── src/
│   ├── App.tsx      # fixed render code; default-exports the root component
│   └── kit.config.ts  # only with the host kit (kit.md)
└── data/
    └── board.json   # the file the live agent rewrites
```

There is no manifest or `spec.json`. Paths are relative to the app root, with
no leading `/` (`src/App.tsx`, `data/board.json`), in MCP tools and in the
agent's `desktop_*` tools alike.

## Files

| File           | Required         | Rule                                                                                                                                                               |
| -------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `src/App.tsx`  | yes              | Default-exports a React 18 component that takes no props. Other `src/**` modules are free. The live agent never edits `src/`.                                      |
| `data/**`      | for agent writes | The only paths the live agent can write. Read only through `import files from "./desktop-files"`. Keep each file a few KB: every agent write sends all data files. |
| `README.md`    | yes              | The agent's manual (below).                                                                                                                                        |
| `package.json` | no               | `dependencies`: any npm package, each with an exact version. React 18 is forced. See "Dependencies" below. `"kit": "motion@1"` adds the host kit ([kit.md](kit.md)). |

- "Required": the write receipt's `missing` lists the file until it exists.
- Dependencies: list exact versions (`"yaml": "2.9.1"`, not `"^2.6.0"`).
  - A range makes the bundler download the package's whole version list from
    jsDelivr on every boot before it can fetch the package. An exact version
    skips that, reuses the prebuilt bundle, and never upgrades silently.
  - Ship no lockfile (`package-lock.json`, `yarn.lock`): the bundler ignores it.
    Sub-dependencies come inside the prebuilt bundle, so an exact top-level
    version already fixes them.
  - React 18 (`18.3.1`) is forced: do not list `react` or `react-dom`.
  - To find what a range resolves to, run `npm view <pkg>@"<range>" version`
    and take the last line.
- Reserved: the runtime supplies `src/index.tsx` (mounts `App`),
  `src/desktop-files.ts`, `src/desktop-events.ts` and `index.html`, and mounts
  the host kit under `src/tt-kit/` when `package.json` declares one. Never
  write them; your own copies are ignored or replaced.
- Every file outside `src/` reaches the app through `./desktop-files`: keep
  briefs and large unrelated files out of the package.
- Files are text. No images or fonts as files: inline SVG, data URIs, or a CSS
  `@import`.

## README.md

The agent's manual. Sections, in order:

```markdown
# Title

One-line description.

## Data

The `data/` files and the shape of each.

## Controls

How to drive the running app, and each event it emits.

## Rules

What the agent must never do. First: a reply that changes the view starts
with the write, with no words before it.
```

The README is not in the prompt. The agent's five tools take `app` (the
FileBase `id`): `desktop_launch` shows the app, `desktop_info` returns this
README and the file list, `desktop_read` reads a file, and `desktop_write` /
`desktop_delete` change whole files under `data/`.

<details>
<summary>Control and rule lines that work</summary>

- Name the file to edit and forbid everything else.
- Describe each data operation in one line: set the topic, add an item, move an
  item (keep its id).
- Say how ids are formed (short, stable) and that the whole file is rewritten
  each time.
- Say "write the file, then speak", so the screen changes as the agent says it.
- For each emitted event give its name, data, and the agent's reaction; say
  whether it asks for a reply (`reply: true`) or is silent context.
- For a timed run, give a start flag (`go: false` while explaining, `go: true`
  starts the clock) and say "stay quiet until the app's event; never count
  aloud over it". Say "sound is off until the learner taps; ask once".
- If something is clickable and not emitted, say the agent never sees it and
  must ask the learner what they picked.
- Keep each line imperative and under ~20 words.

</details>

## Worked example: idea board

<details>
<summary>README.md, data/board.json, and src/App.tsx</summary>

```markdown
# Idea Board

Columns of idea cards the agent fills while brainstorming.

## Data

`data/board.json`: `topic` (the framing question) and `columns[]` of
`{id, title, cards[]}`; a card is `{id, text}`.

## Controls

- Drive the board only by rewriting `data/board.json` with `desktop_write`: send the whole file, then speak.
- Add a card to a column's `cards`; move a card by changing its column, keep its id.
- `star {id}` (silent): the learner starred card `id`. Remember it; do not reply.

## Rules

- A reply that changes the board starts with the write, with no words before it.
- Keep ids short and stable (c1, c2).
```

```json
{
  "topic": "How might we make the first week unforgettable?",
  "columns": [
    {
      "id": "ideas",
      "title": "Ideas",
      "cards": [
        {
          "id": "c1",
          "text": "Interactive product tour led by the voice agent"
        }
      ]
    },
    { "id": "parked", "title": "Parked", "cards": [] }
  ]
}
```

```tsx
import files from "./desktop-files";
import { emit } from "./desktop-events";

type Card = { id: string; text: string };
type Board = {
  topic?: string;
  columns?: { id: string; title: string; cards: Card[] }[];
};

// Missing, half-written or wrongly shaped JSON reads as an empty board.
function readBoard(): Board {
  let raw: unknown;
  try {
    raw = JSON.parse(files["data/board.json"] ?? "{}");
  } catch {
    return {};
  }
  const board = raw as Board | null;
  if (!Array.isArray(board?.columns)) return {};
  const columns = board.columns.map((col) => ({
    ...col,
    cards: Array.isArray(col?.cards) ? col.cards : [],
  }));
  return { topic: board.topic, columns };
}

// Kept short to show the data flow. A real app wraps its screens in the
// slide canvas from layout.md.
export default function App() {
  // Read on every render: an agent write re-renders this component in place.
  const board = readBoard();
  const page = { fontFamily: "system-ui", padding: 24 };
  if (!board.columns) return <p style={page}>Waiting for the agent…</p>;
  return (
    <div style={page}>
      <h1>{board.topic}</h1>
      <div style={{ display: "flex", flexWrap: "wrap", gap: 16 }}>
        {board.columns.map((col) => (
          <section key={col.id}>
            <h2>{col.title}</h2>
            {col.cards.map((card) => (
              <button
                key={card.id}
                style={{ display: "block", marginBottom: 8 }}
                onClick={(e) => {
                  // A learner action: tell the agent, then free Space for push-to-talk.
                  emit("star", { id: card.id });
                  e.currentTarget.blur();
                }}
              >
                {card.text}
              </button>
            ))}
          </section>
        ))}
      </div>
    </div>
  );
}
```

</details>
