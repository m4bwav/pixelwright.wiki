Short, tested routes for jobs that come up often. Each one is a few `pxw.py` commands in order. Every command prints JSON and exits 1 when a gate fails, so a script or an agent can stop at the first failure. `pxw.py` stands for `skills/pixelwright/scripts/pxw.py`. The commands on this page were run against 1.0.0 on 2026-12-03, and the three recipes that say 1.43.0 or newer against 1.45.0 on 2026-12-24.

Contents:

- [A game sprite from an image model's render](#a-game-sprite-from-an-image-models-render)
- [Rescue a blurred or compressed enlargement](#rescue-a-blurred-or-compressed-enlargement)
- [Remove a painted checkerboard](#remove-a-painted-checkerboard)
- [Match a sprite to the rest of the set](#match-a-sprite-to-the-rest-of-the-set)
- [A Game Boy or PICO-8 version](#a-game-boy-or-pico-8-version)
- [A seamless tile, then an isometric one](#a-seamless-tile-then-an-isometric-one)
- [Tile families: ground without a visible grid](#tile-families-ground-without-a-visible-grid)
- [Hexagon tiles](#hexagon-tiles)
- [One step lighter or darker](#one-step-lighter-or-darker)
- [What glows and what shines](#what-glows-and-what-shines)
- [Many icons from one sheet](#many-icons-from-one-sheet)
- [One template, many skins](#one-template-many-skins)
- [Check a cut-out and a strip](#check-a-cut-out-and-a-strip)
- [A colour ramp that does not go chalky](#a-colour-ramp-that-does-not-go-chalky)
- [An idle loop from one still](#an-idle-loop-from-one-still)
- [A living scene from one still: water, weather, light](#a-living-scene-from-one-still-water-weather-light)
- [Clean a model's effect GIF into one sheet](#clean-a-models-effect-gif-into-one-sheet)
- [A 3D model in every direction](#a-3d-model-in-every-direction)
- [Lights, shadows and rotations for an engine](#lights-shadows-and-rotations-for-an-engine)
- [Ship: atlas, Aseprite, tileset](#ship-atlas-aseprite-tileset)

## A game sprite from an image model's render

The render looks like pixel art but has thousands of colours, a soft grid and a background. One recipe does every step:

```json
{"id": "mushroom", "input": "render.png", "palette": 8,
 "clean": {"orphans": true, "outline": "selective"}, "crop": {"pad": 1, "size": "32x32"}}
```

```sh
python pxw.py make recipe.json out
```

`out/mushroom.png` is the sprite, `out/mushroom.gpl` its palette, and the JSON ends with the gates (`alpha_binary`, `colours_outside_palette`, `within_budget`, `size_ok`).

| Render | Sprite (8x) |
|:---:|:---:|
| ![render](images/recipes/make-render.png) | ![sprite](images/recipes/make-sprite-8x.png) |

When the grid is wrong, look at it alone first: `python pxw.py snap render.png snapped.png` reports the scale and offset it found. If the render is flat hi-res art with no grid at all, use `pixelize` instead: `python pxw.py pixelize art.png out.png --height 32 --colours 12`. To see whether a sprite still carries generator tells (speckle, even detail, an exact mirror), run `python pxw.py tells out/mushroom.png`. More: [Making pixel art](Making-Pixel-Art).

## Rescue a blurred or compressed enlargement

Since 1.46.0. A sprite that was enlarged smoothly, saved as a JPEG or shot from a screen has no hard edges left. `snap` finds its grid from the rhythm of the colour changes. This 48x48 sprite was enlarged 6.4 times with bilinear filtering and saved at JPEG quality 60:

```sh
python pxw.py snap blurry.jpg clean.png
python pxw.py palette clean.png final.png --colours 16 --reduce cluster
```

![the blurred JPEG beside the sprite that snap returns](images/recipes/snap-rescue.png)

`"pitch_source": "refit"` in the output says that `snap` enlarged the sprite again and got the same picture, so the size is sure. Since 1.49.1 this also works for plain drawings, which have few edges to measure. Of these four, enlarged 4.4, 6.4, 7.3 and 9.3 times and saved at JPEG quality 70, 15 of 16 come back at their size; 1.48.2 got none:

![four plain drawings as blurred JPEGs, above the sprites that snap returns](images/recipes/snap-plain.png)

It needs the whole picture. On a crop, `"pitch_source": "spectrum"` names the second detector, and `contrast` how clear the grid was (near 0 is clear, near 0.7 is a guess). Check `native` against the size you expect. When it is wrong, give the scale: `--scale 6.4`. `--detector coherence` gives the result of 1.45.

### A grid that bends

Since 1.50.0 `snap` also follows grid lines that wave, or cells that slowly grow and shrink, as in a warped copy or some generated pictures. It pulls the picture straight and then reads it. Above, the two warped enlargements; below, what `python pxw.py snap warped.png clean.png` returns:

![a lighthouse and a fish with wavy pixel grids, above the straight sprites that snap returns](images/recipes/snap-bent.png)

The output says `"pitch_source": "bent"`. Eight such pictures of 4.6 to 9 px a cell all come back at their size (44x52 and 52x38); 1.49.1 got none of them. When the lines wave and the cells also change size by much, `native` can be one cell off, above all on a drawing with wide empty margins. If you know the grid is even, `--scale` or `--elastic off` skips this look.

### Finished sprites stay as they are

Since 1.48.2 `snap` is safe to run on a folder that mixes enlargements with finished sprites. Up to 1.48.1 it shrank four of these five, the 32x36 ghost to 6x8. Now all five come back pixel for pixel, at their own size and after a clean 6x enlargement:

```sh
python pxw.py snap key.png out.png
```

![five drawn sprites above the results of snap, which are the same](images/recipes/own-size.png)

### Sheets of frames

The even spacing of a sprite sheet can look like a pixel grid. Before 1.54.2 `snap` sometimes followed it and shrank the sheet. Left, four animations at their own size; middle, what 1.54.1 returned, scaled back up: the flag had become 96x15 px and lost its wave; right, 1.54.2:

![a slime, a heart, a waving flag and a gem in six frames each, and what two versions of snap return](images/recipes/snap-sheets.png)

`snap` now reads one copy of a drawing that repeats and compares. When that copy does not confirm the grid, the sheet stays as it is, and the output names the copy and the refused cells as `one_copy` and `sheet_scale`. The same sheets enlarged 3 and 4 times still come back at their size.

### One plain sprite

A shape without an outline has no thin lines, and the few steps of its slopes can fit a grid too. Before 1.54.4 one 48 px frame of that flag came back as 13x12 px. Now `snap` looks at the edges of a sprite with a transparent ground, hard edges and up to 64 colours: slopes that climb a pixel at a time mark finished art, which stays as it is. `fine_steps` and `seen_scale` in the output hold the measure and the refused cells.

So cut a plain sprite out before you snap it; a picture without transparency gets no such look. Flags that wave by only a pixel or two are still shrunk in about one of nine test drawings. Compare `native` in the output with the size of your file. When the file is finished art, leave `snap` out.

An enlargement has nothing narrower than one of its cells. Thin lines and corners one pixel apart therefore mark a sprite at its own size, and `one_px` in the output holds the share of each. Heavy noise can leave the same marks on a real enlargement; give `--scale` then.

## Remove a painted checkerboard

Since 1.47.0. Asked for a transparent background, many image models paint the grey and white squares instead. `bg` recognises them along the border and clears both greys. Cut first, on the full-size picture, then snap:

```sh
python pxw.py bg board.png cut.png
python pxw.py snap cut.png sprite.png
```

![the picture with painted squares beside the finished sprite on green](images/recipes/checkerboard-cut.png)

`checkerboard` in the output holds the two greys. The hint about a blend halo needs no action here, because `snap` drops that rim. Squares seen through a ring or under an arm stay; `--holes 30` clears those too.

## Match a sprite to the rest of the set

Give the recipe the sprites it must sit beside, and every colour comes from them:

```json
{"id": "potion", "input": "render.png", "palette": "from:chest.png,key.png", "crop": {"pad": 1, "size": "32x32"}}
```

To recolour a finished sprite instead of making a new one, `swap` maps colours one to one. More: [Palettes](Palettes).

## A Game Boy or PICO-8 version

```sh
python pxw.py palette out/mushroom.png pico.png --palette pico-8
python pxw.py fit pico.png --target gb
```

`fit` reports the tile and colour budget of the target console and exits 1 with `cells_over` when the image is outside it. A PICO-8 sprite usually is: the Game Boy allows 4 colours per 8x8 cell.

![PICO-8 version](images/recipes/palette-pico8-8x.png)

## A seamless tile, then an isometric one

```sh
python pxw.py tile grass.png grass-tile.png
python pxw.py iso grass-tile.png grass-iso.png --scale 2
```

`tile` wraps the edges using only the texture's own colours; `iso` turns the square into a 2:1 diamond, also with no new colours.

| Before, tiled 3x3 | After `tile` | After `iso` |
|:---:|:---:|:---:|
| ![seams](images/recipes/tile-before-3x3.png) | ![no seams](images/recipes/tile-after-3x3.png) | ![iso](images/recipes/iso-4x.png) |

## Tile families: ground without a visible grid

Since 1.43.0. One tile repeats as a grid, however clean its seam. A family of tiles that share a border does not:

```sh
python pxw.py tilecheck grass.png
python pxw.py tilevary grass.png family --count 4
python pxw.py tilelay map grass.png family/*.png --feature flower.png
```

`tilecheck` lists in `faults` what will show when the tile repeats: `seam`, `dark_ring` or `light_ring` (a border darker or lighter than the inside), `gradient` (light baked across it) and `bold_spot` (one mark that will read as an icon). They are warnings; `--strict` makes them fail.

`tilevary` writes four variants. Each keeps the tile's border, so any two fit side by side, and shows another part of the same texture inside, in the tile's own colours.

`tilelay` writes `tiles.png`, `tilemap.json` and this preview, the plain repeat on the left. No cell has the same tile as its left or upper neighbour, and the flower tile stays rare. `repeat` in the JSON says how much the ground looks like itself a few tiles over: 1.0 for the plain repeat, 0.44 here.

![the plain repeat beside the laid family](images/recipes/tilelay-preview.png)

PowerShell does not expand `family/*.png`; name the files there.

A feature tile can come from an image model: hand it the tile, ask for one flower in the middle, and give the answer to `tilevary`. Such a model shifts every colour of the ground a little, and the tile then shows as a patch. `--keep-colours` takes only what was really added, since 1.50.1 without the shifted ground:

```sh
python pxw.py tilevary meadow.png family --from flower.png --keep-colours
```

![flower tiles in a meadow, as the model gave them and after --keep-colours](images/recipes/tile-feature.png)

Here it took 8 of 1,024 pixels, the flower. That flower is drawn; from a real edit model it took 10 to 46 pixels of a 32 px tile.

## Hexagon tiles

Since 1.52.0. A texture cut into a hexagon shows its outline when it is laid, and a hexagon drawn with a polygon tool leaves gaps between the tiles:

```sh
python pxw.py hextile floor.png hex.png --size 32x32 --map look.png
```

![a paving and a floor, cut straight and laid, and made with hextile](images/recipes/hextile.png)

Left, 32 px tiles cut straight out of a paving and a floor; right, the tiles `hextile` made from the same textures. Every pixel of the plane belongs to exactly one tile, and the ground is joined where it differs least, in its own colours. `next_tile` in the output holds the two steps for your engine. `--flat` gives tiles with a flat top.

Give it a texture larger than the tile, or one that wraps. Rows such as boards and bricks have to fit: for a pointy tile their spacing divides 3/4 of its height, so 4, 6, 8 or 12 px on a 32 px tile (the floor above has 12). With `--flat` it has to divide half of the height.

`hextile hex.png --check` tests a finished tile and exits 1 on a gap, an extra pixel or a seam. It follows the outline only: it caught the paving on the left, not the floor. Look at the `--map` picture. On ground with small, even marks, such as water, a straight cut is already fine.

## One step lighter or darker

A damaged, frozen or hidden version of a sprite often needs every colour one step along its own ramp. Since 1.53.0 `swap --step` works out the ramps from which colours touch:

```sh
python pxw.py swap king.png king-dark.png --step -1
```

![a king: as drawn, the old way one step lighter and darker, the new way one step lighter and darker](images/recipes/swap-step.png)

From the left: the king as drawn; one step lighter and darker by colour alone, as before 1.53.0, where the robe turns to skin and the face to fur; one step lighter and darker now. `steps` in the output lists every move, so you can see what went where.

- The lightest tone of a material stays with `+1` and the darkest with `-1`: there is nothing further on the ramp. No new colours are made.
- It is right in about 94 of 100 steps on test sprites, so look at the result. Above, with `-1`, the darkest tone of the fur took a red from the robe it touches.
- `--mask` limits the change to one part. `--palette colours.hex` takes the steps from your own list of colours instead. `--by colour` is the way it worked before.

## What glows and what shines

A normal map alone lets a lantern go dark with the room, and steel looks like cloth. Since 1.54.0 you can say which colours glow, shine or are metal:

```json
{"flame": {"colours": ["fff0a8", "f8b84a"], "glow": 1, "box": [30, 20, 12, 14]},
 "steel": {"colours": ["6c7488", "9aa4b8", "ccd6e4"], "rough": 0.35, "metal": 1}}
```

```sh
python pxw.py normals guard.png out --materials materials.json --relit
```

![a guard with a lantern: by day, in the dark with the normal map alone, in the dark with the materials, the packed map, the glowing pixels](images/recipes/materials.png)

From the left: the sprite by day, in the dark with the normal map alone, in the dark with the materials, the packed map (red glow, green roughness, blue metal) and the glowing pixels alone.

- The trim on the shirt has the flame's colour. The `box` (x, y, width, height) keeps the glow to the lantern.
- The command exits 1 on a colour the sprite lacks and on pixels that are in two materials. `areas` in the output shows where each material was found.
- In Unity's 2D renderer, add the normal map and the packed map to the sprite as secondary textures named `_NormalMap` and `_MaskTex`. Then add a global light with the blend style "Multiply with Mask" and an intensity of 1 minus the light of the room. The glowing pixels show in their own colours and no other pixel changes. "Additive with Mask" burns the flame out to white. Tried in Unity 6000.7 with URP.
- In Godot, put the glowing pixels on a second, unlit sprite above the first. This is from its documents and was not tried.

## Many icons from one sheet

Since 1.45.0. Ask an image model for sixteen items on one sheet, "a 4 by 4 grid of sixteen separate small items, evenly spaced with wide empty gaps, on a flat solid bright green background", and they share light, outline and pixel size. Then:

```sh
python pxw.py items sheet.png icons --sheet 2x3 --names potion,ring,melon,sword,torch,crate
```

| Sheet (two rows, three columns) | `icons/_sheet.png` |
|:---:|:---:|
| ![sheet](images/recipes/items-sheet.png) | ![icons](images/recipes/items-icons.png) |

Every icon is on the same canvas, in one palette, at one pixel size. Items may sit off-centre: a shape is never sliced, and a loose part such as the torch's sparks goes with its item. The ring's inside is cut out because the background is a colour; on a white sheet it would be kept and listed in `background_inside`, since an egg is white too (`--holes 1` cuts it).

The command exits 1 and names the cells that are `missing`, `cut_off` by the image edge, `joined` (two items touch), `off_grid` or `too_big` for `--size`. It cannot tell what an item is, so compare the picture with your names.

## One template, many skins

Since 1.51.0. An interface sheet holds panels, buttons, bars and icons of different sizes, so `items` cannot cut it. `uikit` takes a template of named rectangles. Draw the layout once as flat boxes, let an image model restyle it as often as you like, and cut every answer with the same file:

```json
{"size": [128, 96], "parts": {"panel": {"rect": [4, 4, 48, 40], "margins": [8, 8, 8, 8]},
 "button.normal": [60, 4, 40, 14], "button.hover": [60, 24, 40, 14], "bar.fill": [4, 66, 48, 8], "icon-coin": [106, 4, 16, 16]}}
```

```sh
python pxw.py uikit sheet.png kit.json out --view v.png
```

![two sheets with one layout, and a dialog put together from each](images/recipes/uikit.png)

Left, two sheets with the same layout; right, a dialog put together from the parts. The red studs stand over their rectangles, as generated parts often do. A shape goes whole to the rectangle that holds most of it, so nothing is sliced. `out/kit.json` holds each part's file, offset and nine-slice margins, and all states of a button (`button.normal`, `button.hover`) get one canvas.

The sheet needs a transparent background (`bg sheet.png clean.png --key auto` first). The command exits 1 when a part is empty, two shapes are joined, something lies outside all rectangles or the states of a button differ in size. `states_look_alike` is a hint: image models like to draw normal, hover and pressed the same. No template yet? `--propose kit.json` writes the rectangles of the shapes it sees, and you name them.

## Check a cut-out and a strip

Since 1.44.0. A sprite cut out elsewhere often keeps its old background as a pale or tinted rim:

```sh
python pxw.py halo gem.png --view halo.png --fix gem-clean.png
```

![the gem on black, white and magenta, and its rim marked](images/recipes/halo-view.png)

`halo` names the colour (`white` here) and the share of the edge that carries it. Without `--fix` it exits 1 from a share of 0.2 up; with it, the exit code is about the file it wrote. It sees a rim of one or two pixels (`rim_px` in the output; two since 1.50.1), so bring a large cut-out to native size first. A black background looks like a dark outline and is not found.

![a lantern with a white rim two pixels wide, and after halo --fix](images/recipes/halo-two-px.png)

The lantern lost 214 of its 216 rim pixels and none of its own. The two that stayed sit in the corners above the foot; look for such corners after `--fix`.

`motion` shows where a strip, a GIF or a folder of frames changes:

```sh
python pxw.py motion lamp.png heat.png --still 8,8,16,24
```

![the lamp beside how often each pixel changes](images/recipes/motion-heat.png)

The flame moves on every step (red). The green pixel in the stand is an accident: `strays` lists it, and because the `--still` box covers the stand, the command exits 1.

## A colour ramp that does not go chalky

```sh
python pxw.py ramp --base 3a7bd5 --steps 6 --gpl blue.gpl
python pxw.py ramp --check blue.gpl
```

The ramp leans lights towards yellow and darks towards blue-violet. `--check` flags `ramp_chalky` when the top step loses its colour.

![ramp](images/recipes/ramp-blue.png)

## An idle loop from one still

```sh
python pxw.py idle-breathe knight.png idle --frames 8 --neck-row 8 --chest-row 11 --hip-row 15 --name knight
python pxw.py loopcheck idle
```

The chest rows widen and settle; the head and legs do not move a pixel. `loopcheck` reads the frames in `idle/` (since 1.0.0 it skips the strip saved beside them) and fails a seam or a jump frame. For a sleeping or dead character, `breathe` does the same from a prone frame and adds a "z". For anything more than breathing, write a brief: [Animating a sprite](Animating-A-Sprite).

![idle breath](images/recipes/idle-breathe-8x.gif)

## Snow that only shows in the light

```sh
python pxw.py snow snow --bg street.png --light 43,8,40,40,8 --flakes 160
python pxw.py snow snow2 --bg station.png --light 70,18,65,135,24 --light 136,27,55,118,21 --flakes 900
```

Give each lamp as `x,y,spread,reach,width`: the centre of its light bar, the cone's half-angle past the bar's ends, how far the light reaches and the bar's width. Check `shown_in_light` is 1.0 and `lift_light_corr` is well above 0. If flakes read as rain, lower `--speed`; if they glare, lower `--lift` or raise `--falloff`. Without `--light` the snow falls over the whole scene, as a plain overlay would. Lamps that are not cones (a window, a doorway) take a hand-painted grey `--mask` instead.

![snow under a lamp](images/effects/snow.gif)

## A living scene from one still: water, weather, light

```json
{"id": "pool", "still": "pool.png", "motion": "pool",
 "regions": {"gem": {"rects": [[12, 2, 36, 44]], "alpha": true}, "water": {"rects": [[0, 41, 48, 64]]}},
 "animations": {"loop": {"frames": 24, "rest": "none", "focal": "gem", "tracks": [
   {"effect": "glint", "region": "gem", "scan": true, "hot": [255, 240, 255], "width": 2,
    "curve": [0, 0.042, 0.083, 0.125, 0.167, 0.208, 0.25, 0.292, 0.333, 0.375, 0.417, 0.458,
              0.5, 0.542, 0.583, 0.625, 0.667, 0.708, 0.75, 0.792, 0.833, 0.875, 0.917, 0.958]},
   {"effect": "mirror", "region": "water", "axis": 40, "dim": 0.45, "shimmer": 1, "wave": 5, "loop": 24}]}}}
```

```sh
python pxw.py frames pool.json out
```

Tracks run in order on each frame, so put the reflection last and it shows everything above it. Scene loops look smoothest at 24 frames and 50 ms (20 fps): each step is one pixel or one shade, never a jump. The same pattern works for `foam` round rocks, `sway` over a field, `bokeh` or `billow` over a skyline, and `relight` for day to night; each one's options are in the [Effects catalog](Effects-Catalog#39-scanline-glint-and-a-reflection), sections 32 to 45. For a neon city in the rain, `python pxw.py neonrain out --bg city.png --floor 34` does rain and pool in one command ([section 46](Effects-Catalog#46-neon-rain-into-a-mirrored-pool)).

![crystal glint and reflection](images/effects/scan-reflect.gif) ![rapids](images/effects/rapids-foam.gif) ![day to night](images/effects/day-to-night.gif)

## Clean a model's effect GIF into one sheet

A video or image model's explosion GIF has its own grid, drifting colours and a background. `anim` puts every frame on one grid and one palette and pins them to a sheet (`fx/boom_sheet.png` and `.json`); `fxcheck` then checks that a one-shot ends empty, nothing is clipped at the edges and no frame is a duplicate:

```sh
python pxw.py anim boom.gif fx --name boom --colours 12
python pxw.py fxcheck fx/boom_sheet.json
```

If `anim` finds no shared grid (soft "HD pixel art" has none), measure one art pixel on a zoomed frame and pass `--scale`. For loops, add `--find-loop` to `anim` and `--loop` to `fxcheck`. Before generating an effect at all, check whether a ready-made pixelfx effect fits; the make skill lists that route first.

## A 3D model in every direction

A unit that turns needs the same shape in every facing. Build it once in 3D, render it turned, and reduce all renders together. Factorio's objects are rendered from 3D models too ([Friday Facts 19](https://www.factorio.com/blog/post/fff-19), [146](https://factorio.com/blog/post/fff-146)); the pixel grid and the palette are pixelwright's part. Needs [polywright](https://github.com/m4bwav/polywright) 1.4.0 and Blender for the renders; the tank is polywright's `examples/tank.py`.

<!-- snippets: skip (needs Blender and polywright) -->
```sh
python pw.py bpy examples/tank.py -- /full/path/tank.blend
python pw.py directions tank.blend --out renders --directions 8 --canvas 64
python pxw.py rendersheet renders out --name tank --keep barrel,antenna --tint team,radar
```

| One render | `rendersheet`: eight facings, one palette |
|:---:|:---:|
| ![render](images/recipes/rendersheet-render.png) | ![eight facings](images/recipes/rendersheet-tank.png) |

A rigged GLB with several clips works the same way: `pw.py directions hero.glb --clip Walk --frames 6 --canvas 32x48` gives a sheet with a row per facing.

![walking figure in four facings](images/recipes/rendersheet-walk.gif)

- `--keep` names thin parts that must not break up; `--tint` writes a grey mask sheet for team colours; `--outline auto` draws an outline.
- The shadow is a sheet of its own with its own cell size and pivot. Draw all shadows first, then the units.
- `tank.json` holds the cell of every facing and frame and the pivot, which is the same pixel in all of them.
- A warning such as `no palette colour is near barrel` means the palette is too small: raise `--colours`.
- Look at `tank_preview.png` before you use the sheet. Renders from another program work too: the file layout is in [from-3d.md](https://github.com/m4bwav/pixelwright/blob/main/skills/pixelwright-make/references/from-3d.md).

## Lights, shadows and rotations for an engine

```sh
python pxw.py normals out/mushroom.png nrm --relit
python pxw.py shadow out/mushroom.png shadow
python pxw.py rotate out/mushroom.png rot30.png --deg 30
```

`normals` writes a normal map (OpenGL green-up by default, `--green-down` for DirectX) and, with `--relit`, a preview lit from the upper left. `shadow` writes a drop-shadow sprite and a feet anchor for Phaser, Godot and Unity. `rotate` uses RotSprite and adds no colours.

| `normals --relit` | `rotate --deg 30` |
|:---:|:---:|
| ![normals](images/recipes/normals-relit-6x.png) | ![rotated](images/recipes/rotate-30-8x.png) |

## Ship: atlas, Aseprite, tileset

```sh
python pxw.py atlas atlas.png out/mushroom.png pico.png rot30.png
python pxw.py aseprite idle.aseprite idle/knight_?.png --tag idle:0-7
python pxw.py tileset level.png tiles --cell 16 --flip
```

`atlas` shelf-packs mixed sizes into pages with TexturePacker hash JSON and extruded edges. `aseprite` writes a tagged `.aseprite` file with a timing for each frame ([Aseprite](Aseprite)). `tileset` removes duplicate cells (flips count as duplicates with `--flip`) and writes `tiles.png` and `tilemap.json`.

Every picture on this page comes from `.github/images/gallery/make_gallery.py` in the repository, which draws the inputs in code.
