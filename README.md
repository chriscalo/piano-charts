# Piano Charts

A playable note chart for simple piano songs. One page, no build step, no
dependencies. Open `index.html` in a browser and it works.

**Live:** https://chriscalo.github.io/piano-charts/

It exists because the hard part of learning a song from a chart is not the
notes, it's knowing *which key on the keyboard* a note name refers to. So the
keyboard sits at the top of the chart, on the same CSS grid, and stays there
while you scroll. A column is a column all the way down the page.

## What it does

- **The keys play.** Tap any key, white or black, and it sounds the real pitch
  (equal temperament, A4 = 440). Tapping a note in the chart plays it too.
- **Play button per song**, in that song's tempo, lighting each note as it
  sounds.
- **Tabs to switch songs.** The choice lives in the URL hash, so a link can
  point at one song.
- **The keyboard range is computed per song** from the notes actually used. Hot
  Cross Buns renders as a three-key keyboard, which makes visible how small the
  song really is.
- Light and dark, following the system setting. Keys are real buttons, so the
  whole thing is keyboard-reachable.

## Adding a song

Songs are plain text blocks inside `index.html`. Drop in another
`<script type="text/x-notes">` anywhere on the page and it is discovered
automatically, with a tab. Nothing else to edit.

```html
<script type="text/x-notes">
title: Hot Cross Buns
subtitle: Three notes, and that is the whole song.
tempo: 100

E4/Hot  D4/cross  C4/buns -
E4/Hot  D4/cross  C4/buns -
C4 C4 C4 C4  D4 D4 D4 D4
E4/Hot  D4/cross  C4/buns -
</script>
```

### The format

A header of `key: value` lines, a blank line, then beats. **One token is one
beat.**

| Token | Means |
| --- | --- |
| `C4` | Play that key for a beat. Sharps too: `F#4`. |
| `-` | Hold the previous note one more beat. |
| `.` | Rest for a beat. |
| `F4+G4` | Both keys together, one beat. |
| `C4*6` | Repeat that beat six times. |
| `C4/Hap` | Label the row, for lyrics or counting. |
| `\|` | A barline. Cosmetic; draws a faint rule. |
| `# C major` | A line starting with `#` is a section heading. |

Header keys: `title`, `subtitle`, `tempo` (BPM), and `range` (e.g. `G3-G4`) to
pin the keyboard instead of computing it.

Whitespace and line breaks are free. Notes are named with sharps only; write
`D#4`, not `Eb4`.

### How black notes are drawn

A black note gets no column of its own, because the keyboard has no white key
there. Its chip sits **on the boundary between two white columns**, which is
exactly where the black key is drawn above it. Half a black key hangs off each
edge of the keyboard where the pattern continues, so a `G` still reads as
wedged between two black keys.

## Songs

Happy Birthday · Heart and Soul · Chopsticks · Twinkle Twinkle · Hot Cross Buns
· Mary Had a Little Lamb · Seven Nation Army · Beethoven's Fifth · Imperial
March · Super Mario Bros · Für Elise · Ode to Joy

## Notes for anyone editing the page

Four things that were hit while building this and are easy to reintroduce:

1. **Each white key needs an explicit `grid-column`.** With only `grid-row: 1`
   set, auto-placement walks past the `.blacks` overlay and dumps the keys into
   columns beyond the grid, collapsing the keyboard into a strip.
2. **Don't use `:last-of-type` on the keys.** Every child of the sheet is a
   `div`, so it matches the last div on the page rather than the last key.
3. **Creating the `AudioContext` inside a click handler is not enough.** Under
   Chrome's autoplay policy it can still come up suspended, which swallows every
   note with no error. It has to be `resume()`d explicitly, and iOS needs a
   silent one-frame buffer played to unlock output.
4. **A leading blank line must not end the header block.** The text sits inside
   a `<script>` tag, so it always starts with a newline. Treating any blank line
   as the end of the header made every song parse as "Untitled."

Key labels use their own `--key-label` token rather than `--ink`, because they
sit on a light key surface in both colour schemes; `--ink` renders them
light-on-light in dark mode.

**Project tier:** agent-merged. See [Project Tiers][project-tiers].

**Repository rules:** agents never turn off, weaken or bypass this repository’s
rules or settings. Only the owner turns a rule off, by hand, as the escape
hatch.

[project-tiers]: https://chriscalo.github.io/dev-skills/skills/dev-workflow/project-tiers
