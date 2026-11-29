---
name: fo4-tutorials
description: Video tutorials by topic (workshop, quests, dialogue, scripting, precombines, holotapes, companions) and unverified modding leads. Read when starting work in an area we have not done before.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-11-28
---
Source: two Gemini summaries of these videos (2026-11-28). Links, channels and subjects were checked against YouTube (titles shortened here). **Nobody here has watched them.** The summaries had errors and some advice did not match any linked video's subject, so nothing below is attributed to a video.

## Unverified leads
Not checked. Confirm in the records, the wiki or in game before relying on one, then move it to the doc for its topic.

- **Navmesh:** do not delete vanilla triangles (other mods may reference them, risking a crash); move them far below ground and draw new ones.
- **Quests:** completing an objective does not advance the stage. A start-game-enabled quest with dialogue needs a SEQ file, or lines may be missing until a save and reload.
- **Packages:** the first package in the stack whose conditions pass wins; an unconditioned sandbox on top blocks the rest.
- **Companions:** need `PotentialCompanionFaction`, `CurrentCompanionFaction` on recruitment, and an Ally relationship with the player, or stray hits turn them hostile.
- **Settings holotape without F4SE:** terminal menus driving global variables. Live values with `<Global=Name>` may need the global not Constant and linked to the quest for text replacement. A new terminal fragment may need a lone `;` compiled before properties can be bound.
- **Workshop items:** a recipe with a workshop menu keyword; assignable objects also need `WorkshopWorkObject` and rating actor values.
- **Script helpers:** one `XMarker` as Enable Parent toggles a group; filter `OnTriggerEnter` to the player; a vendor's stock sits in a faction-owned hidden chest.
- **Outfit Studio:** every vertex of an added piece needs bone weights; match biped slots on `ARMA` and `ARMO`.
- **Interiors:** room markers and portals cull rooms.

## Videos

### Fundamentals and releasing (kinggath, "Bethesda Mod School")
- [Welcome](https://www.youtube.com/watch?v=1naNojdx0ek)
- [Fundamentals: What is a Plugin?](https://www.youtube.com/watch?v=4gHuymXXoV8)
- [Fundamentals: Keywords](https://www.youtube.com/watch?v=EKFS7mcq1B0)
- [Releasing Mods 101: Bethesda.net](https://www.youtube.com/watch?v=521L-s5981k)
- [Releasing Mods 102: Nexusmods.com](https://www.youtube.com/watch?v=QZnuGimU-lE)
- [Reverse Engineering 101: Decompiling Script Files](https://www.youtube.com/watch?v=IyaOe83Hj6M)

### Creation Kit, workshop, models (kinggath)
- [CK 101](https://www.youtube.com/watch?v=tIp6WPKBuik)
- [CK 103: Basic Workshop Items](https://www.youtube.com/watch?v=GYlljDLnTZE)
- [CK 104: Assignable Workshop Items](https://www.youtube.com/watch?v=L9L9cl5A0Qo)
- [CK 107: Navmeshing Workshop Objects](https://www.youtube.com/watch?v=3KFK7IRHJCw)
- [3ds Max 101: Setup and Basic Collision](https://www.youtube.com/watch?v=3dKnhOF1Cp8)
- [Workshop Framework 101: Dynamic Cluttered Items](https://www.youtube.com/watch?v=NEimZVyPW9M)
- [Workshop Framework 103: Vendor's Actual Inventory](https://www.youtube.com/watch?v=r3Hvd_ingK8)
- [SIM 101: Basic Plot Buildings](https://www.youtube.com/watch?v=fYh5JynbW1E)

### Scripting (kinggath)
- [Scripting 101: Deployable Turrets](https://www.youtube.com/watch?v=E7bYsu4nC3M)
- [Scripting 103: Settings Holotape](https://www.youtube.com/watch?v=nN9tMxcBVtA)
- [Scripting 104: Controller Quests](https://www.youtube.com/watch?v=e63V8avECmU)
- [Scripting 105: Alternate Activation Perk](https://www.youtube.com/watch?v=TOa1VAT1QXw)

### Quests and dialogue (kinggath)
- [Quest Making 101: Stages and Objectives](https://www.youtube.com/watch?v=OshPvYcmn5o)
- [Quest Making 103: Basic Kill Quests](https://www.youtube.com/watch?v=KhOjn70OPHg)
- [Quest Making 105: Repeatable Quests](https://www.youtube.com/watch?v=-NaU1Hmawp0)
- [Quest Making 106 / Dialogue 105: Dialogue in Quests](https://www.youtube.com/watch?v=o0BAWpLBdfU)
- [Dialogue 101: Custom Voiced NPC](https://www.youtube.com/watch?v=obousrzlG3k)
- [Dialogue 104: Scenes and Player Dialogue](https://www.youtube.com/watch?v=pIyn90MaN8E)
- [Tools 102: Reusing Dialogue (Voice File Reference Tool 2)](https://www.youtube.com/watch?v=QWz-LhGj5A0)

### Precombines and previs
- [Trosski: Precombine and Previs Tutorial](https://www.youtube.com/watch?v=hM3Di75WKj4)
- [Jelly's Production: Understanding and Generating Precombs and Previs](https://www.youtube.com/watch?v=RdRuRieI0kQ)

### Holotapes, NPCs, companions
- [Jonathan Ostrus: Making a Holotape Menu](https://www.youtube.com/watch?v=S0qTqFMTldg)
- [Seddon4494: Workshop NPC](https://www.youtube.com/watch?v=-W4TR8U-YzM)
- [Seddon4494: Commandable Companion](https://www.youtube.com/watch?v=rt-Wwlu1NHo)

### Messages and menus (Darkfox127; check whether Skyrim)
- [Scripting Series 01: Scripting a Message](https://www.youtube.com/watch?v=KeP05l7O77E)
- [Scripting a Menu #02](https://www.youtube.com/watch?v=Hm8GBbTLQAs)
