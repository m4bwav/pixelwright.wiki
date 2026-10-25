A gate is a check whose result is in the JSON. When one fails, `make` and `frames` still write their files, print `"ok": false` and exit 1. The skills add one rule on top: a gate that fails twice for the same sprite stops the work, and the agent reports the gate JSON instead of loosening a threshold.

## Make gates

| Gate | Holds when | Present |
|---|---|---|
| `alpha_binary` | every alpha is 0 or 255 | always |
| `colours` | (a count, not a gate) unique opaque colours in the sprite | always |
| `colours_outside_palette` | 0 colours are outside the palette (an explicit outline colour counts as allowed) | with a palette |
| `within_budget` | `colours` is at most `budget` (default: the palette's size) | with a palette or a `budget` |
| `size_ok` | the canvas is the `crop.size` asked for | with `crop.size` |
| `seam_ratio`, `seam_ok` | the wrap edge's step is at most 1.5 times the mean step inside | with `tile` |
| `aw_pixel` | artwright's `clean_pixel_art` is not false | always: a verdict, or `skipped` |

A budget of 4 on the mushroom, which kept 7 colours:

<!-- outputs: check -->
```json
{"id": "mushroom", "input": "render.png", "palette": "pico-8", "budget": 4}
```

```text
  "gates": {
    "alpha_binary": true,
    "colours": 7,
    "colours_outside_palette": 0,
    "within_budget": false,
    "aw_pixel": {
      "skipped": "artwright's aw.py not found (set PIXELWRIGHT_AW)"
    }
  }
}
$ echo $?
1
```

`size_ok` can only read `true`: a sprite that does not fit the size is refused by the crop step with an error before any gate runs ([Commands](Commands#exit-codes)).

## artwright's verdict

With artwright installed, `make` runs `aw.py pixel` on the sprite and keeps `clean_pixel_art`, `problems`, `near_duplicate_colour_pairs` and `orphans`. With pixelwright 0.6.1 or later and artwright 0.4.1 or later the [Home](Home) sprite passes (this run: 0.6.2 and 0.4.2):

```text
    "aw_pixel": {
      "clean_pixel_art": true,
      "problems": [],
      "near_duplicate_colour_pairs": 0,
      "orphans": {
        "count": 0,
        "first": []
      }
    }
  }
}
$ echo $?
0
```

With pixelwright 0.6.0 and artwright 0.4.0 the same make failed, with `transitional (blend) pixels 1.76%`, and so did any sprite with a dark outline against transparency. The cause, shown on a 12x12 box with a one-pixel dark outline around a red fill: pixelwright stores every cleared pixel as RGBA 0, 0, 0, 0, and artwright's blend test reads the colour of transparent pixels as well, so the outline between that black and a bright fill measured as a blend pixel: 11.11% on that box with artwright 0.4.1 and no `--scale`. Since artwright 0.4.2 a run touching a fully transparent pixel is skipped, so the box comes out clean without `--scale`:

```text
box-black.png: transparent pixels stored as [0, 0, 0, 0], transitional_pixels 0.0, problems []
```

The same box with its transparent pixels stored as white had none on any version:

```text
box-white.png: transparent pixels stored as [255, 255, 255, 0], transitional_pixels 0.0, problems []
```

Since 0.6.1, `make` calls `aw.py pixel --scale 1` (its output is at native size), and artwright 0.4.1 does not fail blend pixels at a stated scale of 1 (it still reports their count; 0.4.1 counted 11.11% here):

```text
box-black.png with --scale 1: transitional_pixels 0.0, clean_pixel_art True, problems []
```

The sprite `make` wrote stores its transparent pixels the same way:

```text
out/mushroom.png: 792 transparent pixels, stored as [(0, 0, 0, 0)]
```

With an older pair (pixelwright 0.6.0, or artwright 0.4.0), or artwright 0.4.1 run by hand without `--scale`, read `problems` before changing a sprite: when the only problem is blend pixels and the sprite has a dark outline against transparency, the outline is the likely cause. The full recipe with orphans, thinning and a selective outline also passes with 0.6.1 and 0.4.1 and later; artwright reports 6 orphan pixels there without failing on them:

```text
      "clean_pixel_art": true,
      "problems": [],
      "near_duplicate_colour_pairs": 0,
      "orphans": {
        "count": 6,
```

The gates are no proof that the input was pixel art. The painted gradient (no grid, scale 1) reduced to 8 colours passed every make gate, artwright's included:

```text
  "gates": {
    "alpha_binary": true,
    "colours": 8,
    "colours_outside_palette": 0,
    "within_budget": true,
    "aw_pixel": {
      "clean_pixel_art": true,
      "problems": [],
      "near_duplicate_colour_pairs": 0,
      "orphans": {
        "count": 0,
        "first": []
      }
    }
  }
}
$ echo $?
0
```

`snap`'s scale of 1 is the warning there; see [Making pixel art](Making-Pixel-Art#snap-find-the-grid).

## Animation gates

| Field | Holds when |
|---|---|
| `rest_frame_identical` | the rest frame equals the still in every RGBA byte (`null` for a loop) |
| `changed_outside_mask` | 0 pixels change outside the tracks' regions |
| `alpha_changed_outside_alpha_regions` | 0 alpha values change outside regions marked `"alpha": true` |
| `new_colours` | 0 colours appear that are not the still's, `extraColours` or a track's declared colours |
| `noticeable` | the peak share of changed pixels is at least 8%, or the peak brightness change in the `focal` region is at least 40 |
| `loop_seam_ok` | loops only: the last-to-first jump changes no more pixels than the largest step inside |
| `pass` | all of the above |

`changed_share_per_frame` and `focal_mean_abs_luma_delta` are the per-frame numbers behind `noticeable`; `noticeable_thresholds` can be changed per brief or per animation (`"noticeable": {"share": 0.08, "luma": 40}`). `aw_pixel_frames` is artwright's frame check (`aw.py pixel --frames`), or `skipped`; it does not count toward `pass`.

A pulse too weak to see:

<!-- outputs: check -->
```json
{"use": {"frames": 6, "focal": "fire", "tracks": [
  {"effect": "pulse", "region": "fire", "hot": [255, 250, 220], "strength": 0.05,
   "curve": [0, 0.5, 1, 1, 0.5, 0]}]}}
```

```console
$ python pxw.py frames brief-weak.json out-weak
{
  "ok": false,
  "id": "forge",
  "gates": "out-weak/forge.gates.json",
  "animations": {
    "use": {
      "pass": false,
      "frames": 6,
      "rest_frame_identical": true,
      "changed_outside_mask": 0,
      "new_colours": 0,
      "noticeable": false,
      "sheet": "out-weak/forge-use-6f.png"
    }
  }
}
$ echo $?
1
```

A `use` animation whose first frame is already glowing, so the rest frame is not the still:

<!-- outputs: check -->
```json
{"use": {"frames": 6, "focal": "fire", "tracks": [
  {"effect": "pulse", "region": "fire", "hot": [255, 250, 220], "curve": [1, 1, 0.8, 0.5, 0.2, 0.1]}]}}
```

```console
$ python pxw.py frames brief-rest.json out-rest
{
  "ok": false,
  "id": "forge",
  "gates": "out-rest/forge.gates.json",
  "animations": {
    "use": {
      "pass": false,
      "frames": 6,
      "rest_frame_identical": false,
      "changed_outside_mask": 0,
      "new_colours": 0,
      "noticeable": true,
      "sheet": "out-rest/forge-use-6f.png"
    }
  }
}
$ echo $?
1
```

A smoke loop from the chimney that is too faint and does not close:

<!-- outputs: check -->
```json
{"smoke": {"frames": 8, "rest": "none", "focal": "sky", "tracks": [
  {"effect": "puffs", "region": "sky", "source": [21, 4], "bornFrames": [0, 4], "life": 8,
   "colours": [[214, 210, 220], [168, 164, 176]], "seed": 5}]}}
```

```text
  "changed_share_per_frame": [
    0.0082,
    0.0185,
    0.0226,
    0.0206,
    0.0267,
    0.0247,
    0.0309,
    0.0267
  ],
  "focal_mean_abs_luma_delta": [
    1.3,
    3.8,
    4.6,
    3.9,
    4.6,
    5.0,
    6.1,
    5.2
  ],
  "noticeable_thresholds": {
    "share": 0.08,
    "luma": 40
  },
  "noticeable": false,
  "loop_seam_changed": 17,
  "loop_seam_ok": false,
  "pass": false,
```

An effect name `frames` does not know stops before any frame is made:

<!-- outputs: check -->
```json
{"use": {"frames": 4, "tracks": [{"effect": "wobble", "region": "fire"}]}}
```

```console
$ python pxw.py frames brief-odd.json out-odd
{
  "ok": false,
  "error": "use: unknown effect(s) ['wobble']; known: ['arc', 'assemble', 'bands', 'bend', 'brighten', 'buildup', 'cart', 'darken', 'drone', 'dust', 'external', 'fill', 'glint', 'model_rotate', 'puffs', 'pulse', 'rotate', 'scroll', 'shift', 'site', 'sparks', 'spill']"
}
$ echo $?
1
```

## A check in CI

The reports are plain JSON, so a build can fail on them. This script reads every `.make.json` in two of the run's output folders:

```python
import json
import sys
from pathlib import Path

failed = []
for path in sorted(Path("out-set").glob("*.make.json")) + sorted(Path("out-budget").glob("*.make.json")):
    report = json.loads(path.read_text(encoding="utf-8"))
    if not report["ok"]:
        failed.append(path.as_posix())
print("failed:", failed or "none")
sys.exit(1 if failed else 0)
```

```console
$ python check_makes.py
failed: ['out-budget/mushroom.make.json']
$ echo $?
1
```

For animations, read `<id>.gates.json` the same way: each animation is a key holding `pass`.
