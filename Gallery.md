Every picture pixelwright's docs show, in one place. All of them are drawn in code and run through `pxw.py`; nothing is hand-touched. Click a picture for the command or brief that made it. Rebuild them all with `python .github/make_gallery.py ../pixelwright.wiki/images/recipes` and `python .github/make_effects.py ../pixelwright.wiki/images/effects`.

## Light, sparkle and weather

| | | |
|:-:|:-:|:-:|
| [![Rain-drop sparkle](images/effects/twinkle.gif)](Effects-Catalog#21-rain-drop-sparkle) | [![Blade glint](images/effects/glint.gif)](Effects-Catalog#29-blade-glint) | [![Shine sweep](images/effects/shine-sweep.gif)](Effects-Catalog#2-shine-sweep) |
| **Rain-drop sparkle** | **Blade glint** | **Shine sweep** |
| [![Lamp glow](images/effects/lamp-glow.gif)](Effects-Catalog#22-lamp-glow) | [![Electric arc](images/effects/arc.gif)](Effects-Catalog#27-electric-arc) | [![Rain over a scene](images/effects/rain.gif)](Effects-Catalog#30-rain-over-a-scene) |
| **Lamp glow** | **Electric arc** | **Rain over a scene** |
| [![Normal-map lighting](images/effects/normal-map-light.gif)](Effects-Catalog#7-normal-map-lighting) | [![Snow under a lamp](images/effects/snow.gif)](Effects-Catalog#31-snow-under-a-lamp) |  |
| **Normal-map lighting** | **Snow under a lamp** |  |

## Particles and liquids

| | | |
|:-:|:-:|:-:|
| [![Forge sparks](images/effects/sparks.gif)](Effects-Catalog#23-forge-sparks) | [![Chimney smoke](images/effects/puffs.gif)](Effects-Catalog#24-chimney-smoke) | [![Lava colour cycle](images/effects/lava-cycle.gif)](Effects-Catalog#25-lava-colour-cycle) |
| **Forge sparks** | **Chimney smoke** | **Lava colour cycle** |
| [![Tank fill](images/effects/fill.gif)](Effects-Catalog#28-tank-fill) |  |  |
| **Tank fill** |  |  |

## Character motion

| | | |
|:-:|:-:|:-:|
| [![Idle breathing](images/effects/idle-breathe.gif)](Effects-Catalog#4-idle-breathing) | [![Sleeping breath](images/effects/sleep-breathe.gif)](Effects-Catalog#11-sleeping-breath) | [![Mirrored walk cycle](images/effects/cycle-mirror.gif)](Effects-Catalog#12-mirrored-walk-cycle) |
| **Idle breathing** | **Sleeping breath** | **Mirrored walk cycle** |
| [![Attack timing](images/effects/strike-timing.gif)](Effects-Catalog#20-attack-timing) | [![Hit flash](images/effects/hit-flash.gif)](Effects-Catalog#1-hit-flash) | [![Glitch](images/effects/glitch.gif)](Effects-Catalog#3-glitch) |
| **Attack timing** | **Hit flash** | **Glitch** |

## Objects and props

| | | |
|:-:|:-:|:-:|
| [![Banner sway](images/effects/banner-bend.gif)](Effects-Catalog#26-banner-sway) | [![Sprite stack turn](images/effects/sprite-stack.gif)](Effects-Catalog#5-sprite-stack-turn) | [![RotSprite spin](images/effects/rotsprite-spin.gif)](Effects-Catalog#6-rotsprite-spin) |
| **Banner sway** | **Sprite stack turn** | **RotSprite spin** |
| [![Four views carved into a stack](images/effects/carve-stack.gif)](Effects-Catalog#15-four-views-carved-into-a-stack) | [![Drop shadow under a hop](images/effects/shadow-hop.gif)](Effects-Catalog#13-drop-shadow-under-a-hop) |  |
| **Four views carved into a stack** | **Drop shadow under a hop** |  |

## Colour and conversion

| | | |
|:-:|:-:|:-:|
| [![Palette swaps](images/effects/palette-swaps.gif)](Effects-Catalog#8-palette-swaps) | [![Pixelize flat art](images/effects/pixelize.gif)](Effects-Catalog#16-pixelize-flat-art) | [![A model's effect GIF, cleaned](images/effects/model-gif-cleanup.gif)](Effects-Catalog#10-a-models-effect-gif-cleaned) |
| **Palette swaps** | **Pixelize flat art** | **A model's effect GIF, cleaned** |
| [![Size ladder](images/effects/size-ladder.gif)](Effects-Catalog#17-size-ladder) |  |  |
| **Size ladder** |  |  |

## Tiles, UI and docs

| | | |
|:-:|:-:|:-:|
| [![Parallax loop](images/effects/parallax.gif)](Effects-Catalog#9-parallax-loop) | [![Nine-slice panel](images/effects/nineslice.gif)](Effects-Catalog#14-nine-slice-panel) | [![Isometric tiles and circles](images/effects/iso.gif)](Effects-Catalog#18-isometric-tiles-and-circles) |
| **Parallax loop** | **Nine-slice panel** | **Isometric tiles and circles** |
| [![Tutorial card](images/effects/tutorial-card.gif)](Effects-Catalog#19-tutorial-card) |  |  |
| **Tutorial card** |  |  |

## From a render to a sprite

| | | | |
|:-:|:-:|:-:|:-:|
| ![blurred render](images/recipes/make-render.png) | ![made sprite](images/recipes/make-sprite-8x.png) | ![PICO-8](images/recipes/palette-pico8-8x.png) | ![rotated](images/recipes/rotate-30-8x.png) |
| An image model's "pixel art" | `make`: 32x32, 7 colours | `palette --palette pico-8` | `rotate --deg 30` (RotSprite) |

| | | | |
|:-:|:-:|:-:|:-:|
| ![seams](images/recipes/tile-before-3x3.png) | ![wrapped](images/recipes/tile-after-3x3.png) | ![iso](images/recipes/iso-4x.png) | ![normals](images/recipes/normals-relit-6x.png) |
| A grass texture tiled 3x3 | after `tile`: no seams | then `iso` | `normals --relit` |

![ramp](images/recipes/ramp-blue.png)

A hue-shifted six-step ramp:

```sh
python skills/pixelwright/scripts/pxw.py ramp --base 3a7bd5
```

## A building and a tutorial card

| | |
|:-:|:-:|
| ![A forge's use animation](images/forge-use-8x.gif) | ![One still, three animations](images/tutorials/one-still-three-animations.gif) |
| A forge's use animation from one still ([Animating a sprite](Animating-A-Sprite)) | `pxw.py tutorial` ([Tutorial cards](Tutorial-Cards)) |

## New in 1.37 and 1.38

Loops at 20 fps; click one for its brief.

| | | |
|---|---|---|
| [![A moon turns](images/effects/moon-spin.gif)](Effects-Catalog#32-a-moon-turns) | [![Light flowing in a crystal](images/effects/crystal-flow.gif)](Effects-Catalog#33-light-flowing-in-a-crystal) | [![Rapids round rocks](images/effects/rapids-foam.gif)](Effects-Catalog#34-rapids-round-rocks) |
| [![Lightning](images/effects/lightning.gif)](Effects-Catalog#35-lightning) | [![Dissolve and return](images/effects/dissolve.gif)](Effects-Catalog#36-dissolve-and-return) | [![Block wipe](images/effects/block-wipe.gif)](Effects-Catalog#37-block-wipe) |
| [![Day to night](images/effects/day-to-night.gif)](Effects-Catalog#38-day-to-night) | [![Scanline glint and a reflection](images/effects/scan-reflect.gif)](Effects-Catalog#39-scanline-glint-and-a-reflection) | [![Smoke along a bent plume](images/effects/smoke-billow.gif)](Effects-Catalog#40-smoke-along-a-bent-plume) |
| [![A spirit made of dots](images/effects/stipple-spirit.gif)](Effects-Catalog#41-a-spirit-made-of-dots) | [![Bokeh in a night forest](images/effects/bokeh.gif)](Effects-Catalog#42-bokeh-in-a-night-forest) | [![Wind through wheat](images/effects/wheat-sway.gif)](Effects-Catalog#43-wind-through-wheat) |
| [![Snow with a wobble](images/effects/snow-wobble.gif)](Effects-Catalog#44-snow-with-a-wobble) | [![Glitch with an RGB split](images/effects/glitch-split.gif)](Effects-Catalog#45-glitch-with-an-rgb-split) | [![Neon rain into a mirrored pool](images/effects/neon-rain.gif)](Effects-Catalog#46-neon-rain-into-a-mirrored-pool) |
