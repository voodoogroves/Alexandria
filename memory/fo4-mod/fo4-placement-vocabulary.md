---
name: fo4-placement-vocabulary
description: The words the owner and the assistant use to place and tweak parts on armor (left/right, front/back, outer, anchored, floating, roll, landmarks) and what each means, plus the loop that keeps placement rounds short. Read at the start of any session that places or adjusts a part on a suit.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-13
---
Source: a review of the PAX sessions of 2026-12-11 to 12-13 (Bear-Boar-Bird, Cherry Bomb). Ask when a word below is ambiguous; do not guess twice.

## Words and what they mean
| Say | Understood as |
|---|---|
| **wearer's left / right** | the suit's own side. Default. X is the wearer's right, Y front, Z up. |
| **screen left / right** (or "in the picture") | as seen in the screenshot. From outside the right arm, screen right is the front. Say which view when it matters. |
| **front / back** | the way Y points / the opposite. |
| **outer / inner** | away from / toward the body's centre line; for a limb, the side away from the torso is outer. |
| **toward the elbow / hand, up / down the limb** | along the limb; clearer than "up" and "down", which the posed body changes. |
| **anchored, seated** | the part's root touches the surface or sits just inside it. |
| **floating** | a gap between part and surface. |
| **hanging off** | one end leaves the surface (a fin's thin end, a claw past the foot). |
| **clip, poke through** | geometry inside geometry. A little at a root is fine and often wanted; a helmet face through a mask is not. |
| **sunk** | pushed into the surface on purpose (hides a join; "under the fur"). |
| **roll** | turn round the limb's own axis, toward the front or the back. |
| **rotate counter-clockwise** | in the picture shown. Confirm the view if two are in play. |
| **tall end / thin end** | the big root and the tip (fins, blades, feathers). |
| **landmarks** | rivet, bolt, ridge, groove, cuff, collar, wheel, canister: named features of the vanilla part. Place relative to them ("between the rivets and the bolt channel"), and point at one in a screenshot. |
| **chassis / frame** | the base armor model (X-01, T-51); a frame is also the placed power armor frame in a settlement. |
| **round** | one build, one install, one look in game. |
| **test mod / fold into** | built in its own `<Project> <Name> Test` mod, then merged into the main plugin. |

## The loop that keeps placement short
1. **Anchor the reference first.** Before placing anything taken from another model ("launcher", "fin", "exhaust"), render that one part alone, labelled with its part number and where it came from, and get a yes. Wrong parts cost two rounds in one session (sentry torso drums mistaken for launchers).
2. **One part, one flat picture, then the frame.** A single object in a PNG (one brake light) settles the shape before any placement. Then mockup, stand-in piece, own model.
3. **One change per round**, and say what was played and what was not.
4. **Place by landmarks and write it down**: a line per placed part (part id, piece, bone, x y z, roll, scale, who judged and when).
5. **Two rounds, the same complaint: stop.** Restate the ask as a short list, re-anchor the reference, then build. Do not stack a third guess on the first two.
6. **Label guesses as guesses** before building on them. Check a claim about the game (what the Pipboy equip does, why a mod does nothing) against a test before telling the owner it is a cause.
7. **Mirror with the mirror twin** and check it against the other side by position (see `fo4-fitting-to-the-player`).
