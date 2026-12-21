# Game Profile — Number Shift — The World Between Numbers

Schema: `schemas/game-profile.schema.json`
Profile version: 1.0 (Gate 1) · Date: 2026-12-21

## Identity
- Working title: **Number Shift — The World Between Numbers**
- Slug: `number-shift`
- One-line concept: A story-driven **2.5D side-scrolling number-shifting puzzle adventure** in which **Zero**, a forgotten numeral, changes the values written into objects and people to repair the breaking **Equation**, reunite the divided number personalities, and discover that zero is the place that makes every other number possible.
- Source material / reference: User brief "Number Shift — The World Between Numbers" (FACT-USER, 2026-12-21). No other source material supplied.
- Repository: `https://github.com/WaterWheelSite/number-shift` (public, branch `main`, created 2026-12-21; DEC-002). A search of all 76 WaterWheelSite repositories found no existing Number Shift repo (FACT-PROJECT).
- Profile version: 1.0
- Status: Gate 1 profile complete (2026-12-21); full Standard design package completed 2026-12-21 (Gates 2, 3, 5 at design; Gate 4/6 `HOLD`). **Design baseline signed off by user 2026-12-21 ("Confirm defaults", DEC-021): `ASM-001..018` Confirmed, `OQ-001..012` Resolved, `RSK-011` Closed, build-start gate PASS at design** — see `PROGRESS.md`.

## Experience

### Player Needs Profile (owner: `references/player-experience-principles.md`)
- Primary player types: **mastery seeker** (the systemic "aha" of changing one value and watching every affected law respond) and **explorer** (what each number controls, who the number personalities are, what was erased from the Equation).
- Secondary player types: **relaxer** (untimed, no-fail, steady side-scrolling rhythm) and **narrative-immersed player** (friendships with One, Two and Three; the quiet authority of The Sum).
- Top three needs served:
  1. **Competence** — deterministic, fair value-shifting puzzles where the insight is the player's own; every change is legible and reversible (Research: self-determination; Heuristic: flow / sawtooth difficulty).
  2. **Curiosity** — the mystery of why every equation has an empty first space, what the number personalities are hiding, and what the Equation erased (Heuristic: information-gap / mystery; narrative transportation — Limited).
  3. **Relatedness / belonging** — Zero, the forgotten number, builds friendships with One, Two and Three; their gifts become real puzzle verbs (Limited/Heuristic: narrative transportation; Research: relatedness in self-determination theory).
- Needs intentionally not targeted: social comparison, leaderboards, competitive urgency, FOMO/streaks, gambling-style variable rewards, spending-driven status, grind.
- Why this player chooses this game: numbers are not tiles — they are the **physical laws and characters of the world**. One numeral change can lengthen a bridge, lift a platform, dissolve a door, reveal a ghost path, sync a machine or rebuild a broken region, and the companions' personalities become abilities.
- Thank You Test sentence: *"The player will be glad tomorrow that they played because each room gave them a fair 'aha' — a moment where changing one number visibly reshaped the world — the number companions felt like real friends whose gifts changed how they could think, and they could stop at a clean point any time with no pressure to spend or hurry."*

### Core experience
- Player fantasy: You are **Zero** — the forgotten number between all numbers — and you can rewrite the value that defines any object, reshaping bridges, doors, gravity, time and broken structures to mend a world made of arithmetic.
- Player promise: *"Change one number and the world changes with it — and the number nobody counted turns out to be the one that holds everything in place."*
- Core action: Read the side-view room; walk Zero within reach of numbered objects; shift a value up or down or reset it to zero; use companion gifts at the objects they unlock; move through what the changed values make possible.
- Core rule: Every numbered object's displayed integer deterministically controls a physical or logical property (span length, weight against a gravity value, door seal, gate equality, ghost-structure existence, moving speed, reconstruction pattern). All laws resolve on a fixed side-view grid with pure integer state rules and no fail state (ASM-008; full rule table owned by `mechanics.md`).
- Core loop: **Read** the room (number plaques, law symbols, obstacles, companions) → **Plan** which values must change and in what order → **Move** Zero within reach → **Shift / Reset / Use gift** → **Resolve** the world (geometry, gravity, gates, time, mending) → **Feedback** (numeral morph, structure move, glow, sound) → **Consequence** (bridge spans, platform rises, door dissolves, structure reconstructs, path opens) → **Next decision**.
- Win condition: Room — every required seal, weave, projection or mend condition is satisfied and Zero enters the open Exit Gate. Chapter — all 6 rooms solved plus the chapter-closing story beat. Game — Chapter 4's final choice is confirmed (`ANCHOR` or `RENEW`) and its epilogue resolves.
- Fail condition: **None by design (ASM-007).** Rooms are untimed; there are no enemies, damage or death. Changing a value under Zero triggers a gentle **Safe-Revert**; moving mechanisms and pulse gates never harm Zero. Undo, Reset and Room Restart are always free and unlimited.
- Session length (target): 10–20 minutes = 2–4 rooms plus one story beat (ASM-006). Individual rooms 2–6 minutes (median 3.5; ASM-005).
- Intended emotional / cognitive experience: calm curiosity → focused experimentation → the "aha" of a value clicking into place → awe when a whole structure rebuilds → warmth from companion moments; across chapters, rising mystery and unease toward the final choice.
- Natural stopping point: Every solved room (Room Complete overlay, journal entry saved, next-room preview) and every chapter ending (story beat + chapter card).

