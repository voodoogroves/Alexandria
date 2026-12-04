---
name: fo4-modular-armor-mods
description: Making one armor item whose look, resistances, effects and linings are workbench mods - AddonIndex model swaps, OMOD properties, loose mods (free reinstall), cloning vanilla lining mods at build time, vanilla strings, light plugin ids, and how vanilla stealth armor works. Read before designing mods for an armor item.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-04
---
Assault's modular frame (Rhodes `scratch/fo4-assault`): one bound ARMO, an Armor slot whose options swap the whole visible frame and add stats and effects, a Paint slot and five lining slots. Everything below was proven in game unless tagged *(read)*. Record layouts: `fo4-armor-records-from-scratch`; effects and conditions: `fo4-perks-and-damage`, `fo4-gotchas-records`.

## Swapping the model with a mod (`AddonIndex`)
- An ARMO lists model entries as `INDX` (uint16) then `MODL` (an ARMA). **The armor shows only the entries whose index equals the current AddonIndex**; several ARMA records can share one index (a body and five plates all `INDX 3`), and an ARMA record can be listed under several indices (reuse the body and the gloves in every group). No mod = index 0.
- A mod sets it with OMOD property 7: function SET (0) to a value, or ADD (2). Vanilla's Raider armor does exactly this: "Size" mods set 1, 2, 3, 100, 200 and "Material" mods add 10, so the model entry for 11 to 13 is "size n with that material". *(read: 29 vanilla ARMOs have several indices)*
- **A mod cannot change an item's biped slots.** The ARMO's own slot mask is fixed, so an item that must show plates in slots 41 to 45 claims them always, even bare. To let vanilla armor be worn over a bare frame, keep a separate item that claims fewer slots.

## OMOD property list (24 bytes each: type, function, index, two values, 4 spare)
Armor mods (`DATA` ends with the property block; its count is at offset 4; the form type `ARMO` is at offset 10). Types: 0 integer, 1 float, 4 form id (second value `0x1B8`), 6 form id plus float. Functions: 0 set, 1 multiply and add, 2 add. **Indices:** 0 Enchantments (add), 3 Keywords (add), 4 Weight (float), 5 Value, 6 Rating (damage resistance), 7 AddonIndex, 9 DamageTypeValues (damage type form plus float: energy `00060A81`, radiation `00060A85`), 10 ActorValues (actor value form plus float), 12 ColorRemappingIndex, 13 MaterialSwaps. Vanilla's Metal armor "Material" mods are Rating add, Value add, Weight, Keywords, MaterialSwaps and DamageTypeValues for energy; its **lining mods** are only weight and value multipliers (function 1), one enchantment, one keyword (`dn_HasLining_*`) and sometimes an actor value or a damage type: so cloning a vanilla lining's property block gives the same effect.
OMOD record order: `EDID`, `FULL`, `DESC`, `DATA`, `MNAM` (the target keyword the item must carry), `LNAM` (the loose mod). An armor mod recipe (`COBJ`): `EDID`, `FVPA` (components), `DESC`, `CTDA` (conditions, e.g. an Armorer perk), `CNAM` (the OMOD), `INTV`; no workbench fields.

## Slots and names
A slot is an **attach point** keyword (type 2) listed in the item's `APPR`; its `FULL` is the name the workbench shows ("Armor", "Left Arm Lining"). Mods list that attach point in their `DATA` and the item's target keyword in `MNAM`. Each slot is exclusive; "none" is simply no mod, so a default look is the index-0 group. Our own attach points keep our options from mixing with vanilla's.

## Loose mods: pay once, swap freely *(in game)*
**1306 vanilla OMODs (521 armor) have a Loose Mod** (`LNAM` to a `MISC` item named `miscmod_<mod edid>`). Removing the mod hands the item back (MODS tab of the Pip-Boy); installing from it costs nothing again. Give every option an `LNAM` and a `MISC` (EDID, `OBND`, `PTRN`, `FULL`, `MODL` a mod crate model, `MODT`, one keyword `00135C17`, `DATA` value 20 weight 0.5). Name loose items with their slot ("Brawling (Left Arm)") when the same mod exists in several slots.

## Cloning vanilla mods at build time
Read the vanilla OMOD's property block (the last `24 x count` bytes of `DATA`) and its recipe (`FVPA`, `CTDA`, `INTV` of the `COBJ` whose `CNAM` is that OMOD), and write our own OMOD at our attach point with our target keyword: the effects, material costs and Armorer perk gates stay vanilla's. **Names and descriptions are localized ids**: read `strings/fallout4_en.strings` (names) and `.dlstrings` (descriptions) from `Fallout4 - Interface.ba2` (`dlcrobot_en.*` in `DLCRobot - Main.ba2`): a header (count, size), a directory of (id, offset) pairs, then the strings (zero-terminated; `.dlstrings` have a length first). Write our plugin's `FULL` and `DESC` as plain text. Read at build time; never commit the text.

## Light plugin ids
A light (ESL) plugin's object ids must be `0x800` to `0xFFF`. **Console ids are `FE` + the plugin's load-order number (three digits) + the last three digits of the file id**; the load-order part changes. Say the last three digits, and use `help "word" 4 ARMO` for the full id.

## How vanilla stealth armor works *(read)*
- The legendary armor **Chameleon** (`ench_mod_LegendaryArmor_Chameleon` `001F4D16`): a constant enchantment with `ChameleonEffectArmorMod` (`000976E0`) at magnitude 20, conditions **function 25 == 0 and function 286 == 1**. Its description says "while you're sneaking and not moving": **function 25 is "is moving", function 286 is "is sneaking"**, function 14 is an actor value (`ActionPoints` `000002D5`). (Condition `CTDA`: compare value at offset 4, function at offset 8, parameter at 12; type byte `0x40` is "greater than", `0x00` "equal".)
- Vanilla's power armor stealth spell `SpellPA_Stealth`: Chameleon 50 when AP above 1 and sneaking and not moving, and `DisDamageActionPoints` (`0003E060`) 1 under the same conditions.
- The Creation Club **Chinese Stealth Armor** (`ccBGSFO4019`) is one ARMO and one spell, applied by a Papyrus script on the armor (`ccBGSF04019_ArmorScript`): Chameleon 50 when AP above 1 and sneaking (moving or still), and an AP drain of 2 **only while sneaking and moving** (function 25 == 1). Both effects are vanilla records, so a constant enchantment with the same effects and conditions reproduces it with no script and no dependency. *(the enchantment version is not built yet)*
