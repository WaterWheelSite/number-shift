# GAME-DESIGN — Number Shift — The World Between Numbers

## 0. Document control

| Item | Value |
|---|---|
| Game title | **Number Shift — The World Between Numbers** |
| Slug | `number-shift` |
| Repository | `https://github.com/WaterWheelSite/number-shift` (public, branch `main`, created 2026-12-21 — DEC-002) |
| Output root | `C:\Work\number-shift\.docs\gameplan\` |
| Preset | **Standard** (ASM-001; default rule, unconfirmed — OQ-003) |
| Package version | 0.1.0 (Gate 1 — Profile) |
| Date | 2026-12-21 |
| Mode | Checkpointed — stopped at Checkpoint 1 awaiting user `"continue"` (DEC-008) |
| Source material | User brief "Number Shift — The World Between Numbers" (FACT-USER, 2026-12-21) |
| Evidence labels | `FACT-USER`, `FACT-PROJECT`, `MEASURED`, `ASM`, `PROPOSAL`, `DEC`, `OQ`, `RSK` (+ psychology strength Research / Limited / Heuristic) |
| Owning files | Section files own their rules; this file is the complete master snapshot rebuilt after every gate/batch. |

**Build state:** Gate 1 (Understand) complete. Gates 2–6 not started. Only Gate 1 deliverables exist; planned deliverables are listed in `deliverable-manifest.md` and `PROGRESS.md` and are not created as empty files.

---

## 1. Executive summary

**Number Shift — The World Between Numbers** is a story-driven **2.5D side-scrolling number-shifting puzzle adventure** (puzzle primary + adventure/narrative). In a world built and governed by an ancient numerical system called **The Equation**, every building, creature, gravity field, clock and even identity is defined by a number. **Zero**, a small forgotten numeral, wakes in a breaking region of the world to find bridges too short, doors sealing passages, platforms too heavy to float, time running out of step and whole structures missing. Unlike every other character, Zero can **Shift** the value written into an object — changing a bridge's length from 2 to 5, lowering a platform's weight from 8 to 1 so it floats, or resetting a locked door's number to 0 so it dissolves — and can create paths where nothing exists.

Across **4 chapters × 6 handcrafted rooms = 24 rooms**, Zero repairs the Equation's failing laws, meets the number personalities whose loneliness and gifts shape the journey — **One** (who wants everything to stand alone), **Two** (who duplicates what she loves but struggles to be alone), **Three** (who plays with unexpected combinations) — and confronts **The Sum**, the Equation's caretaker, who is deleting "remainders" to keep a broken balance. At the origin of the Equation, Zero learns the erased term was never a mistake: zero is the **place** that gives every other number its position and room to grow. The player makes one final choice with two hopeful endings: **ANCHOR — Take Your Place** or **RENEW — Begin Again**.

- **One thing that must be fun:** the systemic "aha" of Number Shift — changing one numeral and watching the world obey instantly (bridge grows, platform floats, door dissolves, ghost path appears at zero, structure mends), then chaining those changes into a solution.
- **Largest design risk:** shifting becomes arithmetic busywork or "find the one key number", or too many law types / 2.5D depth cues make cause and effect opaque (RSK-001/002/003).
- **Largest technical risk:** deterministic simulation and solver over live geometry, timed Shuttles/Pulse Gates, companion gifts and safe-revert, while holding 60 FPS with glow and reconstruction VFX on low-end mobile (RSK-005/006).
- **Smallest prototype:** Unity 2.5D greybox, 2 rooms (~6–8 min): **P1** "The First Step" (LVL-01-01 layout — Shift + Spanbridge) and **P2** "The Bridge That Isn't There" (LVL-01-04 layout — Null Projection at zero + Spanbridge + Null Door reset), with full minimal flow → 5-player Round 1 pass test.
- **Business model (ASM):** premium one-off; no ads, no IAP, no live ops, no daily loop. **Platforms (ASM):** mobile landscape touch-first (Android/iOS) + desktop secondary.

---

## 2. Game Profile (owner: `profile.md`)

### 2.1 Identity

| Field | Value |
|---|---|
| Working title | **Number Shift — The World Between Numbers** |
| Slug | `number-shift` |
| One-line concept | A story-driven 2.5D side-scrolling number-shifting puzzle adventure in which Zero, a forgotten numeral, changes the values written into objects to repair the breaking Equation, reunite the divided number personalities, and discover that zero is the place that makes every other number possible. |
| Source material | User brief (FACT-USER, 2026-12-21) |
| Repository | No existing Number Shift repo among 76 WaterWheelSite repos → created `WaterWheelSite/number-shift` (public, DEC-002) |
| Status | Profile complete (Gate 1); design pending |

### 2.2 Player Needs Profile

- **Primary player types:** **mastery seeker** (the systemic "aha" of changing one value and seeing every affected law respond) and **explorer** (what each number controls, who the number personalities are, what the Equation erased).
- **Secondary player types:** **relaxer** (untimed, no-fail, steady side-scrolling rhythm) and **narrative-immersed player** (friendships with One, Two and Three; The Sum's quiet authority).
- **Top three needs served:**
  1. **Competence** — deterministic, fair value-shifting puzzles where insight is the player's own; every change is legible and reversible (Research: self-determination; Heuristic: flow / sawtooth difficulty).
  2. **Curiosity** — why every equation has an empty first space, what the number personalities hide, and what the Equation erased (Heuristic: information gap / mystery; narrative transportation — Limited).
  3. **Relatedness / belonging** — Zero, the forgotten number, builds friendships whose gifts become real puzzle verbs (Limited/Heuristic: narrative transportation; Research: relatedness in self-determination theory).
- **Needs intentionally not targeted:** social comparison, leaderboards, competitive urgency, FOMO/streaks, gambling-style variable rewards, spending-driven status, grind.
- **Why this player chooses this game:** numbers are not tiles; they are the physical laws and characters of the world. One change can lengthen a bridge, lift a platform, dissolve a door, reveal a ghost path, sync a machine or rebuild a region — and companions' personalities become abilities.
- **Thank You Test sentence:** *"The player will be glad tomorrow that they played because each room gave them a fair 'aha' — a moment where changing one number visibly reshaped the world — the number companions felt like real friends whose gifts changed how they could think, and they could stop at a clean point any time with no pressure to spend or hurry."*

### 2.3 Core experience

| Field | Value |
|---|---|
| Player fantasy | You are Zero — the forgotten number between all numbers — and you can rewrite the value that defines any object, reshaping bridges, doors, gravity, time and broken structures to mend a world made of arithmetic. |
| Player promise | *"Change one number and the world changes with it — and the number nobody counted turns out to be the one that holds everything in place."* |
| Core action | Read the side-view room; walk Zero within reach of numbered objects; shift a value up or down or reset it to zero; use companion gifts at the objects they unlock; move through what the changed values make possible. |
| Core rule | Every numbered object's displayed integer deterministically controls a physical or logical property (span length, weight against a gravity value, door seal, gate equality, ghost-structure existence, moving speed, reconstruction pattern). All laws resolve on a fixed side-view grid with pure integer state rules and no fail state (ASM-008; full rule table owned by `mechanics.md` in Gate 3). |
| Core loop | **Read** (number plaques, law symbols, obstacles, companions) → **Plan** which values must change and in what order → **Move** Zero within reach → **Shift / Reset / Use gift** → **Resolve** the world (geometry, gravity, gates, time, mending) → **Feedback** (numeral morph, structure move, glow, sound) → **Consequence** (bridge spans, platform rises, door dissolves, structure reconstructs, path opens) → **Next decision**. |
| Win condition | Room: every required seal/weave/projection/mend condition satisfied and Zero enters the open Exit Gate. Chapter: all 6 rooms + closing story beat. Game: Chapter 4 final choice confirmed (`ANCHOR` or `RENEW`) and epilogue resolves. |
| Fail condition | **None by design (ASM-007).** Untimed; no enemies, damage or death. A value change under Zero triggers gentle **Safe-Revert**; moving mechanisms and pulse gates never harm Zero; Undo, Reset and Room Restart are always free and unlimited. |
| Session length (target) | 10–20 min = 2–4 rooms + one story beat (ASM-006); rooms 2–6 min (median 3.5; ASM-005). |
| Intended emotional / cognitive experience | Calm curiosity → focused experimentation → the "aha" of a value clicking → awe when a structure rebuilds → warmth from companion moments; rising mystery across chapters toward the final choice. |
| Natural stopping point | Every solved room (Room Complete overlay, journal entry, next-room preview) and every chapter ending (story beat + chapter card). |

### 2.4 Classification (axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER ("Puzzle Adventure") |
| Secondary genre influences | adventure, narrative | FACT-USER ("Story-Driven", "Adventure") |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters × 6 handcrafted rooms = 24 rooms | FACT-USER (4 chapters); ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; soft perspective/parallax staging; 24×13 visible cell viewport over 28×13 rooms; cinematic world-transformation camera moves | FACT-USER; ASM-008 |
| Art style | stylised, surreal-geometric, luminous, tactile; 3D-looking characters in layered 2.5D environments; floating numerical structures, glowing mathematical glyphs, geometric architecture | FACT-USER |
| Asset representation | hybrid: soft-3D-look 2D sprites/props on layered 2D side-view planes; no runtime 3D meshes | ASM-015 |
| Interaction model | move (Zero walks left/right + auto-step 1 cell), select numbered object, shift ±1, Zero Reset, contextual interact | FACT-USER; ASM-010 |
| Narrative model | character-led linear cinematic story with environmental storytelling; one final binary choice and two hopeful epilogues | FACT-USER; ASM-011 |
| Complexity | layered (shift → zero projection → combination → gravity → companion gifts → reconstruction → time sync → carry → final choice) | FACT-USER; ASM-008 |
| Platform | mobile landscape touch-first (Android/iOS); secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard; gamepad optional later | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops | ASM-003 (OQ-002) |
| Production scale | small team, 24 rooms, 14–18 weeks to content-complete | ASM-005, ASM-014 |
| Preset | **Standard** | ASM-001 (OQ-003) |

### 2.5 Audience and constraints
- **Audience / age band:** 13+ teen/adult puzzle-adventure players; family-safe; reading age 11+ (ASM-004; OQ-008).
- **Age / safety:** surreal "world breaking apart" imagery is wondrous rather than frightening; no gore, violence, horror, gambling, chat or UGC. Photosensitivity from glowing numerals, reconstruction bursts and time re-syncs is a P0 safety consideration (REQ-023). No in-game purchases under ASM-003.
- **Accessibility needs:** colour-blind-safe law families (colour never the only signal), photosensitivity flash limits, reduced-motion mode, full sound-off play, captions and on-screen story text, 150 % text, ≥48 dp touch targets, high-contrast mode, keyboard-only desktop play, screen-reader labels on menus/dialogs. Measurable rules owned by `accessibility-localization.md` (Gate 3).
- **Team / skills:** small team — 1 designer, 1 Unity programmer, 1–2 artists, contract composer/SFX (ASM-014; OQ-006).
- **Time / budget:** 14–18 weeks to content-complete at Standard scope (ASM-014; OQ-006).
- **Technical constraints:** Unity URP 2D; deterministic integer-grid value simulation; no Unity physics for puzzle outcomes; mobile memory/GPU budgets; save/resume; data-driven rooms validated by a headless solver (ASM-008, ASM-002).
- **Reuse opportunities (FACT-PROJECT):** 76 WaterWheelSite repos inspected 2026-12-21: `game-dev-unity-skills`, `unity-publishing-pipeline`, design-only Gameplay Skill v3 packages (for example `ice-slide-challenge`, `laser-escape`, `conveyor-jam`, `gearbox-kingdom`, `rail-rascals`) and `glowcatch` (single-file microgame). No component is claimed reusable until Gate 2 inspects relevant trees.

### 2.6 Experience Hypothesis

> "For curious puzzle-adventure players aged 13+ who enjoy reshaping systems and meeting memorable characters, Number Shift delivers the feeling of being Zero, a forgotten number who can rewrite the value that defines any object, through shifting, zero-resetting, combining, synchronizing and reconstructing numbered objects, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal and shifting rule of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that changing a value or zero created the path they used, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

### 2.7 Risks and unknowns
- **The one thing that must be fun:** the systemic "aha" of **Number Shift** — one numeral change makes the world obey instantly, and those changes chain into a solution.
- **Largest design risk:** value-shifting becomes arithmetic busywork, or too many plaque/law types make cause and effect opaque; 2.5D depth could blur what is walkable (RSK-001/002/003).
- **Largest technical risk:** deterministic solver/simulation over live geometry, shuttles, pulse gates, companion gifts and safe-revert while holding 60 FPS with glow/reconstruction VFX on low-end mobile (RSK-005/006).
- **Assumptions:** `ASM-001`..`ASM-018`. **Open questions:** `OQ-001`..`OQ-013`.

### 2.8 Smallest prototype
- **P1 — The First Step (LVL-01-01 layout):** Zero shifts a Spanbridge from 2 to 4; it visibly extends across a gap; Zero crosses to the Exit. Teaches select → shift → world obeys → walk.
- **P2 — The Bridge That Isn't There (LVL-01-04 layout):** Zero resets a projection dial to 0 so a Null Projection bridge appears, extends a Spanbridge and resets a Null Door to 0 before reaching the Exit. Tests the "zero creates possibility" aha and chained shifting.
- **Flow:** room load, walk/auto-step, select, shift ±1, Zero Reset, Undo/Reset, Pause, room complete + one story beat, quit/return; placeholder art `TEMP-ASSET`.
- **Success criteria (ASM thresholds, Gate 4):** ≥ 4/5 understand P1 goal + shifting rule unaided; ≥ 4/5 want the next room; median enjoyment ≥ 4/5; median fairness ≥ 4/5; ≥ 4/5 explain unprompted that zero/value change created the P2 path; zero crashes/P0; input-to-feedback ≤ 100 ms on the minimum device class.
- **Method:** moderated think-aloud playtest, 5 target players (13+), observation notes + 5-point scales + free-recall questions; consent, no personal data stored.

---

## 3. Module Activation Report (owner: `module-activation.md`)

Preset **Standard** · **ACTIVE 18 · NOT APPLICABLE 5 · BLOCKED 0**

| Module | Status | Reason (short) |
|---|---|---|
| Game understanding and profile | ACTIVE | Core Gate 1 profile, hypothesis, classification |
| Mechanics and interaction | ACTIVE | Core value-law objects, Shift/Reset/gifts, reach, safe-revert, no-fail, undo, hints, tutorial |
| UI and screens | ACTIVE | 19 screens planned: map, journal, Shift Dial HUD, gift cards, hint, final choice |
| Player experience | ACTIVE | Always loaded; needs, Psych Rationale, thank-you test |
| Prototype and validation | ACTIVE | Always loaded; Gate 4 2-room 5-player pass test |
| Reuse audit | ACTIVE | Always loaded; 76 org repos to inspect at Gate 2 |
| Technical architecture | ACTIVE | Unity URP 2D, deterministic integer-grid domain, solver, live geometry/time, save, budgets |
| Art and asset pipeline | ACTIVE | 2.5D soft-3D look, 4 chapter worlds, law-family visual language, reconstruction variants |
| QA and playtesting | ACTIVE | Solvability, edge cases, determinism, a11y passes, playtests |
| Accessibility and localization | ACTIVE | Measurable a11y rules; English launch |
| Ethics | ACTIVE | Full `EQ-01`..`EQ-21` audit, Thank You Test |
| Game feel and reward | ACTIVE | Colour combo, 24 reward rows planned |
| Level and content design | ACTIVE | 24 rooms, 8 full samples planned, `room-schema/1` |
| Narrative and world | ACTIVE | Zero, One, Two, Three, The Sum; 4 chapters; final choice + 2 epilogues |
| Progression and economy | NOT APPLICABLE | No currency/upgrades/shops/resources; linear unlock in `levels.md`; gifts unlock by story order |
| Simulation and systems | NOT APPLICABLE | Gravity/time/reconstruction are deterministic rules in `mechanics.md`; no agents/schedules/physics |
| AI and procedural systems | NOT APPLICABLE | All 24 rooms handcrafted; no generation or adaptive opponent |
| Animation and audio | ACTIVE | Character, object, reconstruction, timed-device animations; adaptive music, SFX, haptics |
| Monetization and live ops | NOT APPLICABLE | Premium one-off (ASM-003/OQ-002): no ads, IAP, events, live ops |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop/streaks/notifications |
| Analytics and privacy | ACTIVE | Minimal consent-gated `ANL-001..028` planned |
| Release and legal | ACTIVE | Standard checklist: policy, store, legal, production |
| Asset prompts | ACTIVE | Mandatory `asset-engine.md` final deliverable |

Multiplayer/network/social: not requested; no module exists; not designed.

---

## 4. Registers snapshot (Gate 1)

### 4.1 Requirements (`registers/requirements.md`, 32 Draft)

`REQ-001` deterministic value resolution · `REQ-002` Shift ±1 within bounds · `REQ-003` Zero Reset to 0 · `REQ-004` Spanbridge length = value + Safe-Revert · `REQ-005` Null Door blocks >0, dissolves at 0 · `REQ-006` Null Projection walkable iff linked value 0 · `REQ-007` Ballast weight ≤ Gravity value floats, Glyph shiftable, Zero rides · `REQ-008` Combine Seal A+B=target (target 2..18; Carry Sum 10..18) · `REQ-009` Bound Link + One's Solo · `REQ-010` Two's Twin Frame/Twin Echo · `REQ-011` Three's Weave Seal + Twist (+,−,×; A≥B for −) · `REQ-012` Mend Frame SUM/MATCH/CHAIN permanently reconstructs Fracture · `REQ-013` Shuttle speed 1–4 cells/s, 1.5 s dwell, clock re-sync · `REQ-014` Pulse Gate open iff `(t mod 12b) < 3b`, safe commit · `REQ-015` ≥3 timing-sync rooms · `REQ-016` untimed no-fail, Undo ≥512/Reset/Restart free · `REQ-017` free 3-tier solver hints + 120 s auto-assist · `REQ-018` 4×6 rooms sequential + final choice · `REQ-019` teach before test; TUT-001..015 · `REQ-020` 35 story beats, every room has story role · `REQ-021` Number Journal · `REQ-022` colour never sole signal (law shapes) · `REQ-023` flash ≤3/s, reduced motion · `REQ-024` sound-off complete + text · `REQ-025` save/resume/atomic/backup · `REQ-026` no ads/IAP/paid randomness · `REQ-027` consent-gated PII-free analytics · `REQ-028` performance budgets + 30-min soak · `REQ-029` final choice fairness · `REQ-030` room validation/solver/8 samples · `REQ-031` accessibility (48 dp, 150 %, keyboard, screen reader, toggles) · `REQ-032` English-only externalised strings, 30–40 % expansion. Priorities: all P0 except `REQ-015`, `REQ-017`, `REQ-021`, `REQ-032` (P1). All **Draft**.

### 4.2 Assumptions (`registers/assumptions.md`, 18 Open)
ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4×6 = 24 rooms · ASM-006 session 10–20 min · ASM-007 untimed no-fail · ASM-008 deterministic 28×13 grid/state, values 0–18, tick 1/12 s · ASM-009 law-family shapes, numerals 0–18 · ASM-010 walk + direct value manipulation · ASM-011 binary final choice ANCHOR/RENEW + two hopeful epilogues · ASM-012 no VO, text-first · ASM-013 English-only launch · ASM-014 small team, 14–18 weeks · ASM-015 soft-3D-look sprites on layered 2D stage · ASM-016 companion gifts One→Solo, Two→Twin Echo, Three→Twist · ASM-017 3-tier solver hints + 120 s auto-assist · ASM-018 haptics default off, full sound-off/reduced-motion/high-contrast.

### 4.3 Decisions (`registers/decision-log.md`, 8)
DEC-001 Standard preset default · DEC-002 repo search (76 org repos) and creation `WaterWheelSite/number-shift` + local/output root `C:\Work\number-shift` · DEC-003 title/slug · DEC-004 classification axes · DEC-005 design north star (values-as-laws; grid model finalized in Gate 3) · DEC-006 4×6 rooms, 8 samples · DEC-007 fresh supporting cast The Sum + erased-zero lore pending OQ-011 · DEC-008 checkpointed mode (Gate 1 stop).

### 4.4 Open questions (`registers/open-questions.md`, 13 Open)
OQ-001 platform targets/orientation/min device · OQ-002 business model · OQ-003 preset confirmation · OQ-004 control model · OQ-005 final decision structure · OQ-006 content size/team/time · OQ-007 art approach · OQ-008 target age band · OQ-009 launch languages/VO · OQ-010 collapsing-world hazard vs no-fail · OQ-011 supporting cast/ending canon · OQ-012 companion abilities · OQ-013 prototype test results (Gate 4).

### 4.5 Risks (`registers/risk-register.md`, 14 Open)
RSK-001 shifting becomes busywork (Med/High) · RSK-002 law/plaque overload (Med/High) · RSK-003 2.5D depth ambiguity (Med/High) · RSK-004 scope exceeds small team (High/Med) · RSK-005 solver/simulation edge cases (Med/High) · RSK-006 glow/reconstruction VFX perf (Med/Med) · RSK-007 photosensitivity (Med/High) · RSK-008 colour-blind/low-vision confusion (High/High) · RSK-009 reconstruction/world-state art cost (Med/High) · RSK-010 text-only companions feel thin (Med/Med) · RSK-011 wrong platform/business assumption (Low/Med) · RSK-012 solvability/soft-lock regressions (Med/Med) · RSK-013 title/IP/licence risk (Low/High) · RSK-014 time-sync/carry difficulty spikes (Med/Med).

### 4.6 Policy (`registers/policy-register.md`)
No policy rows checked at Gate 1; `POL-001..POL-010` added in Gate 3 Batch D with source URLs, date checked, conservative values and next review date.

---

## 5. Gate status and Checkpoint 1 self-check

| Gate | Status | Evidence |
|---|---|---|
| 1 Understand | **Complete — Checkpoint 1 awaiting `"continue"`** | `profile.md`; `module-activation.md` (23/23 modules routed); `registers/*`; this master snapshot |
| 2 Reuse audit | Not started | To do after `"continue"` |
| 3 Design | Not started | Planned active-module files listed in `deliverable-manifest.md` |
| 4 Prototype | Not started | Protocol to be written in `test-notes.md`; outcome will be `HOLD` unless real evidence exists |
| 5 Production plan & traceability | Not started | `traceability.csv` planned |
| 6 Release | Not started | Final `asset-engine.md` and self-check planned |

**Checkpoint 1 checklist:**
- [x] Output root resolved (`C:\Work\number-shift\.docs\gameplan\`) and recorded in `PROGRESS.md`.
- [x] Game Profile complete with separate classification axes and falsifiable Experience Hypothesis.
- [x] One thing that must be fun, largest design risk, largest technical risk and smallest prototype stated.
- [x] Every catalog module has a status + reason (18 ACTIVE / 5 NOT APPLICABLE / 0 BLOCKED).
- [x] Registers initialised; 32 requirements drafted; 18 assumptions, 13 OQs, 8 decisions, 14 risks recorded; policy rows scheduled for Gate 3.
- [x] Deliverable Manifest lists every deliverable as Written / Planned / N/A — reason; no empty placeholder files.
- [x] Repo created under WaterWheelSite and wired as `origin`.
- [ ] User confirmation of defaults / `"continue"` (waits at Checkpoint 1).

### Open items summary and next actions
- **ASM: 18 open** (owner: user/designer; confirm at Checkpoint 1 or by Checkpoint 2). **OQ: 13 open** (OQ-001..OQ-012 for user before design; OQ-013 prototype evidence for Checkpoint 3). **DEC: 8 recorded.** **RSK: 14 open** with mitigations drafted; owner assignments in Gate 3. **POL: 0 checked / 10 planned.**
- **Next action (owner: user):** reply `"continue"` (or `"Keep defaults"`) to proceed with Gate 2 → Gate 3 → Gate 5 → Checkpoint 3 assessment, or answer any of OQ-001/002/003/011/012 first. **Then (owner: Claude):** inspect org trees for reuse, write the full active-module design package, `data/rooms` samples, traceability, 118 planned test cases, `asset-engine.md`, and record honest Gate 4/Gate 6 `HOLD` outcomes.

**Checkpoint 1 delivered. Awaiting user `"continue"`.**
