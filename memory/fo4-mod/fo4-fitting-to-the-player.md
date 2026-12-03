---
name: fo4-fitting-to-the-player
description: Fitting a vanilla shape (a robot frame, armor plates) onto the player as worn armor with your own scripts - the container model, skin instances and bone maps, folded triangles, cutting flat parts finer, fitting to the suit's true surface, decals, feet and boots, generated straps. Read before building worn armor from parts of another model.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-02
---
Tags: *(in game)* seen by the owner; *(read)* seen in the files; *(measured)* checked with a script against the written model. Source: the Assault suit (Rhodes `scratch/fo4-assault/`: `writeframe.py`, `fitlib.py`, `poke.py`), about twenty rounds, 2026-12-02. Parts and paths are in `fo4-parts-index`; model-writing basics in `fo4-nif-models`; the records in `fo4-armor-records-from-scratch`. **Numbers are for the female body and the Marine wetsuit container.**

## The container
- Start from a vanilla **outfit** model that already holds every bone node and one skinned shape (here the Marine wetsuit `dlc03/armor/combatunderarmor/foutfit.nif`: 68 nodes, then the shape, skin instance, bone data, shader, texture set). Keep every node block byte for byte; replace the five tail blocks with yours. *(in game)*
- Outfit meshes are stored in the body's own space (sole at z -121, neck at z -4, x to the wearer's right, y forward) with the bone data's inverse bind transforms. Store your vertices in that space and **copy the container's skin instance and bone data**; then any placement function can move vertices and the game skins them. *(in game)*
- A second shape (plates beside the frame): append five more blocks (shape, skin instance, bone data, shader, textures), and **add the new shape to the root node's child list** (child count at byte 72, refs after it). Rewrite the header's size table and the string table (append only). *(in game)*
- A shape taken from another model keeps its vertex bytes and bone weights. Give it a skin instance of its own: bone refs point at the container's nodes **by name**, and its bone data is copied from its own model. *(in game)*
- **A model with two shapes (a decal first, the body second) has two skin instances: take the shape's own.** Taking the first shape's (8 bones for a vest that needs 30) stretched the vest into black spikes. *(in game)*
- Layout used: skinned 32 bytes, `0x0005B00050430208` (position and bitangent x as halves, uv, normal and bitangent y, tangent and bitangent z, four half weights, four bone numbers). Layout `...0209` is 36 bytes: a vertex colour sits before the weights. Segments: three, all triangles in the last. *(in game)*
- Stop the build if any vertex uses a bone number past its shape's bone list. *(measured)*

## Skinning a part from another skeleton
- Map each source bone to the human bone doing the same job and merge weights (at most four): thigh, calf, foot, toe, upper arm twists, forearm, clavicle, chest, spines, head. The parts then bend with the joints. *(in game)*
- A helper bone the container lacks (`LArm_UpperTwist2`): use its twin with or without `_skin`; it sits in the same place. *(in game)*
- Carry normals, tangents and bitangents through a placement function with the numerical slope (cofactor of its three columns, sign of the determinant). *(in game)*

## Placing a shape: what failed and what worked
- **A fit can fold triangles** (about 4 to 6%; the source has none). The game draws one side only, so a folded triangle is a hole the black suit shows through (dark slits on a plate). Turn every triangle whose winding disagrees with its own normals. *(in game)*
- **An oval round the leg is not the leg.** The thigh bulges about 1 unit past a bounding oval at the side. A flat polygon with a few corners also cuts through a bulge between them, however well the corners clear it. Cut the polygon finer (three rounds of four: 34 to 2,176 triangles) and push every point off the suit's **true surface** (a ray test against the suit's triangles, binned by cell). Move both faces of a thin plate by the same amount, or its thickness collapses. *(in game; measured: 82 of 159 sample points poking, 0 after)*
- Do not apply that push to every part: thin parts near the surface collapse. Apply it to the parts that need it.
- **Decals** (1 to 2 triangle parts with a dark texture: bolts, vents) buried in the part they sit on show as black diamonds. Raise each onto its host's outermost surface (0.12 proud, at most 2.5 away). *(in game)*
- **Linked parts:** moving one part (a swivel 1.4 out of a plate) tore it from what it was fixed to. Pull every vertex of other small parts within 1.5 of its old place along with it, with a falloff. Find what touches what in the source model first (gaps under 1). *(in game)*
- A copy of a vanilla plate raised and fitted with the **same function as its neighbours**, with its edges placed on the neighbours' inner faces, reads as welded; copied with the standoff of its own, it floated. *(in game)*
- Bolts and rivets on vanilla plates are in the **texture**, not modelled. To lose some, slide the UV of the vertices at that edge into the island. *(in game)*

## Feet and boots
- The outfit's boot is not under the leg's axis: measure it in the outfit mesh (middle, which way it points, length, width: here 19 degrees outward, 19.2 long, 10.7 wide, 4.7 further out than the leg axis) and fit the foot parts to it: scale to its size plus a margin (1.30 across, 1.22 long was right), turn, move, and blend into the shin over a few units of height. *(in game)*

## Generated parts
- A strap across the back of the leg: a swept strip (outer and inner faces, top, bottom, two end caps) round the leg's oval at one height, the ends set from where the two side plates end at that height, standing about 0.9 off the suit's real back surface (ray along y), skinned wholly to one bone, mirrored (turn the winding when mirroring). Textured by a flat projection from one spot in the part's own texture. *(in game)*
- Choose that texture spot by scanning windows for yellow areas with the most spread in brightness and hue; a spot picked by eye was nearly flat. *(measured; in game)*

## Heads
- A head frame made for a robot head is too narrow (7.6 across inside; a human head is about 13 wide, 21 tall, 12.6 deep): widen it 1.9 across, 1.2 tall, 0.9 deep. Round parts (motor, tank) must be scaled evenly or they go oval. Parts that hang off the same mount must move together, with their own smaller stretch, or hoses end in the air. Slot 54 leaves the hair. *(in game)*

## Habits that saved rounds
- **Measure, then look.** The black diamond, the swivel and the feet were each found by measuring against the suit mesh and the source model, not by guessing from pictures. Offline renders show shape only, no textures.
- Build variants with one change switched off and compare the vertices to learn which change did what.
- One change per round, and say which file changed; the game must be closed to install (the install script refuses while `Fallout4.exe` runs).
