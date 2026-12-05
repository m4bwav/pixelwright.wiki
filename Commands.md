`pxw.py` has 47 commands in 1.0.0. The tables below cover the 18 that 0.8.4 had, in depth; [Added after 0.8.4](#added-after-084) lists the other 29 with their arguments. Each prints one JSON object on stdout (indented two spaces), except `review`, which prints one line of JSON and then serves until stopped, and `--version`, which prints the version.

```console
$ python pxw.py --help
usage: pxw.py [-h] [--version]
              {make,snap,bg,palette,clean,swap,ramp,crop,tile,fit,pad,unpad,locality,action-inputs,dirs,font,rotate,stack,carve,tileset,palettes,frames,grid,mask,buildup,assemble,collapse,contact,breathe,idle-breathe,anim,loop,loopcheck,gait,fxcheck,nineslice,overlap,shadow,normals,pack,aseprite,iso,pixelize,tells,atlas,review,doctor} ...

pxw.py (pixelwright): real pixel art made from a render, and sprite animation
made in code from a still.

positional arguments:
  {make,snap,bg,palette,clean,swap,ramp,crop,tile,fit,pad,unpad,locality,action-inputs,dirs,font,rotate,stack,carve,tileset,palettes,frames,grid,mask,buildup,assemble,collapse,contact,breathe,idle-breathe,anim,loop,loopcheck,gait,fxcheck,nineslice,overlap,shadow,normals,pack,aseprite,iso,pixelize,tells,atlas,review,doctor}
    ramp                hue-shifted colour ramp from a base colour, or check a
                        ramp for chalky lights
    pad                 sprite into an edit model's canvas at an integer
                        scale, box in a sidecar
    unpad               crop the pad box from an edited canvas and box-
                        downscale
    locality            before/after gate: an image edit changed only inside
                        its edit boxes
    action-inputs       first/last-frame stills on a floor strip for an i2v
                        character action
    dirs                cut a 3x3 eight-direction ring, a 2x2 four-view sheet
                        or a 6x4 walk/attack/hurt sheet into frames, gated
    font                atlas sheet (one character per grid cell) to a TTF,
                        empty cells reported
    rotate              rotate pixel art without new colours (RotSprite or
                        nearest)
    stack               sprite stack: slices (bottom first) to a sheet of N
                        turned angles
    carve               four orthographic views (TOP, SIDE, FRONT, BACK) to a
                        slice strip (visual hull)
    tileset             dedupe cells (flip-aware) to tiles.png + tilemap.json
    breathe             sleep loop from a prone (death) frame: breathing + z
    idle-breathe        standing idle breath from one still: chest rows widen,
                        head and legs fixed
    anim                animated GIF/frames from an image model -> one grid,
                        one palette, pinned sheet
    loop                cycle period (lag profile) and whole-cycle loop window
                        of aligned frames
    loopcheck           loop gate: seam over the median step, jump frames
                        (flow-off >= 3), jolt
    gait                ground speed of a walk-in-place cycle from its contact
                        foot
    fxcheck             effect sheet gates: one-shot ends empty, no edge
                        clipping, dup/empty frames, loop seam
    nineslice           9-slice gate: margins whose middle strips repeat
                        exactly, stretched preview
    overlap             silhouette-overlap gate: repaint outline vs its guide
                        render (IoU)
    shadow              drop-shadow sprite + feet anchor JSON (Phaser, Godot,
                        Unity) for a 2D prop
    normals             normal map for 2D lights from a sprite, sheet or GIF
    aseprite            frames (or one strip with --sheet W) to a tagged
                        .aseprite file; no frames = summarise OUT
    iso                 square top-down texture to a 2:1 isometric diamond
                        tile, no new colours
    pixelize            flat lineless hi-res art to pixel art: source palette,
                        majority vote per cell, no blends
    tells               generated-art tells: speckle share, even detail, exact
                        mirror (native scale)
    atlas               mixed-size sprites shelf-packed into pages +
                        TexturePacker hash JSON, edges extruded

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
$ echo $?
0
```

Every command's JSON starts with `ok`, and a command that writes a file also prints `out`; the tables leave those two out. `--help` after a command lists its arguments, with no description of the command:

```console
$ python pxw.py snap --help
usage: pxw.py snap [-h] [--scale SCALE] [--offset OFFSET] [--max MAX]
                   input out

positional arguments:
  input
  out

options:
  -h, --help       show this help message and exit
  --scale SCALE
  --offset OFFSET  X,Y of the first block edge, with --scale
  --max MAX
$ echo $?
0
```

## Make commands

| Command | Arguments and options | Prints |
|---|---|---|
| `make` | `<recipe.json> <outdir>` `[--root DIR]` (paths in the recipe are relative to it, default `.`) `[--no-aw]` | `ok`, `id`, `out`, `preview`, `size`, `steps` (each step's numbers), `gates`; for several sprites, `ok` and `sprites` |
| `snap` | `<in> <out>` `[--scale S]` `[--offset X,Y]` `[--max 64]` | `scale`, `offset`, `native`, `uniform_blocks`, `detected`, `coherence` (`null` when you gave the scale; left out when no grid was found) |
| `bg` | `<in> <out>` `[--colour auto or R,G,B]` `[--tol 40]` `[--holes N]` (since 0.8.0) | `colour`, `cleared`, `enclosed_cleared` (since 0.8.0), and `note` when the border was already transparent |
| `palette` | `<in> <out>` with exactly one of `--palette P` and `--colours N`; `[--dither bayer2, bayer4 or bayer8]` `[--dither-space srgb or linear]` `[--max-step L]` (both since 0.8.0) `[--gpl OUT]` | `palette` (hex), `used`, `before` |
| `clean` | `<in> <out>` `[--alpha 128]` `[--orphans]` `[--thin]` `[--corners]` (since 0.8.0) `[--outline auto, selective or R,G,B]` `[--light top-left, top-right, top or none]` | `colours`, and `orphans_fixed`, `doubles_thinned`, `outlined`, `corners_fixed` for the steps that ran |
| `swap` (since 0.8.0) | `<in.png or folder> <out.png or folder>` with `--map map.json`, or `--from a.gpl --to b.gpl` (any palette file) | `out` (a list), `mapped`, `unmapped`, `note`; exit 1 when a colour is unmapped |
| `crop` | `<in> <out>` `[--pad 0]` `[--size pow2 or WxH]` `[--anchor bottom or centre]` | `sprite`, `canvas`, `at` |
| `tile` | `<in> <out>` `[--band N]` (default a quarter of the shorter side) | `seam_ratio_before`, `seam_ratio`, `new_colours` |
| `palettes` | none | the built-in palettes and their sizes, and what else `--palette` takes |

Examples of each: [Making pixel art](Making-Pixel-Art) and [Palettes](Palettes).

## Animation commands

| Command | Arguments and options | Prints |
|---|---|---|
| `frames` | `<brief.json> <outdir>` `[--root DIR]` `[--only NAME]` `[--no-aw]` | `ok`, `id`, `gates` (the gates file), and per animation `pass`, `frames`, `rest_frame_identical`, `changed_outside_mask`, `new_colours`, `noticeable`, `sheet` |
| `grid` | `<image> <out.png>` `[--zoom 8]` `[--step 8]` | `out`, `size`, `zoom` |
| `mask` | `<brief.json> <out.png>` `[--root DIR]` `[--zoom 4]` | `pixels_per_region`, `empty_regions` |
| `buildup` | `<brief.json> <out.json>` `[--anim place]` `[--frames 6]` | `anim`, `frames`, `buildup_frames` |
| `assemble` | `<brief.json> <out.json> --plan plan.json` `[--anim place]` `[--root DIR]` | `anim`, `frames`, `assemble_frames`, `uncovered_pixels`, `empty_parts`, `steps_ending_after_assembly` |
| `contact` | `<sheet.png> <out.png> --frames N` `[--per 5]` `[--zoom 3]` | `frames`, `frame_size` |
| `pack` | `<out.png> <frame.png>...` | `frames`, `frame_size` |
| `review` | `<dir>` `[--port 8765]` `[--extra items.json]` `[--print-page]` | `url`, `picks`, then serves on 127.0.0.1 |

Examples of each: [Animating a sprite](Animating-A-Sprite).

## Both

`doctor` takes nothing and prints `version`, `python`, `numpy`, `pillow`, `missing`, `aw` and `effects` ([Getting started](Getting-Started#check-the-set-up)). `--version` prints the version alone.

## Added after 0.8.4

Each prints one JSON object and exits 1 when its gate fails, like the rest. `python pxw.py <command> --help` lists the arguments; the [CHANGELOG](https://github.com/m4bwav/pixelwright/blob/main/CHANGELOG.md) says when each arrived and why. Several are shown end to end on [Recipes](Recipes).

| Command | What it does | Arguments |
|---|---|---|
| `collapse` | rubble, collapse and clear strips from a still and a pit plan | `--name NAME [--frames FRAMES] [--seed SEED] [--clear-to CLEAR_TO] still plan outdir` |
| `fit` | console budgets: unique tiles and colours per cell for Game Boy (`gb`) or NES; exits 1 with `cells_over` | `[--target {gb,nes}] [--cell CELL] [--tiles TILES] [--colours COLOURS] [--area AREA] [--flip] input` |
| `ramp` | hue-shifted colour ramp from a base colour, or check a ramp for chalky lights | `[--base BASE] [--check CHECK] [--steps STEPS] [--shift SHIFT] [--ratio RATIO] [--top TOP] [--gpl GPL]` |
| `pad` | sprite into an edit model's canvas at an integer scale, box in a sidecar | `[--canvas CANVAS] [--margin MARGIN] [--border BORDER] [--box BOX] [--beside] input out` |
| `unpad` | crop the pad box from an edited canvas and box- downscale | `--box BOX [--tol TOL] [--before BEFORE] [--edit EDIT] [--threshold THRESHOLD] [--max-changed MAX_CHANGED] [--max-mae MAX_MAE] input out` |
| `locality` | before/after gate: an image edit changed only inside its edit boxes | `[--box BOX] [--edit EDIT] [--protect PROTECT] [--margin MARGIN] [--threshold THRESHOLD] [--max-changed MAX_CHANGED] [--max-mae MAX_MAE] [--max-component MAX_COMPONENT] [--diff DIFF] before after` |
| `action-inputs` | first/last-frame stills on a floor strip for an i2v character action | `[--last LAST] [--name NAME] [--size SIZE] [--multiple MULTIPLE] [--fill FILL] [--ground GROUND] [--strip STRIP] [--bg BG] [--floor FLOOR] [--shade SHADE] [--tol TOL] [--max-overlap MAX_OVERLAP] input outdir` |
| `dirs` | cut a 3x3 eight-direction ring, a 2x2 four-view sheet or a 6x4 walk/attack/hurt sheet into frames, gated | `[--grid {3x3,2x2,6x4}] [--names NAMES] [--repeat REPEAT] [--bg BG] [--tol TOL] input outdir` |
| `font` | atlas sheet (one character per grid cell) to a TTF, empty cells reported | `--grid GRID --chars CHARS [--px PX] [--baseline BASELINE] [--mono] [--gap GAP] [--fill FILL] [--name NAME] [--bg BG] [--tol TOL] input out` |
| `rotate` | rotate pixel art without new colours (RotSprite or nearest) | `--deg DEG [--pivot PIVOT] [--method {rotsprite,nearest}] input out` |
| `stack` | sprite stack: slices (bottom first) to a sheet of N turned angles | `[--angles ANGLES] [--shift SHIFT] [--method {nearest,rotsprite}] [--count COUNT] [--gif GIF] [--ms MS] [--squash SQUASH] [--outline OUTLINE] input out` |
| `carve` | four orthographic views (TOP, SIDE, FRONT, BACK) to a slice strip (visual hull) | `[--slices SLICES] [--round] [--side-nose {left,right}] [--bg-tol BG_TOL] input out` |
| `tileset` | dedupe cells (flip-aware) to tiles.png + tilemap.json | `[--cell CELL] [--flip] [--columns COLUMNS] input outdir` |
| `breathe` | sleep loop from a prone (death) frame: breathing + z | `[--frame-size FRAME_SIZE] [--pick PICK] [--scrub SCRUB] [--rise RISE] [--frames FRAMES] [--head {left,right}] [--no-z] [--fps FPS] [--name NAME] prone outdir` |
| `idle-breathe` | standing idle breath from one still: chest rows widen, head and legs fixed | `[--frames FRAMES] [--gain GAIN] [--neck-row NECK_ROW] [--chest-row CHEST_ROW] [--hip-row HIP_ROW] [--axis-x AXIS_X] [--name NAME] still outdir` |
| `anim` | animated GIF/frames from an image model -> one grid, one palette, pinned sheet | `[--name NAME] [--key KEY] [--tol TOL] [--neutral-greys] [--grey-chroma GREY_CHROMA] [--keep-spill] [--fringe FRINGE] [--scale SCALE] [--max MAX] [--colours COLOURS] [--palette PALETTE] [--max-extra MAX_EXTRA] [--accent ACCENT] [--accent-min ACCENT_MIN] [--anchor {bottom,none}] [--only ONLY] [--sheet SHEET] [--sheet-cut {gutter,equal}] [--zoom ZOOM] [--extrude EXTRUDE] [--tag TAG] [--sort {luma,hue,sat,val}] [--slots SLOTS] [--align-feet] [--find-loop] [--loop-min LOOP_MIN] [--ground-speed] [--fps FPS] [--period-min PERIOD_MIN] [--period-max PERIOD_MAX] [--slot-height SLOT_HEIGHT] [--light-layer] [--hold [HOLD]] [--alpha-band ALPHA_BAND] [--hold-once] [--light-steps LIGHT_STEPS] [--light-floor LIGHT_FLOOR] [--hue-tol HUE_TOL] [--max-jitter MAX_JITTER] [--max-overlap MAX_OVERLAP] inputs [inputs ...] outdir` |
| `loop` | cycle period (lag profile) and whole-cycle loop window of aligned frames | `[--frame-width FRAME_WIDTH] [--min MIN] [--max MAX] input` |
| `loopcheck` | loop gate: seam over the median step, jump frames (flow-off >= 3), jolt | `[--frame-width FRAME_WIDTH] [--find-loop] [--loop-min LOOP_MIN] input` |
| `gait` | ground speed of a walk-in-place cycle from its contact foot | `[--frame-width FRAME_WIDTH] [--fps FPS] [--feet-row FEET_ROW] [--facing {auto,left,right}] [--pole-width POLE_WIDTH] input` |
| `fxcheck` | effect sheet gates: one-shot ends empty, no edge clipping, dup/empty frames, loop seam | `[--loop] [--hold] [--wisps [WISPS]] sheet` |
| `nineslice` | 9-slice gate: margins whose middle strips repeat exactly, stretched preview | `[--margins MARGINS] [--size SIZE] [--out OUT] input` |
| `overlap` | silhouette-overlap gate: repaint outline vs its guide render (IoU) | `[--warn WARN] [--fail FAIL] [--tol TOL] guide repaints [repaints ...]` |
| `shadow` | drop-shadow sprite + feet anchor JSON (Phaser, Godot, Unity) for a 2D prop | `[--name NAME] [--guide GUIDE] [--style {soft,pixel}] [--shape {ellipse,cast}] [--base BASE] [--width WIDTH] [--squash SQUASH] [--shear SHEAR] [--offset OFFSET] [--blur BLUR] [--opacity OPACITY] [--color COLOR] [--tol TOL] input outdir` |
| `normals` | normal map for 2D lights from a sprite, sheet or GIF | `[--name NAME] [--frame-size FRAME_SIZE] [--green-down] [--strength STRENGTH] [--shape SHAPE] [--detail DETAIL] [--relit] [--zoom ZOOM] input outdir` |
| `aseprite` | frames (or one strip with --sheet W) to a tagged .aseprite file; no frames = summarise OUT | `[--sheet SHEET] [--duration DURATION] [--tag TAG] out [frames ...]` |
| `iso` | square top-down texture to a 2:1 isometric diamond tile, no new colours | `[--scale {1,2,3,4}] inp out` |
| `pixelize` | flat lineless hi-res art to pixel art: source palette, majority vote per cell, no blends | `--height HEIGHT [--colours COLOURS] [--coverage COVERAGE] [--bg-tol BG_TOL] [--outline OUTLINE] [--seed SEED] inp out` |
| `tells` | generated-art tells: speckle share, even detail, exact mirror (native scale) | `[--tile TILE] [--json] inp` |
| `atlas` | mixed-size sprites shelf-packed into pages + TexturePacker hash JSON, edges extruded | `[--max MAX] [--pad PAD] [--extrude EXTRUDE] out images [images ...]` |
| `tutorial` (since 1.4.0) | animated tutorial card GIF, still and report from a JSON spec, for a README or wiki ([Tutorial cards](Tutorial-Cards)) | `[--name NAME] [--scale 2] [--ms 100] [--max-frames 240] [--still N] spec outdir` |

## Exit codes

| Code | When | Stream |
|---|---|---|
| 0 | the command ran and every check held | JSON on stdout |
| 1 | a gate or check failed (`"ok": false` with the numbers), the command refused (`"ok": false` with an `error`), or an input file is missing or unreadable (since 0.6.2; 0.6.0 and 0.6.1 printed Python's traceback on stderr) | JSON on stdout |
| 2 | the argument parser refused the command line: its usage text | stderr |
| 2 | `palette` with both or neither of `--palette` and `--colours`; `swap` with neither `--map` nor both `--from` and `--to` (from the source; not run) | JSON on stdout |

The program counted each stream for five of these cases:

```text
python pxw.py: exit 2, stdout 0 lines, stderr 3 lines
python pxw.py palette cleared.png x.png --palette pico-8 --dither floyd: exit 2, stdout 0 lines, stderr 6 lines
python pxw.py palette cleared.png x.png --palette pico-8 --colours 6: exit 2, stdout 4 lines, stderr 0 lines
python pxw.py crop clean.png tiny.png --size 16x16: exit 1, stdout 4 lines, stderr 0 lines
python pxw.py snap nothing.png x.png: exit 1, stdout 4 lines, stderr 0 lines
```

A refusal:

```console
$ python pxw.py crop clean.png tiny.png --size 16x16
{
  "ok": false,
  "error": "sprite is 20x19 (+0 pad); it does not fit 16x16"
}
$ echo $?
1
```

A missing input file:

```console
$ python pxw.py snap nothing.png x.png
{
  "ok": false,
  "error": "FileNotFoundError: [Errno 2] No such file or directory: 'nothing.png'"
}
$ echo $?
1
```

No command at all:

```console
$ python pxw.py
usage: pxw.py [-h] [--version]
              {make,snap,bg,palette,clean,swap,crop,tile,palettes,frames,grid,mask,buildup,assemble,contact,pack,review,doctor} ...
pxw.py: error: the following arguments are required: cmd
$ echo $?
2
```

Only `snap` was run with a missing file. From the source: `frames` and `assemble` name a still they cannot read as `brief or still unreadable: ...`; since 0.6.2 every other missing or unreadable file reaches the catch-all in `main`, which prints the error's type and message as above.

## Every refusal the run printed

| Command | Message |
|---|---|
| `crop`, `make` | `sprite is 20x19 (+0 pad); it does not fit 16x16` |
| `palette` | `give exactly one of --palette and --colours` (exit 2) |
| `palette`, `make` | `palette not found: sweetie-16 (built-in: pico-8)` |
| `pack` | `frames differ in size: [(12, 12), (32, 32)]` |
| `swap` | exit 1 with `unmapped` listing the colours the map left out ([Making pixel art](Making-Pixel-Art#swap-recolour-a-finished-sprite)) |
| `frames` | `use: unknown effect(s) ['wobble']; known: [...]` (the list is every effect `doctor` names) |
| `review` | `port 8799 is in use; stop the server on it or pick another port` |

The `palette not found` row for `make` comes from the source: `make` loads named palettes with the same function. Not run.
