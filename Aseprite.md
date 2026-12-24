pixelwright works with [Aseprite](https://www.aseprite.org/), the pixel-art editor, in both directions. It writes `.aseprite` files with frames, timings and tags, and it reads back what a person changed by hand. You do not need Aseprite installed to run any command on this page.

- [Export frames to an .aseprite file](#export-frames-to-an-aseprite-file)
- [Export a strip, with several tags](#export-a-strip-with-several-tags)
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

## Check a file

With no frames, the command summarises a file it wrote. Each tag is its name, first frame, last frame and direction (0 forward, 1 reverse, 2 ping-pong).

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
  ]
}
```

This reader is for pixelwright's own exports. Do not rely on it for a layered or indexed file saved in Aseprite; export a PNG from there instead.

## What the file holds

- 32-bit RGBA colour, not indexed.
- One layer, named `Layer 1`, with one cel per frame.
- The timing of every frame, and every tag.
- The sprite's colours as the file's palette, when there are 256 or fewer. Above that the file has no palette.

## Carry the palette over

`palette` with `--gpl` writes the locked colours as a GIMP palette, which Aseprite can load. See [Palettes](Palettes).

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

The outputs on this page come from the 1.41.2 release. pixelwright's tests write files and read them back, and when the command was added a separate reader, the `aseprite` package on PyPI, read a 4-frame file too. Opening a file in the Aseprite application, loading the palette there and running an MCP server were not tested for this page.
