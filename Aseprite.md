pixelwright works with [Aseprite](https://www.aseprite.org/), the pixel-art editor, in both directions. It writes `.aseprite` files with frames, timings, tags and layers, and it reads back what a person changed by hand. You do not need Aseprite installed to run any command on this page.

- [Export frames to an .aseprite file](#export-frames-to-an-aseprite-file)
- [Export a strip, with several tags](#export-a-strip-with-several-tags)
- [Write several layers](#write-several-layers)
- [Cut a sprite into parts](#cut-a-sprite-into-parts)
- [Check a file](#check-a-file)
- [What the file holds](#what-the-file-holds)
- [Carry the palette over](#carry-the-palette-over)
- [Learn from a hand edit](#learn-from-a-hand-edit)
- [Aseprite MCP servers](#aseprite-mcp-servers)
- [What was tested](#what-was-tested)

## Export frames to an .aseprite file

Give the output file, then the frames in order. `--duration` takes one value in milliseconds for every frame, or a comma list with one value each. `--tag` is `name:FROM-TO`, counting frames from 0.

```sh
python pxw.py aseprite walk.aseprite walk0.png walk1.png walk2.png walk3.png --duration 100,80,100,80 --tag walk:0-3
```

<!-- outputs: check -->
```json
{
  "ok": true,
  "out": "walk.aseprite",
  "frames": 4,
  "frame_size": [
    16,
    16
  ],
  "palette": 3,
  "tags": [
    "walk"
  ],
  "bytes": 534
}
```

`palette` is 3 for this two-colour sprite because the transparent colour counts as one.

## Export a strip, with several tags

`--sheet W` cuts one horizontal strip into frames W pixels wide, so a sheet from `frames` or `anim` goes straight in. Repeat `--tag` for each animation, and add `:reverse` or `:pingpong` for the direction.

```sh
python pxw.py aseprite strip.aseprite walk-strip.png --sheet 16 --duration 100 --tag idle:0-1:pingpong --tag walk:2-3
```

A width that does not divide the strip stops with exit code 1 and writes nothing:

<!-- outputs: check -->
```json
{
  "ok": false,
  "error": "strip width 64 is not a multiple of --sheet 15"
}
```

So do frames of different sizes:

<!-- outputs: check -->
```json
{
  "ok": false,
  "error": "frames differ in size: [(16, 16), (16, 64)]"
}
```

## Write several layers

Since 1.42.0, `--layer NAME=FILES` puts a layer above the frames, and `--name` names the bottom one. Give one file per frame, separated by commas, or a single still that stays through the whole animation. Repeat it for more layers, bottom first.

```sh
python pxw.py aseprite lit.aseprite walk0.png walk1.png walk2.png walk3.png --name body --layer glow=glow.png
```

<!-- outputs: check -->
```json
{
  "ok": true,
  "out": "lit.aseprite",
  "frames": 4,
  "frame_size": [
    16,
    16
  ],
  "palette": 4,
  "tags": [],
  "bytes": 726,
  "layers": [
    "body",
    "glow"
  ]
}
```

## Cut a sprite into parts

Since 1.42.0, `layers` cuts one still into named parts, each on its own layer, so you can move an arm or a head in Aseprite. Name the front part first. A part is a mask image (white where the part is) or a box as `x0,y0,x1,y1`, where the last column and row are not included.

```sh
python pxw.py layers knight.png parts --part arm=8,6,18,10
```

<!-- outputs: check -->
```json
{
  "ok": true,
  "aseprite": "parts/knight.aseprite",
  "size": [
    20,
    16
  ],
  "layers": [
    {
      "name": "base",
      "pixels": 96,
      "filled": 36,
      "png": "parts/base.png"
    },
    {
      "name": "arm",
      "pixels": 40,
      "filled": 0,
      "png": "parts/arm.png"
    }
  ],
  "stack_equals_still": true
}
```

The `parts` folder gets one PNG for each layer and a layered `knight.aseprite`. Whatever no part claims goes to `base`.

A part hides what is behind it, so moving it would leave a hole. Each lower layer therefore continues 3 pixels under the parts in front (`filled` counts those pixels). The arm above can move 3 pixels and the body stays whole; without the fill, the same move left 12 empty pixels. `--fill` changes the distance, and `--fill 0` turns it off. The fill copies the most common neighbouring colour of that layer, so it adds no new colours. It knows nothing about folds or shading. Repaint it for a larger move.

Nothing is filled under a see-through pixel, because the fill would show. `stack_equals_still` confirms that the layers together give the original picture.

## Check a file

With no frames, the command summarises a file it wrote. Each tag is its name, first frame, last frame and direction (0 forward, 1 reverse, 2 ping-pong). `layers` runs from the bottom up.

```sh
python pxw.py aseprite strip.aseprite
```

<!-- outputs: check -->
```json
{
  "ok": true,
  "file": "strip.aseprite",
  "size": [
    16,
    16
  ],
  "frames": 4,
  "durations": [
    100,
    100,
    100,
    100
  ],
  "tags": [
    [
      "idle",
      0,
      1,
      2
    ],
    [
      "walk",
      2,
      3,
      0
    ]
  ],
  "layers": [
    "Layer 1"
  ]
}
```

This reader is for pixelwright's own exports. It refuses an indexed file or a linked cel, so for a file saved in Aseprite export a PNG from there instead.

## What the file holds

- 32-bit RGBA colour, not indexed.
- One layer, named `Layer 1` unless you name it, plus those you add; each has one cel per frame.
- The timing of every frame, and every tag.
- The sprite's colours as the file's palette, when there are 256 or fewer. Above that the file has no palette.

## Carry the palette over

`palette` with `--gpl` writes the locked colours as a GIMP palette, which Aseprite can load. See [Palettes](Palettes). To turn the sprite into an indexed Aseprite file with that palette, run Aseprite's own command line:

```sh
aseprite --batch q.png --palette pico.gpl --color-mode indexed --save-as x.aseprite
```

## Learn from a hand edit

After you finish a sprite in Aseprite, export it as a PNG at its original size and compare it with the version pixelwright delivered:

```sh
python pxw.py touchup walk0.png edited.png --diff diff.png
```

Here one corner pixel was erased and one pixel was painted yellow. Part of the report:

<!-- outputs: skip (an excerpt of the touchup case; the whole report is in the saved output) -->
```json
{
  "changed": 2,
  "removed": 1,
  "added": 0,
  "recoloured": 1,
  "colours_new": ["ffec27"],
  "hints": ["colours added outside the agent's set: the palette or budget may be short"]
}
```

It also lists colour swaps, stray pixels you cleared and the box of each changed region. `diff.png` shows removed pixels in red, added in green and recoloured in yellow. The agent can then ask why, and write the answer down as a rule for the next sprite. `touchup` only reports; it never fails a sprite.

## Aseprite MCP servers

An Aseprite MCP server lets an agent draw inside the editor. pixelwright does not include one or connect to one; the two meet at the file. Export with `aseprite`, let the agent or a person edit in Aseprite, save a PNG, then run `touchup` and the [gates](Gates) on it.

## What was tested

The outputs on this page come from the 1.42.0 release. pixelwright's tests write files and read them back, and when the command was added a separate reader, the `aseprite` package on PyPI, read a 4-frame file too. The exports were also opened in Aseprite 1.3.18.7 on Windows, in batch mode. Every frame matched pixel for pixel, and the timings and tags were right. The layers flattened to the original picture, and moving a part 3 pixels left no hole. The palette loaded, and `touchup` found a pixel that had been changed and saved in Aseprite. Not tested: an Aseprite MCP server.
