# Tutorial cards

A tutorial card is a square animated GIF that teaches one idea: a title band, a few labelled panels that each loop
their own example, short notes with the key word highlighted, and do or don't tags. Pixel artists post their
tutorials this way. `pxw.py tutorial` (since 1.4.0) renders one from a JSON spec, so a README or wiki page can
show a technique moving.

![One still, three animations](images/tutorials/one-still-three-animations.gif)

This card was made from the sprite and idle loop on [Recipes](Recipes) and the two frames `pxw.py flash --red`
wrote:

```json
{
  "title": "ONE STILL, THREE ANIMATIONS",
  "subtitle": "pixelwright animates in code: *no new colours*",
  "size": [256, 256],
  "layout": "rows",
  "ms": 120,
  "footer": "made with pxw.py tutorial",
  "panels": [
    {"label": "IDLE: *idle-breathe*", "art": "idle.gif",
     "notes": ["Chest rows widen and settle.", "Head and legs never move a pixel."]},
    {"label": "HIT: *flash*", "art": ["sprite.png", "flash/flash_swap.png", "flash/flash_invert.png", "sprite.png"],
     "hold": {"0": 3, "3": 2},
     "notes": ["Swap onto a target palette, then its *inverse*.", "Every colour already exists."]},
    {"label": "AVOID: blur", "tag": "dont", "art": "render.png",
     "notes": ["A raw render is not pixel art: *snap* it to its grid first."]}
  ]
}
```

```sh
python pxw.py tutorial hit.json out --name one-still-three-animations   # GIF, still PNG and a JSON report
```

## What the spec takes

- `art`: a GIF or WebP, one PNG, a PNG strip with `cols` (and `rows`), or a list of PNGs, relative to the spec.
  `hold` repeats frames (`{"0": 3}` shows frame 0 four times) so a key pose stays on screen.
- `layout`: `cols` (panels side by side, art over notes) or `rows` (art left, label and notes right).
- `*word*` turns a word the accent colour. `tag`: `do` or `dont`. `palette` overrides any of bg, panel, band,
  ink, accent, muted, good, bad, title_ink.

## Gates

The command exits 1 and lists every problem when the title or footer needs two lines, a label is wider than its
panel, the notes do not fit, or the art cannot draw at a whole scale of 1 or more. The loop length is the least
common multiple of the panels' frame counts, so each panel loops cleanly (the card above: 7 idle frames and 9
flash frames make 63). With 256 colours or fewer, every frame shares one exact palette, so the art's colours
survive the GIF. The full reference is
[tutorial-cards.md](https://github.com/m4bwav/pixelwright/blob/main/skills/pixelwright-animate/references/tutorial-cards.md).
