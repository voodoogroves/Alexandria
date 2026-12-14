# PAX decisions, superseded

Moved out of Rhodes `docs/decisions.md` on 2026-12-13 when project decisions moved into their repos. Nothing here is current; the line that replaced each is named. Never a source of truth.

- 2026-11-29: PAX ships as one mod built in `fo4-pax` (plugin `PAX.esp`; record IDs are never reused); its design notes and single handoff stay in Rhodes `scratch/pax/` until the release is specified.
  - *Superseded 2026-12-04 (work lives in the repo) and 2026-12-11.*
- 2026-12-02: **PAX first release scope:** two to three armor sets (the Scrappy Raider and the Super T45 are built; a third is open) plus the advanced training with its helmet and holotapes. Why: the owner's call once both sets worked in game.
  - *Superseded 2026-12-03, then 2026-12-11.*
- 2026-12-02: **Mod releases are recorded, not committed.** When a version is locked and uploaded, add `docs/releases/<version>.md` in its repo (build commit, file list with SHA-256, upload URL and date, changelog) and tag the commit `v<version>`. The zip itself stays out of git (2026-11-24), kept in `~/Games/<project>-build/releases/` and rebuilt from the tag. Why: the zip is built from game assets; a public repo would distribute them more widely than Nexus.
  - *Superseded 2026-12-05 (versions and releases are separate; Rhodes `docs/decisions.md`).*
- 2026-12-02: **Warmonger Assaultron plate armor goes to PAX as a power armor set** (a candidate for the open third set), not a human-sized suit in FO4-Assault. Why: the owner's call after measuring: the plates are about T-60 wide and deep (front plus rear 57 deep, 36 to 40 wide against 60 and 36) and fit a human body only as a box on the back; mockups in `scratch/fo4-assault/`.
  - *Dropped 2026-12-03; Warmonger waits for a later release.*
- 2026-12-03: **PAX first release ships two armor sets: Scrappy Raider and Super T45.** The third set is dropped (Warmonger and the other candidates wait for a later release). Why: the owner's call; the tapes and the training are the real gap, and a third set would be a lot of fitting work.
  - *Superseded 2026-12-11 (a bigger package; `fo4-pax` `docs/decisions.md`).*
