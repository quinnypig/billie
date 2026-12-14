# Making a new seasonal Billie

Every seasonal Billie is the *same* platypus in a different costume: same pose,
same disdain, same thick hand-drawn outlines — just wearing the occasion. The
trick to keeping them consistent is to **edit the canonical art** rather than
generate a new platypus from scratch, then convert the result to the half-block
ANSI art the CLI actually renders.

Each season ships two files in `src/billie/static/`:

- `billie-<season>.png` — high-res art, shown in Kitty-graphics-capable
  terminals (Kitty, Ghostty, WezTerm).
- `billie-<season>.txt` — 256-color half-block ANSI art, the fallback everywhere
  else. This is the one most people see.

## Prerequisites

- [`imagemage`](https://github.com/quinnypig/imagemage) — the image CLI:
  ```bash
  brew tap quinnypig/imagemage && brew install imagemage
  export OPENAI_API_KEY="..."   # imagemage defaults to OpenAI gpt-image-2
  ```
- [`pngquant`](https://pngquant.org/) and [`oxipng`](https://github.com/shssoichiro/oxipng)
  — `brew install pngquant oxipng`, to squeeze the PNG.
- [`uv`](https://docs.astral.sh/uv/) — runs the Python helpers in `tools/`.
  Pillow is pulled in on the fly with `uv run --with pillow`; it is deliberately
  **not** a project dependency (the shipped package never touches it).

## The pipeline

Working in a scratch directory, with `<season>` as the new name:

### 1. Edit the base art into a costume

```bash
imagemage edit src/billie/static/billie.png \
  "Add <the costume/props>. Keep the EXACT same grumpy, disdainful platypus: \
   same yellow-green body, blue duck bill, angry furrowed brow, orange webbed \
   feet, blue crosshatched tail, same seated arms-crossed pose, same flat \
   hand-drawn cartoon style with thick dark outlines. Fully transparent \
   background, no scenery, no floor." \
  -o /tmp/billie-<season>.png --force
```

The "keep the EXACT same platypus" clause is what holds the family together —
lean on it. Props read best when Billie is visibly unimpressed by them.

### 2. Reclaim real transparency, crop, and right-size

gpt-image renders "transparent" as an opaque light checkerboard, so the edit
comes back with no real alpha. `tools/debg.py` flood-fills that light
background inward from the border to true transparency — detached, colorful
elements (confetti) and interior light details (a candle flame) survive because
the fill only spreads across background-colored pixels. It then crops to content
and caps the longest side (1000px keeps it in family with its siblings):

```bash
uv run --with pillow python tools/debg.py \
  /tmp/billie-<season>.png src/billie/static/billie-<season>.png 1000
```

Then shrink it. The PNG is sent through the terminal on every run (over ssh too,
now that `ghostty +ssh` forwards `TERM_PROGRAM`), and flat cartoon art survives
a 256-color palette with no visible difference at about a fifth of the size:

```bash
pngquant --quality=80-98 --speed 1 --force --ext .png \
  src/billie/static/billie-<season>.png
oxipng -o 4 --strip safe src/billie/static/billie-<season>.png
```

If Billie ends up with a light halo or, worse, see-through, nudge `SPREAD_MAX`
/ `LIGHT_MIN` at the top of `debg.py`. Or just re-prompt step 1 asking for a
**flat solid white** background, which keys even more cleanly than a
checkerboard.

### 3. Convert to half-block ANSI

`tools/png_to_ansi.py` renders the PNG as `▄`/`▀` half-blocks — foreground is
the bottom pixel, background the top — at 60 columns (the house width). Fully
transparent cells become spaces, so there is no dark-mode halo on the edges:

```bash
uv run --with pillow python tools/png_to_ansi.py \
  src/billie/static/billie-<season>.png src/billie/static/billie-<season>.txt 60
```

Sanity-check it in a real terminal:

```bash
cat src/billie/static/billie-<season>.txt
```

### 4. Animate it

Every Billie is animated. Kitty and Ghostty 1.4+ play Kitty-protocol
animations by themselves, so billie sends the extra frames, prints, and exits
while the terminal keeps the loop going. Other terminals never get the frames
and just show the still PNG. (A test fails if a Billie has no animation.)

Frames ship as small patches (only the rectangle that changed) plus a
`billie-<season>.anim.json` manifest, both generated next to the PNG from an
entry in `tools/animations.toml`. Most Billies just blink: find the eyes in
the final, shrunk PNG and list a box around each, with a few pixels of skin
around it:

```toml
[billie-<season>]
effect = "blink"
eyes = [[x, y, w, h], [x, y, w, h]]
```

If the costume has something that ought to move, use a prop effect instead:
`flicker` (candle flames), `steam` (wisps over a cup or pie), `glow` (a
lightsaber, or a jack-o'-lantern lighting up), `twinkle` (glitter), or `pulse`
(hearts). For Christmas, `chase` lights each bulb once and then plays the
blink. List the centres of the coloured bulbs in order along the wire in
`bulbs`, avoiding white highlights. The builder saves the orders that skip
adjacent bulbs. Each invocation picks one at random for the terminal to loop.
For reflections that follow a fixed path, use `gleams` instead of `bulbs`.
The drive and pager share the `led` double flash. The `ear`, `badges`, `invoice`,
`drip`, and `key` effects depend on the specific drawing. Check the moving
joint and the edges of its patch after changing the art.
Terminals hold every frame as a full decoded image. Keep to eight extra frames
by sequencing effects instead of generating every combination.

Then build it and look at the preview GIF:

```bash
uv run --with pillow python tools/animate.py build billie-<season> \
  --preview /tmp/billie-anim
open /tmp/billie-anim/billie-<season>.gif
```

For something none of the effects cover, draw full-size frames any way you
like and package them with `animate.py pack`.

## Wire the season into the code

1. Add an entry to `SEASONS` in `src/billie/seasons.py`. The CLI gets its
   choices directly from those keys. Set `pic` to `billie-<season>.txt` and
   give it a `words` pool. Seasonal words replace the default pool.
2. Use an inclusive `dates` range of month/day pairs for fixed dates.
   Repeat the pair for a single day, as in `((7, 28), (7, 28))`. For moving
   dates, supply a predicate taking a date and returning a boolean.
3. Add the name to the expected set in `tests/test_seasons.py` and test the
   boundaries and any dates that overlap other seasons.

Then:

```bash
uv run pytest
billie -s <season>      # eyeball it
```

## Notes

- First calendar match in `SEASONS` order wins; `billing` (day-of-month) is
  checked last. List a precise single-day holiday **above** any wider or movable
  season it can overlap — in particular above the dynamic Easter window, which
  drifts across late March and early April — so the specific day beats the broad
  one. (This is why `backup` on Mar 31 and `aprilfools` on Apr 1 sit before
  `easter`.)
- Kitty rendering derives the PNG name from the `.txt` name, so the two files
  must share a stem (`billie-<season>`). The same goes for `.anim.json`.
- If you re-edit a Billie's PNG, re-run `tools/animate.py build` for it. The
  patches are cut from the old PNG and will no longer line up.
- Half-block art is twice as tall in pixels as it is in character rows, so a
  ~60×34 `.txt` needs a terminal at least 34 rows tall; the CLI bows out with a
  polite complaint if the terminal is too small.
