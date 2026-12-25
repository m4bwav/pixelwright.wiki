pixelwright works on its own. These plugins either call it or are called by it. For each one, this page covers what passes between them, an example, and when the pair is worth having.

## artwright

[artwright](https://github.com/m4bwav/artwright): artwright's `aw.py` measures pixel art (grid, palette, doubled corners). pixelwright fixes what it finds, and still works on its own.

**Handoff.** pixelwright's `doctor` reports artwright's `aw.py` when it is installed. Grid detection is a fixing step inside pixelwright, so neither plugin needs the other. artwright's doubled-corner count matches pixelwright's `clean.corners`.

**Example.** A render becomes pixel art in pixelwright, artwright-pixel measures it, any doubled corners go back through `clean.corners`, and a second measure reads zero.

**Use both when** you want an outside check on the result, not only pixelwright's own gates.

## polywright

[polywright](https://github.com/m4bwav/polywright): `pw.py directions` renders a 3D model in 4, 8 or 16 facings with its shadow, part colours and normals, and `rendersheet` makes one pixel art sheet of it.

**Handoff.** A folder with the renders and `directions.json` (canvas, scale, pivot, facings, part colours). `rendersheet` also reads such a folder from any other renderer.

**Example.** [A 3D model in every direction](Recipes#a-3d-model-in-every-direction).

**Use both when** a unit has to turn or walk in eight facings and must stay the same unit.

## sfxwright

[sfxwright](https://github.com/m4bwav/sfxwright): pixelwright makes no sound. With sfxwright installed, the actions that need sound go to it (`synth retro` suits pixel games and needs no model), and its `sounds.json` pairs files with strips.

**Handoff.** pixelwright lists its animation strips and the actions that need sound. sfxwright makes them and writes `sounds.json`, which pixelwright reads to pair each strip with its sound.

**Example.** A jump, a hit and a coin pickup are animated in pixelwright. sfxwright synthesises three retro sounds with no model, and the strips ship with their sounds and licences.

**Use both when** a pixel game needs motion and sound to land on the same frame.

## askwright

[askwright](https://github.com/m4bwav/askwright): pixelwright's review page links to an askwright question set or inbox, so keep/redo picks and the questions that go with them sit together.

**Handoff.** The review page's `--link` points at the askwright page for the same batch. Clicks save to `<batch>/picks.json`, and askwright answers land next to them.

**Example.** A batch of twelve sprites: the person marks keep or redo on the review page and answers "which palette?" on the linked askwright page, and the next session reads both files.

**Use both when** a batch needs a person's picks and decisions together.

## grindwright

[grindwright](https://github.com/m4bwav/grindwright): grindwright's animation lane runs pixelwright and tracks each render's start and end images, so a changed input files a redo.

**Handoff.** grindwright picks animation work, runs pixelwright, and records inputs with `grw.py track record`. `track check --add` files a redo when one changes.

**Example.** A character's base sprite is repainted, and grindwright notices and queues every strip built from it.

**Use both when** a game has many sprites and keeps changing. grindwright remembers what depends on what.

## fractalwright

[fractalwright](https://github.com/m4bwav/fractalwright): fractalwright's renders become pixel-art fractals through pixelwright's grid snap and palette lock.
