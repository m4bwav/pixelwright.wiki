Ten effects pixelwright makes from one still sprite, each shown as it comes out. Every sprite here is drawn in code and every effect is a `pxw.py` command, so the whole page is rebuilt by one script: `python .github/make_effects.py ../pixelwright.wiki/images/effects`. Built with pxw.py 1.14.1 on 2026-12-05. `pxw.py` stands for `skills/pixelwright/scripts/pxw.py`.

None of these add colours the sprite did not already have (except the shine band and the flash palette, which are one chosen colour or set). That is the point: the effects drop into a palette-locked game without repainting.

| | | |
|:-:|:-:|:-:|
| [![Hit flash](images/effects/hit-flash.gif)](#1-hit-flash) | [![Shine sweep](images/effects/shine-sweep.gif)](#2-shine-sweep) | [![Glitch](images/effects/glitch.gif)](#3-glitch) |
| [Hit flash](#1-hit-flash) | [Shine sweep](#2-shine-sweep) | [Glitch](#3-glitch) |
| [![Idle breathe](images/effects/idle-breathe.gif)](#4-idle-breathing) | [![Sprite stack](images/effects/sprite-stack.gif)](#5-sprite-stack-turn) | [![RotSprite spin](images/effects/rotsprite-spin.gif)](#6-rotsprite-spin) |
| [Idle breathing](#4-idle-breathing) | [Sprite stack turn](#5-sprite-stack-turn) | [RotSprite spin](#6-rotsprite-spin) |
| [![Normal map light](images/effects/normal-map-light.gif)](#7-normal-map-lighting) | [![Palette swaps](images/effects/palette-swaps.gif)](#8-palette-swaps) | [![Parallax](images/effects/parallax.gif)](#9-parallax-loop) |
| [Normal-map lighting](#7-normal-map-lighting) | [Palette swaps](#8-palette-swaps) | [Parallax loop](#9-parallax-loop) |

And one more, wider: [a model's effect GIF, cleaned](#10-a-models-effect-gif-cleaned).

## 1. Hit flash

![A green slime flashes red, then pale, when hit](images/effects/hit-flash.gif)

```
pxw.py flash slime.png flash --red
```

Two frames: the sprite mapped onto a target palette and its inverse, by lightness rank, so the shape and shading survive. `--to player.png` takes the target colours from another sprite instead of the built-in red set.

## 2. Shine sweep

![A blue gem flashes white, then a slanted highlight sweeps across it](images/effects/shine-sweep.gif)

```
pxw.py shine gem.png shine --frames 6 --width 2 --flash --name gem
```

A slanted band crosses only the opaque pixels; the sheet starts and ends on the rest frame so it loops. The JSON reports `new_colours` and `changed_outside: 0`. Good for pickups, buttons and "this item is rare".

## 3. Glitch

![A knight corrupts, scrambles, blinks out and snaps back](images/effects/glitch.gif)

```
pxw.py glitch knight.png glitch --frames 10 --amount 3 --seed 4 --name knight
```

Strip shifts, a V-sync bar, scanlines, a noise frame and a blank frame, planned in a loop that starts and ends still. All from the sprite's own colours; `--seed` makes it repeatable.

## 4. Idle breathing

![A knight's chest rises and falls; head and feet stay put](images/effects/idle-breathe.gif)

```
pxw.py idle-breathe knight.png idle --frames 8 --neck-row 8 --chest-row 11 --hip-row 15 --name knight
```

The chest rows widen and the head rides up a pixel while the feet stay pinned. One still in, a game-ready idle loop out. Its sibling `breathe` makes a sleeping loop from a lying-down frame.

## 5. Sprite stack turn

![A little red-roofed cottage turns in place, seen from above at an angle](images/effects/sprite-stack.gif)

```
pxw.py stack house.png stack.png --angles 24 --count 10 --squash 0.75 --outline 281c24 --gif turn.gif
```

Ten flat 14×14 slices, bottom first, stacked into a pseudo-3D prop and turned through 24 angles. No 3D model, no new colours (plus the one outline you ask for).

## 6. RotSprite spin

![A mushroom spins a full turn with crisp edges](images/effects/rotsprite-spin.gif)

```
pxw.py rotate mush.png r040.png --deg 40
```

RotSprite rotation (upscale, rotate, downscale with the palette kept), run here every 20°. Plain nearest-neighbour rotation shreds thin lines; this keeps the outline whole and reports `new_colours: 0`. Give the sprite room: rotate keeps the canvas size.

## 7. Normal-map lighting

![A mushroom lit by a small light circling it; shading follows the cap's dome](images/effects/normal-map-light.gif)

```
pxw.py normals mush.png nrm --name mush
```

`normals` builds a normal map from the silhouette and the painted shading, ready for Godot, Unity or Phaser 2D lights. The orbiting light in this GIF is the gallery script lighting that map in four bands, the way an engine would; pxw makes the map, not the light.

## 8. Palette swaps

![One knight in blue, red and green team colours, PICO-8, Game Boy, darker and lighter](images/effects/palette-swaps.gif)

```
pxw.py palette knight.png k-pico.png --palette pico-8
pxw.py palette knight.png k-gb.png --palette gameboy
pxw.py swap knight.png k-dark.png --step -1
pxw.py swap knight.png k-light.png --step +1
```

One sprite, many versions: PICO-8 and Game Boy palettes, and a step down or up each colour's own ramp for night and highlight variants. `swap --map` recolours named colours (the team colours here are a plain cloth recolour in the script); `--from`/`--to` swap palette files index for index.

## 9. Parallax loop

![A knight walks over grass while hills and stars scroll at different speeds](images/effects/parallax.gif)

```
pxw.py parallax sky.png far.png near.png ground.png par --width 96 --height 48 --speeds 0,1,2,4 --overlay walk.png:4 --delay 70
```

Back-to-front layers moving a whole number of pixels per frame, so the loop is exactly `--width` frames and seamless, with a walk cycle drawn on top. `--plan` lists which speeds and cycle lengths fit before you render.

## 10. A model's effect GIF, cleaned

![Left: a blurry, noisy fireball on magenta as an image model draws it. Right: the same animation as real pixel art](images/effects/model-gif-cleanup.gif)

```
pxw.py anim model.gif anim --name fire --key magenta --colours 4 --scale 5
```

Left is what an image model hands back: soft "HD pixel art", a drifting grid, noise and a magenta key. Right is `anim`'s output: one pixel grid for every frame, one 4-colour palette, the key removed, frames pinned in a sheet. Without `--scale` it refuses this input and says why (no shared grid found), rather than guessing.

## Make your own

Every effect is listed with all its options in [Commands](Commands), and the end-to-end jobs are in [Recipes](Recipes). For an effect sheet you made elsewhere, `pxw.py fxcheck` checks that a one-shot ends empty, nothing clips the edge and the loop seam is clean.
