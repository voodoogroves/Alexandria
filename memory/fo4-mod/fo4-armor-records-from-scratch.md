---
name: fo4-armor-records-from-scratch
description: Writing worn-armor records (ARMO and ARMA), built-in mods (a default object template with its own OMOD, ENCH and MGEF) and a workbench recipe (COBJ) from scratch in a light plugin - the field layouts that loaded, slots, stats and resist values, the unlock of Automatron parts, console IDs. Read before adding armor that has no vanilla record to copy, or giving armor built-in effects.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-02
---
Tags: *(in game)* loaded and worn; *(read)* seen in vanilla records; *(open)* not checked. Source: the Assault suit (Rhodes `scratch/fo4-assault/scripts/buildplugin.py`), 2026-12-02. Models: `fo4-fitting-to-the-player`. Older records pattern (a copy of a vanilla piece): `fo4-super-t45`.

## Plugin
- Light plugin: the `TES4` record carries flags `0x200`; record form version 131; **own IDs are `<number of masters>` then `000800` and up** (one master: `01000800`; three: `03000800`; adding a master only moves that top byte, the console ID `fe...` and saves are unaffected; rewrite every own ID in the file). IDs are never reused: saves hold them. In game the top byte is the light plugin's index: find an item with `help "<name>" 4 ARMO`, then `player.additem <id> 1`. *(in game)*
- Names (`FULL`) and descriptions (`DESC`) can be plain text in a plugin that is not localized: it loaded without trouble, and the names show. *(in game)*

