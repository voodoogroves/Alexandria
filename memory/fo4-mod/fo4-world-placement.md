---
name: fo4-world-placement
description: Placing things in the world with xEdit scripts - dead actors and poses, cell and worldspace overrides, containers that do not refill, loose items, our own interior room with doors, ladder and navmesh.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-28
---
Tags: *(in game)* seen by playing; *(plugin files)* read from saved plugins. Working script: `fo4-regalia-of-mystery/build/xedit/BuildWorld.pas`. Get coordinates with `player.getpos x`, `y`, `z`.

## Precombines and previs *(wiki "Precombined References", read 2026-11-28)*
- Precombines merge a cell's static geometry into combined meshes; previs is visibility data computed from them.
- A plugin that changes a reference used in them disables **both** for that area (a performance cost). Newly added references are not affected, though previs treats them as dynamic objects.
- Changing a mesh under an existing reference does not disable them by itself; editing any combined reference in that cell does.
- Rebuilding them is a Creation Kit job (World and Visibility menus), neighbouring cells included. Only one set can apply to an area, so mods touching the same cells conflict.

## Adding references to a cell
- Override the cell record (`wbCopyElementToFile(cell, file, False, True)`; its references are not copied), then `Add(cell, 'REFR' or 'ACHR', True)` and set `NAME`, `DATA` position and rotation. Worked in exterior and interior cells; scenery looked normal and the previs data matched vanilla. *(in game, plugin files)*
- An exterior cell brings an override of the worldspace record. xEdit's copy drops `OFST`, `RNAM` and `CLSZ`; no problem seen. It is the `Fallout4.esm` version, so check what DLC and Creation Club files change in it (2026-11-26: only those blocks and an icon path). *(plugin files)*
- Check that no other loaded plugin overrides the same cells.
- `No Respawn` on a placed object is record flag `0x40000000`. Behaviour after an area reset was not yet checked.

## Exact heights from the vanilla models *(plugin files, 2026-12-27; heights seen right in game 2026-12-28)*
Worked example: `fo4-pax/build/places.py`.
- Surface height = the supporting reference's model vertices, times its `XSCL` scale, turned, plus its position. **Do not skip `XSCL`:** crates at 1.5 and billboards at 0.5 are common. `OBND` includes handles, so it can sit above the real top.
- Rotation order in `DATA`: turn (z) first, then y, then x, each clockwise. So everything on one sloped floor shares the same x and y tilt, whatever way it faces. For a slope: x = -(rise per unit north), y = rise per unit east.
- To hold an item still, do as the game's `DefaultDisableHavokOnLoad`: `OnLoad`, `SetMotionType(Motion_Keyframed)`, then `MoveToMyEditorLocation()`.
- **Measure the collision surface too, not only the visible one.** The crosshair stops at the support's collision. A thin pinned item under it can be seen but not taken: two tapes (1.2 units thick) were lost this way on a crate at scale 1.5 (collision 2.2 above the boards) and a billboard walkway at 0.5 *(in game: could not be taken; cause from the model data)*. Recessed lids are the usual case; the raised battens are flush. Reader: `fo4-pax/models/collision.py`.
- Before choosing a spot, look for references with `XESP` (enable parent) or the Initially Disabled flag (`0x800`) near it: quest areas such as Cambridge Police Station swap furniture and crates.

## A dead body
- Base: a copy of `Loot_CorpseSettlerFemale_Empty` `0020A578` (no respawn). Clear "Use template: base data" (`ACBS` template flag bit 7), or it takes the template's name. *(in game)*
- The placed `ACHR` needs **Starts Dead** (`0x200`) and a saved pose: copy `XRGD` and `XRGB` from a vanilla placement (e.g. `ACHR` `001289CF`). Without them it stood upright in a T-pose. *(in game)*
- Clothing it should wear but not give as loot: a copy flagged **Non-Playable** (record flag `0x4`) in its outfit (`OTFT`).

## A container with one item, once
- Our own copy of a vanilla container: clear the Respawns flag (`DATA` bit `0x02`), remove `VMAD` and the vanilla items, add the item. *(in game; refill after a reset not yet checked)*
- Add our own container rather than editing a shared base record.
- Some meshes name no material to swap (`Suitcase01.nif`); the prewar suitcase mesh does.

## Our own interior, from a copied vanilla room *(in game 2026-12-28)*
Worked example: `fo4-pax/build/test/build_pax2.py` (plugin written directly, no Creation Kit). Doors both ways, a companion following in, walking and leaving, and a save made inside all worked.
- Copy the `CELL` and its references under new ids. Drop `XCRI`, `XPRI`, `PCMB` and `VISI`: precombined meshes belong to the vanilla cell's id. Drop references' `EDID`, quest activators and unique loot. Lights carry record flag `0x100`; keep it.
- **Navmesh:** copy the `NAVM` and patch bytes in `NVNM`: the cell id (offset 12), the door reference and its triangle, and door flag `0x400` on that triangle. Add a `NAVI` override (`00000FF1`) holding only `NVER` and our own patched `NVMI`. The inside door needs `XNDP` (navmesh, triangle).
- **Load doors:** each door's `XTEL` names the other door and where the player lands (position and turn). Both are persistent (`0x400`, group type 8); the outdoor one goes in the worldspace's persistent cell (Commonwealth `00018AA2`), so the outdoor cell itself needs no override. A companion came along with no outdoor navmesh edit; other NPCs using such a door is untested.
- A ladder is an ordinary load door: `LadderMetalTall01` `0001D2F9` (256 tall), static `00076486`.
- **Seen from below, a trapdoor (`MetalTrapdoor01`) has no underside.** Turn it over: x = 180 degrees, and **negate the z turn**, because z is applied first and x last.
- Before choosing a spot, scan every installed plugin for the cell: `fo4-pax` `work/scripts/scout.py` (local only, git-ignored).
