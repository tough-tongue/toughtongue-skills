# Doodle theme

An opt-in look for lessons and games, taken from how Google Doodles work: the
lesson's key word is the stage, one thing in it comes alive, and colour is loud
for a few seconds, then rests. Use it only when the user asks for the Doodle
theme (or "Doodle style", "like the Doodles"). Otherwise use the default theme
in [layout.md](layout.md).

Method only: never use Google's logo, its letterforms, its logo colour order,
or any Doodle art or character. The slide canvas, the safe gaps and the 14 px
text rule in [layout.md](layout.md) still hold.

## Contents

- Six moves
- Tokens
- Recipes
- Motion rules

## Six moves

| Move                          | In an app                                                                                 |
| ----------------------------- | ----------------------------------------------------------------------------------------- |
| The word is the stage         | Open each lesson on its key word, set large. Swap one letter for the lesson's object      |
| One hero, pastel echoes       | When a value moves, keep where it was: now is ink plus the hero colour, before is tints   |
| Two colours a scene, on white | One pair per scene: the first colour is the hero, the second is echoes and reacting letters |
| Letters made of something     | One material per course (felt, yarn, balloon, clay, glitter), on the stage word only     |
| Soft 3D you could pick up     | Rounded matte solids in the scene's pair, no outlines; the answer gets a face and a hop   |
| A short loop that ends on the word | Wind up, one action, settle, then hold on a frame where the word reads              |

- Swap one letter, two at most. A new learner must read the word in a second.
- At most four echoes on screen, and one hero per screen.

## Tokens

### Scene pairs

| Pair  | Hero      | Echo      | Good for                            |
| ----- | --------- | --------- | ----------------------------------- |
| Pitch | `#8fdc2f` | `#5a3ff0` | Drills, sport, anything with speed  |
| Yarn  | `#ff5cb5` | `#d89614` | Small talk, warm openers, finales   |
| Sky   | `#ffc226` | `#2f86ff` | Interviews, explainers, calm        |
| Ember | `#ff7420` | `#12b89a` | Negotiation, objections, pressure   |
| Reef  | `#12b89a` | `#ff5a5f` | Listening, reflection, coaching     |

- Text on any pair colour is ink `#1c1b2e`, in both themes. The one exception
  is white on violet `#5a3ff0`. On the dark ground, violet is `#8a76ff` and
  gold is `#f0b032`.
- A pair never signals a result: a green tick and a word mean right, a red
  outline and a cross mean wrong, gold means a win.

### The rest

| Token              | Value                                             | Rule                                               |
| ------------------ | ------------------------------------------------- | -------------------------------------------------- |
| Ground             | `#ffffff`, dark `#14131d`                          | No frame or panel; art sits on it with a shadow    |
| Ink                | `#1c1b2e`, dark `#f3f1fb`                          | The hero's dark colour and all text; never grey    |
| Muted, hairline    | `#5c5a70`, `#e5e2ee`; dark `#aaa7c0`, `#2e2c3e`    | Captions, dividers                                 |
| Echo tint          | The pair colour at 26 to 30% over the ground       | `color-mix(in srgb, var(--hero) 30%, var(--ground))` |
| Stage word         | Fredoka 600, about 170 px on the wide canvas       | One word a scene, fitted to the canvas width       |
| Reading text       | Figtree 400 to 600                                 | Questions, choices, takeaways                      |
| Numbers and labels | Space Mono                                         | Scores, timers, step labels                        |
| Shape              | Radius 22 to 28 px, pills, circles                 | Buttons: a solid pill on a 3 px ledge that presses down |
| Spring             | `cubic-bezier(.34, 1.56, .64, 1)`                  | Every settle                                       |

Fonts, one import as the first rule of the app's style string:

```css
@import url("https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Figtree:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap");
```

## Recipes

### Stage word with a swapped letter

```tsx
<div className="word">
  m<span className="slot" />tion<i className="ball" />
</div>
```

```css
.word { position: relative; font: 600 170px/1 Fredoka, sans-serif; white-space: nowrap; }
.slot { display: inline-block; width: .56em; height: .56em; border-radius: 50%; border: .03em dashed var(--hair); }
.ball { position: absolute; left: 0; top: 0; width: .56em; height: .56em; border-radius: 50%; background: var(--hero); }
```

- The dashed slot holds the letter's place while the object is away.
- Measure the slot after `document.fonts.ready`, then move the object with
  `transform`.
- A word that will not fit the canvas at about 100 px is too long for a stage
  word: pick a shorter key word, or set it as an ordinary title.

### Echoes

- In flight: stamp a tint copy every 70 ms at the object's position and fade it
  over 0.7 s. Reuse a pool of 8.
- On a state change: leave one tint at the old position; each later change
  steps its opacity down 0.28, and the fifth is dropped.

### Squash and settle

- Wind up: `scale(1.18, 0.78)` and back over 0.25 s. In flight:
  `scale(0.96, 1.04)`.
- Land: a damped wobble over 0.35 s, `d = sin(q·2π)·(1−q)·0.2`, then
  `scale(1+d, 1−d)`.

### Material letters (SVG text)

| Material | How                                                                          |
| -------- | ---------------------------------------------------------------------------- |
| Felt     | Fill, a same-colour 9 px round stroke, then a white dashed `7 6` stroke on top |
| Yarn     | A 9 px pattern rotated 32°: base colour, one dark band, one light thread      |
| Balloon  | A diagonal gradient: white, colour, deep shade, colour                       |
| Clay     | A vertical gradient light to deep, and a soft shadow under the whole word    |
| Glitter  | A gold gradient plus `feTurbulence` noise thresholded to sparse specks       |

### Soft 3D

- Matte material (roughness about 0.96, no metalness), one soft top light, and
  a faint ink disc under each body as its contact shadow.
- Rounded forms only: spheres, capsules, tori. The answer gets two ink dots for
  eyes and a small hop.
- Draw a flat SVG version too, for phones and devices without WebGL.

## Motion rules

- Loop timing: wind up 0.25 s, act at most 2.4 s, settle 0.35 s, then hold at
  least as long as the act.
- Motion only on a tap or an agent write, then stillness. Nothing loops while
  the learner thinks or speaks.
- Respect `prefers-reduced-motion`: place everything at its end state.