## Classification (keep axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER ("Puzzle Adventure") |
| Secondary genre influences | adventure, narrative | FACT-USER ("Story-Driven", "Adventure") |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters × 6 handcrafted rooms = 24 rooms | FACT-USER (4 chapters); ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; soft perspective/parallax staging; 24×13 visible cell viewport over 28×13 rooms; cinematic world-transformation camera moves | FACT-USER; ASM-008 |
| Art style | stylised, surreal-geometric, luminous, tactile; 3D-looking characters in layered 2.5D environments; floating numerical structures, glowing mathematical glyphs, geometric architecture | FACT-USER |
| Asset representation | hybrid: 3D-rendered look applied to 2D sprites/props on layered 2D side-view planes; no runtime 3D meshes | ASM-015 |
| Interaction model | move (Zero walks left/right + auto-step 1 cell), select numbered object, shift ±1, Zero Reset, contextual interact | FACT-USER ("shift values"); ASM-010 |
| Narrative model | character-led linear cinematic story with environmental storytelling; one final binary choice and two hopeful epilogues | FACT-USER (4 chapters); ASM-011 |
| Complexity | layered (shift → zero projection → combination → gravity → companion gifts → reconstruction → time sync → carry → final choice) | FACT-USER; ASM-008 |
| Platform | mobile landscape touch-first (Android/iOS); secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard; gamepad optional later | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops | ASM-003 (OQ-002) |
| Production scale | small team, 24 rooms, 14–18 weeks to content-complete | ASM-005, ASM-014 |
| Preset (Prototype / Standard / Full) | **Standard** | ASM-001; confirmed by user 2026-12-21 (DEC-021) |

## Audience and constraints
- Intended audience / age band: 13+ teen and adult puzzle-adventure players; family-safe content; reading age 11+ (ASM-004; OQ-008).
- Age / safety considerations: surreal "world breaking apart" imagery is wondrous rather than frightening; no gore, violence, horror, gambling, chat or user-generated content. Photosensitivity from glowing numerals, reconstruction bursts and time re-syncs is a P0 safety consideration (REQ-023). No purchases exist in-game under ASM-003.
- Accessibility needs: colour-blind-safe law families (colour is never the only signal), photosensitivity flash limits, reduced-motion mode for parallax, numeral morphs and reconstruction cinematics, full sound-off play, captions and text for all story, text size 150 %, ≥48 dp touch targets, high-contrast mode, keyboard-only desktop play, screen-reader labels on menus and dialogs. Measurable rules owned by `accessibility-localization.md`.
- Team / skills: small team — 1 game designer, 1 Unity programmer, 1–2 artists (2.5D/3D-look sprites), contract composer/SFX (ASM-014; OQ-006).
- Time / budget constraints: 14–18 weeks to content-complete at Standard scope (ASM-014; OQ-006).
- Technical constraints: Unity URP 2D renderer; deterministic integer-grid value simulation; no Unity physics for puzzle outcomes; mobile memory/GPU budgets; save/resume; all rooms data-driven and validated by a headless solver (ASM-008, ASM-002).
- Reuse opportunities (FACT-PROJECT, 76 org repos listed 2026-12-21): **WaterWheelSite** hosts `game-dev-unity-skills` (shared Unity development skills/framework, docs), `unity-publishing-pipeline` (build/publish orchestrator), several Gameplay Skill v3 design-only packages (for example `ice-slide-challenge`, `laser-escape`, `conveyor-jam`, `gearbox-kingdom`, `rail-rascals`) and a single-file `glowcatch` microgame. Gate 2 will inspect the relevant trees for actual reusable components; none are claimed as reusable yet.

