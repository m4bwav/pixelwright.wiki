# pixelwright

pixelwright is an agent plugin for pixel art that an AI agent makes and animates in code. It has three agent skills and one Python script, `pxw.py`. The make half takes an image model's "pixel art" (thousands of colours, a blurred grid, a background) and turns it into a sprite with one pixel per block, a locked palette and hard alpha. The animate half moves parts of an existing still inside masks, so the rest frame is the still byte for byte and nothing outside the masks changes. Both halves end in gates: checks that print JSON and exit 1 when one fails.

It does not render images: an image generator such as ComfyUI or PixelLab does. It does not judge art: artwright's `aw.py pixel` does, and pixelwright calls it as a gate when it is installed.

**1.0.0** (2026-12-03) is the first stable release: the commands, the make recipe and the animation brief keep their meaning until 2.0. Since 0.8.4, the last version these pages described, `pxw.py` grew from 18 commands to 47: tiles and isometric tiles, ramps, RotSprite rotation, sprite stacks, normal maps, shadows, atlases, `.aseprite` export ([Aseprite](Aseprite)), model-animation cleanup (`anim`, `loopcheck`, `fxcheck`) and more. [Recipes](Recipes) shows the common jobs end to end; [Gallery](Gallery) shows every picture on one page; [Effects catalog](Effects-Catalog) shows forty-six animated effects with the command or brief behind each; [Commands](Commands) lists every command; [Versions and upgrading](Versions-And-Upgrading) has the release list. The longer pages (Making pixel art, Palettes, Animating a sprite, Gates) were written and checked against 0.8.4; what they show still works in 1.0.0, but they do not cover the newer commands.

Newest, from 1.43.0 to 1.54.3: [sheets of frames keep their size](Recipes#sheets-of-frames), [glow and metal for lit sprites](Recipes#what-glows-and-what-shines), [one step lighter or darker](Recipes#one-step-lighter-or-darker), [hexagon tiles](Recipes#hexagon-tiles), [cut interface sheets with one template](Recipes#one-template-many-skins), [straighten a grid that bends](Recipes#a-grid-that-bends), [a 3D model in every direction](Recipes#a-3d-model-in-every-direction), [rescue a blurred enlargement](Recipes#rescue-a-blurred-or-compressed-enlargement), [remove a painted checkerboard](Recipes#remove-a-painted-checkerboard), [tile families](Recipes#tile-families-ground-without-a-visible-grid), [many icons from one sheet](Recipes#many-icons-from-one-sheet), and [checks for a cut-out and a strip](Recipes#check-a-cut-out-and-a-strip).

| A model's render | `make` | `normals --relit` | `idle-breathe` |
|:---:|:---:|:---:|:---:|
| ![render](images/recipes/make-render.png) | ![sprite](images/recipes/make-sprite-8x.png) | ![normals](images/recipes/normals-relit-6x.png) | ![idle](images/recipes/idle-breathe-8x.gif) |

```sh
claude plugin marketplace add m4bwav/pixelwright
claude plugin install pixelwright@pixelwright
```

## The smallest example

An image model's render of a mushroom: 132x132 pixels, 10,103 colours, drawn at 6x on a near-white ground and blurred. This recipe snaps it to its grid, clears the ground, reduces it to 8 colours and crops it to 32x32:

<!-- outputs: check -->
```json
{"id": "mushroom", "input": "render.png", "palette": 8, "crop": {"pad": 1, "size": "32x32"}}
```

```sh
python pxw.py make recipe.json out
```

The gates at the end of the output:

```text
  "gates": {
    "alpha_binary": true,
    "colours": 7,
    "colours_outside_palette": 0,
    "within_budget": true,
    "size_ok": true,
    "aw_pixel": {
      "skipped": "artwright's aw.py not found (set PIXELWRIGHT_AW)"
    }
  }
}
```

The render, and the 32x32 sprite the command wrote, both shown with nearest-neighbour scaling (the render at 2x, the sprite at 8x):

![The render: a blurred mushroom on a near-white ground](images/render-2x.png) ![The made sprite: 32x32, 7 colours, clear background](images/mushroom-make-8x.png)

The run had no artwright installed, so the last gate was skipped. With artwright 0.4.1 or later installed, the same sprite passes its verdict too; [Gates](Gates#artwrights-verdict) says which versions that needs.

## How the pages show commands

`pxw.py` on these pages stands for `skills/pixelwright/scripts/pxw.py` inside the plugin, and `sw.py` for `skills/pixelwright-animate/scripts/sw.py`. The command examples were refreshed against the released 0.8.4 tag archive on 2026-10-26, on Windows with Python 3.14.6, numpy 2.5.2 and Pillow 12.3.0. The installation transcript on [Getting started](Getting-Started) retains its stated 0.8.2 provenance; the old-version comparison uses 0.7.0.

Inputs were pictures drawn in code: the mushroom render, a forge still, a gradient and a few small sprites. No real artwork was used. The program is in the repository at `ai-docs/notes/2026-10-24-wiki-verify.py`. Earlier 0.8.2 outputs on Windows and Linux agreed apart from a few version and error-message differences. Python 3.9 and Linux were not re-run for the 0.8.4 update.

## Pages

- [Getting started](Getting-Started): install, Python packages, `doctor`, artwright, where the files land.
- [Recipes](Recipes): common jobs end to end, from a render to an engine atlas, with pictures.
- [Making pixel art](Making-Pixel-Art): the make pipeline step by step on the render, and the recipe.
- [Palettes](Palettes): PICO-8, palette files, a set's own colours, extracting N colours, dithering.
- [Animating a sprite](Animating-A-Sprite): a brief, regions, frames, construction, the review page.
- [Commands](Commands): the `pxw.py` commands in use; the 0.8.4 set in depth, with its options, output fields, streams and exit codes.
- [Command list](Command-List): every command of `pxw.py` 1.54.3 with its options, from the tool's own help.
- [Gates](Gates): what each make and animation gate checks, failing examples, a CI check.
- [Versions and upgrading](Versions-And-Upgrading): each release, and what changed up to 1.0.0.
- [Coming from spritewright](Coming-From-Spritewright): what was renamed and what still works.
- [FAQ](FAQ): painted images, wandering grids, missing artwright, network use.
- [Development](Development): tests, CI, the rules in AGENTS.md, re-running this wiki's checks.

## Elsewhere

- [README](https://github.com/m4bwav/pixelwright#readme) and [CHANGELOG](https://github.com/m4bwav/pixelwright/blob/main/CHANGELOG.md)
- [Release v1.0.0](https://github.com/m4bwav/pixelwright/releases/tag/v1.0.0)
- [Issues](https://github.com/m4bwav/pixelwright/issues)

## Works with other plugins

artwright, sfxwright, askwright, grindwright: see [Works with](Works-with) for what each pairing does.
