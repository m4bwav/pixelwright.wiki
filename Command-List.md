<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `pxw.py` 1.54.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`make`](#make) | build sprites from a recipe: snap, cut, palette and clean-up steps on a render, then the gates |
| [`find`](#find) | find pixel art in folders; --study writes native-pixel copies |
| [`tech`](#tech) | read techniques (palette, ramps, outline, dither, AA) off native art |
| [`snap`](#snap) | find the pixel grid of an enlarged or generated image and write it at native size |
| [`bg`](#bg) | clear the background: a flat colour, or --key for a keyed or measured one |
| [`holes`](#holes) | find holes a background cut left in a figure, against the uncut source; --fill closes them |
| [`islands`](#islands) | gate/fix loose pixel islands in animation frames (drop specks, rejoin near pieces) |
| [`debris`](#debris) | gate/fix backdrop leftovers on cut figures: leg-gap pockets, floor haze and shadow, loose floor specks, pinholes and 1 px cracks |
| [`intact`](#intact) | gate animation frames made from one still: no extra pieces, no colour mass that grows or vanishes |
| [`limbcut`](#limbcut) | gate the part cut out to swing: the limb only, no clothing cut along with it |
| [`rigid`](#rigid) | gate a part that moves as one piece (hand, prop): one offset for all its pixels in every frame |
| [`palette`](#palette) | map an image to a palette file, or reduce it to a number of colours; optional ordered dither |
| [`clean`](#clean) | clean a sprite: hard alpha, stray pixels, doubled outline pixels, corners, an outline |
| [`swap`](#swap) | recolour by an exact colour map: team colours, enemy tiers, night tiles |
| [`ramp`](#ramp) | hue-shifted colour ramp from a base colour, or check a ramp for chalky lights |
| [`crop`](#crop) | trim to the figure, then pad or place it on a canvas size |
| [`tile`](#tile) | make a texture repeat without a seam, using only its own colours |
| [`tilecheck`](#tilecheck) | repeat faults of a ground tile; with variants, the gate for mixing them |
| [`tilevary`](#tilevary) | variants of a ground tile with the same border, so any two sit side by side |
| [`hextile`](#hextile) | a hexagon tile from a texture, exact to the pixel and with its three seams closed; or check one |
| [`tilelay`](#tilelay) | lay a tile family over a map: tilemap, and a preview beside the naive repeat |
| [`fit`](#fit) | count unique cells and colours per cell against a console's limits (Game Boy, NES) |
| [`flash`](#flash) | hit-flash frames: palette swap onto a target palette and its inverse, no new colours |
| [`isoorder`](#isoorder) | isometric boxes: draw order per rotation, and what no order can draw right |
| [`isolines`](#isolines) | diagonal edges keep a whole step rhythm (2:1 iso); --tile checks a diamond |
| [`isocircle`](#isocircle) | iso circle: top-plane ellipse w x w/2, or a sheared side-plane circle |
| [`tutorial`](#tutorial) | animated tutorial card (GIF + still) from a JSON spec, for READMEs and wikis |
| [`parallax`](#parallax) | pixel-perfect parallax loop from layers, back to front; gates and a GIF |
| [`strike`](#strike) | attack timing: startup, smear, follow-through hold, recovery flags |
| [`screen`](#screen) | native resolution vs displays (integer scale), tile grid, sprite box and share |
| [`pad`](#pad) | sprite into an edit model's canvas at an integer scale, box in a sidecar |
| [`unpad`](#unpad) | crop the pad box from an edited canvas and box-downscale |
| [`locality`](#locality) | before/after gate: an image edit changed only inside its edit boxes |
| [`action-inputs`](#action-inputs) | first/last-frame stills on a floor strip for an i2v character action |
| [`dirs`](#dirs) | cut a 3x3 eight-direction ring, a 2x2 four-view sheet or a 6x4 walk/attack/hurt sheet into frames, gated |
| [`uikit`](#uikit) | cut a sheet of interface parts by a template of named rectangles: a new sheet is a new skin |
| [`items`](#items) | cut one generated sheet of separate things into a sprite each: one pixel grid, one palette, gated |
| [`font`](#font) | atlas sheet (one character per grid cell) to a TTF, empty cells reported |
| [`rotate`](#rotate) | rotate pixel art without new colours (RotSprite or nearest) |
| [`stack`](#stack) | sprite stack: slices (bottom first) to a sheet of N turned angles |
| [`cubenet`](#cubenet) | fold a 4N x 3N cross sheet into a block: six faces, 12 seam ratios, iso preview |
| [`ladder`](#ladder) | one item at several sizes (16/24/32): shared colours and silhouette; --draft |
| [`legible`](#legible) | sprite vs floor under a tint: per-frame L\*, contrast, region pixels; warns |
| [`carve`](#carve) | four orthographic views (TOP, SIDE, FRONT, BACK) to a slice strip (visual hull) |
| [`tileset`](#tileset) | dedupe cells (flip-aware) to tiles.png + tilemap.json |
| [`palettes`](#palettes) | list the built-in palettes and what else --palette takes |
| [`frames`](#frames) | render a brief's animations: frames, sheet, GIF and gates |
| [`grid`](#grid) | enlarged copy with a numbered pixel grid, to read coordinates |
| [`mask`](#mask) | show a brief's regions in colour over the still, with their pixel counts |
| [`buildup`](#buildup) | put welding and build-up frames before a brief's animation |
| [`assemble`](#assemble) | put construction frames before an animation, part by part, from a plan |
| [`collapse`](#collapse) | rubble, collapse and clear animations from a still and a plan |
| [`contact`](#contact) | enlarged contact sheet of a frame strip |
| [`breathe`](#breathe) | sleep loop from a prone (death) frame: breathing + z |
| [`idle-breathe`](#idle-breathe) | standing idle breath from one still: chest rows widen, head and legs fixed |
| [`anim`](#anim) | animated GIF/frames from an image model -> one grid, one palette, pinned sheet |
| [`loop`](#loop) | cycle period (lag profile) and whole-cycle loop window of aligned frames |
| [`loopcheck`](#loopcheck) | loop gate: seam over the median step, jump frames (flow-off >= 3), jolt |
| [`motion`](#motion) | where a strip or GIF moves: regions, strays, a heat picture; --still boxes as a gate |
| [`halo`](#halo) | does a cut-out sprite still carry its old background in its edge; view and repair |
| [`gait`](#gait) | ground speed of a walk-in-place cycle from its contact foot |
| [`fxcheck`](#fxcheck) | effect sheet gates: one-shot ends empty, no edge clipping, dup/empty frames, loop seam |
| [`squash`](#squash) | squash/stretch keeps the mass: frame area vs the rest frame, one-axis squash flagged |
| [`rain`](#rain) | rain overlay loop: streaks held per spot, phase-offset copies, 2-3 faint shades, rogue drops |
| [`neonrain`](#neonrain) | rain in every colour of the scene's lights falling into pools of flickering colour dashes; hue-stepping light orbs |
| [`snow`](#snow) | snow seen only in the light: 1 px flakes, straight slow falls, depth layers, lifted by a lamp-cone light map |
| [`shine`](#shine) | slanted white band sweeping across a sprite's opaque pixels; palette plus one colour |
| [`glitch`](#glitch) | glitch loop: strip shifts, V-sync bar, scanlines, noise and blank frames; no new colours |
| [`cycle-mirror`](#cycle-mirror) | half a run/walk cycle to the whole: second half mirrored, --keep parts unmirrored |
| [`loopplan`](#loopplan) | combined period of part loops, longer coprime lengths nearby, phase offsets for copies |
| [`lines`](#lines) | line step rhythm at any angle: regular, repeating, curve or broken; thick spots |
| [`clusters`](#clusters) | cluster noise: clusters per colour, orphans, small clusters, weak corner links |
| [`ysort`](#ysort) | y-sort offset where a prop meets the ground; tall or L-shaped props split into pieces |
| [`nineslice`](#nineslice) | 9-slice gate: margins whose middle strips repeat exactly, stretched preview |
| [`overlap`](#overlap) | silhouette-overlap gate: repaint outline vs its guide render (IoU) |
| [`touchup`](#touchup) | what a human's hand edit changed in the agent's sprite (native scale) |
| [`reflect`](#reflect) | water reflection: mirror below the sprite, dither mask, seeded row shifts and pixel drops |
| [`shadow`](#shadow) | drop-shadow sprite + feet anchor JSON (Phaser, Godot, Unity) for a 2D prop |
| [`normals`](#normals) | normal map for 2D lights from a sprite, sheet or GIF |
| [`pack`](#pack) | join frames of one size into a strip |
| [`aseprite`](#aseprite) | frames (or one strip with --sheet W) to a tagged .aseprite file; no frames = summarise OUT |
| [`layers`](#layers) | cut a still into named layers, the pixels each part hides filled in |
| [`iso`](#iso) | square top-down texture to a 2:1 isometric diamond tile, no new colours |
| [`pixelize`](#pixelize) | flat lineless hi-res art to pixel art: source palette, majority vote per cell, no blends |
| [`rendersheet`](#rendersheet) | a 3D model rendered to N facings (polywright's pw.py directions) to one pixel art sheet: one palette, grid and pivot, plus shadow, tint and normal sheets |
| [`tells`](#tells) | generated-art tells: speckle share, even detail, exact mirror (native scale) |
| [`aa`](#aa) | anti-alias check: halftone value between its two colours, no AA on 1:1 or straight steps, concentric bands |
| [`blocks`](#blocks) | is it pixel art everywhere: block size, then per-tile grid and flatness; --expect WxH, --heatmap, --fix (snap to the found grid) |
| [`offgrid`](#offgrid) | render half pixel art, half vector: share of edges off the pixel axes, smooth regions, fix via pixelize |
| [`atlas`](#atlas) | mixed-size sprites shelf-packed into pages + TexturePacker hash JSON, edges extruded |
| [`review`](#review) | serve a folder of takes on 127.0.0.1 and save the picks to picks.json |
| [`doctor`](#doctor) | what is installed and what is missing; run this first |

## Options for every command

```text
usage: pxw.py [-h] [--version]
              {make,find,tech,snap,bg,holes,islands,debris,intact,limbcut,rigid,palette,clean,swap,ramp,crop,tile,tilecheck,tilevary,hextile,tilelay,fit,flash,isoorder,isolines,isocircle,tutorial,parallax,strike,screen,pad,unpad,locality,action-inputs,dirs,uikit,items,font,rotate,stack,cubenet,ladder,legible,carve,tileset,palettes,frames,grid,mask,buildup,assemble,collapse,contact,breathe,idle-breathe,anim,loop,loopcheck,motion,halo,gait,fxcheck,squash,rain,neonrain,snow,shine,glitch,cycle-mirror,loopplan,lines,clusters,ysort,nineslice,overlap,touchup,reflect,shadow,normals,pack,aseprite,layers,iso,pixelize,rendersheet,tells,aa,blocks,offgrid,atlas,review,doctor} ...

pxw.py (pixelwright): real pixel art made from a render, and sprite animation made in code from a
still.

positional arguments:
  {make,find,tech,snap,bg,holes,islands,debris,intact,limbcut,rigid,palette,clean,swap,ramp,crop,tile,tilecheck,tilevary,hextile,tilelay,fit,flash,isoorder,isolines,isocircle,tutorial,parallax,strike,screen,pad,unpad,locality,action-inputs,dirs,uikit,items,font,rotate,stack,cubenet,ladder,legible,carve,tileset,palettes,frames,grid,mask,buildup,assemble,collapse,contact,breathe,idle-breathe,anim,loop,loopcheck,motion,halo,gait,fxcheck,squash,rain,neonrain,snow,shine,glitch,cycle-mirror,loopplan,lines,clusters,ysort,nineslice,overlap,touchup,reflect,shadow,normals,pack,aseprite,layers,iso,pixelize,rendersheet,tells,aa,blocks,offgrid,atlas,review,doctor}
    make                build sprites from a recipe: snap, cut, palette and clean-up steps on a
                        render, then the gates
    find                find pixel art in folders; --study writes native-pixel copies
    tech                read techniques (palette, ramps, outline, dither, AA) off native art
    snap                find the pixel grid of an enlarged or generated image and write it at
                        native size
    bg                  clear the background: a flat colour, or --key for a keyed or measured one
    holes               find holes a background cut left in a figure, against the uncut source;
                        --fill closes them
    islands             gate/fix loose pixel islands in animation frames (drop specks, rejoin near
                        pieces)
    debris              gate/fix backdrop leftovers on cut figures: leg-gap pockets, floor haze
                        and shadow, loose floor specks, pinholes and 1 px cracks
    intact              gate animation frames made from one still: no extra pieces, no colour mass
                        that grows or vanishes
    limbcut             gate the part cut out to swing: the limb only, no clothing cut along with
                        it
    rigid               gate a part that moves as one piece (hand, prop): one offset for all its
                        pixels in every frame
    palette             map an image to a palette file, or reduce it to a number of colours;
                        optional ordered dither
    clean               clean a sprite: hard alpha, stray pixels, doubled outline pixels, corners,
                        an outline
    swap                recolour by an exact colour map: team colours, enemy tiers, night tiles
    ramp                hue-shifted colour ramp from a base colour, or check a ramp for chalky
                        lights
    crop                trim to the figure, then pad or place it on a canvas size
    tile                make a texture repeat without a seam, using only its own colours
    tilecheck           repeat faults of a ground tile; with variants, the gate for mixing them
    tilevary            variants of a ground tile with the same border, so any two sit side by
                        side
    hextile             a hexagon tile from a texture, exact to the pixel and with its three seams
                        closed; or check one
    tilelay             lay a tile family over a map: tilemap, and a preview beside the naive
                        repeat
    fit                 count unique cells and colours per cell against a console's limits (Game
                        Boy, NES)
    flash               hit-flash frames: palette swap onto a target palette and its inverse, no
                        new colours
    isoorder            isometric boxes: draw order per rotation, and what no order can draw right
    isolines            diagonal edges keep a whole step rhythm (2:1 iso); --tile checks a diamond
    isocircle           iso circle: top-plane ellipse w x w/2, or a sheared side-plane circle
    tutorial            animated tutorial card (GIF + still) from a JSON spec, for READMEs and
                        wikis
    parallax            pixel-perfect parallax loop from layers, back to front; gates and a GIF
    strike              attack timing: startup, smear, follow-through hold, recovery flags
    screen              native resolution vs displays (integer scale), tile grid, sprite box and
                        share
    pad                 sprite into an edit model's canvas at an integer scale, box in a sidecar
    unpad               crop the pad box from an edited canvas and box-downscale
    locality            before/after gate: an image edit changed only inside its edit boxes
    action-inputs       first/last-frame stills on a floor strip for an i2v character action
    dirs                cut a 3x3 eight-direction ring, a 2x2 four-view sheet or a 6x4
                        walk/attack/hurt sheet into frames, gated
    uikit               cut a sheet of interface parts by a template of named rectangles: a new
                        sheet is a new skin
    items               cut one generated sheet of separate things into a sprite each: one pixel
                        grid, one palette, gated
    font                atlas sheet (one character per grid cell) to a TTF, empty cells reported
    rotate              rotate pixel art without new colours (RotSprite or nearest)
    stack               sprite stack: slices (bottom first) to a sheet of N turned angles
    cubenet             fold a 4N x 3N cross sheet into a block: six faces, 12 seam ratios, iso
                        preview
    ladder              one item at several sizes (16/24/32): shared colours and silhouette;
                        --draft
    legible             sprite vs floor under a tint: per-frame L*, contrast, region pixels; warns
    carve               four orthographic views (TOP, SIDE, FRONT, BACK) to a slice strip (visual
                        hull)
    tileset             dedupe cells (flip-aware) to tiles.png + tilemap.json
    palettes            list the built-in palettes and what else --palette takes
    frames              render a brief's animations: frames, sheet, GIF and gates
    grid                enlarged copy with a numbered pixel grid, to read coordinates
    mask                show a brief's regions in colour over the still, with their pixel counts
    buildup             put welding and build-up frames before a brief's animation
    assemble            put construction frames before an animation, part by part, from a plan
    collapse            rubble, collapse and clear animations from a still and a plan
    contact             enlarged contact sheet of a frame strip
    breathe             sleep loop from a prone (death) frame: breathing + z
    idle-breathe        standing idle breath from one still: chest rows widen, head and legs fixed
    anim                animated GIF/frames from an image model -> one grid, one palette, pinned
                        sheet
    loop                cycle period (lag profile) and whole-cycle loop window of aligned frames
    loopcheck           loop gate: seam over the median step, jump frames (flow-off >= 3), jolt
    motion              where a strip or GIF moves: regions, strays, a heat picture; --still boxes
                        as a gate
    halo                does a cut-out sprite still carry its old background in its edge; view and
                        repair
    gait                ground speed of a walk-in-place cycle from its contact foot
    fxcheck             effect sheet gates: one-shot ends empty, no edge clipping, dup/empty
                        frames, loop seam
    squash              squash/stretch keeps the mass: frame area vs the rest frame, one-axis
                        squash flagged
    rain                rain overlay loop: streaks held per spot, phase-offset copies, 2-3 faint
                        shades, rogue drops
    neonrain            rain in every colour of the scene's lights falling into pools of
                        flickering colour dashes; hue-stepping light orbs
    snow                snow seen only in the light: 1 px flakes, straight slow falls, depth
                        layers, lifted by a lamp-cone light map
    shine               slanted white band sweeping across a sprite's opaque pixels; palette plus
                        one colour
    glitch              glitch loop: strip shifts, V-sync bar, scanlines, noise and blank frames;
                        no new colours
    cycle-mirror        half a run/walk cycle to the whole: second half mirrored, --keep parts
                        unmirrored
    loopplan            combined period of part loops, longer coprime lengths nearby, phase
                        offsets for copies
    lines               line step rhythm at any angle: regular, repeating, curve or broken; thick
                        spots
    clusters            cluster noise: clusters per colour, orphans, small clusters, weak corner
                        links
    ysort               y-sort offset where a prop meets the ground; tall or L-shaped props split
                        into pieces
    nineslice           9-slice gate: margins whose middle strips repeat exactly, stretched
                        preview
    overlap             silhouette-overlap gate: repaint outline vs its guide render (IoU)
    touchup             what a human's hand edit changed in the agent's sprite (native scale)
    reflect             water reflection: mirror below the sprite, dither mask, seeded row shifts
                        and pixel drops
    shadow              drop-shadow sprite + feet anchor JSON (Phaser, Godot, Unity) for a 2D prop
    normals             normal map for 2D lights from a sprite, sheet or GIF
    pack                join frames of one size into a strip
    aseprite            frames (or one strip with --sheet W) to a tagged .aseprite file; no frames
                        = summarise OUT
    layers              cut a still into named layers, the pixels each part hides filled in
    iso                 square top-down texture to a 2:1 isometric diamond tile, no new colours
    pixelize            flat lineless hi-res art to pixel art: source palette, majority vote per
                        cell, no blends
    rendersheet         a 3D model rendered to N facings (polywright's pw.py directions) to one
                        pixel art sheet: one palette, grid and pivot, plus shadow, tint and normal
                        sheets
    tells               generated-art tells: speckle share, even detail, exact mirror (native
                        scale)
    aa                  anti-alias check: halftone value between its two colours, no AA on 1:1 or
                        straight steps, concentric bands
    blocks              is it pixel art everywhere: block size, then per-tile grid and flatness;
                        --expect WxH, --heatmap, --fix (snap to the found grid)
    offgrid             render half pixel art, half vector: share of edges off the pixel axes,
                        smooth regions, fix via pixelize
    atlas               mixed-size sprites shelf-packed into pages + TexturePacker hash JSON,
                        edges extruded
    review              serve a folder of takes on 127.0.0.1 and save the picks to picks.json
    doctor              what is installed and what is missing; run this first

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
```

## make

Build sprites from a recipe: snap, cut, palette and clean-up steps on a render, then the gates

<details><summary>Usage and options</summary>

```text
usage: pxw.py make [-h] [--root ROOT] [--no-aw] recipe outdir

positional arguments:
  recipe
  outdir

options:
  -h, --help   show this help message and exit
  --root ROOT
  --no-aw
```

</details>

## find

Find pixel art in folders; --study writes native-pixel copies

## tech

Read techniques (palette, ramps, outline, dither, AA) off native art

## snap

Find the pixel grid of an enlarged or generated image and write it at native size

<details><summary>Usage and options</summary>

```text
usage: pxw.py snap [-h] [--scale SCALE] [--offset OFFSET] [--max MAX] [--elastic {auto,on,off}]
                   [--detector {auto,coherence}] [--pitch-fallback {runlen,off}]
                   input out

positional arguments:
  input
  out

options:
  -h, --help            show this help message and exit
  --scale SCALE
  --offset OFFSET       X,Y of the first block edge, with --scale
  --max MAX
  --elastic {auto,on,off}
                        walk each cell edge to the nearest strong boundary (auto: when either axis
                        coherence < 0.7)
  --detector {auto,coherence}
                        auto also checks for blurred, compressed, wide, drifting or bent grids;
                        coherence is the detector of 1.45 and older alone
  --pitch-fallback {runlen,off}
                        no grid found: snap at the modal same-colour run length (elastic); off
                        keeps the image
```

</details>

## bg

Clear the background: a flat colour, or --key for a keyed or measured one

<details><summary>Usage and options</summary>

```text
usage: pxw.py bg [-h] [--colour COLOUR] [--tol TOL] [--holes HOLES] [--fringe FRINGE] [--key KEY]
                 [--ramp RAMP] [--shadow]
                 input out

positional arguments:
  input
  out

options:
  -h, --help       show this help message and exit
  --colour COLOUR
  --tol TOL
  --holes HOLES    also clear enclosed background patches of N+ pixels
  --fringe FRINGE  peel edge pixels that are a mix of the background and the pixel inside them
                   (line within F x tol/4), up to two rings (the blend halo of a soft render);
                   fringe_left is reported either way
  --key KEY        chroma key: green, magenta, blue or R,G,B (keys every matching pixel, spill
                   clamped); measured (background read from the border, edge-connected, line
                   unmix); auto (measured, refused when the subject is too close to the
                   background)
  --ramp RAMP      LOW,HIGH key-channel excess for a soft alpha ramp (default binary cut at 62.5)
  --shadow         also clear the cast shadow (background hue, darker)
```

</details>

## holes

Find holes a background cut left in a figure, against the uncut source; --fill closes them

<details><summary>Usage and options</summary>

```text
usage: pxw.py holes [-h] [--source SOURCE] [--min MIN] [--tol TOL] [--leak LEAK] [--fill FILL]
                    input

positional arguments:
  input

options:
  -h, --help       show this help message and exit
  --source SOURCE  the uncut render, same size: sorts gaps from bites
  --min MIN
  --tol TOL
  --leak LEAK      subject pixels cleared from outside allowed (needs --source)
  --fill FILL      write a copy with the bites restored (from --source, else the nearest colour)
```

</details>

## islands

Gate/fix loose pixel islands in animation frames (drop specks, rejoin near pieces)

<details><summary>Usage and options</summary>

```text
usage: pxw.py islands [-h] [--speck SPECK] [--reach REACH] [--fix] frames [frames ...]

positional arguments:
  frames         frame PNGs or folders

options:
  -h, --help     show this help message and exit
  --speck SPECK  pieces under this fraction of the main body are dropped
  --reach REACH  pieces this close (px) slide into contact
  --fix          rewrite the frames in place
```

</details>

## debris

Gate/fix backdrop leftovers on cut figures: leg-gap pockets, floor haze and shadow, loose floor specks, pinholes and 1 px cracks

<details><summary>Usage and options</summary>

```text
usage: pxw.py debris [-h] [--bg BG] [--bg-from BG_FROM] [--lying LYING] [--fix] files [files ...]

positional arguments:
  files              cut stills or frame PNGs

options:
  -h, --help         show this help message and exit
  --bg BG            backdrop colour RRGGBB
  --bg-from BG_FROM  read the backdrop colour from pixel (1,1) of this uncut image
  --lying LYING      regex on file names of lying frames (death, trip): only pinholes are judged
  --fix              rewrite the files in place
```

</details>

## intact

Gate animation frames made from one still: no extra pieces, no colour mass that grows or vanishes

<details><summary>Usage and options</summary>

```text
usage: pxw.py intact [-h] [--mass MASS] [--floor FLOOR] [--area AREA] [--lost] [--speck SPECK]
                     [--ghost GHOST]
                     ref frames [frames ...]

positional arguments:
  ref            the still the frames were made from
  frames         frame PNGs or folders

options:
  -h, --help     show this help message and exit
  --mass MASS    hue-bin change allowed, as a fraction of the still's
  --floor FLOOR  ...and at least this fraction of the figure area
  --area AREA    total opaque area change allowed
  --lost         also flag hue mass that shrinks (a dropped limb)
  --speck SPECK  still pieces under this fraction of the figure are ignored
  --ghost GHOST  opt-in: flag inner dark outline growth over this fraction (old edge of a moved
                 arm left behind); use on arm/upper-body frames, crossing legs raise it
```

</details>

## limbcut

Gate the part cut out to swing: the limb only, no clothing cut along with it

<details><summary>Usage and options</summary>

```text
usage: pxw.py limbcut [-h] --hand HAND [--facing {right,left}] [--slab SLAB] [--side SIDE]
                      [--cross CROSS]
                      ref mask

positional arguments:
  ref                   the still the piece was cut from
  mask                  PNG, white where the piece is (same size as the still)

options:
  -h, --help            show this help message and exit
  --hand HAND           x0,y0,x1,y1 of the hand (or the limb's end) in still pixels
  --facing {right,left}
  --slab SLAB
  --side SIDE
  --cross CROSS
```

</details>

## rigid

Gate a part that moves as one piece (hand, prop): one offset for all its pixels in every frame

<details><summary>Usage and options</summary>

```text
usage: pxw.py rigid [-h] --box BOX [--match MATCH] [--torn TORN] [--reach REACH]
                    ref frames [frames ...]

positional arguments:
  ref            the still the frames were made from
  frames         frame PNGs or folders

options:
  -h, --help     show this help message and exit
  --box BOX      x0,y0,x1,y1 in still pixels: the part that must move as one piece (a hand)
  --match MATCH  share of a row's pixels that must match at its best offset
  --torn TORN    share of torn rows allowed per frame
  --reach REACH  largest sideways move of the part searched, px
```

</details>

## palette

Map an image to a palette file, or reduce it to a number of colours; optional ordered dither

<details><summary>Usage and options</summary>

```text
usage: pxw.py palette [-h] [--palette PALETTE] [--colours COLOURS]
                      [--dither {bayer2,bayer4,bayer8,fs,atkinson}]
                      [--dither-strength DITHER_STRENGTH] [--sort {luma,hue,sat,val}]
                      [--dither-space {srgb,linear}] [--max-step MAX_STEP] [--gpl GPL]
                      [--reduce {median,merge,cluster}] [--merge-threshold MERGE_THRESHOLD]
                      [--hue-gate]
                      input out

positional arguments:
  input
  out

options:
  -h, --help            show this help message and exit
  --palette PALETTE
  --colours COLOURS
  --dither {bayer2,bayer4,bayer8,fs,atkinson}
                        fs: Floyd-Steinberg; atkinson: quieter lights and darks; both stills only
  --dither-strength DITHER_STRENGTH
                        with fs or atkinson: share of the error passed on, 0..1
  --sort {luma,hue,sat,val}
                        order of --gpl and the reported palette
  --dither-space {srgb,linear}
  --max-step MAX_STEP   no dither between colours further apart in OKLab lightness
  --gpl GPL
  --reduce {median,merge,cluster}
                        --colours picker: median cut (averaged boxes), merge (frequency-ordered
                        OKLab) or cluster (k-means in OKLab, nearest to the source); the last two
                        invent no colours
  --merge-threshold MERGE_THRESHOLD
                        OKLab distance that joins a colour to a cluster
  --hue-gate            exit 1 when an area changes hue at the snap (shift.hue_areas; always
                        reported)
```

</details>

## clean

Clean a sprite: hard alpha, stray pixels, doubled outline pixels, corners, an outline

<details><summary>Usage and options</summary>

```text
usage: pxw.py clean [-h] [--alpha ALPHA] [--orphans] [--thin] [--outline OUTLINE]
                    [--light {top-left,top-right,top,none}] [--corners] [--square-lines [COLOR]]
                    [--outline-width OUTLINE_WIDTH] [--outline-shape {diamond,square,circle}]
                    [--inside]
                    input out

positional arguments:
  input
  out

options:
  -h, --help            show this help message and exit
  --alpha ALPHA
  --orphans
  --thin
  --outline OUTLINE     auto, selective or R,G,B
  --light {top-left,top-right,top,none}
  --corners             pixel-perfect lines in the darkest colour
  --square-lines [COLOR]
                        fill diagonal-only joins so lines are 4-connected (default the darkest
                        colour); not with --corners
  --outline-width OUTLINE_WIDTH
                        thick band of N px grown outside the sprite (default: 1 px on its edge)
  --outline-shape {diamond,square,circle}
  --inside              band on the sprite's own edge pixels (inline)
```

</details>

## swap

Recolour by an exact colour map: team colours, enemy tiers, night tiles

<details><summary>Usage and options</summary>

```text
usage: pxw.py swap [-h] [--map MAP] [--from SRC] [--to DST] [--ramp RAMP] [--step STEP]
                   [--mask MASK] [--palette PALETTE] [--by {touch,colour}]
                   input out

positional arguments:
  input                a PNG, or a folder of PNGs (frames)
  out                  a PNG, or a folder when input is one

options:
  -h, --help           show this help message and exit
  --map MAP            JSON object: each hex colour to its replacement
  --from SRC           palette file, index to index with --to
  --to DST
  --ramp RAMP          palette file, dark to light: each colour to the entry at its lightness rank
  --step STEP          +N lighter or -N darker along each colour's palette ramp
  --mask MASK          with --step: only pixels white in this PNG
  --palette PALETTE    with --step: ramps from this palette (default: the image's own colours)
  --by {touch,colour}  with --step and no --palette: find ramps by which colours touch (default),
                       or by hue and chroma alone, as before 1.53.0
```

</details>

## ramp

Hue-shifted colour ramp from a base colour, or check a ramp for chalky lights

<details><summary>Usage and options</summary>

```text
usage: pxw.py ramp [-h] [--base BASE] [--check CHECK] [--material {metal,ice,slime}]
                   [--steps STEPS] [--shift SHIFT] [--ratio RATIO] [--top TOP] [--gpl GPL]
                   [--wheel WHEEL] [--desat DESAT] [--png PNG]

options:
  -h, --help            show this help message and exit
  --base BASE           build: base colour hex or R,G,B
  --check CHECK         check: palette file, dark to light
  --material {metal,ice,slime}
                        with --check: material rules instead of the chalky/burn flags (metal: 5+
                        steps, wide value range, warns on warm or chromatic lights; ice: 6 cool
                        steps to snow white; slime: 4 tones, hard highlight)
  --steps STEPS
  --shift SHIFT         max hue lean in degrees: lights to yellow, darks to blue-violet
  --ratio RATIO         ramp_chalky when the top step's chroma is under this share of the next
  --top TOP             OKLab lightness of the top step; lower keeps strong reds and blues more
                        chromatic
  --gpl GPL             with --base: write the ramp as a GIMP palette
  --wheel WHEEL         with --base: N rows, the ramp turned 360/N degrees of hue per row
  --desat DESAT         with --wheel: add each row's middle steps with chroma times this
  --png PNG             with --wheel: swatch grid PNG
```

</details>

## crop

Trim to the figure, then pad or place it on a canvas size

<details><summary>Usage and options</summary>

```text
usage: pxw.py crop [-h] [--pad PAD] [--size SIZE] [--anchor {bottom,centre}] [--floor 0-255]
                   input out

positional arguments:
  input
  out

options:
  -h, --help            show this help message and exit
  --pad PAD
  --size SIZE           pow2 or WxH
  --anchor {bottom,centre}
  --floor 0-255         treat alpha below this as empty and clear it (16 for a model's transparent
                        PNG)
```

</details>

## tile

Make a texture repeat without a seam, using only its own colours

<details><summary>Usage and options</summary>

```text
usage: pxw.py tile [-h] [--band BAND] input out

positional arguments:
  input
  out

options:
  -h, --help   show this help message and exit
  --band BAND
```

</details>

## tilecheck

Repeat faults of a ground tile; with variants, the gate for mixing them

<details><summary>Usage and options</summary>

```text
usage: pxw.py tilecheck [-h] [--feature PNG [PNG ...]] [--ring RING] [--max-drift MAX_DRIFT]
                        [--strict]
                        base [variants ...]

positional arguments:
  base
  variants              tiles that must mix with the base and each other

options:
  -h, --help            show this help message and exit
  --feature PNG [PNG ...]
                        rarer tiles (flowers, a crack): new colours and a shifted mean are
                        allowed, the ring is not
  --ring RING           border that every tile shares, in px (default: 1, 2 from 48 px tiles on)
  --max-drift MAX_DRIFT
                        mean colour distance to the base, OKLab x100 (default 2)
  --strict              exit 1 on the base's own faults too (slabs have a real border)
```

</details>

## tilevary

Variants of a ground tile with the same border, so any two sit side by side

<details><summary>Usage and options</summary>

```text
usage: pxw.py tilevary [-h] [--count COUNT] [--ring RING] [--band BAND] [--seed SEED]
                       [--from PNG [PNG ...]] [--keep-colours] [--mask]
                       base outdir

positional arguments:
  base                  a tile that already wraps (pxw.py tile)
  outdir

options:
  -h, --help            show this help message and exit
  --count COUNT
  --ring RING           border kept from the base, in px (default: 1, 2 from 48 px tiles on)
  --band BAND           px behind the ring where the join may run (default: an eighth of the tile)
  --seed SEED
  --from PNG [PNG ...]  edited pictures of the tile to join in, instead of other parts of its own
                        texture
  --keep-colours        with --from: keep the pictures' own colours (features)
  --mask                also write the area an edit model may repaint (white)
```

</details>

## hextile

A hexagon tile from a texture, exact to the pixel and with its three seams closed; or check one

<details><summary>Usage and options</summary>

```text
usage: pxw.py hextile [-h] [--size SIZE] [--flat] [--band BAND] [--map MAP] [--check] input [out]

positional arguments:
  input        an opaque ground texture; with --check a finished hexagon tile
  out

options:
  -h, --help   show this help message and exit
  --size SIZE  WxH of the tile (default 32x32, whose slanted sides are clean 2:1 lines)
  --flat       flat side on top (default: a point on top)
  --band BAND  px in which the texture may be joined to itself (default a quarter of the tile)
  --map MAP    also write 6 x 6 tiles laid out
  --check      input is a finished tile: exit 1 on a wrong outline or a visible seam
```

</details>

## tilelay

Lay a tile family over a map: tilemap, and a preview beside the naive repeat

<details><summary>Usage and options</summary>

```text
usage: pxw.py tilelay [-h] [--feature PNG [PNG ...]] [--feature-share SHARE] [--map MAP]
                      [--seed SEED] [--zoom ZOOM]
                      outdir base [variants ...]

positional arguments:
  outdir
  base
  variants

options:
  -h, --help            show this help message and exit
  --feature PNG [PNG ...]
                        rare tiles, never close to each other
  --feature-share SHARE
                        of the cells (default 0.05)
  --map MAP             columns x rows in tiles (default 16x12)
  --seed SEED
  --zoom ZOOM           preview scale (default 1)
```

</details>

## fit

Count unique cells and colours per cell against a console's limits (Game Boy, NES)

<details><summary>Usage and options</summary>

```text
usage: pxw.py fit [-h] [--target {gb,nes}] [--cell CELL] [--tiles TILES] [--colours COLOURS]
                  [--area AREA] [--flip] [--sprite] [--scene] [--shared SHARED]
                  input

positional arguments:
  input

options:
  -h, --help         show this help message and exit
  --target {gb,nes}
  --cell CELL
  --tiles TILES
  --colours COLOURS
  --area AREA
  --flip
  --sprite           nes: one sprite, 3 colours plus the shared one, NES colours only
  --scene            nes: whole scene, 12 colours plus shared; 3+shared per 8x8 reported
  --shared SHARED    the colour every sprite shares (hex)
```

</details>

## flash

Hit-flash frames: palette swap onto a target palette and its inverse, no new colours

<details><summary>Usage and options</summary>

```text
usage: pxw.py flash [-h] [--to TO] [--red] input outdir

positional arguments:
  input
  outdir

options:
  -h, --help  show this help message and exit
  --to TO     sprite whose colours are the target palette (e.g. the player)
  --red       target a built-in red set
```

</details>

## isoorder

Isometric boxes: draw order per rotation, and what no order can draw right

<details><summary>Usage and options</summary>

```text
usage: pxw.py isoorder [-h] [--items] [--tile TILE] [--rise RISE] [--rot {0,1,2,3,all}]
                       [--out OUT]
                       input

positional arguments:
  input                JSON list of {"name", "at": [x,y,z], "size": [w,d,h], "item"?, "color"?} in
                       tiles

options:
  -h, --help           show this help message and exit
  --items              sort whole items (parts sharing "item"), each one sprite
  --tile TILE          floor tile in pixels (default 64x32)
  --rise RISE          pixels one tile of height covers (default 32)
  --rot {0,1,2,3,all}  quarter turn (default all)
  --out OUT            PNG: each rotation drawn right, and below it the pixels a painted order
                       gets wrong in red

ok and exit 0 mean only that wrong_px is 0 at every turn. Identical boxes, or flat parts
overlapping in one plane, exit 0 with an arbitrary order, so a script must read no_order as well.
no_order also counts overlaps hidden behind a third part: a listed group can sometimes be painted
right in another order.
```

</details>

## isolines

Diagonal edges keep a whole step rhythm (2:1 iso); --tile checks a diamond

<details><summary>Usage and options</summary>

```text
usage: pxw.py isolines [-h] [--ratio RATIO] [--min-len MIN_LEN] [--color COLOR] [--tile TILE]
                       [--json JSON]
                       input

positional arguments:
  input

options:
  -h, --help         show this help message and exit
  --ratio RATIO
  --min-len MIN_LEN
  --color COLOR      hex of a drawn outline colour (default: opaque pixels next to clear ones)
  --tile TILE        WxH with W = 2H: lattice and mirror check of a diamond tile
  --json JSON        also write the report here
```

</details>

## isocircle

Iso circle: top-plane ellipse w x w/2, or a sheared side-plane circle

<details><summary>Usage and options</summary>

```text
usage: pxw.py isocircle [-h] [--w W] [--plane {top,left,right}] [--color COLOR] [--fill FILL] out

positional arguments:
  out

options:
  -h, --help            show this help message and exit
  --w W
  --plane {top,left,right}
  --color COLOR
  --fill FILL           hex fill inside the outline
```

</details>

## tutorial

Animated tutorial card (GIF + still) from a JSON spec, for READMEs and wikis

<details><summary>Usage and options</summary>

```text
usage: pxw.py tutorial [-h] [--name NAME] [--scale SCALE] [--ms MS] [--max-frames MAX_FRAMES]
                       [--still STILL]
                       spec outdir

positional arguments:
  spec                  card JSON: title, subtitle, size, layout cols|rows, panels [{label, art,
                        notes, tag}]
  outdir

options:
  -h, --help            show this help message and exit
  --name NAME           file stem for the .gif, .png and .json
  --scale SCALE         integer upscale of the native card
  --ms MS               ms per frame unless the spec sets ms
  --max-frames MAX_FRAMES
                        cap on the common loop of all panels
  --still STILL         frame saved as the still PNG
```

</details>

## parallax

Pixel-perfect parallax loop from layers, back to front; gates and a GIF

<details><summary>Usage and options</summary>

```text
usage: pxw.py parallax [-h] --width WIDTH [--height HEIGHT] [--speeds SPEEDS] [--delay DELAY]
                       [--overlay OVERLAY] [--scale SCALE] [--plan]
                       [items ...]

positional arguments:
  items              layer PNGs back to front, then the output folder

options:
  -h, --help         show this help message and exit
  --width WIDTH      canvas width W = loop length in frames
  --height HEIGHT
  --speeds SPEEDS    comma list: a W-wide layer is tiled k times (k px/frame; 0 = static)
  --delay DELAY      ms per frame in loop.gif
  --overlay OVERLAY  SHEET.png:FRAMES, a cycle drawn bottom-centre; FRAMES must divide W
  --scale SCALE
  --plan             list speeds and overlay cycles for --width; no render
```

</details>

## strike

Attack timing: startup, smear, follow-through hold, recovery flags

<details><summary>Usage and options</summary>

```text
usage: pxw.py strike [-h] [--ms MS] [--fps FPS] [--phases PHASES] [--frame-width FRAME_WIDTH]
                     [--weight {light,medium,heavy}] [--json]
                     input

positional arguments:
  input                 folder of frames or a horizontal strip

options:
  -h, --help            show this help message and exit
  --ms MS               ms per frame, comma list
  --fps FPS
  --phases PHASES       A,S,B,F,R,I per frame (default: inferred from the biggest leaps)
  --frame-width FRAME_WIDTH
  --weight {light,medium,heavy}
  --json                accepted for symmetry; output is always JSON
```

</details>

## screen

Native resolution vs displays (integer scale), tile grid, sprite box and share

<details><summary>Usage and options</summary>

```text
usage: pxw.py screen [-h] [--native NATIVE] [--display DISPLAY] [--tile TILE] [--sprite SPRITE]
                     [--json]

options:
  -h, --help         show this help message and exit
  --native NATIVE    WxH (omit to list natives 240..640 wide that scale exactly)
  --display DISPLAY  WxH, repeatable (default 1920x1080, 2560x1440, 3840x2160)
  --tile TILE
  --sprite SPRITE
  --json             accepted for symmetry; output is always JSON
```

</details>

## pad

Sprite into an edit model's canvas at an integer scale, box in a sidecar

<details><summary>Usage and options</summary>

```text
usage: pxw.py pad [-h] [--canvas CANVAS] [--margin MARGIN] [--border BORDER] [--box BOX]
                  [--beside]
                  input out

positional arguments:
  input
  out

options:
  -h, --help       show this help message and exit
  --canvas CANVAS
  --margin MARGIN
  --border BORDER  hex border colour
  --box BOX        sidecar path (default: out with .json)
  --beside         master on the left half, the box is the empty right half: a new cast member
                   drawn there keeps the master's pixel size (unpad reads it back)
```

</details>

## unpad

Crop the pad box from an edited canvas and box-downscale

<details><summary>Usage and options</summary>

```text
usage: pxw.py unpad [-h] --box BOX [--tol TOL] [--before BEFORE] [--edit EDIT]
                    [--threshold THRESHOLD] [--max-changed MAX_CHANGED] [--max-mae MAX_MAE]
                    input out

positional arguments:
  input
  out

options:
  -h, --help            show this help message and exit
  --box BOX
  --tol TOL
  --before BEFORE       the padded canvas sent to the model: run the locality gate first
  --edit EDIT           with --before: U0,V0,U1,V1 box (shares of the canvas) the edit may change;
                        repeatable. Without it only the border is checked
  --threshold THRESHOLD
  --max-changed MAX_CHANGED
  --max-mae MAX_MAE
```

</details>

## locality

Before/after gate: an image edit changed only inside its edit boxes

<details><summary>Usage and options</summary>

```text
usage: pxw.py locality [-h] [--box BOX] [--edit EDIT] [--protect PROTECT] [--margin MARGIN]
                       [--threshold THRESHOLD] [--max-changed MAX_CHANGED] [--max-mae MAX_MAE]
                       [--max-component MAX_COMPONENT] [--diff DIFF]
                       before after

positional arguments:
  before
  after

options:
  -h, --help            show this help message and exit
  --box BOX             pad sidecar: the pad border must not change
  --edit EDIT           U0,V0,U1,V1 box (shares of the image) that may change; repeatable
  --protect PROTECT     U0,V0,U1,V1 box that must not change; repeatable
  --margin MARGIN       edit boxes grow by this share before the check
  --threshold THRESHOLD
                        channel change (0-255, after a 3x3 blur) that counts
  --max-changed MAX_CHANGED
                        largest changed share of a region
  --max-mae MAX_MAE     largest mean absolute difference of a region
  --max-component MAX_COMPONENT
                        largest connected change in pixels (off by default)
  --diff DIFF           write a diff PNG: changes red, edit boxes green, protect boxes orange
```

</details>

## action-inputs

First/last-frame stills on a floor strip for an i2v character action

<details><summary>Usage and options</summary>

```text
usage: pxw.py action-inputs [-h] [--last LAST] [--name NAME] [--size SIZE] [--multiple MULTIPLE]
                            [--fill FILL] [--ground GROUND] [--strip STRIP] [--bg BG]
                            [--floor FLOOR] [--shade SHADE] [--tol TOL]
                            [--max-overlap MAX_OVERLAP]
                            input outdir

positional arguments:
  input                 the stance sprite (first frame, and last unless --last)
  outdir

options:
  -h, --help            show this help message and exit
  --last LAST           a different end pose (default: the stance, so the loop closes)
  --name NAME
  --size SIZE           WxH or a preset: h3-480, h3-608, h3-768, h3-480-portrait, h3-608-portrait,
                        h3-768-portrait
  --multiple MULTIPLE   round a WxH size down to this step
  --fill FILL           largest sprite height as a share of canvas height
  --ground GROUND       ground line as a share of canvas height
  --strip STRIP         floor strip height as a share of canvas height
  --bg BG               hex background (the key for pxw.py anim later)
  --floor FLOOR         hex strip colour (default: the background times --shade)
  --shade SHADE
  --tol TOL             RGB distance (sum) counted as the key colour
  --max-overlap MAX_OVERLAP
```

</details>

## dirs

Cut a 3x3 eight-direction ring, a 2x2 four-view sheet or a 6x4 walk/attack/hurt sheet into frames, gated

<details><summary>Usage and options</summary>

```text
usage: pxw.py dirs [-h] [--grid {3x3,2x2,6x4}] [--names NAMES] [--repeat REPEAT] [--bg BG]
                   [--tol TOL]
                   input outdir

positional arguments:
  input
  outdir

options:
  -h, --help            show this help message and exit
  --grid {3x3,2x2,6x4}
  --names NAMES         comma list of frame names in reading order (8 for 3x3 skipping the centre,
                        4 for 2x2, 24 for 6x4)
  --repeat REPEAT       2x2: silhouette overlap that counts as a repeated view
  --bg BG               hex background (default: the top-left pixel)
  --tol TOL
```

</details>

## uikit

Cut a sheet of interface parts by a template of named rectangles: a new sheet is a new skin

<details><summary>Usage and options</summary>

```text
usage: pxw.py uikit [-h] [--reach REACH] [--view VIEW] [--propose TEMPLATE] [--gap GAP]
                    sheet [template] [outdir]

positional arguments:
  sheet               the sheet with a transparent background, at the template's size or 2, 3, 4
                      ... times it
  template            JSON: {"size": [w, h], "parts": {"panel": [x, y, w, h], "button.hover":
                      ...}}
  outdir

options:
  -h, --help          show this help message and exit
  --reach REACH       px (of the template) a shape may stand over its rectangle (default 3)
  --view VIEW         also write the sheet with the rectangles drawn on it; red: empty or too far
                      over
  --propose TEMPLATE  write a first template from the shapes on the sheet instead
  --gap GAP           with --propose: shapes this many px apart are one part (default 2)
```

</details>

## items

Cut one generated sheet of separate things into a sprite each: one pixel grid, one palette, gated

<details><summary>Usage and options</summary>

```text
usage: pxw.py items [-h] --sheet SHEET [--names NAMES] [--size SIZE] [--anchor {bottom,centre}]
                    [--scale SCALE] [--colours COLOURS] [--palette PALETTE] [--colour COLOUR]
                    [--tol TOL] [--holes HOLES] [--fringe FRINGE]
                    input outdir

positional arguments:
  input
  outdir

options:
  -h, --help            show this help message and exit
  --sheet SHEET         ROWSxCOLS of things on the sheet, e.g. 4x4
  --names NAMES         comma list of file names in reading order (default 01, 02, ...)
  --size SIZE           WxH canvas of every sprite (default: the largest item)
  --anchor {bottom,centre}
  --scale SCALE         image pixels per art pixel, when the grid is not found
  --colours COLOURS     colours for the whole sheet (default 32)
  --palette PALETTE     use this palette instead (.hex, .gpl or a Lospec name)
  --colour COLOUR       background colour (default: the most common border colour)
  --tol TOL
  --holes HOLES         also clear enclosed background patches of this many art pixels or more; 0
                        keeps them all (default: 1 on a coloured background, 0 on white or grey)
  --fringe FRINGE       peel edge pixels that are mixed with the background (default: 2 on a
                        coloured background, 0 on white or grey)
```

</details>

## font

Atlas sheet (one character per grid cell) to a TTF, empty cells reported

<details><summary>Usage and options</summary>

```text
usage: pxw.py font [-h] --grid GRID --chars CHARS [--px PX] [--baseline BASELINE] [--mono]
                   [--gap GAP] [--fill FILL] [--name NAME] [--bg BG] [--tol TOL]
                   input out

positional arguments:
  input
  out

options:
  -h, --help           show this help message and exit
  --grid GRID          COLSxROWS of the atlas
  --chars CHARS        the characters in reading order; a space skips a cell
  --px PX              font pixels per cell WxH (default: the cell's image pixels)
  --baseline BASELINE  font-pixel row from the top where the baseline sits (default: the bottom)
  --mono               fixed advance = cell width (default: trimmed to the ink + --gap)
  --gap GAP
  --fill FILL          share of a sampled block that must be ink
  --name NAME
  --bg BG              hex background (default: the top-left pixel)
  --tol TOL
```

</details>

## rotate

Rotate pixel art without new colours (RotSprite or nearest)

<details><summary>Usage and options</summary>

```text
usage: pxw.py rotate [-h] --deg DEG [--pivot PIVOT] [--method {rotsprite,nearest}] input out

positional arguments:
  input
  out

options:
  -h, --help            show this help message and exit
  --deg DEG
  --pivot PIVOT         X,Y (default: the centre)
  --method {rotsprite,nearest}
```

</details>

## stack

Sprite stack: slices (bottom first) to a sheet of N turned angles

<details><summary>Usage and options</summary>

```text
usage: pxw.py stack [-h] [--angles ANGLES] [--shift SHIFT] [--method {nearest,rotsprite}]
                    [--count COUNT] [--gif GIF] [--ms MS] [--squash SQUASH] [--outline OUTLINE]
                    input out

positional arguments:
  input                 a vertical strip of equal slices, or a folder of slice PNGs
  out

options:
  -h, --help            show this help message and exit
  --angles ANGLES
  --shift SHIFT         X,Y each layer moves from the one under it
  --method {nearest,rotsprite}
  --count COUNT         slices in the strip (default: square slices)
  --gif GIF             also write a turning GIF here
  --ms MS               GIF frame time
  --squash SQUASH       camera pitch: 1 straight down, 0.75 angled top-down
  --outline OUTLINE     RRGGBB: one 1 px outline around the finished stack (never per slice)
```

</details>

## cubenet

Fold a 4N x 3N cross sheet into a block: six faces, 12 seam ratios, iso preview

<details><summary>Usage and options</summary>

```text
usage: pxw.py cubenet [-h] [--zoom ZOOM] [--max-ratio MAX_RATIO] input outdir

positional arguments:
  input                 cross: top over front; left, front, right, back across; bottom under front
  outdir

options:
  -h, --help            show this help message and exit
  --zoom ZOOM           preview scale
  --max-ratio MAX_RATIO
                        seam ratio above this is a hard edge
```

</details>

## ladder

One item at several sizes (16/24/32): shared colours and silhouette; --draft

<details><summary>Usage and options</summary>

```text
usage: pxw.py ladder [-h] [--draft [DRAFT ...]] [--outdir OUTDIR] [--sheet SHEET]
                     [--height HEIGHT] [--max-delta MAX_DELTA] [--min-iou MIN_IOU]
                     inputs [inputs ...]

positional arguments:
  inputs                the same item at each size; the largest is the reference

options:
  -h, --help            show this help message and exit
  --draft [DRAFT ...]   write palette-snapped downsizes of the largest to redraw
  --outdir OUTDIR       where drafts go (default: here)
  --sheet SHEET         side-by-side PNG at one height
  --height HEIGHT
  --max-delta MAX_DELTA
                        OKLab distance a colour may sit from the reference's
  --min-iou MIN_IOU     silhouette overlap at the smallest size
```

</details>

## legible

Sprite vs floor under a tint: per-frame L\*, contrast, region pixels; warns

<details><summary>Usage and options</summary>

```text
usage: pxw.py legible [-h] --bg BG [--tint TINT] [--frame-size FRAME_SIZE] [--brief BRIEF]
                      [--min-lstar MIN_LSTAR] [--min-contrast MIN_CONTRAST] [--json]
                      sheet

positional arguments:
  sheet

options:
  -h, --help            show this help message and exit
  --bg BG               floor or backdrop PNG
  --tint TINT           scene light R,G,B multiplied into sprite and floor (default 255,255,255)
  --frame-size FRAME_SIZE
                        WxH (default: square frames of the sheet height, else one frame)
  --brief BRIEF         JSON: regions {name: {rects, colours}} and keep {name: min_px}
  --min-lstar MIN_LSTAR
                        warn when a frame's L* median is below this
  --min-contrast MIN_CONTRAST
                        warn when sprite minus floor L* is below this
  --json                accepted for symmetry; output is always JSON
```

</details>

## carve

Four orthographic views (TOP, SIDE, FRONT, BACK) to a slice strip (visual hull)

<details><summary>Usage and options</summary>

```text
usage: pxw.py carve [-h] [--slices SLICES] [--round] [--side-nose {left,right}] [--bg-tol BG_TOL]
                    [--bevel BEVEL] [--strip-outline [JUMP]]
                    input out

positional arguments:
  input                 one row sheet of the four views with gaps, or
                        TOP.png,SIDE.png,FRONT.png,BACK.png
  out                   vertical slice strip, ground slice first, ready for stack

options:
  -h, --help            show this help message and exit
  --slices SLICES       layer count (default: the SIDE view's height)
  --round               clip each slice to the ellipse of its spans (towers, pots)
  --side-nose {left,right}
                        which way SIDE's front faces
  --bg-tol BG_TOL       colour distance from the corner that counts as background
  --bevel BEVEL         chamfer outer box corners N voxels deep (1-2); walls, edges and thin fins
                        stay
  --strip-outline [JUMP]
                        drop the views' drawn 1 px dark outline first (an edge pixel goes when
                        JUMP, default 20, luma darker than its inside); solid dark parts keep
                        their edge
```

</details>

## tileset

Dedupe cells (flip-aware) to tiles.png + tilemap.json

<details><summary>Usage and options</summary>

```text
usage: pxw.py tileset [-h] [--cell CELL] [--flip] [--columns COLUMNS] input outdir

positional arguments:
  input
  outdir

options:
  -h, --help         show this help message and exit
  --cell CELL
  --flip
  --columns COLUMNS
```

</details>

## palettes

List the built-in palettes and what else --palette takes

<details><summary>Usage and options</summary>

```text
usage: pxw.py palettes [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## frames

Render a brief's animations: frames, sheet, GIF and gates

<details><summary>Usage and options</summary>

```text
usage: pxw.py frames [-h] [--root ROOT] [--only ONLY] [--no-aw] brief outdir

positional arguments:
  brief
  outdir

options:
  -h, --help   show this help message and exit
  --root ROOT
  --only ONLY
  --no-aw
```

</details>

## grid

Enlarged copy with a numbered pixel grid, to read coordinates

<details><summary>Usage and options</summary>

```text
usage: pxw.py grid [-h] [--zoom ZOOM] [--step STEP] image out

positional arguments:
  image
  out

options:
  -h, --help   show this help message and exit
  --zoom ZOOM
  --step STEP
```

</details>

## mask

Show a brief's regions in colour over the still, with their pixel counts

<details><summary>Usage and options</summary>

```text
usage: pxw.py mask [-h] [--root ROOT] [--zoom ZOOM] brief out

positional arguments:
  brief
  out

options:
  -h, --help   show this help message and exit
  --root ROOT
  --zoom ZOOM
```

</details>

## buildup

Put welding and build-up frames before a brief's animation

<details><summary>Usage and options</summary>

```text
usage: pxw.py buildup [-h] [--anim ANIM] [--frames FRAMES] brief out

positional arguments:
  brief
  out

options:
  -h, --help       show this help message and exit
  --anim ANIM
  --frames FRAMES
```

</details>

## assemble

Put construction frames before an animation, part by part, from a plan

<details><summary>Usage and options</summary>

```text
usage: pxw.py assemble [-h] --plan PLAN [--anim ANIM] [--root ROOT] brief out

positional arguments:
  brief
  out

options:
  -h, --help   show this help message and exit
  --plan PLAN
  --anim ANIM
  --root ROOT
```

</details>

## collapse

Rubble, collapse and clear animations from a still and a plan

<details><summary>Usage and options</summary>

```text
usage: pxw.py collapse [-h] --name NAME [--frames FRAMES] [--seed SEED] [--clear-to CLEAR_TO]
                       still plan outdir

positional arguments:
  still
  plan
  outdir

options:
  -h, --help           show this help message and exit
  --name NAME
  --frames FRAMES
  --seed SEED
  --clear-to CLEAR_TO
```

</details>

## contact

Enlarged contact sheet of a frame strip

<details><summary>Usage and options</summary>

```text
usage: pxw.py contact [-h] --frames FRAMES [--per PER] [--zoom ZOOM] sheet out

positional arguments:
  sheet
  out

options:
  -h, --help       show this help message and exit
  --frames FRAMES
  --per PER
  --zoom ZOOM
```

</details>

## breathe

Sleep loop from a prone (death) frame: breathing + z

<details><summary>Usage and options</summary>

```text
usage: pxw.py breathe [-h] [--frame-size FRAME_SIZE] [--pick PICK] [--scrub SCRUB] [--rise RISE]
                      [--frames FRAMES] [--head {left,right}] [--no-z] [--fps FPS] [--name NAME]
                      prone outdir

positional arguments:
  prone
  outdir

options:
  -h, --help            show this help message and exit
  --frame-size FRAME_SIZE
                        WxH when <prone> is a strip; then --pick N (default last frame)
  --pick PICK
  --scrub SCRUB         RRGGBB to paint out (blood); repeatable
  --rise RISE
  --frames FRAMES
  --head {left,right}
  --no-z
  --fps FPS
  --name NAME
```

</details>

## idle-breathe

Standing idle breath from one still: chest rows widen, head and legs fixed

<details><summary>Usage and options</summary>

```text
usage: pxw.py idle-breathe [-h] [--frames FRAMES] [--gain GAIN] [--neck-row NECK_ROW]
                           [--chest-row CHEST_ROW] [--hip-row HIP_ROW] [--axis-x AXIS_X]
                           [--name NAME]
                           still outdir

positional arguments:
  still
  outdir

options:
  -h, --help            show this help message and exit
  --frames FRAMES
  --gain GAIN           peak chest widening (at most 0.25)
  --neck-row NECK_ROW
  --chest-row CHEST_ROW
  --hip-row HIP_ROW
  --axis-x AXIS_X       torso axis x (default: centre of the torso rows)
  --name NAME
```

</details>

## anim

Animated GIF/frames from an image model -> one grid, one palette, pinned sheet

<details><summary>Usage and options</summary>

```text
usage: pxw.py anim [-h] [--name NAME] [--key KEY] [--tol TOL] [--neutral-greys]
                   [--grey-chroma GREY_CHROMA] [--keep-spill] [--fringe FRINGE] [--scale SCALE]
                   [--max MAX] [--colours COLOURS] [--palette PALETTE] [--max-extra MAX_EXTRA]
                   [--accent ACCENT] [--accent-min ACCENT_MIN] [--anchor {bottom,none}]
                   [--only ONLY] [--sheet SHEET] [--sheet-cut {gutter,equal}] [--zoom ZOOM]
                   [--extrude EXTRUDE] [--tag TAG] [--sort {luma,hue,sat,val}] [--slots SLOTS]
                   [--align-feet] [--find-loop] [--loop-min LOOP_MIN] [--ground-speed] [--fps FPS]
                   [--period-min PERIOD_MIN] [--period-max PERIOD_MAX] [--slot-height SLOT_HEIGHT]
                   [--light-layer] [--hold [HOLD]] [--alpha-band ALPHA_BAND] [--hold-once]
                   [--light-steps LIGHT_STEPS] [--light-floor LIGHT_FLOOR] [--hue-tol HUE_TOL]
                   [--max-jitter MAX_JITTER] [--max-overlap MAX_OVERLAP]
                   inputs [inputs ...] outdir

positional arguments:
  inputs                one animated GIF/APNG/WebP, or the frames in order
  outdir

options:
  -h, --help            show this help message and exit
  --name NAME
  --key KEY             magenta, green, auto, none or a hex colour
  --tol TOL
  --neutral-greys       palette colours under --grey-chroma become true greys
  --grey-chroma GREY_CHROMA
  --keep-spill          skip the despill (key colour bleeding into the subject)
  --fringe FRINGE       key-tinted edge pixels within tol x this stay out of the palette
  --scale SCALE         art pixel size in image pixels (fractional is fine, e.g. 2.6)
  --max MAX
  --colours COLOURS
  --palette PALETTE     map every frame to this palette instead of building one (.hex, .gpl or a
                        Lospec name)
  --max-extra MAX_EXTRA
                        extra colours kept for small far-off accents
  --accent ACCENT       OKLab error that makes a pixel an accent
  --accent-min ACCENT_MIN
  --anchor {bottom,none}
  --only ONLY           a-b frame range, 0-based inclusive
  --sheet SHEET         RxC: the one input is a grid sheet (a model's 4x4); cut it at the gutters
  --sheet-cut {gutter,equal}
                        equal: skip gutter search
  --zoom ZOOM
  --extrude EXTRUDE     pad each sheet frame with N copies of its edge pixels
  --tag TAG             name:from-to[:forward|reverse|pingpong|pingpong_reverse[:repeat]];
                        repeatable, written as meta.frameTags
  --sort {luma,hue,sat,val}
                        order of the .hex palette
  --slots SLOTS         CxR: the input is one i2v clip of a C x R character sheet; one loop per
                        slot
  --align-feet          with --slots: pin each slot's foot row and centre
  --find-loop           with --slots: keep the window with the smallest wrap jump
  --loop-min LOOP_MIN   shortest loop window in frames (when no period is found)
  --ground-speed        with --slots: measure each slot's walk speed (gait)
  --fps FPS             with --ground-speed: playback rate for pxPerSecond
  --period-min PERIOD_MIN
                        with --find-loop: shortest cycle period in frames
  --period-max PERIOD_MAX
                        with --find-loop: longest cycle period in frames
  --slot-height SLOT_HEIGHT
                        with --slots: scale each character to this height in pixels
  --light-layer         soft-alpha effects: palette colour sheet with Bayer-dithered mid alpha
                        plus an additive <name>_light.png glow sheet
  --hold [HOLD]         temporal hysteresis: a pixel keeps last frame's colour while it is within
                        this squared OKLab distance of its best match (1e-3 when bare)
  --alpha-band ALPHA_BAND
                        with --hold: alpha shares that keep last frame's opacity
  --hold-once           with --hold: no warm-up seed (one-shots, not loops)
  --light-steps LIGHT_STEPS
                        alpha levels of the light sheet
  --light-floor LIGHT_FLOOR
                        alpha under this stays out of the colour sheet
  --hue-tol HUE_TOL     with --slots: key hue width (share of the wheel)
  --max-jitter MAX_JITTER
                        with --slots: refuse a slot whose raw foot row moves more than this share
                        of its height
  --max-overlap MAX_OVERLAP
                        with --slots: refuse a slot when more than this share of its character
                        matches the key
```

</details>

## loop

Cycle period (lag profile) and whole-cycle loop window of aligned frames

<details><summary>Usage and options</summary>

```text
usage: pxw.py loop [-h] [--frame-width FRAME_WIDTH] [--min MIN] [--max MAX] input

positional arguments:
  input                 folder of frames or a horizontal strip

options:
  -h, --help            show this help message and exit
  --frame-width FRAME_WIDTH
                        strip input: frame width (default: square frames)
  --min MIN             shortest period in frames
  --max MAX             longest period in frames
```

</details>

## loopcheck

Loop gate: seam over the median step, jump frames (flow-off >= 3), jolt

<details><summary>Usage and options</summary>

```text
usage: pxw.py loopcheck [-h] [--frame-width FRAME_WIDTH] [--find-loop] [--loop-min LOOP_MIN] input

positional arguments:
  input                 a GIF, a folder of frames or a horizontal strip

options:
  -h, --help            show this help message and exit
  --frame-width FRAME_WIDTH
                        strip input: frame width (default: square frames)
  --find-loop           also pick the best loop window (position + velocity)
  --loop-min LOOP_MIN   shortest window for --find-loop
```

</details>

## motion

Where a strip or GIF moves: regions, strays, a heat picture; --still boxes as a gate

<details><summary>Usage and options</summary>

```text
usage: pxw.py motion [-h] [--frame-width FRAME_WIDTH] [--still X0,Y0,X1,Y1] [--stray STRAY]
                     [--once]
                     input [out]

positional arguments:
  input                 a GIF, a folder of frames or a horizontal strip
  out                   picture: the first frame beside how often each pixel changes

options:
  -h, --help            show this help message and exit
  --frame-width FRAME_WIDTH
                        strip input: frame width (default: square frames)
  --still X0,Y0,X1,Y1   a box where nothing may change (exit 1); repeatable
  --stray STRAY         regions of up to this many px are listed as strays (default 3)
  --once                a one-shot: leave out the step from the last frame to the first
```

</details>

## halo

Does a cut-out sprite still carry its old background in its edge; view and repair

<details><summary>Usage and options</summary>

```text
usage: pxw.py halo [-h] [--colour COLOUR] [--view VIEW] [--fix FIX] input

positional arguments:
  input

options:
  -h, --help       show this help message and exit
  --colour COLOUR  R,G,B of the old background, when known (default: white, grey, green, magenta,
                   blue)
  --view VIEW      picture: the sprite on black, white and magenta, and the halo pixels marked
  --fix FIX        write the sprite without the halo pixels
```

</details>

## gait

Ground speed of a walk-in-place cycle from its contact foot

<details><summary>Usage and options</summary>

```text
usage: pxw.py gait [-h] [--frame-width FRAME_WIDTH] [--quad LH LF RH RF] [--fps FPS]
                   [--feet-row FEET_ROW] [--facing {auto,left,right}] [--pole-width POLE_WIDTH]
                   [input]

positional arguments:
  input                 folder of frames or a horizontal strip

options:
  -h, --help            show this help message and exit
  --frame-width FRAME_WIDTH
                        strip input: frame width (default: square frames)
  --quad LH LF RH RF    quadruped: four leg-layer strips (left hind, left fore, right hind, right
                        fore); checks the walk footfall order
  --fps FPS
  --feet-row FEET_ROW   ground row (default: median lowest opaque row)
  --facing {auto,left,right}
  --pole-width POLE_WIDTH
                        ground runs this thin that rise straight up are a staff
```

</details>

## fxcheck

Effect sheet gates: one-shot ends empty, no edge clipping, dup/empty frames, loop seam

<details><summary>Usage and options</summary>

```text
usage: pxw.py fxcheck [-h] [--loop] [--hold] [--wisps [WISPS]] [--allow-blank] sheet

positional arguments:
  sheet            the sheet's JSON (pxw anim or TexturePacker array/hash); image beside it

options:
  -h, --help       show this help message and exit
  --loop           a looping effect: check the seam instead of the empty end
  --hold           the effect ends on a held state the engine keeps: last frame must be drawn
  --wisps [WISPS]  one-shot fades to wisps: at most one blank cell at the end and the last drawn
                   frame at most this share of the peak's pixels (default 0.05; after
                   baenv/beanfx)
  --allow-blank    blank frames between drawn ones are intended (electricity, flashes): no
                   warning, but two blanks in a row fail (after saint11's Electric card)
```

</details>

## squash

Squash/stretch keeps the mass: frame area vs the rest frame, one-axis squash flagged

<details><summary>Usage and options</summary>

```text
usage: pxw.py squash [-h] [--rest REST] [--tol TOL] sheet

positional arguments:
  sheet        the sheet's JSON (pxw anim or TexturePacker array/hash); image beside it

options:
  -h, --help   show this help message and exit
  --rest REST  index of the rest (undeformed) frame (default 0)
  --tol TOL    largest allowed area drift and one-axis change (default 0.15)
```

</details>

## rain

Rain overlay loop: streaks held per spot, phase-offset copies, 2-3 faint shades, rogue drops

<details><summary>Usage and options</summary>

```text
usage: pxw.py rain [-h] [--bg BG] [--size SIZE] [--drops DROPS] [--shades SHADES] [--len LEN]
                   [--positions POSITIONS] [--hold HOLD] [--step STEP] [--slant SLANT]
                   [--rogue ROGUE] [--base BASE] [--lift LIFT] [--rogue-lift ROGUE_LIFT] [--adapt]
                   [--max-lift MAX_LIFT] [--seed SEED] [--name NAME] [--ms MS] [--scale SCALE]
                   outdir

positional arguments:
  outdir

options:
  -h, --help            show this help message and exit
  --bg BG               scene PNG: sets the size and base colour, adds loop.gif and a contrast
                        check
  --size SIZE           WxH when no --bg (default 64x64)
  --drops DROPS
  --shades SHADES       drop shades (default 3)
  --len LEN             streak length in px (default 3)
  --positions POSITIONS
                        spots one drop crosses (default 4)
  --hold HOLD           frames each spot is held (default 3; cycle = positions x hold)
  --step STEP           rows between spots (default 2 x len)
  --slant SLANT         x shift left per row; 0 = straight down (default 1)
  --rogue ROGUE         one-frame drops in a brighter colour (default 1)
  --base BASE           colour the shades lift from (hex; default the scene median, else 2E3A4E)
  --lift LIFT           OKLab lightness of the lightest shade over base (default 0.08)
  --rogue-lift ROGUE_LIFT
  --adapt               with --bg: each drop lifts the scene pixel under it (gradients, bright
                        spots)
  --max-lift MAX_LIFT   warn when drops average more lift than this over the scene
  --seed SEED
  --name NAME
  --ms MS               frame duration (default 100)
  --scale SCALE         loop.gif scale
```

</details>

## neonrain

Rain in every colour of the scene's lights falling into pools of flickering colour dashes; hue-stepping light orbs

<details><summary>Usage and options</summary>

```text
usage: pxw.py neonrain [-h] [--bg BG] [--size SIZE] [--floor FLOOR] [--colours COLOURS]
                       [--drops DROPS] [--frames FRAMES] [--laps LAPS] [--len LEN] [--dash DASH]
                       [--dash-max DASH_MAX] [--on ON] [--splash SPLASH] [--depth DEPTH]
                       [--stray STRAY] [--jitter JITTER] [--orbs ORBS] [--seed SEED] [--name NAME]
                       [--ms MS] [--scale SCALE]
                       outdir

positional arguments:
  outdir

options:
  -h, --help           show this help message and exit
  --bg BG              scene PNG: sets the size, the palette (its lit colours) and the pool's
                       mirrored colours; adds loop.gif
  --size SIZE          WxH when no --bg (default 160x100)
  --floor FLOOR        row where the pool starts: a share of the height (<1) or a row (default
                       0.55)
  --colours COLOURS    hex list instead of the scene's lights (default: the scene's, else a
                       9-colour neon set)
  --drops DROPS
  --frames FRAMES      loop length (default 40, as the source)
  --laps LAPS          falls per drop per loop (default 2)
  --len LEN            longest streak in px; each drop 1..len (default 3: median 2, as the source)
  --dash DASH          median pool-dash length before gaps merge (default 3: measured median 4, as
                       the source)
  --dash-max DASH_MAX  longest pool dash (default 22, the source 90th percentile)
  --on ON              share of the loop each pool dash shows (default 0.5)
  --splash SPLASH      frames a landing dash grows (default 3)
  --depth DEPTH        share of the pool's height the mirror reaches before it is gone (default
                       0.6)
  --stray STRAY        share of unlit water that still gets a lone colour dash (default 0.03)
  --jitter JITTER      sideways shift of each mirrored row, px (default 2)
  --orbs ORBS          drifting lights that step through the palette's hues (default 1)
  --seed SEED
  --name NAME
  --ms MS              frame duration (default 60, as the source)
  --scale SCALE        loop.gif scale
```

</details>

## snow

Snow seen only in the light: 1 px flakes, straight slow falls, depth layers, lifted by a lamp-cone light map

<details><summary>Usage and options</summary>

```text
usage: pxw.py snow [-h] --bg BG [--light LIGHT] [--mask MASK] [--flakes FLAKES] [--speed SPEED]
                   [--frames FRAMES] [--layers LAYERS] [--lift LIFT] [--falloff FALLOFF]
                   [--floor FLOOR] [--drift DRIFT] [--seed SEED] [--wobble WOBBLE] [--name NAME]
                   [--ms MS] [--scale SCALE]
                   outdir

positional arguments:
  outdir

options:
  -h, --help         show this help message and exit
  --bg BG            scene PNG the flakes lift (sets the size)
  --light LIGHT      lamp x,y[,spread_deg,reach,width]: light bar centre, half-angle past its ends
                     (45), reach px (0.6 x height), bar width (0); repeat per lamp
  --mask MASK        grayscale light map PNG instead of --light (white = fully lit)
  --flakes FLAKES
  --speed SPEED      far layer fall in px a frame (default 0.6; layer k falls k x as fast)
  --frames FRAMES    loop length (default: lit band height / speed)
  --layers LAYERS    depth layers: layer k falls k x as fast, nearer is brighter (default 2)
  --lift LIFT        OKLab lightness added at full light (default 0.8; capped at white)
  --falloff FALLOFF  lift follows light^falloff; above 1 keeps bright flakes near the lamp
                     (default 1.5)
  --floor FLOOR      flakes hidden where light <= floor (default 0.05)
  --drift DRIFT      times a flake crosses the width per loop, so the loop still closes; negative
                     goes left (default 0: straight down)
  --seed SEED
  --wobble WOBBLE    side sway in px, two swings a loop (default 0: none)
  --name NAME
  --ms MS            frame duration (default 33, the source's 30 fps)
  --scale SCALE      loop.gif scale
```

</details>

## shine

Slanted white band sweeping across a sprite's opaque pixels; palette plus one colour

<details><summary>Usage and options</summary>

```text
usage: pxw.py shine [-h] [--frames FRAMES] [--width WIDTH] [--slant SLANT] [--color COLOR]
                    [--flash] [--name NAME] [--ms MS]
                    input outdir

positional arguments:
  input
  outdir

options:
  -h, --help       show this help message and exit
  --frames FRAMES  band positions between the rest frames (default 4)
  --width WIDTH    band width in px across the slant (default 2)
  --slant SLANT    x shift per row; 0 = vertical band (default 1)
  --color COLOR    band colour (default FFFFFF)
  --flash          a whole-silhouette flash frame before the sweep
  --name NAME
  --ms MS          frame duration written to the sheet JSON (default 80)
```

</details>

## glitch

Glitch loop: strip shifts, V-sync bar, scanlines, noise and blank frames; no new colours

<details><summary>Usage and options</summary>

```text
usage: pxw.py glitch [-h] [--frames FRAMES] [--amount AMOUNT] [--seed SEED] [--no-noise]
                     [--no-blank] [--split SPLIT] [--name NAME] [--ms MS]
                     input outdir

positional arguments:
  input
  outdir

options:
  -h, --help       show this help message and exit
  --frames FRAMES  frames in the loop, the two still ends included (default 10)
  --amount AMOUNT  largest shift in px (default 3)
  --seed SEED
  --no-noise       leave out the noise frame
  --no-blank       leave out the blank frame
  --split SPLIT    RGB split in px on the glitch frames: red right, blue left; adds colours
                   (default 0: off)
  --name NAME
  --ms MS          frame duration written to the sheet JSON (default 60)
```

</details>

## cycle-mirror

Half a run/walk cycle to the whole: second half mirrored, --keep parts unmirrored

<details><summary>Usage and options</summary>

```text
usage: pxw.py cycle-mirror [-h] [--keep KEEP] [--name NAME] [--ms MS] sheet outdir

positional arguments:
  sheet        the half cycle's sheet JSON (pxw or TexturePacker); image beside it
  outdir

options:
  -h, --help   show this help message and exit
  --keep KEEP  mask PNG (frame size, opaque = keep): asymmetric parts restored unmirrored
  --name NAME
  --ms MS      frame duration written to the sheet JSON (default 100)
```

</details>

## loopplan

Combined period of part loops, longer coprime lengths nearby, phase offsets for copies

<details><summary>Usage and options</summary>

```text
usage: pxw.py loopplan [-h] [--spread SPREAD] [--instances INSTANCES] [--seed SEED] [--ms MS]
                       lengths [lengths ...]

positional arguments:
  lengths               frame count of each part loop

options:
  -h, --help            show this help message and exit
  --spread SPREAD       how far each suggested length may move (default 2)
  --instances INSTANCES
                        copies of the first loop: spread start offsets
  --seed SEED
  --ms MS               frame duration, to report periods in seconds
```

</details>

## lines

Line step rhythm at any angle: regular, repeating, curve or broken; thick spots

<details><summary>Usage and options</summary>

```text
usage: pxw.py lines [-h] [--color COLOR] [--min-len MIN_LEN] input

positional arguments:
  input

options:
  -h, --help         show this help message and exit
  --color COLOR      check only lines of this colour (hex or R,G,B); also flags 2x2 thick spots
  --min-len MIN_LEN  shortest segment checked, in px (default 6)
```

</details>

## clusters

Cluster noise: clusters per colour, orphans, small clusters, weak corner links

<details><summary>Usage and options</summary>

```text
usage: pxw.py clusters [-h] [--small SMALL] [--max-orphans MAX_ORPHANS] input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  --small SMALL         largest cluster counted as small (default 2)
  --max-orphans MAX_ORPHANS
                        orphans allowed before failing (default 0)
```

</details>

## ysort

Y-sort offset where a prop meets the ground; tall or L-shaped props split into pieces

<details><summary>Usage and options</summary>

```text
usage: pxw.py ysort [-h] [--split] [--tol TOL] [--span SPAN] [--overhang] [--float FLOAT]
                    [--slices SLICES] [--json JSON]
                    input

positional arguments:
  input

options:
  -h, --help       show this help message and exit
  --split          split where the ground contact row jumps by more than --tol
  --tol TOL        rows of ground-contact change inside one piece (default 2)
  --span SPAN      with --split: most rows a piece's ground contact may drift (a slope or diagonal
                   wall splits; default 4)
  --overhang       with --split: pieces hanging above a touching neighbour (arms, canopies) join
                   it
  --float FLOAT    a hovering object: rows from its lowest pixel down to the ground
  --slices SLICES  with --split: write each piece as a PNG in this folder
  --json JSON      also write the result to this file
```

</details>

## nineslice

9-slice gate: margins whose middle strips repeat exactly, stretched preview

<details><summary>Usage and options</summary>

```text
usage: pxw.py nineslice [-h] [--margins MARGINS] [--size SIZE] [--out OUT] input

positional arguments:
  input              the panel, button or frame PNG

options:
  -h, --help         show this help message and exit
  --margins MARGINS  L,T,R,B to check (default: the smallest margins that repeat exactly)
  --size SIZE        WxH: render the panel stretched to this size with the margins
  --out OUT          where to write the stretched preview (needs --size)
```

</details>

## overlap

Silhouette-overlap gate: repaint outline vs its guide render (IoU)

<details><summary>Usage and options</summary>

```text
usage: pxw.py overlap [-h] [--warn WARN] [--fail FAIL] [--tol TOL] guide repaints [repaints ...]

positional arguments:
  guide        the guide render (alpha, or a flat background)
  repaints

options:
  -h, --help   show this help message and exit
  --warn WARN  warn below this raw IoU
  --fail FAIL  fail below this raw IoU
  --tol TOL    border-colour key tolerance (sum of RGB differences)
```

</details>

## touchup

What a human's hand edit changed in the agent's sprite (native scale)

<details><summary>Usage and options</summary>

```text
usage: pxw.py touchup [-h] [--shift SHIFT] [--top TOP] [--diff DIFF] [--zoom ZOOM] agent human

positional arguments:
  agent          the sprite as the agent delivered it
  human          the same sprite after the human's edit, same size

options:
  -h, --help     show this help message and exit
  --shift SHIFT  largest move in px tried when aligning (mirror always tried)
  --top TOP      how many swaps and regions to list
  --diff DIFF    write a diff PNG: removed red, added green, recoloured yellow over the human's
                 grey
  --zoom ZOOM    nearest zoom of the diff PNG
```

</details>

## reflect

Water reflection: mirror below the sprite, dither mask, seeded row shifts and pixel drops

<details><summary>Usage and options</summary>

```text
usage: pxw.py reflect [-h] --out OUT [--gap GAP] [--depth DEPTH]
                      [--dither {checker,bayer2,bayer4,none}] [--density DENSITY] [--fade]
                      [--jitter JITTER] [--jitter-p JITTER_P] [--drop DROP] [--seed SEED] [--only]
                      input

positional arguments:
  input                 sprite (alpha) or scene on a flat background

options:
  -h, --help            show this help message and exit
  --out OUT
  --gap GAP             background rows between the sprite and its reflection
  --depth DEPTH         reflection rows (default: the full height)
  --dither {checker,bayer2,bayer4,none}
  --density DENSITY     share of reflection pixels the dither keeps
  --fade                dither density falls to 0 with depth
  --jitter JITTER       largest row shift in pixels (0: none)
  --jitter-p JITTER_P   chance a row shifts
  --drop DROP           chance a kept reflection pixel is erased
  --seed SEED
  --only                write the reflection alone
```

</details>

## shadow

Drop-shadow sprite + feet anchor JSON (Phaser, Godot, Unity) for a 2D prop

<details><summary>Usage and options</summary>

```text
usage: pxw.py shadow [-h] [--name NAME] [--guide GUIDE] [--style {soft,pixel}]
                     [--shape {ellipse,cast}] [--base BASE] [--width WIDTH] [--squash SQUASH]
                     [--shear SHEAR] [--offset OFFSET] [--blur BLUR] [--opacity OPACITY]
                     [--color COLOR] [--tol TOL]
                     input outdir

positional arguments:
  input                 the sprite (alpha, or a flat background)
  outdir

options:
  -h, --help            show this help message and exit
  --name NAME           output stem (default: the input's)
  --guide GUIDE         take the silhouette from this guide render instead (e.g. the clay or depth
                        pass)
  --style {soft,pixel}  blurred alpha, or one flat alpha
  --shape {ellipse,cast}
                        contact ellipse under the base, or the silhouette laid flat behind it
  --base BASE           share of the height that counts as the base
  --width WIDTH         ellipse width as a multiple of the base width
  --squash SQUASH       ellipse height / width, or the cast's flattening
  --shear SHEAR         cast: sideways lean per unit of height
  --offset OFFSET       dx,dy in pixels
  --blur BLUR
  --opacity OPACITY
  --color COLOR         r,g,b
  --tol TOL             border-colour key tolerance when there is no alpha
```

</details>

## normals

Normal map for 2D lights from a sprite, sheet or GIF

<details><summary>Usage and options</summary>

```text
usage: pxw.py normals [-h] [--name NAME] [--frame-size FRAME_SIZE] [--green-down]
                      [--strength STRENGTH] [--shape SHAPE] [--detail DETAIL] [--relit]
                      [--materials JSON] [--zoom ZOOM]
                      input outdir

positional arguments:
  input                 a sprite, a sheet (with --frame-size) or an animated GIF/APNG
  outdir

options:
  -h, --help            show this help message and exit
  --name NAME           output stem (default: the input's)
  --frame-size FRAME_SIZE
                        WxH of one sheet cell; each cell gets its own normals
  --green-down          DirectX convention (-Y green); default OpenGL/Unity/Godot
  --strength STRENGTH
  --shape SHAPE         silhouette volume
  --detail DETAIL       how much painted lightness becomes relief
  --relit               also write <name>_relit.png: source | normals | lit from upper left
  --materials JSON      also write <name>_m.png (R glow, G roughness, B metal) and <name>_e.png
                        (the glowing pixels alone): {"lamp": {"colours": ["ffe28a"], "glow": 1,
                        "box": [x, y, w, h]}, "steel": {"colours": [...], "rough": 0.3, "metal":
                        1}}; with --relit also <name>_dark.png
  --zoom ZOOM
```

</details>

## pack

Join frames of one size into a strip

<details><summary>Usage and options</summary>

```text
usage: pxw.py pack [-h] out frames [frames ...]

positional arguments:
  out
  frames

options:
  -h, --help  show this help message and exit
```

</details>

## aseprite

Frames (or one strip with --sheet W) to a tagged .aseprite file; no frames = summarise OUT

<details><summary>Usage and options</summary>

```text
usage: pxw.py aseprite [-h] [--sheet SHEET] [--duration DURATION] [--tag TAG] [--layer NAME=FILES]
                       [--name NAME]
                       out [frames ...]

positional arguments:
  out
  frames

options:
  -h, --help           show this help message and exit
  --sheet SHEET        cut one horizontal strip into frames W pixels wide
  --duration DURATION  ms per frame, one value or a comma list
  --tag TAG            name:FROM-TO[:forward|reverse|pingpong], frames from 0; repeatable
  --layer NAME=FILES   a layer above the frames: one still, a comma list with one file per frame,
                       or a strip with --sheet; repeatable, bottom first
  --name NAME          name of the bottom layer (default: Layer 1)
```

</details>

## layers

Cut a still into named layers, the pixels each part hides filled in

<details><summary>Usage and options</summary>

```text
usage: pxw.py layers [-h] --part NAME=MASK [--fill FILL] [--base BASE] still outdir

positional arguments:
  still
  outdir

options:
  -h, --help        show this help message and exit
  --part NAME=MASK  mask PNG (white = the part) or x0,y0,x1,y1 (x1 and y1 not included);
                    repeatable, front part first
  --fill FILL       px each lower layer grows under the parts in front (default 3)
  --base BASE       name of the layer that keeps the rest
```

</details>

## iso

Square top-down texture to a 2:1 isometric diamond tile, no new colours

<details><summary>Usage and options</summary>

```text
usage: pxw.py iso [-h] [--scale {1,2,3,4}] inp out

positional arguments:
  inp
  out

options:
  -h, --help         show this help message and exit
  --scale {1,2,3,4}  1: 2N x N (half the texels); 2+: all
```

</details>

## pixelize

Flat lineless hi-res art to pixel art: source palette, majority vote per cell, no blends

<details><summary>Usage and options</summary>

```text
usage: pxw.py pixelize [-h] --height HEIGHT [--colours COLOURS] [--coverage COVERAGE]
                       [--bg-tol BG_TOL] [--outline OUTLINE] [--seed SEED]
                       inp out

positional arguments:
  inp
  out

options:
  -h, --help           show this help message and exit
  --height HEIGHT      sprite height in pixels (before the outline)
  --colours COLOURS    palette size learnt from the source (14-18 for a character)
  --coverage COVERAGE  a cell less opaque than this is clear
  --bg-tol BG_TOL      opaque input: corner colour keyed out within this
  --outline OUTLINE    auto (dark of the dominant hue), none, or a hex colour
  --seed SEED
```

</details>

## rendersheet

A 3D model rendered to N facings (polywright's pw.py directions) to one pixel art sheet: one palette, grid and pivot, plus shadow, tint and normal sheets

<details><summary>Usage and options</summary>

```text
usage: pxw.py rendersheet [-h] [--name NAME] [--colours COLOURS] [--palette PALETTE]
                          [--coverage COVERAGE] [--keep KEEP] [--keep-cover KEEP_COVER]
                          [--tint TINT] [--outline OUTLINE] [--shadow-alpha SHADOW_ALPHA]
                          [--no-settle] [--ground GROUND] [--zoom ZOOM] [--turn-ms TURN_MS]
                          renders outdir

positional arguments:
  renders               folder with directions.json and the renders
  outdir

options:
  -h, --help            show this help message and exit
  --name NAME           file name stem
  --colours COLOURS     palette size learnt from all renders together
  --palette PALETTE     a palette instead: a built-in name, a file, or from:<png>[,<png>] (match a
                        set)
  --coverage COVERAGE   a pixel less covered than this is clear
  --keep KEEP           comma list of thin parts (barrel, antenna) that win a pixel from --keep-
                        cover up
  --keep-cover KEEP_COVER
  --tint TINT           comma list of parts to write as a grey mask sheet for team colours
  --outline OUTLINE     none, auto (dark of the dominant hue), or a hex colour
  --shadow-alpha SHADOW_ALPHA
                        opacity of the shadow sheet's pixels, 1-255
  --no-settle           leave lone pixels as the vote made them
  --ground GROUND       ground colour of the previews
  --zoom ZOOM           preview enlargement
  --turn-ms TURN_MS
```

</details>

## tells

Generated-art tells: speckle share, even detail, exact mirror (native scale)

<details><summary>Usage and options</summary>

```text
usage: pxw.py tells [-h] [--tile TILE] [--json] [--colour] [--loud LOUD] [--max-hues MAX_HUES] inp

positional arguments:
  inp

options:
  -h, --help           show this help message and exit
  --tile TILE
  --json               accepted for symmetry; output is always JSON
  --colour, --color    also hue families, loud share and scheme (warnings only)
  --loud LOUD          with --colour: warn when the loud share is above this
  --max-hues MAX_HUES  with --colour: warn above this many hue families
```

</details>

## aa

Anti-alias check: halftone value between its two colours, no AA on 1:1 or straight steps, concentric bands

<details><summary>Usage and options</summary>

```text
usage: pxw.py aa [-h] [--min-step MIN_STEP] [--json] input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  --min-step MIN_STEP  shortest step (px) worth anti-aliasing (default 2)
  --json               accepted for symmetry; output is always JSON
```

</details>

## blocks

Is it pixel art everywhere: block size, then per-tile grid and flatness; --expect WxH, --heatmap, --fix (snap to the found grid)

<details><summary>Usage and options</summary>

```text
usage: pxw.py blocks [-h] [--expect EXPECT] [--scale SCALE] [--tile TILE] [--heatmap HEATMAP]
                     [--fix FIX]
                     input

positional arguments:
  input

options:
  -h, --help         show this help message and exit
  --expect EXPECT    WxH the art should be at native size (e.g. 32x48)
  --scale SCALE      block size to test instead of detecting it
  --tile TILE        tile size in blocks (default 8)
  --heatmap HEATMAP  write the picture with failing tiles tinted
  --fix FIX          write the picture snapped to the found grid at native size
```

</details>

## offgrid

Render half pixel art, half vector: share of edges off the pixel axes, smooth regions, fix via pixelize

<details><summary>Usage and options</summary>

```text
usage: pxw.py offgrid [-h] [--limit LIMIT] [--tile TILE] [--edge EDGE] [--heatmap HEATMAP]
                      [--fix FIX] [--height HEIGHT] [--colours COLOURS]
                      input

positional arguments:
  input

options:
  -h, --help         show this help message and exit
  --limit LIMIT      flag above this off-axis edge share (default 0.30)
  --tile TILE        region size for the smooth-area map (default 64)
  --edge EDGE        gradient strength that counts as an edge (default 60)
  --heatmap HEATMAP  write a copy with smooth regions tinted magenta
  --fix FIX          when flagged, write a pixelized copy here
  --height HEIGHT    with --fix: sprite height in pixels (default 72)
  --colours COLOURS  with --fix: palette size (default 24)
```

</details>

## atlas

Mixed-size sprites shelf-packed into pages + TexturePacker hash JSON, edges extruded

<details><summary>Usage and options</summary>

```text
usage: pxw.py atlas [-h] [--max MAX] [--pad PAD] [--extrude EXTRUDE] out images [images ...]

positional arguments:
  out
  images

options:
  -h, --help         show this help message and exit
  --max MAX          page side in pixels
  --pad PAD          transparent gap between sprites
  --extrude EXTRUDE  edge pixels repeated around each sprite
```

</details>

## review

Serve a folder of takes on 127.0.0.1 and save the picks to picks.json

<details><summary>Usage and options</summary>

```text
usage: pxw.py review [-h] [--port PORT] [--extra EXTRA] [--link URL LABEL] [--print-page] dir

positional arguments:
  dir

options:
  -h, --help        show this help message and exit
  --port PORT
  --extra EXTRA
  --link URL LABEL  a link at the top of the page, e.g. the askwright question inbox; repeatable
  --print-page      print the page HTML and exit (for tests)
```

</details>

## doctor

What is installed and what is missing; run this first

<details><summary>Usage and options</summary>

```text
usage: pxw.py doctor [-h]

options:
  -h, --help  show this help message and exit
```

</details>