## Experience Hypothesis
> "For curious puzzle-adventure players aged 13+ who enjoy reshaping systems and meeting memorable characters, Number Shift delivers the feeling of being Zero, a forgotten number who can rewrite the value that defines any object, through shifting, zero-resetting, combining, synchronizing and reconstructing numbered objects, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal and shifting rule of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that changing a value or zero created the path they used, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

## Risks and unknowns
- **The one thing that must be fun:** the systemic "aha" of **Number Shift** — changing one numeral and seeing the world obey instantly (bridge grows, platform floats, door dissolves, ghost bridge appears at zero, structure mends), then chaining those changes into a solution. If shifting is only "find the one right key number" busywork or a cutscene, the game fails.
- **Largest design risk:** value-shifting collapses into arithmetic busywork, or too many plaque/law types make cause and effect opaque; 2.5D depth could also blur what is walkable (RSK-001, RSK-002, RSK-003).
- **Largest technical risk:** a deterministic solver and simulation over live geometry, moving Shuttles, pulse gates, companion gifts and safe-revert, while holding 60 FPS with glow and reconstruction VFX on low-end mobile (RSK-005, RSK-006).
- **Assumptions (`ASM`):** ASM-001..ASM-018 (`registers/assumptions.md`).
- **Open questions (`OQ`):** OQ-001..OQ-012 **Resolved** by user confirmation of defaults 2026-12-21 (DEC-021); **OQ-013** (prototype test results) remains Open (`registers/open-questions.md`).

Key assumptions summary:
- ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4 chapters × 6 rooms = 24 · ASM-006 session 10–20 min · ASM-007 untimed, no-fail · ASM-008 deterministic 28×13 grid/state model · ASM-009 values 0–18 with law-family shapes · ASM-010 hybrid walk + direct value manipulation · ASM-011 binary final choice with two epilogues · ASM-012 no voice-over · ASM-013 English-only launch · ASM-014 small team, 14–18 weeks · ASM-015 hybrid soft-3D-look sprites on layered 2.5D stage · ASM-016 companion gift unlock order · ASM-017 free 3-tier hints + 120 s auto-assist · ASM-018 haptics off by default, full sound-off/reduced-motion support.

## Smallest prototype
- **Slice:** Unity 2.5D greybox vertical slice of **2 rooms (~6–8 minutes)** with `TEMP-ASSET` placeholders and one representative moment of the core twist:
  - **P1 — The First Step (LVL-01-01 layout):** Zero walks to a short Spanbridge, shifts its numeral from 2 to 4, the bridge visibly extends across a gap, and Zero crosses to the Exit. Teaches select → shift → world obeys → walk.
  - **P2 — The Bridge That Isn't There (LVL-01-04 layout):** a chasm can only be crossed by resetting a projection dial to 0 so a Null Projection bridge appears; beyond it a Spanbridge must be extended and a Null Door reset to 0 before the Exit. Tests the "zero creates possibility" aha and chained shifting.
  - Full minimal flow: room load, walk/auto-step, select, shift ±1, Zero Reset, Undo/Reset, Pause, room-complete moment with one story beat, quit/return.
- **Success criteria (ASM thresholds, Gate 4):**
  - ≥ 4 of 5 target players understand the goal and shifting rule of P1 unaided.
  - ≥ 4 of 5 target players want to play the next room.
  - Median enjoyment ≥ 4/5; median perceived fairness ≥ 4/5.
  - ≥ 4 of 5 can explain unprompted that resetting a value to zero (or changing a value) created the path in P2 (twist comprehension).
  - Zero crashes, zero P0 blockers; input-to-feedback ≤ 100 ms on the minimum device class.
- **Test method:** moderated think-aloud playtest with 5 target players (13+ puzzle/adventure players); observation notes, 5-point enjoyment/fairness scales and short free-recall questions; participant consent, guardian consent for minors, no personal data stored (`test-notes.md` to be written in Gate 3).
