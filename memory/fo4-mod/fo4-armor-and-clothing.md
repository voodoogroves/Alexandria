---
name: fo4-armor-and-clothing
description: Armor and clothing items - underarmor and biped slot use, ballistic weave, sneak effects, conditions on enchantment effects, neck items, glove and boot meshes, dress texture wrapping. Resist effects and stat buffs are in fo4-perks-and-damage.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-11-24
---
Writing worn-armor records from scratch (ARMO, ARMA, slots, mod slots): `fo4-armor-records-from-scratch`.

Tags: *(in game)* tested by playing; *(xEdit)* read from the records. Source: the Regalia Garb, Veil and Eye specs.

## Slots and mods
- **Underarmor layout:** slots 33 and 36 to 40 (`First Person Flags` = 1992) and none of 41 to 45, as the Raider, Rustic, High School and Gunner underarmors (`BOD2 c8070000`). Chest and leg armor then go over it. *(in game)*
- Most vanilla dresses also occupy the [A] torso and leg slots, so armor cannot be worn with them. *(xEdit)*
- **Ballistic weave** is offered by keyword: a copy of the Sequin Dress inherits `ma_Railroad_ClothingArmor` `0020DE40` and is offered it. *(in game)*
- The Surgical Mask (`000787DA`) uses slots 48 and 49 only, so hats work with a copy of it. *(in game)*
- A `MISC` item cannot be worn. For a worn neck item, the Nuka-World Shock Collar (`06029AFA`) works as a base (it adds that DLC as a master); no base-game human neck item was found. *(in game for the collar)*
- A copy of armor with `EITM` delivers a constant enchantment, and so a perk, while worn. *(in game)*

## Gloves and boots (read from plugins and meshes, 2026-11-26; not tried in game)
- No wearable glove-only item was found in the base game, the six DLCs or the installed Creation Club plugins (slots 34 and 35 appear on outfits and skins).
- Many outfits have a separate glove mesh: list them with `baunpack <archive> --list .nif` and search for `glove`.
- A suit mesh can also hold gloves as their own shape: female Nuka Girl suit, `DLC04\Clothes\NukaSpaceSuit\NukaSpaceSuitF_Body.nif`, shape `NukaSpaceGirl_Gloves:0` (first person: `NukaSpaceGirl_Gloves_1stPerson:0` in `NukaSpaceGirlF_Body_1stPerson.nif`). The male mesh has no separate glove shape, and neither has a separate boot shape.

## Stealth anchors *(xEdit)*
- Sneak rank 1: `Mod Detection Sneak Skill` Add +20 and `Mod Detection Movement` x0.9. The Sneak Skill value reads as the "harder to detect" percentage.
- Stealth Boy: +50 and x0.5. Sneak bobblehead: `Mod Detection Light` x0.9 and `Mod Detection Movement` x0.9.
- Ninja uses `Mod Sneak Attack Mult` Add (rank 1: +1 ranged, +0.5 melee). A copy changed sneak attack damage. *(in game)*
- Sneaking speed: `enchArmorStealthMoveMod` `00245BDE` (`Fortify Actor Speed Mult` 5, effect condition `IsSneaking`).
- Chameleon (`001F4D16`) uses `Stealth Field` `000976E0` magnitude 20, conditions `IsMoving` and `IsSneaking`. Shadowed: `00183313`.
- An enchantment's effects can carry conditions, so a second item can amplify through `WornHasKeyword`.

## Recolouring clothing *(in game)*
- To learn how a texture wraps, paint a UV test texture (a hue per tenth of the width, fading down the height) and photograph it on mannequins. Regalia's `build/art/make_dress.py --debug-uv` does this for the Sequin Dress.
- Painting whole 4x4 blocks stair-steps at distant mip levels; blend and re-encode edge blocks.
- BC3 (the Surgical Mask): recolour the colour half of each block and keep the alpha half.
- Sequin Dress: `0011A27B`, addon `0011A27A`; the swap goes on the addon (`MO2S` male, `MO3S` female).

## Wrist guards and the Pip-Boy slot *(read from records and meshes, 2026-12-07; the screenshot is in game)*
- **Mechanist Armor** (`DLC01_ClothesMechanistArmor` `01008BC1`, DLCRobot) wears long steel gauntlets and gloves on both forearms. The model is `dlc01/armor/mechanist/mechanistbody.nif` (female; `mechanistbodym.nif` male) and is player-skinned. The right gauntlet is a loose tube (`ForeArm1` to `3` bones) with two wrist rings over a black glove; the left matches and **hides the Pip-Boy**. Its body addon `01008BC0` sets biped bit 30 (slot 60), the Pip-Boy's slot (`PipboyAA` `0001ED3D`, `pipboylowplayer.nif`; variants `PipboyVault81` and `PipboyDusty`). The armor record itself does not claim it. First person with the screen up is untested for our pieces.
- `armor/metal/mgloves_heavy_1.nif` is mostly a forearm guard (skinned to `ForeArm3_skin`, a few small parts to the hand); **no `ARMA` in `Fallout4.esm` uses it** (DLCs not checked).
- The Assaultron hand plates and Robobrain hand armor sit in a different frame from the arm files and need bone work to place; the Hydraulic hand's rods are tilted with the hand.
