---
name: fo4-gotchas-build
description: Rules for building FO4 plugins and models on the Deck without losing rounds. Read before writing or running a build script.
applies-to: [fo4-mod]
kind: gotcha
verified: 2026-12-09
---

# Build gotchas (xEdit 4.1.5f, own model scripts, MO2, Steam Deck)

Detail: `fo4-xedit-scripting`, `fo4-deck-workflow`.

## Scripts
- The release binary is the authority: the upstream source clone is newer. Read the script error text.
- `AddNewFile` takes no arguments. Call `AddMasterIfMissing(file, 'Fallout4.esm')` right after it.
- Another plugin's record: write `LoadOrderFormIDtoFileFormID(f, GetLoadOrderFormID(rec))`, never `FormID(rec)`.
- OMOD data is `ElementBySignature(o, 'DATA')`; by name it silently finds nothing.
- Pick list entries by name, never by index.
- Log every written value and stop with `FAIL` when one is wrong.

## Own models (`fo4-nif-models`)
- Rebuilding a model's string table: rewrite every string index. A lighting shader has two (material and root material). Miss one and the game crashes at random.
- **Only the first shape of a model may be a "frame" item** (one that reuses the container's own skin block): its skin points at the block after the first item, so as a later shape it reads another item's bone data (36 bones, not the 88 it lists) and floats off the body, with no error. Put it first and compare bone counts of each skin instance and its bone data after writing (`fo4-assault-frame` `writewaist.py`, 2026-12-09).
- A model crashes the game: get a crash log (`fo4-testing`) before swapping parts.

## Worn armor fitted from other parts (`fo4-fitting-to-the-player`)
- A fit can fold triangles, and a folded triangle is a hole (the game draws one side). Turn any triangle whose winding disagrees with its normals.
- A model with two shapes (a decal first) has two skin instances: take the shape's own, not the first one's, or its vertices point at the wrong bones (black spikes).
- A flat polygon with few corners cuts through a bulge between them: cut it finer and fit every point to the suit's real surface, not to an oval.
- Check fit by measuring against the suit mesh, not by eye.
- A rigid part skinned to a **twist bone** (`UpperTwist1/2`, `ForeArm2/3`) is flung round the limb's axis when the limb rolls: put rigid parts on the swing bone. A housing on the chest is left behind when the collarbone swings and one on the collarbone tears off the torso: blend by distance. See `fo4-fitting-to-the-player`.
- A model's bone origins are in its skin data (`-R^T T / s` of each bone's skin-to-bone transform); a bone's parent is in `skeleton.nif`, not in the outfit model.
- Never let a build script wipe the whole extracted folder: it also holds study meshes. Clean only what the script recreates.

## Mixed parts and textures (detail: `fo4-mixed-parts-and-textures`)
- A part with several shapes has one raw vertex block and one bone list **per shape**: take each shape's own, or its vertex numbers run off the first shape's data.
- Projecting UVs onto a texture atlas streaks; recolouring BC1 by scaling both endpoints can flip the block mode. Both are in the lookup.
- A build loop must never write an empty model (a wrong path wrote empty files): skip and say so, and check a model's shape count after a build.
- A render shows shape, not texture or shading: say what it cannot show, and check the output of a failed step.

## Running
- MO2 must be closed before `ModOrganizer.ini` is edited, or it writes the old value back. Check from the host (see `fo4-deck-workflow`) and wait to be told, then have the person check **Applying script "<name>"**.
- Editing the contents of the script already pointed at needs no ini change.
- The plugin is written only if the save prompt is accepted, into the game's real `Data` folder. Use a new name for each run. After an aborted run, answer No or delete the partial plugin.
- xEdit cannot see `/tmp`; use home paths (`Z:\home\deck\...`).
- Never start xEdit with `proton run`.
