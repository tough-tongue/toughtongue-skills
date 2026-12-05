# Layout: a slide, not a page

How an app sits in its pane: one fixed canvas scaled to fit, clear of what the
host draws on top, laid out like a slide. The opt-in Doodle look is in
[doodle-theme.md](doodle-theme.md).

## Contents

- The slide canvas
- What the host draws over the app
- Slide grammar
- Theme and type
- Check every state

## The slide canvas

An app never scrolls. Design it at fixed pixels, like a slide, and scale the
whole canvas to fit the pane, centred, with room above and below.

- Two canvases: wide 1120×630 (16:9) and tall 400×780 (a phone held upright).
  Pick by the pane: width ÷ height ≥ 0.95 is wide.
- Scale with `transform`; never resize fonts per pane. `html, body` get
  `overflow: hidden`.
- Inside the canvas, size everything in px. Clamp long text
  (`-webkit-line-clamp`) so nothing spills past the canvas edge.
- Panes: about 790×620 on a laptop, up to about 1190×860 when enlarged, and a
  tall slide-over on a phone.

```tsx
import { useEffect, useState, type ReactNode } from "react";

const WIDE = { w: 1120, h: 630 };
const TALL = { w: 400, h: 780 };

function usePane() {
  const read = () => ({ w: window.innerWidth, h: window.innerHeight });
  const [pane, setPane] = useState(read);
  useEffect(() => {
    const onResize = () => setPane(read());
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);
  return pane;
}

// Children get `tall` so each screen can pick its tall or wide arrangement.
export function Stage({ children }: { children: (tall: boolean) => ReactNode }) {
  const pane = usePane();
  const tall = pane.w / pane.h < 0.95;
  const size = tall ? TALL : WIDE;
  const gap = { x: 16, top: 24, bottom: tall ? 64 : 24 };
  const room = { w: pane.w - 2 * gap.x, h: pane.h - gap.top - gap.bottom };
  const scale = Math.min(room.w / size.w, room.h / size.h, 1.5);
  const top = gap.top + (room.h - size.h * scale) / 2;
  return (
    <div
      style={{
        position: "absolute",
        left: "50%",
        top,
        width: size.w,
        height: size.h,
        transform: `translateX(-50%) scale(${scale})`,
        transformOrigin: "top center",
      }}
    >
      {children(tall)}
    </div>
  );
}
```

Pair it with `html, body, #root { margin: 0; height: 100%; overflow: hidden; }`
in the app's style string.

## What the host draws over the app

The host draws on top of the app's frame. Keep what the learner must read out
of these places.

| Overlay          | Where                                                      | When                                 |
| ---------------- | ---------------------------------------------------------- | ------------------------------------ |
| Write notice     | Top-right corner, about 360×72 px each, up to four stacked | About 3 s after every agent write    |
| Subtitles        | On a phone, a card of up to two lines just above the call controls, over the bottom of the pane | While the agent speaks, if subtitles are on |
| Hints and nudges | On a phone, above the call controls                        | Briefly, during the call             |
| Spotlight layout | Agent tiles at the bottom-right, the timer at the top-left | The whole call                       |

- The canvas code above keeps a gap of 24 px above and below, and 64 px below
  on a tall canvas. Keep those gaps.
- Nothing the learner must read right after a write goes in the top-right
  corner. A kicker on the left of the top row is fine.
- No buttons in the bottom 64 px of a phone pane.

## Slide grammar

Every screen reads like a slide, top to bottom:

1. Kicker: a short label (the step, the section), small and muted.
2. Title: one full-width line. Never squeeze it into a column beside a visual.
3. A hairline.
4. Body: one idea. Two columns, or the visual first and then the text with its
   button.

- One hero per screen. While the learner talks about something, it is the
  biggest thing on screen.
- One shared frame component draws kicker, title and hairline on every screen,
  so screens line up as the agent moves between them.

## Theme and type

- Support light and dark with `prefers-color-scheme`. The Tough Tongue app
  follows the system theme by default, so the app and the host agree.
- Text reads at 14 px or more on screen. The canvas shrinks in the default
  pane, so set body text at about 22 px on the wide canvas and 20 px on the
  tall one.
- Numbers and labels in a monospace font (Space Mono matches the Tough Tongue
  app); reading text in one sans family.
- Right and wrong always pair a colour with a word or icon (a tick and
  "Right", a cross and "Not quite"); never colour alone.
- The Doodle theme only when the user asks for it:
  [doodle-theme.md](doodle-theme.md).

## Check every state

Open the `view_url` and resize the window (or use the browser's device
toolbar) to a laptop pane (790×620), a large pane (1190×860) and a phone
(390×844). On each screen the app shows, check:

- Nothing scrolls, and no text is cut at the canvas edge.
- Text reads at 14 px or more.
- The top-right corner and, on the phone, the bottom 64 px hold nothing the
  learner must read or tap.
- The title has its own full-width line.