## ARMA (what is drawn)
`EDID`; `BOD2` (a u32 of slots: slot N is bit N-30); `RNAM` Human `00013746`; `DNAM` 12 bytes copied from a vanilla addon (`000000000200001700000000`); `MOD2`/`MO2T` (male model, 20 byte hash block `04000000` and zeros) and `MOD3`/`MO3T` (female); `MODL` three additional races (`000EAFB6`, `000E8D09`, `0010BD65`). Model paths are under `Meshes\` and written without it. No first-person model was given: **first person not looked at** *(open)*. *(in game)*

## ARMO (what is worn)
`EDID`, `OBND` (copied), `PTRN` (copied), `FULL`, `MOD2` (ground model: a vanilla one; the vanilla combat chest `Armor\CombatArmor\GO_Torso.nif` works), `BOD2`, `RNAM`, `KSIZ` and `KWDA`, `DESC`, `INDX` (0) then `MODL` (the ARMA), `DATA` (value i32, weight f32, health i32), `FNAM` (u16 rating, then zeros), **one** `DAMA` holding every pair (damage type, value; 8 bytes per pair, so 16 for two: separate `DAMA` records lose all but the last, which showed as energy resistance 0), `APPR` (attach points). One ARMO can carry several ARMAs (the Chinese stealth armor has a body addon and a hat addon). *(in game)*

## Slots used
Chest 41, left arm 42, right arm 43, left leg 44, right leg 45; a head frame on **54**, which leaves hair visible; underarmor sits on 33 and 36 to 40, so these go over it. *(in game)*

## Stats and mod slots, copied from the vanilla piece it follows
- Read the vanilla record at build time (`FNAM`, `DATA`, `KWDA`, `APPR`) and add a small bonus. Combat armor base: torso 15 rating, 60 value, 8 weight; arms 9, 25, 2; legs 8, 25, 2 (right leg 4 weight in the file). `DAMA` energy `00060A81` equals the rating. *(read)*
- Radiation: damage type `00060A85` (`dtRadiationExposure`). The vanilla radiation linings add +15 torso and +10 limb; ours is built in at about a third. *(read; the number's effect in game not checked)*
- Keywords to keep from the vanilla piece: the body part, `ObjectTypeArmor` `000F4AE9`, the material and lining keywords (`ma_armor_Combat_Torso` `00121FBD`, `ma_armor_lining` `0007FACA`, `ma_armor_Universal_Lining_*`). Leave off dog retrieval `0007820B`, the tutorial marker `0023D317`, `ma_armor_Combat_Paint` `0024A0F9` and the naming keyword `00237E56`. *(read)*
- The Pip-Boy: damage resistance from `FNAM`; energy (`00060A81`) and radiation (`00060A85`) from `DAMA`. A suit 225/225/75 worked. *(in game)*
- Attach points (`APPR`) of combat armor: `ap_armor_Tier` `000536C6` (material tier; **swaps the model**, leave off), `ap_armor_Lining` `00022821`, `ap_armor_Size` `00182E5A`, `ap_Legendary` `001E32C8`, `ap_armor_Paint` `0024A0FA` (swaps the material, leave off). **Whether the workbench offers the kept slots with no object template (`OBTE`) is not checked.** *(open)*
- The Creation Club Brotherhood armor skin is a single material-swap property and no stat. *(read)*

## Built-in effects: a default object template *(in game: STR, END, falling, limb damage and jump all took)*
- Vanilla armor gets effects from OMODs (object mods); an armor lists default ones in its **object template**: `OBTE` (count), then per combination `OBTF` (empty), `FULL`, `OBTS`, and a `STOP` at the end. `OBTS` = u32 include count, u32 property count (0), 4 zero bytes, `ffff`, u8 default (1), u8 keyword count (0), u16 0, then 7 bytes per include (OMOD formid, min level 0, optional 0, "don't use all" 1). Copied from Combat armor and Military fatigues. *(in game)*
- **The armor's `APPR` must list the attach point the OMOD uses**, or the mod is dropped. A new attach point is a `KYWD` (`CNAM ffff0000`, `DNAM` text, `TNAM` 2). *(in game; fixed the missing effects)*
- **A suit already in the inventory keeps the instance it was made with.** After fixing a template, `player.removeitem` and `player.additem` a fresh one before judging. *(in game)*
- OMOD `DATA`: u32 include count, u32 property count, 2 zero bytes, `ARMO`, 2 zero bytes, attach point formid (offset 16), u32 parent slots (0), u32 items (0), includes, then 24-byte properties (value type, function 2 = add, index, 12 value bytes). Indexes: 0 enchantments, 3 keywords, 10 actor values (type 4 value = formid, 0x1B8, 0; type 6 = formid, float, 0). `MNAM` = a keyword the armor carries. *(in game)*
- What carried over from vanilla: Fortifying = Strength `0002C2` and Endurance `0002C4`, +1 each; falling = ENCH on MGEF `ArmorFallingEffect` `00183314` plus AV `FallingDamageMod` `000BA43D`; Strengthened = ENCH `000BA431`, keyword `001FE35B`, AV `ReduceLimbDamageMod` `000BA43E` +20 each; Weighted = ENCH `00245B9F`, keyword `00245B9E`, AV `00245BA4` +10; Dense = ENCH `00245B03`, keyword `00245B02`. Jump height needs an own MGEF (value modifier on AV `JumpHeightMult` `00249E95`, data copied from the CC Moon Boots) and an ENCH (constant effect, 36-byte `ENIT` copied from vanilla); the AV reads 2.5 with magnitude 2.5. *(in game)*
- Sturdy combat armor is `Material_2`: weight adds torso +1.88, limbs +1.25, helmet +1; the Pip-Boy rating steps are double the OMOD's. Base set weighs 22 (right leg 4 in the file). Mechanist outfit 20 lb, rating 70. *(read)*

## Workbench recipes (`COBJ`) *(in game)*
- Fields: `EDID`, `FVPA` (component formid + count), `DESC`, `CTDA` x conditions (32 bytes each), `CNAM` (the created ARMO), `BNAM` (workbench keyword; chemistry station `WorkbenchChemlab` `00102158`), `FNAM` (category keyword; `RecipeUtility` `0006980C` took it), `INTV` (u16 count 1, u16 priority 0).
- Conditions copied from the Hydraulic parts: a `GetGlobalValue` (function 0x4A) on `co_DLC01Bot_Torso_Assaultron_Armor_Construction_Global` (form `0100DE32` in DLCRobot, `0200DE32` when it is our third master) and `HasPerk` (function 0x1C0) on `Armorer03` `0004B256` (the **fourth** rank). Only the Automatron finale quest `DLC01MQ05` sets that global (found by reading its script's strings): in game `set co_DLC01Bot_Torso_Assaultron_Armor_Construction_Global to 1` and `player.addperk 4b256` to test. Robot Hydraulic parts cost 8 steel, 8 rubber, 8 ceramic, 4 adhesive each. *(read; the recipe built and crafted in game)*
- Component ids: steel `0001FABD`, rubber `0001FAB9`, ceramic `0001FA9A`, adhesive `0001FAA5`, leather `0001FAAE`, cloth `001223C7`. Standard-tier armor mods have empty recipes and the armor records list no components: base scrap values are not in the files; read them in game. *(read)*

## Creation Club files on the Deck
Their `.esl` and archives may sit in MO2's `overwrite` folder (not in a mod folder), listed in the profile's load order but **not enabled** in `plugins.txt`: tick the plugin in the Plugins tab. Chinese Stealth Armor: one ARMO with a body addon (slots 33 to 45, 51, 60) and a hat addon (30 to 32, 46 to 50); in game `FE00AF99`. *(in game)*

## Install loop
Build to a folder outside git, copy into `mods/<name>` in MO2 (the install script refuses while the game runs), refresh MO2 (F5), tick the mod and its plugin. A rebuilt model replaces the old one on the next load; new records need the plugin reloaded. *(in game)*
