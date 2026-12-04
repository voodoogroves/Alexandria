---
name: fo4-gotchas-build
description: Rules for building FO4 plugins and models on the Deck without losing rounds. Read before writing or running a build script.
applies-to: [fo4-mod]
kind: gotcha
verified: 2026-12-04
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
- A model crashes the game: get a crash log (`fo4-testing`) before swapping parts.

## Worn armor fitted from other parts (`fo4-fitting-to-the-player`)
- A fit can fold triangles, and a folded triangle is a hole (the game draws one side). Turn any triangle whose winding disagrees with its normals.
- A model with two shapes (a decal first) has two skin instances: take the shape's own, not the first one's, or its vertices point at the wrong bones (black spikes).
- A flat polygon with few corners cuts through a bulge between them: cut it finer and fit every point to the suit's real surface, not to an oval.
- Check fit by measuring against the suit mesh, not by eye.
- A rigid part skinned to a **twist bone** (`UpperTwist1/2`, `ForeArm2/3`) is flung round the limb's axis when the limb rolls: put rigid parts on the swing bone. A housing on the chest is left behind when the collarbone swings and one on the collarbone tears off the torso: blend by distance. See `fo4-fitting-to-the-player`.
- A model's bone origins are in its skin data (`-R^T T / s` of each bone's skin-to-bone transform); a bone's parent is in `skeleton.nif`, not in the outfit model.
- Never let a build script wipe the whole extracted folder: it also holds study meshes. Clean only what the script recreates.

## Mixed parts and textures (Assault, 2026-12-04)
- Vanilla player armor (not robot parts) shares the wetsuit container's skin space and bones: copy its vertex bytes and weights as they are (`plate_item`, with the shape-name prefix of that armor: `F_` for combat armor, `FArm` for the metal arms) and cut it to the loose parts wanted by position along the limb's axis. No fitting.
- A part with several shapes has one raw vertex block and one bone list **per shape**: take each shape's own (`build_geometry(..., shape_nth, only_nth)`), or its vertex numbers run off the end of the first shape's data. A shape with a `BSEffectShaderProperty` is a different writer: skip it and say so.
- **Projecting UVs onto a texture atlas streaks**: a spot and density measured from one triangle spill past the plate's UV island into its neighbours. Take the centre and density of a whole big, smooth UV island and keep the patch inside it, or keep the authored UVs and recolour the texture.
- Recolouring BC1 by scaling both endpoints can flip the block mode (four colours need c0 above c1): when the order changes, swap the endpoints and exchange index 0 with 1 (and 2 with 3 in four-colour mode); check the mean colour before and after. Pulling each endpoint toward its own luminance takes the brown out without a decoder.
- A generated part needs a normal per vertex (the radial direction at that vertex) to shade smooth; one normal per quad shows as flat facets. Smooth a radius measured from a low-poly surface (local maximum, then blur) or its edges come out scalloped.
- **An animated effect shape (an electric glow, a scrolling texture) is a chain of blocks, copied whole**: the shape (its alpha ref points at a `NiAlphaProperty`), the `BSEffectShaderProperty` (name string at offset 0, first controller at 8), each `BSEffectShaderPropertyFloatController` (next controller at 0, target = the shader at 22, interpolator at 26, controlled variable at 30; 6 and 8 are the UV offsets), each `NiFloatInterpolator` (data ref at 4), `NiFloatData`, and the alpha property (name string at 0). Copy them from the game's own part with every reference renumbered and the two string indices remapped; the geometry takes the same fit as the lit shape beside it. Block positions must be cumulative in the writer (an item is not always five blocks). *(in game 2026-12-04: Voltaic's glow animates)*
- A build loop must never write an empty model: a wrong path ("this tier has none") wrote empty files and the render showed only the body. Skip and say so, and check a model's shape count after a build.
- A render shows shape, not texture or shading: say what it cannot show, and check the output of a failed step (a crashed build left an earlier picture in place).

## Running
- MO2 must be closed before `ModOrganizer.ini` is edited, or it writes the old value back. Check from the host (see `fo4-deck-workflow`) and wait to be told, then have the person check **Applying script "<name>"**.
- Editing the contents of the script already pointed at needs no ini change.
- The plugin is written only if the save prompt is accepted, into the game's real `Data` folder. Use a new name for each run. After an aborted run, answer No or delete the partial plugin.
- xEdit cannot see `/tmp`; use home paths (`Z:\home\deck\...`).
- Never start xEdit with `proton run`.
