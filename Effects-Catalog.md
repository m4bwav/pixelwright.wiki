Forty-six effects pixelwright makes, most from one still sprite, each shown as it comes out. Every sprite here is drawn in code and every effect is a `pxw.py` command, so the whole page is rebuilt by one script: `python .github/make_effects.py ../pixelwright.wiki/images/effects`. Sections 1 to 20 built with pxw.py 1.14.1 on 2026-12-05, 21 to 30 with 1.19.0 on 2026-12-11, 32 to 45 with 1.38.0 on 2026-12-17 (when every GIF was rebuilt at 512 px or more on its long side), 46 with 1.39.0 on 2026-12-18. `pxw.py` stands for `skills/pixelwright/scripts/pxw.py`.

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

New in 1.37 to 1.39 (sections 32 to 46, 24-frame loops at 20 fps):

| | | |
|:-:|:-:|:-:|
| [![A moon turns](images/effects/moon-spin.gif)](#32-a-moon-turns) | [![Light flowing in a crystal](images/effects/crystal-flow.gif)](#33-light-flowing-in-a-crystal) | [![Rapids round rocks](images/effects/rapids-foam.gif)](#34-rapids-round-rocks) |
| [A moon turns](#32-a-moon-turns) | [Light flowing in a crystal](#33-light-flowing-in-a-crystal) | [Rapids round rocks](#34-rapids-round-rocks) |
| [![Lightning](images/effects/lightning.gif)](#35-lightning) | [![Dissolve and return](images/effects/dissolve.gif)](#36-dissolve-and-return) | [![Block wipe](images/effects/block-wipe.gif)](#37-block-wipe) |
| [Lightning](#35-lightning) | [Dissolve and return](#36-dissolve-and-return) | [Block wipe](#37-block-wipe) |
| [![Day to night](images/effects/day-to-night.gif)](#38-day-to-night) | [![Scanline glint and a reflection](images/effects/scan-reflect.gif)](#39-scanline-glint-and-a-reflection) | [![Smoke along a bent plume](images/effects/smoke-billow.gif)](#40-smoke-along-a-bent-plume) |
| [Day to night](#38-day-to-night) | [Scanline glint and a reflection](#39-scanline-glint-and-a-reflection) | [Smoke along a bent plume](#40-smoke-along-a-bent-plume) |
| [![A spirit made of dots](images/effects/stipple-spirit.gif)](#41-a-spirit-made-of-dots) | [![Bokeh in a night forest](images/effects/bokeh.gif)](#42-bokeh-in-a-night-forest) | [![Wind through wheat](images/effects/wheat-sway.gif)](#43-wind-through-wheat) |
| [A spirit made of dots](#41-a-spirit-made-of-dots) | [Bokeh in a night forest](#42-bokeh-in-a-night-forest) | [Wind through wheat](#43-wind-through-wheat) |
| [![Snow with a wobble](images/effects/snow-wobble.gif)](#44-snow-with-a-wobble) | [![Glitch with an rgb split](images/effects/glitch-split.gif)](#45-glitch-with-an-rgb-split) | [![Neon rain into a mirrored pool](images/effects/neon-rain.gif)](#46-neon-rain-into-a-mirrored-pool) |
| [Snow with a wobble](#44-snow-with-a-wobble) | [Glitch with an rgb split](#45-glitch-with-an-rgb-split) | [Neon rain into a mirrored pool](#46-neon-rain-into-a-mirrored-pool) |



From a frames brief (one still, tracks of effects; see [Animating a sprite](Animating-A-Sprite)):

| | | |
|:-:|:-:|:-:|
| [![Rain-drop sparkle](images/effects/twinkle.gif)](#21-rain-drop-sparkle) | [![Lamp glow](images/effects/lamp-glow.gif)](#22-lamp-glow) | [![Forge sparks](images/effects/sparks.gif)](#23-forge-sparks) |
| [Rain-drop sparkle](#21-rain-drop-sparkle) | [Lamp glow](#22-lamp-glow) | [Forge sparks](#23-forge-sparks) |
| [![Chimney smoke](images/effects/puffs.gif)](#24-chimney-smoke) | [![Lava colour cycle](images/effects/lava-cycle.gif)](#25-lava-colour-cycle) | [![Banner sway](images/effects/banner-bend.gif)](#26-banner-sway) |
| [Chimney smoke](#24-chimney-smoke) | [Lava colour cycle](#25-lava-colour-cycle) | [Banner sway](#26-banner-sway) |
| [![Electric arc](images/effects/arc.gif)](#27-electric-arc) | [![Tank fill](images/effects/fill.gif)](#28-tank-fill) | [![Blade glint](images/effects/glint.gif)](#29-blade-glint) |
| [Electric arc](#27-electric-arc) | [Tank fill](#28-tank-fill) | [Blade glint](#29-blade-glint) |

And [rain over a scene](#30-rain-over-a-scene) and [snow under a lamp](#31-snow-under-a-lamp) (wider).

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

![A woman in a blue dress corrupts, scrambles, blinks out and snaps back](images/effects/glitch.gif)

```
pxw.py glitch woman.png glitch --frames 10 --amount 4 --seed 4 --name woman
```

Strip shifts, a V-sync bar, scanlines, a noise frame and a blank frame, planned in a loop that starts and ends still. All from the sprite's own colours; `--seed` makes it repeatable.

## 4. Idle breathing

![A woman's chest rises and falls; head and feet stay put](images/effects/idle-breathe.gif)

```
pxw.py idle-breathe woman.png idle --frames 8 --neck-row 16 --chest-row 21 --hip-row 28 --name woman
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

![One woman in blue, red and green dresses, PICO-8, Game Boy, darker and lighter](images/effects/palette-swaps.gif)

```
pxw.py palette woman.png w-pico.png --palette pico-8
pxw.py palette woman.png w-gb.png --palette gameboy
pxw.py swap woman.png w-dark.png --step -1
pxw.py swap woman.png w-light.png --step +1
```

One sprite, many versions: PICO-8 and Game Boy palettes, and a step down or up each colour's own ramp for night and highlight variants. `swap --map` recolours named colours (the team colours here are a plain cloth recolour in the script); `--from`/`--to` swap palette files index for index.

## 9. Parallax loop

![A woman walks over grass while hills and stars scroll at different speeds](images/effects/parallax.gif)

```
pxw.py parallax sky.png far.png near.png ground.png par --width 192 --height 96 --speeds 0,1,2,4 --overlay walk.png:4 --delay 70
```

Back-to-front layers moving a whole number of pixels per frame, so the loop is exactly `--width` frames and seamless, with a walk cycle drawn on top. `--plan` lists which speeds and cycle lengths fit before you render.

## 10. A model's effect GIF, cleaned

![Left: a blurry, noisy fireball on magenta as an image model draws it. Right: the same animation as real pixel art](images/effects/model-gif-cleanup.gif)

```
pxw.py anim model.gif anim --name fire --key magenta --colours 4 --scale 5
```

Left is what an image model hands back: soft "HD pixel art", a drifting grid, noise and a magenta key. Right is `anim`'s output: one pixel grid for every frame, one 4-colour palette, the key removed, frames pinned in a sheet. Without `--scale` it refuses this input and says why (no shared grid found), rather than guessing.

## 11. Sleeping breath

![A woman lying on her side breathes slowly while a z floats up](images/effects/sleep-breathe.gif)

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

## 21. Rain-drop sparkle

![A rune greatsword with pale blue motes falling round it, each a dot, then a cross, then a dot](images/effects/twinkle.gif)

```json
{"effect": "twinkle", "box": [2, 2, 38, 38], "count": 14, "life": 6, "loop": 12,
 "fall": 0.5, "slant": -0.25, "colours": [[200, 222, 255], [96, 120, 176]], "seed": 7}
```

Each mote falls a short slant as a dot with a 1 px streak, opens into a plus or an x with dim arms, and closes to a dot. Phases are seeded and spread so the field always shimmers and the strip loops when `loop` equals the frame count. Keep the colours a shade or two from the item's cold highlight, not pure white.

## 22. Lamp glow

![A street lamp's pane warms up, lights its housing and post, and dims](images/effects/lamp-glow.gif)

```json
[{"effect": "brighten", "region": "metal", "gain": 0.9, "hotspot": [12, 9], "radius": 14, "floor": 0.1},
 {"effect": "pulse", "region": "glass", "hot": [255, 240, 190], "strength": 1.0}]
```

`pulse` pushes the pane toward a hot colour; `brighten` with a `hotspot` lights the metal less with distance, so the housing keeps its shading. Give the brief warm `extraColours`, or the light snaps back to the still's dark palette.

## 23. Forge sparks

![Sparks leap from a glowing ingot on an anvil and skip along the floor](images/effects/sparks.gif)

```json
{"effect": "sparks", "source": [17, 19, 21, 20], "bornFrames": [0, 1, 2, 6, 7], "count": 18,
 "colours": [[255, 240, 180], [255, 170, 60], [200, 80, 30]], "vy": [-2.4, -1.0], "floor": 31, "bounce": 0.45}
```

1 px sparks with a half-strength tail, cooling through the colour list as they age. `floor` and `bounce` make them hit the ground and skip.

## 24. Chimney smoke

![Smoke puffs rise from a chimney, drift right, grow and thin](images/effects/puffs.gif)

```json
{"effect": "puffs", "source": [29, 11], "bornFrames": [0, 3, 6, 9], "colours": [[200, 200, 210], [150, 150, 164]],
 "life": 9, "vx": [0.2, 0.6], "r0": 1.5, "grow": 0.35}
```

Two shades, binary alpha, no soft edges. `vx` is a range.

## 25. Lava colour cycle

![A lava channel flows as its colours step along their ramp](images/effects/lava-cycle.gif)

```json
{"effect": "cycle", "region": "flow", "ramp": "auto", "steps": 5, "curve": [0, 0.1, ..., 0.9]}
```

Colour cycling: every pixel on the ramp steps one place along it, so nothing moves but the flow reads clearly, and no colour leaves the ramp.

## 26. Banner sway

![A red banner sways from its rail; the top holds and the hem swings](images/effects/banner-bend.gif)

```json
{"effect": "bend", "part": "cloth", "amp": 2, "power": 1.5, "curve": [0, 0.5, 0.9, 1, ..., -1, -0.5]}
```

Each row moves sideways by depth to the power `power`, so the rail stays fixed and the hem moves most.

## 27. Electric arc

![An electric arc jumps between two copper-capped posts, a new shape each frame](images/effects/arc.gif)

```json
{"effect": "arc", "paths": [[9, 8, 38, 8]], "colours": [[230, 240, 255], [120, 150, 255]], "jag": 2.5,
 "curve": [1, 1, 0, 1, 1, 1, 0, 0, 1, 1]}
```

A jagged one-pixel bolt with glow pixels beside it; a curve of 0 drops it for a frame, which reads as flicker.

## 28. Tank fill

![A glass tank fills with green liquid from the bottom](images/effects/fill.gif)

```json
{"effect": "fill", "region": "liquid", "hot": [200, 255, 200], "curve": [0, 0.09, ..., 1]}
```

The empty part is dimmed and the level line runs hot. Good for charge bars and progress in a building.

## 29. Blade glint

![A highlight sweeps up a sword's blade](images/effects/glint.gif)

```json
{"effect": "glint", "region": "blade", "hot": [240, 246, 255], "width": 3, "slope": -1,
 "curve": [0, 0, 0.15, ..., 1, 1]}
```

The brief version of section 2's shine: a band across one region, with `slope` matching the blade's angle. Combine it with section 21 for a rare item.

## 30. Rain over a scene

![Thin rain streaks fall over a night street with lit windows](images/effects/rain.gif)

```
pxw.py rain rain --bg street.png --size 48x32 --adapt
```

One short streak held at each of four spots, copies started on different frames, shades only just above the scene. `--adapt` lifts the scene pixel under each drop, so the strip fits this scene only; without it the strip is a transparent overlay that tiles over any scene.

## 31. Snow under a lamp

![Single-pixel snow shows only in a street lamp's light, brighter near the lamp](images/effects/snow.gif)

```
pxw.py snow snow --bg street.png --light 43,8,40,40,8 --flakes 160
```

At night, snow is seen only where light falls on it. `--light x,y,spread,reach,width` places a lamp's light bar and its cone (repeat it per lamp, or pass a grey `--mask`); flakes outside the cone are left out, and each flake lifts the scene pixel under it, much more near the lamp (`--lift 0.8`, `--falloff 1.5`). Flakes are single pixels falling straight down in two layers (`--speed 0.6` px a frame and twice that), and the loop wraps through the lit rows only, so it stays short. The JSON reports `shown_in_light` and `lift_light_corr`. Measured from a lamp-lit snow loop posted to r/PixelArt; written fresh.

## 32. A moon turns

![A cratered moon turns once on its axis](images/effects/moon-spin.gif)

```json
{"effect": "spin", "region": "ball", "turns": 1, "curve": [0, 0.02, ..., 0.98]}
```

The surface slides fast across the middle and slow at the rim, and the far side is the front mirrored, so one turn loops with no new colours. Paint the ball flat and put its outline outside the region: baked light or a rim ring would turn with the surface. 48 frames at about 17 fps.

## 33. Light flowing in a crystal

![Lava-lamp light drifts inside a violet crystal](images/effects/crystal-flow.gif)

```json
{"effect": "flow", "region": "gem", "scale": 6, "speed": 1, "loop": 24, "curve": [0, 0.04, ..., 0.96]}
```

Travelling waves plus the crystal's own shading, cut back into its own ramp with a 4x4 ordered dither. The outline and brightest highlight stay where they were painted. 24 frames at 20 fps.

## 34. Rapids round rocks

![White foam dashes stream past three rocks in a river](images/effects/rapids-foam.gif)

```json
{"effect": "foam", "region": "water", "rocks": "rocks", "dir": [1, 0], "streak": [0, 1], "count": 18, "loop": 24}
```

Short dashes ride the current, laid across it (`streak`), and foam collars hug the upstream side of each rock, holding their shape and flickering at the edges. Only the water moves.

## 35. Lightning

![A forked lightning bolt strikes the hills and lights the sky](images/effects/lightning.gif)

```json
{"effect": "bolt", "region": "sky", "top": [30, 0], "ground": 42, "branches": 2, "flash": [150, 160, 210], "strength": 0.35, "strikes": [4, 5, 15]}
```

One- or two-frame strikes, each a new 1 px zigzag with short forks, plus a flash of the sky snapped to the scene's colours. The sky region is a mask, so the hills stay dark.

## 36. Dissolve and return

![The heroine dissolves pixel by pixel and comes back](images/effects/dissolve.gif)

```json
{"effect": "dissolve", "region": "her", "cell": 1, "curve": [0, 0.08, ..., 1, ..., 0.08]}
```

Each pixel has a fixed threshold, so what went stays gone and the way back is the same path run backward. `cell` 2 or more eats blocks instead.

## 37. Block wipe

![A dark block snaps across a village scene and back](images/effects/block-wipe.gif)

```json
{"effect": "wipe", "region": "all", "colour": [20, 18, 30], "dir": "right", "steps": 6}
```

A scene transition in hard jumps with no easing, like the old consoles' screen wipes.

## 38. Day to night

![A village fades from day to night and back in stepped palette swaps](images/effects/day-to-night.gif)

```json
{"effect": "relight", "region": "all", "steps": 4, "dark": 0.55, "tint": [30, 40, 100], "tintStrength": 0.3}
```

Every colour moves toward a darker, bluer version in four hard steps, one shade per step, so the gates still pass. `map` pins a colour's night version (here the lit windows stay warm).

## 39. Scanline glint and a reflection

![A floating crystal with a level glint sweeping down it, reflected in rippling water](images/effects/scan-reflect.gif)

```json
[{"effect": "glint", "region": "gem", "scan": true, "width": 2},
 {"effect": "mirror", "region": "water", "axis": 40, "dim": 0.45, "shimmer": 1, "wave": 5, "loop": 24}]
```

`glint` with `scan` is a level band moving down. `mirror` reflects the frame as built so far, so the glint shows in the water too, and `shimmer` slides each row sideways in a loop.

## 40. Smoke along a bent plume

![Grey smoke rolls from a factory chimney along a bent plume](images/effects/smoke-billow.gif)

```json
{"effect": "billow", "spine": [[43, 13], [46, 6], [56, 2], [70, 0]], "widen": 1.6, "clumps": 7, "loop": 24}
```

Round clumps travel a fixed path and widen as they go, each shaded light to dark from the `light` side. Unlike `puffs` they do not thin out, so the plume stands still while it boils.

## 41. A spirit made of dots

![A ghostly figure made of cyan dots re-scattered every frame](images/effects/stipple-spirit.gif)

```json
{"effect": "stipple", "region": "spirit", "density": 0.45, "loop": 24, "colours": [[120, 230, 255], [60, 150, 220], [200, 250, 255]]}
```

The region is the heroine's silhouette as a mask image; each frame scatters a new set of dots inside it. Good for holograms, spirits and teleports.

## 42. Bokeh in a night forest

![Warm bokeh orbs and rings rise in front of dark trees](images/effects/bokeh.gif)

```json
{"effect": "bokeh", "region": "all", "count": 12, "maxR": 4, "rings": 0.4, "speeds": 2, "loop": 24}
```

Filled dots and 1 px rings rise straight up at whole crossings per loop, change colour as they climb and hide near the top.

## 43. Wind through wheat

![A wave of wind runs through a wheat field](images/effects/wheat-sway.gif)

```json
{"effect": "sway", "region": "field", "amp": 2, "wavelength": 40, "power": 1.5, "root": "bottom", "loop": 24}
```

Pixels slide sideways by whole pixels, more the higher they sit above the root row, along a wave that travels across the field. Nothing new is drawn.

## 44. Snow with a wobble

![Lamp-lit snow drifting side to side as it falls](images/effects/snow-wobble.gif)

```
pxw.py snow snow --bg street.png --light 43,8,40,40,8 --flakes 160 --wobble 1
```

Section 31's snow with `--wobble`: each flake sways sideways as it falls instead of dropping straight.

## 45. Glitch with an RGB split

![The heroine glitches with red and blue channels torn apart](images/effects/glitch-split.gif)

```
pxw.py glitch woman.png glitch --split 1 --frames 16 --amount 3
```

Section 1's glitch with `--split`: red shifts right and blue left on the glitch frames. It adds colours, so leave it off for strict palettes.

## 46. Neon rain into a mirrored pool

![Rain in every sign colour falls on a night street and lands in a wet pool that mirrors the signs](images/effects/neon-rain.gif)

```
pxw.py neonrain neonrain --bg neon-city.png --floor 34 --drops 100 --depth 1 --seed 3
```

New in 1.39. The rain takes its colours from the scene's lit pixels (the six signs here), and the street below `--floor` becomes a pool of short dashes that mirror the signs above and blink on and off as drops land. 40 frames at 60 ms, the timing of the wallpaper it was measured on. Under four lit colours it warns that plain `rain` will read the same. `--depth` sets how far down the reflection reaches; `--orbs` adds drifting lights.

## Make your own

Every effect is listed with all its options in the [command list](Command-List), and the end-to-end jobs are in [Recipes](Recipes). For an effect sheet you made elsewhere, `pxw.py fxcheck` checks that a one-shot ends empty, nothing clips the edge and the loop seam is clean.
