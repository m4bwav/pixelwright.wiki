Twenty effects pixelwright makes, most from one still sprite, each shown as it comes out. Every sprite here is drawn in code and every effect is a `pxw.py` command, so the whole page is rebuilt by one script: `python .github/make_effects.py ../pixelwright.wiki/images/effects`. Built with pxw.py 1.14.1 on 2026-12-05. `pxw.py` stands for `skills/pixelwright/scripts/pxw.py`.

None of these add colours the sprite did not already have (except the shine band and the flash palette, which are one chosen colour or set). That is the point: the effects drop into a palette-locked game without repainting.

| | | |
|:-:|:-:|:-:|
| [![Hit flash](images/effects/hit-flash.gif)](#1-hit-flash) | [![Shine sweep](images/effects/shine-sweep.gif)](#2-shine-sweep) | [![Glitch](images/effects/glitch.gif)](#3-glitch) |
| [Hit flash](#1-hit-flash) | [Shine sweep](#2-shine-sweep) | [Glitch](#3-glitch) |
| [![Idle breathe](images/effects/idle-breathe.gif)](#4-idle-breathing) | [![Sprite stack](images/effects/sprite-stack.gif)](#5-sprite-stack-turn) | [![RotSprite spin](images/effects/rotsprite-spin.gif)](#6-rotsprite-spin) |
| [Idle breathing](#4-idle-breathing) | [Sprite stack turn](#5-sprite-stack-turn) | [RotSprite spin](#6-rotsprite-spin) |
| [![Normal map light](images/effects/normal-map-light.gif)](#7-normal-map-lighting) | [![Palette swaps](images/effects/palette-swaps.gif)](#8-palette-swaps) | [![Parallax](images/effects/parallax.gif)](#9-parallax-loop) |
| [Normal-map lighting](#7-normal-map-lighting) | [Palette swaps](#8-palette-swaps) | [Parallax loop](#9-parallax-loop) |
| [![Sleeping breath](images/effects/sleep-breathe.gif)](#11-sleeping-breath) | [![Mirrored walk cycle](images/effects/cycle-mirror.gif)](#12-mirrored-walk-cycle) | [![Drop shadow under a hop](images/effects/shadow-hop.gif)](#13-drop-shadow-under-a-hop) |
| [Sleeping breath](#11-sleeping-breath) | [Mirrored walk cycle](#12-mirrored-walk-cycle) | [Drop shadow under a hop](#13-drop-shadow-under-a-hop) |
| [![Nine-slice panel](images/effects/nineslice.gif)](#14-nine-slice-panel) | [![Four views carved into a stack](images/effects/carve-stack.gif)](#15-four-views-carved-into-a-stack) | [![Pixelize flat art](images/effects/pixelize.gif)](#16-pixelize-flat-art) |
| [Nine-slice panel](#14-nine-slice-panel) | [Four views carved into a stack](#15-four-views-carved-into-a-stack) | [Pixelize flat art](#16-pixelize-flat-art) |
| [![Size ladder](images/effects/size-ladder.gif)](#17-size-ladder) | [![Isometric tiles and circles](images/effects/iso.gif)](#18-isometric-tiles-and-circles) | [![Tutorial card](images/effects/tutorial-card.gif)](#19-tutorial-card) |
| [Size ladder](#17-size-ladder) | [Isometric tiles and circles](#18-isometric-tiles-and-circles) | [Tutorial card](#19-tutorial-card) |

And two more: [a model's effect GIF, cleaned](#10-a-models-effect-gif-cleaned) (wider) and [attack timing](#20-attack-timing).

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

## 11. Sleeping breath

![A knight lying on its side breathes slowly while a z floats up](images/effects/sleep-breathe.gif)

```
pxw.py breathe prone.png sleep --frames 8 --head right --name sleep
```

A sleep loop from one lying-down (or death) frame: the torso rises and falls by a pixel and a small z drifts up from the head. `--frame-size` and `--pick` take the frame from a strip; `--scrub RRGGBB` paints out blood first; `--no-z` drops the z.

## 12. Mirrored walk cycle

![Left: four drawn frames of half a walk. Right: the full eight-frame cycle made from them](images/effects/cycle-mirror.gif)

```
pxw.py cycle-mirror half.json mirror --name walk --ms 110
```

Draw half a walk (one leg leading), and `cycle-mirror` appends the other half by swapping the legs, so the loop is twice as long for no extra drawing. Left is the drawn half on repeat, right is the full cycle. `--keep mask.png` restores parts that must not flip, such as a sword on one side.

## 13. Drop shadow under a hop

![A mushroom hops; its shadow shrinks and fades as it rises](images/effects/shadow-hop.gif)

```
pxw.py shadow mush.png sh --style pixel --width 2.4 --opacity 0.6 --name s
```

`shadow` makes a contact ellipse under the sprite's base (or a cast shadow with `--shape cast`), in one flat alpha for pixel art or blurred with `--style soft`. The hop itself is the script's: it calls `shadow` once per height with a smaller `--width` and `--opacity`, then lifts the sprite.

## 14. Nine-slice panel

![A small UI panel stretches to several sizes, corners and border staying crisp](images/effects/nineslice.gif)

```
pxw.py nineslice panel.png --size 40x24 --out ns3.png
```

One 12x12 panel stretched to seven sizes. With no `--margins` it finds the smallest margins that repeat exactly and checks them, so corners and rivets never smear. The JSON gives the margins to paste into your engine's 9-slice settings.

## 15. Four views carved into a stack

![A round tower made from four flat views turns in place](images/effects/carve-stack.gif)

```
pxw.py carve views.png tower.png --round
pxw.py stack tower.png tstack.png --angles 24 --count 16 --squash 0.7 --outline 281c24 --gif tower.gif
```

Draw a top, side, front and back view in one row; `carve` intersects them into a slice strip (a visual hull), and `--round` clips each slice to an ellipse for towers and pots. `stack` then turns it like section 5.

## 16. Pixelize flat art

![A smooth potion illustration turns into a 24-pixel-tall sprite](images/effects/pixelize.gif)

```
pxw.py pixelize potion.png potion-px.png --height 24 --colours 6
```

For flat, clean art (vector, a hand drawing, a cel render) rather than a model's "pixel art": `pixelize` samples it onto a grid of the height you ask, learns a small palette from it and adds an outline in the dark of the main hue.

## 17. Size ladder

![A gem shown at 16, 24 and 32 pixels](images/effects/size-ladder.gif)

```
pxw.py ladder gem32.png --draft 24 16 --outdir lad
```

`--draft` writes palette-snapped downsizes of the largest size to redraw from; given all three finished sizes, `ladder` checks they share colours and keep the silhouette (`--min-iou`). These are the raw drafts, before any cleanup by hand.

## 18. Isometric tiles and circles

![A square grass tile becomes a 2:1 isometric diamond, then iso circles on the top, left and right planes](images/effects/iso.gif)

```
pxw.py iso tile.png isotile.png --scale 2
pxw.py isocircle c-top.png --w 16 --plane top --color 281c24 --fill e0b050
```

`iso` turns a top-down tile into a 2:1 diamond with the clean two-across, one-down edge steps. `isocircle` draws a circle on any of the three planes, for wheels, windows and portholes.

## 19. Tutorial card

![A dark card titled HIT FLASH with an idle slime and a slime that flashes when hit](images/effects/tutorial-card.gif)

```
pxw.py tutorial card.json card --name card --scale 2
```

An animated card for a README or wiki from a JSON spec: a title band, labelled panels that each loop their own art, short notes with highlighted words and do/don't tags. Here it reuses section 1's frames. The spec format is in the skill's `references/tutorial-cards.md`.

## 20. Attack timing

![A swordsman winds up, swings with a smear frame, follows through and recovers](images/effects/strike-timing.gif)

```
pxw.py strike strike.png --frame-width 24 --ms 120,80,40,60,120,160
```

The frames are drawn by the script; `strike` reads them. It finds the phases from the biggest leaps (here startup, smear, follow-through, recovery), sums each phase's time and flags a startup too long for the weight class or a missing follow-through hold. The GIF plays at twice the checked times so the phases are easy to see.

## Make your own

Every effect is listed with all its options in [Commands](Commands), and the end-to-end jobs are in [Recipes](Recipes). For an effect sheet you made elsewhere, `pxw.py fxcheck` checks that a one-shot ends empty, nothing clips the edge and the loop seam is clean.
