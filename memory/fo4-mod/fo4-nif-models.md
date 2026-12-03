---
name: fo4-nif-models
description: Writing or rebuilding FO4 .nif models with your own scripts (skinned armor pieces from vanilla shapes, junk merged into vanilla armor), and finding why a model crashes the game, a power armor helmet as headgear with bolt-ons.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-01
---
Fitting parts of another model onto the player as worn armor (container, bone maps, folds, true-surface fit): `fo4-fitting-to-the-player`.

Tags: *(in game)* tested by playing; *(read)* seen in the files; *(upstream)* from outside docs, not checked here. Game 1.11.240, model stream version 130. Writers: `fo4-pax` `models/`; the shared previewer: Rhodes `scripts/nif/nifpreview.py`.

## String references: the random crash

- A model has one string table in its header; blocks refer to names by **index**. If you rebuild the table, rewrite **every** index in **every** block you copied. *(read)*
- A `BSLightingShaderProperty` has **two**: the material name at byte offset 4 and the **root material** (the `.bgsm` template, easy to miss) at offset 60. Offsets read in vanilla weapon and power armor shaders with no extra data. *(read)*
- An index past the end **crashes the game while loading the model, only sometimes**: the same file can load once and crash the next time. *(in game, 2026-11-26/27)*
- Crash signature: access violation in `BSFixedString::operator=`, under `NiStream::LoadFixedString` and `BSLightingShaderProperty::LoadBinary`; the report names the model file and material. *(in game, crash logger)*
- Check on read-back: every string index is -1 or inside the table, and names the same string as in the source. Offline renderers and size checks do not catch this. *(read)*

## Finding a crash in your own model

1. **Install a crash logger first** (`fo4-testing`). It named the file and the loading step on the first try. Seven rounds of swapping model parts before that did not find it. *(in game)*
2. With a crash that comes and goes, **"it did not crash" proves little.** A part carrying the same fault survived and pointed the search the wrong way. *(in game)*
3. Comparing against a model that works helps, but compare **what each reference points to**, not only block layout and sizes.

## Skinned shape from a static weapon shape

- A worn piece: `BSSubIndexTriShape` + `BSSkin::Instance` + `BSSkin::BoneData`. Layout and placement that loaded in game: `fo4-power-armor`. *(in game)*
- Vertex layout word: static `0x0001B00000430205` (20 bytes: position, UV, normal, tangent) becomes skinned `0x0005B00050430208` (32 bytes: adds four half-float weights and four bone indices). Other layouts exist. *(read)*
- Set the skinned bit `0x2` in the shader's first flag word (offset 16). *(read; that it is required is untested)*
- The shader and its `BSShaderTextureSet` can be copied from the source model; repoint the texture set block reference (offset 40) and both strings. *(read)*

## Merging junk into a vanilla armor model

Adding objects to a vanilla skinned armor piece, so they are part of it. Worked for two power armor legs and a torso. *(in game, 2026-11-27)* Writer: `fo4-pax` `models/writeleg.py`.

- **Keep every vanilla block byte for byte.** Append new blocks; change only the root node's child list, and add new strings at the end of the table.
- Each added object: a skinned `BSTriShape` wholly weighted to **one existing bone node**, stored in that bone's coordinates with an identity skin transform, plus its own `BSSkin::Instance`, `BSSkin::BoneData`, shader, texture set and, if the source has one, `NiAlphaProperty`.
- A copied shader keeps its look: material file or inline textures. Remap **every** string index (shader name, root material, alpha name) and set the skinned bit. If your vertices have no colours, clear the vertex-colour flag (`0x20`, second flag word). A shader may have no texture set (`-1`).
- Bend flat plates by cutting triangles finer, blending UVs and normals.
- A see-through wire look: a band of our own with the base game's chain-link texture, using the shader of the Overboss leg's `ChainLleg` shape (two-sided, alpha test). Texture density 0.0176 per model unit.
- Check which way a source faces before writing: the preview reader's `shapes()` **already applies node transforms**; applying them again turns rotated sources (a hubcap) inside out.
- Point a model mod (`OMOD`) on a new armor piece's template at the file: a crafted power armor piece shows it.

## Textures and generated shapes *(PAX, 2026-11-27/28)*

