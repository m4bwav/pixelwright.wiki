Every release is a tag with a GitHub release and no files attached; `claude plugin install` takes the newest. The versions between two tags were never released on their own: 0.8.2 holds the changes of 0.7.1 to 0.8.1 too. The [CHANGELOG](https://github.com/m4bwav/pixelwright/blob/main/CHANGELOG.md) has every entry with its reason.

## Releases

| Tag | Date (UTC) | What changed |
|---|---|---|
| `v0.6.0` | 2026-10-24 | first public release; spritewright renamed, the make half added ([Coming from spritewright](Coming-From-Spritewright)) |
| `v0.6.1` | 2026-10-24 | `make` calls artwright with `--scale 1` ([Gates](Gates#artwrights-verdict)) |
| `v0.6.2` | 2026-10-24 | a missing input prints JSON, not a traceback; artwright is also looked for under `CLAUDE_CONFIG_DIR` |
| `v0.6.3` | 2026-10-25 | review page items `display: full` and `kind: info` |
| `v0.7.0` | 2026-10-25 | natural construction: `assemble` plan `"vocabulary": "natural"`, effect `site` |
| `v0.8.2` | 2026-10-26 | the versions below |
| `v0.8.3` | 2026-10-26 | natural plans can lay whole log courses and plank roofs board by board; plans without the new fields are unchanged |
| `v0.8.4` | 2026-10-26 | flicker motion matching; `flicker_at` format and fog caveats; image output unchanged |
| `v0.8.5` | 2026-10-28 | chimneys on the roof stay in the roof polygon |
| `v0.8.6` | 2026-10-29 | the pit build order for dug sites |
| `v0.8.7` | 2026-10-29 | a round scaffold for natural construction |
| `v0.8.8` | 2026-10-29 | review --link |
| `v0.8.9` | 2026-10-29 | a square scaffold for square buildings, lighter planking |
| `v0.8.10` | 2026-10-29 | adding a part to a still that already has strips |
| `v0.8.11` | 2026-10-30 | pit props only where they stand against the sky |
| `v0.8.12` | 2026-10-30 | `propGround: "clear"` for a fenced yard |
| `v0.8.13` | 2026-11-01 | props one at a time, `propGround` per prop |
| `v0.8.14` | 2026-11-01 | stone buildings and small structures (docs only) |
| `v0.8.15` | 2026-11-01 | fires lit last, stack mouths with their rim (docs only) |
| `v0.8.16` | 2026-11-02 | a still showing the working state gets a cold idle still (docs only) |
| `v0.8.17` | 2026-11-02 | a changed still re-makes every strip and review media resting on it (docs only) |
| `v0.8.18` | 2026-11-02 | fill a dark opening by fading its rim inward (docs only) |
| `v0.8.19` | 2026-11-02 | no scaffold on low or wide sites; buildings in a painted yard rise with the rim (docs only) |
| `v0.8.20` | 2026-11-03 | upgrade strips (`before`: the old level comes down, the new one rises) |
| `v0.8.21` | 2026-11-03 | upgrades build over the old level; the scaffold's back half stands behind it |
| `v0.8.22` | 2026-11-03 | an upgrade's back footing, string, post and plates stand behind the old building |
| `v0.8.23` | 2026-11-03 | learning on old-roof scraps in upgrade strips |
| `v0.9.0` | 2026-11-04 | pixel type reference from Arcade Game Typography |
| `v0.9.1` | 2026-11-04 | `roofFaces` frames a complex roof one face at a time |
| `v0.9.2` | 2026-11-05 | learnings consolidated, 83 active to 10 |
| `v0.10.0` | 2026-11-06 | `collapse` command for rubble, collapse and clear strips |
| `v0.10.1` | 2026-11-06 | `collapse` leaves a fenced yard open |
| `v0.10.2` | 2026-11-06 | `collapse` pit plans leave no dirt ghost of a fallen prop |
| `v0.11.0` | 2026-11-06 | `stack` on moving effects, `detached_pixels_late` on upgrades |
| `v0.12.0` | 2026-11-09 | `anim` cleans an image model's effect GIF into one sheet |
| `v0.13.0` | 2026-11-09 | `normals` writes normal maps for 2D lights |
| `v0.13.1` | 2026-11-09 | character actions from a video model (docs) |
| `v0.13.2` | 2026-11-09 | code-drawn route and craft rules (docs) |
| `v0.13.3` | 2026-11-09 | explosion pattern and engine game-feel layers (docs) |
| `v0.14.0` | 2026-11-10 | `pxw.py breathe` sleep loop from a prone frame |
| `v0.15.0` | 2026-11-10 | `pxw.py anim --sheet RxC` cuts one model sprite sheet into frames |
| `v0.16.0` | 2026-11-11 | `pxw.py fit` console tile and colour budgets, `gameboy` palette |
| `v0.17.0` | 2026-11-12 | `pxw.py pad`/`unpad` for edit models, `pxw.py dirs` ring-sheet cutter |
| `v0.18.0` | 2026-11-12 | `pxw.py dirs --grid 2x2` and the Klein 4B spritesheet LoRA route |
| `v0.19.0` | 2026-11-12 | `pxw.py font` (atlas to TTF) and the Ref2Font route row |
| `v0.19.1` | 2026-11-13 | pose from a mannequin render (Qwen-Image-Edit-2511, AnyPose fix) |
| `v0.19.2` | 2026-11-14 | raised descenders or a taller cell for lowercase pixel type |
| `v0.19.3` | 2026-11-17 | code-drawn cost baseline; skeletal-sprite route noted |
| `v0.20.0` | 2026-11-17 | `anim --slots` (ten characters from one clip) and the `overlap` gate |
| `v0.21.0` | 2026-11-17 | walk/combat sheet route and `dirs --grid 6x4` |
| `v0.21.1` | 2026-11-17 | non-square output cells note for pixel type |
| `v0.22.0` | 2026-11-18 | `pxw.py shadow` (drop shadow + feet anchor) and the colour-match note |
| `v0.23.0` | 2026-11-19 | RotSprite rotate, FS dither, ramps, palette sort, tilesets, sheet tags, thick outlines, onion skin |
| `v0.24.0` | 2026-11-19 | sparks bounce off a floor; pixelfx hand-off |
| `v0.25.0` | 2026-11-19 | elastic grid snap, Atkinson dither, sprite stack, colour cycle |
| `v0.27.0` | 2026-11-19 | cadence_mixed, contact and sound frames, Williams timing rules |
| `v0.28.0` | 2026-11-20 | action-inputs, first/last-frame stills on a floor strip |
| `v0.29.0` | 2026-11-20 | chroma key with spill clamp in `pxw.py bg` |
| `v0.30.0` | 2026-11-21 | dead_hold, cycle_same_silhouette, sound_before_contact; in-between ladder |
| `v0.31.0` | 2026-11-21 | rigid_shape_drift (report-only) |
| `v0.33.0` | 2026-12-02 | anim --light-layer and fxcheck (effect sheets) |
| `v0.34.0` | 2026-12-02 | aseprite export, iso tiles, doctor without numpy |
| `v0.35.0` | 2026-12-02 | fxcheck wisps and hold endings, tail and centre reports |
| `v0.36.0` | 2026-12-02 | pxw.py locality and unpad --before/--edit (edit locality gate); pxw.py gait and anim --ground-speed (walk speed from the contact foot); loop period (lag profile) for anim --find-loop and pxw.py loop; anim --hold (temporal palette hysteresis) |
| `v0.37.0` | 2026-12-02 | pxw.py pixelize (flat lineless master to pixel art by majority vote) |
| `v0.37.1` | 2026-12-02 | pixelfx ready-made effects as the first FX route |
| `v0.38.0` | 2026-12-02 | pxw.py pad --beside (new cast member at the master's pixel size) |
| `v0.39.0` | 2026-12-03 | pxw.py carve (four views to slices), stack --squash and --outline |
| `v0.40.0` | 2026-12-03 | pxw.py nineslice (9-slice margins gate and stretched preview) |
| `v0.41.0` | 2026-12-03 | sprite-gen harvest: measured key, run-length pitch, loop gate, idle breath |
| `v1.0.0` | 2026-12-03 | first stable release: formats frozen until 2.0; `loopcheck` on a folder skips a strip saved beside the frames and reads `f_10` after `f_9` |
| `v1.1.0` to `v1.41.2` | 2026-12-03 to 2026-12-23 | see the [releases](https://github.com/m4bwav/pixelwright/releases) |
| `v1.42.0` | 2026-12-24 | `layers`, and several layers in one file for `aseprite` ([Aseprite](Aseprite#write-several-layers)) |
| `v1.43.0` | 2026-12-25 | `tilecheck`, `tilevary`, `tilelay` ([Tile families](Recipes#tile-families-ground-without-a-visible-grid)) |
| `v1.44.0` | 2026-12-25 | `halo`, `motion` ([Check a cut-out and a strip](Recipes#check-a-cut-out-and-a-strip)) |
| `v1.45.0` | 2026-12-25 | `items` ([Many icons from one sheet](Recipes#many-icons-from-one-sheet)); `halo --fix` exits 1 when the rim is still there |
| `v1.46.0`, `v1.46.1` | 2026-12-25 | `snap` finds the grid of blurred, compressed and wide enlargements ([Rescue](Recipes#rescue-a-blurred-or-compressed-enlargement)) and takes the middle of each cell. Results change where the two detectors disagree; `--detector coherence` gives the old ones |
| `v1.47.0` | 2026-12-25 | `bg` clears a painted transparency checkerboard ([Recipe](Recipes#remove-a-painted-checkerboard)) |
| `v1.48.0`, `v1.48.1` | 2026-12-25 | `palette --reduce cluster`; an unknown `reduce` in a recipe is now an error; `snap` finds the grid behind a few big shapes |
| `v1.48.2` | 2026-12-25 | `snap` returns finished sprites unchanged ([Recipe](Recipes#finished-sprites-stay-as-they-are)) |
| `v1.49.0` | 2026-12-25 | `rendersheet` ([A 3D model in every direction](Recipes#a-3d-model-in-every-direction)) |
| `v1.49.1` | 2026-12-25 | `snap` finds the size of plain drawings after a smooth enlargement ([Recipe](Recipes#rescue-a-blurred-or-compressed-enlargement)) |
| `v1.50.0` | 2026-12-25 | `snap` reads grids that wave or drift; it takes about twice as long ([Recipe](Recipes#a-grid-that-bends)) |
| `v1.50.1` | 2026-12-25 | `halo` finds and removes rims two pixels wide ([Recipe](Recipes#check-a-cut-out-and-a-strip)); `tilecheck` calls fewer false seams on flat tiles; `tilevary --keep-colours` keeps the ground ([Recipe](Recipes#tile-families-ground-without-a-visible-grid)) |
| `v1.51.0` | 2026-12-25 | `uikit` ([One template, many skins](Recipes#one-template-many-skins)) |
| `v1.52.0` | 2026-12-25 | `hextile` ([Hexagon tiles](Recipes#hexagon-tiles)) |
| `v1.53.0` | 2026-12-25 | `swap --step` keeps to the material, so its output changes; `--by colour` gives the old one ([One step lighter or darker](Recipes#one-step-lighter-or-darker)) |
| `v1.54.0` | 2026-12-25 | `normals --materials`: glow, roughness and metal ([What glows and what shines](Recipes#what-glows-and-what-shines)) |
| `v1.54.1` | 2026-12-25 | Notes on 3D models beside painted sprites; no command changes |
| `v1.54.2` | 2026-12-25 | `snap` and `make` leave sheets of repeated parts at their size ([Sheets of frames](Recipes#sheets-of-frames)) |
| `v1.54.3` | 2026-12-25 | A wrong line in a palette file is named; a byte order mark costs no colour ([Palettes](Palettes)) |
| `v1.54.4` | 2026-12-26 | A single plain sprite keeps its size in `snap` ([Recipes](Recipes#one-plain-sprite)); the right light style for glow in Unity |

What 0.8.2 holds, from the CHANGELOG:

| Version | Change | Opt-in? |
|---|---|---|
| 0.7.1 | skill advice: a natural plan needs a roof of a different material than the walls | docs only |
| 0.7.2 | `site` lines clipped to the finished silhouette (`clip: false` for the old lines); `drawn_outside_silhouette` in every animation's gates, failing `site` animations above 0 | clipping is the new default for `site` |
| 0.7.3 | skill advice: trace natural roofs on a grid; put shared loops out of step with a random hold on frame 0 | docs only |
| 0.8.0 | `snap` tests its grid against chance | **no: changes default output** |
| 0.8.0 | `background.holes` (`bg --holes`), `dither.space: linear` and `dither.max_step` (`--dither-space`, `--max-step`), `clean.corners` (`--corners`), `fog`, the `swap` command, `model_rotate`'s `filter: box` | yes |
| 0.8.1 | `flicker_pixels` and `flicker_at` in the gates (failing only with `max_flicker_pixels`), `cadence_uneven`, `arc`'s `perfect` | reports only; `perfect` yes |
| 0.8.2 | skill advice: open-sided buildings take the ordinary natural plan | docs only |

## Upgrading from 0.7.0 to 0.8.2

The wiki's program ran every case on these pages with 0.8.2, and the smooth-render `snap` case with 0.7.0 as well. Against the 0.7.0 outputs saved on 2026-10-24, these were the differences:

- **`snap` on images with few edges.** A smooth JPEG render that 0.7.0 snapped at scale 57 into a 13x13 image now comes back at scale 1, unchanged ([Making pixel art](Making-Pixel-Art#too-few-edges-to-be-a-grid)). Every render with a real grid on these pages snapped exactly as before. If a recipe relied on detection for a soft image that is pixel art after all, give the scale: `"snap": {"scale": S, "offset": [X, Y]}`.
- **New report fields.** The background step prints `enclosed_cleared` (0 unless `holes` is set), in `bg` and in every `make` report. Each animation's gates add `drawn_outside_silhouette` and `flicker_pixels` (with `flicker_at` when there are any), and `cadence_uneven` when it applies. A script that compares whole reports will see them; one that reads `ok` and `pass` will not. On these pages they changed no `pass`: the forge's animations passed and failed as in 0.7.0.
- **Help text.** `swap` is in the command list, and `palette --help` shows `--dither-space` and `--max-step`, so the usage text runs to more lines.
- **The same.** Every sprite, sheet and number on these pages other than those fields and versions, and the three pictures on [Home](Home), [Making pixel art](Making-Pixel-Art) and [Animating a sprite](Animating-A-Sprite) (byte for byte). The CHANGELOG says the same of default outputs on random images for every dither pattern, and that sheets and frames from 0.8.1 match 0.8.0.

`site` animations built with 0.7.0 draw fewer construction lines in 0.8.2 and can now fail on `drawn_outside_silhouette`; that was not run for this wiki (no `site` case). Add `"clip": false` to the track to keep the 0.7.0 frames.

## Upgrading from 0.8.2 to 0.8.3

Natural construction plans can set `"walls": "logs"` with a `course` size in pixels, and `"roofOrder": "boards"` with a `board` size. Whole log courses grow from the front corner out; roof boards are laid side by side from the front rake, each whole from eave to ridge. Plans without these fields are unchanged. This comes from the source and CHANGELOG; the wiki's examples do not use the options.

## Upgrading from 0.8.3 to 0.8.4

The flicker gate now matches a travelling pixel through three frames even when its step exceeds 1 px. Incoming and outgoing steps may differ by 1 px. Over transparent sky the match uses alpha so a spark may change colour; over opaque art it uses RGBA. `flicker_pixels` and its `flicker_at` sample may shrink. An animation capped with `max_flicker_pixels` may now pass without changing a pixel in the sheet.

`flicker_at` keeps the same format: up to 8 unique `[x, y]` pairs in row order, with no frame index. The docs now say this explicitly. Motion matching is a heuristic; unmatched motion and intentional blinks can still count.

Fog output is unchanged. The recipe now warns that a high amount with a sparse palette can reduce every opaque pixel to one colour while the gates still pass. Inspect the result, lower the amount or choose a palette with more steps near the air colour.

## Upgrading from 0.8.4 to 1.0.0

Almost everything added since 0.8.4 is a new command or an opt-in option; recipes and briefs written for 0.8.4 still run. These defaults changed, from the CHANGELOG (not re-run for this wiki):

- **`snap` when no grid is found** (0.41.0): it now falls back to the modal same-colour run length (`--pitch-fallback runlen`, the default) instead of giving up at scale 1. A soft render that 0.8.4 left alone may now be downscaled; pass `--scale 1` to keep it. Since 1.48.2 it leaves an image with detail one pixel wide alone, and no longer takes runs under 3 px.
- **`loop_seam_ok`** (0.41.0): a loop now also fails when the seam is more than twice the median step or any frame jumps (flow-off of 3 or more). The old rule is still reported as `loop_seam_ok_max`.
- **`anim --find-loop`** (0.36.0, 0.41.0): it picks whole cycles first and, since 0.41.0, matches velocity as well as position, so the window it picks can change.
- **`loopcheck` on a folder** (1.0.0): frames are read in natural order and a file of another size (the strip `idle-breathe` saves beside its frames) is skipped; 0.41.0 crashed on that folder.

## Upgrading in Claude Code

```sh
claude plugin marketplace update pixelwright
claude plugin update pixelwright@pixelwright
```

Both commands are listed by `claude plugin --help` and `claude plugin marketplace --help` in Claude Code 2.1.281; neither was run for this wiki, which installed 0.8.2 fresh into an empty configuration folder ([Getting started](Getting-Started)). `claude plugin update` says a restart is needed to apply it. Check the version afterwards with `python pxw.py --version`.