- **Look at the texture before placing a model.** Extract it from `Fallout4 - Textures<n>.ba2` with `baunpack` and convert with `ffmpeg -i file.dds -frames:v 1 file.png`. One street sign board is lettered on one face and plain rust on the other; the plain face went outward first. *(in game)*
- A road sign may be blank: `highwaysign01` is a green panel whose second shape is the border; `highwaysignletters_d.dds` is a separate alphabet. `signemployeesonly01` carries real lettering (stored sideways). *(in game)*
- A source shape keeps its own textures, which can surprise: the house frying pan is pale pink enamel. *(in game)*
- Generated shapes (bolts, straps, wire links): reuse the armor model's own shader and texture, anchored at a texture spot near the part with a flat projection (about 0.004 texture units per model unit). It reads as the suit's metal. *(in game)*
- Chain made of modeled links is heavy (about 6,000 triangles and 700 KB for two turns); no slowdown reported. A see-through band is far cheaper for wire.
- Offline previews show shape only: no textures or transparency.

- A bone the model lacks can be added as a `NiNode` (the skeleton pose, no children) in the root's child list. *(in game)*
- A static source with vertex colours (layout `0x3b00005430206`): drop the last 4 bytes of each vertex and clear the shader's vertex-colour flag. *(in game)*

## Format reference

- Field-by-field definitions of `.nif` blocks: `nif.xml` from the NifTools project (github.com/niftools/nifxml), which NifSkope reads. *(upstream)* Check it before working offsets out from bytes.

## A power armor helmet worn by a person *(in game, 2026-11-29)*
Writer: `fo4-pax` `models/writehat.py`; test records `build/test/build_hat.py`.
- Base `pa_t45_helmet.nif` shifted (0, 3.67, -139.25) into head-model coordinates, same size for both sexes; every vertex on `Head_skin` with `basemalehead.nif`'s bone data. Records copied from the flight helmet; its slots `0x000F0003` hide hair; slot 54 leaves hair.
- A see-through window can wear the flight helmet's glass effect shader. The male head is two meshes: face and `faceparts/maleheadrear.nif`.
- Bolt-on props: static shapes written as `BSSubIndexTriShape` on the head bone, effect-shader glass and alpha copied; vertex colours dropped. A skinned prop can lose its own bones the same way.
- A glowing bulb: our own effect shader, white utility texture, red base colour (casts no light).
- `Shared\Black Flat.BGSM` renders **pale** under the sky; a black inline lighting shader with no specular showed no dark surface either (cause unknown).

## Cutting and borrowing in a vanilla piece *(PAX Super T45, in game, 2026-12-01)*
Writer: `fo4-pax` `models/writesuper.py`. The set is in `fo4-super-t45`.
- **Material swap by name:** change the material name in the model's string table; the blocks stay byte for byte. A piece can name two materials (the T-45 helmet does): map every one.
- **Removing triangles from a vanilla shape** (`BSSubIndexTriShape`): triangle count at block offset `NODE_HEAD+36` (u32), vertex count at `+40` (u16), data size at `+42` (u32, vertices plus triangles), vertices from `+46` (stride is the layout word's low nibble x 4), then the triangles (3 x u16), then the segment data. The vanilla arms and helmet have a header (triangles, segments, segments) and one entry per segment (start, count, parent -1, 0) with **all triangles in the last segment**; rewrite the header and the last count. Leave the vertices. Read back: vertices equal, new triangles a subset. *(in game)*
- **Slicing a mesh at a plane:** split the triangles that cross it and blend position, texture and directions, so the edge is straight and closed. Dropping whole triangles gives a jagged edge (fine for cloth).
- **Borrowing a shape from another model:** express it in the donor bone's frame (a bone's local x runs along it), stretch to the target bone's length and girth, then push each point out of the target's outline (measured per angle, 48 steps, with the neighbours +-2 and +-2 units along). **Cut the triangles finer first (x16):** a big triangle sags between its pushed-out corners and shows the armor or whatever lies under it. Cache the outline per quarter unit: measuring it for every point took minutes, then 3 seconds. *(in game)*
- Measure it: sample points across the cloth and count those inside the armor's outline (3.8% became 0).
- **Thin parts do not survive** a vertex-by-vertex fit: rope loops and vines twist and poke out. Keep the cloth, leave the strings. A backing sheet that copies the nearest vertex's texture coordinates smears; a flat sheet shows as a flat patch. *(in game)*
- **Gaps are not holes:** two overlapping closed plates leave see-through gaps no boundary-edge search finds. Project the assembled model from several directions and look for enclosed uncovered pixels. Close them with a dome built from rays from inside the bowl (slots filled from their neighbours, pulled in 1.0), and small real holes with a fan patch set behind the plate, both in the armor's own metal. *(in game)*
- **Seating a part into a shoulder:** remove the vanilla triangles under the part's footprint and above its inner surface, then whole leftover groups of the pad (keep a solid disc); remove nothing the part only touches. **Fixes that cut by touch took the wrong things** (the cowl lost its chin and cheeks); change one thing at a time.
- **The winding check:** triangles facing their own normals at least 60% for cloth with rope bands (the source itself is not 90%); a flipped part would be far lower.
