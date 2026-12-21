# GAME-DESIGN — Number Shift — The World Between Numbers

## 0. Document control

| Item | Value |
|---|---|
| Game title | **Number Shift — The World Between Numbers** |
| Slug | `number-shift` |
| Repository | `https://github.com/WaterWheelSite/number-shift` (public, branch `main`, created 2026-12-21 — DEC-002) |
| Output root | `C:\Work\number-shift\.docs\gameplan\` |
| Preset | **Standard** (ASM-001; confirmed by user 2026-12-21 — DEC-021) |
| Package version | **1.0.1** — Gate 1 + Gate 2 + Gate 3 (all active modules) + Gate 5 + Gate 6 assessment + **design baseline signed off 2026-12-21 (DEC-021)**; Gate 4/6 evidence `HOLD` |
| Date | 2026-12-21 |
| Mode | Checkpointed — Checkpoint 1 completed (user "Continue"); Checkpoints 2 and 3 assessment delivered in the continuation turn (DEC-008, DEC-020); **user confirmed all assumed defaults ("Confirm defaults", 2026-12-21 — DEC-021)** |
| Source material | User brief "Number Shift — The World Between Numbers" (FACT-USER, 2026-12-21) |
| Evidence labels | `FACT-USER`, `FACT-PROJECT`, `MEASURED`, `ASM`, `PROPOSAL`, `DEC`, `OQ`, `RSK` (+ psychology strength Research / Limited / Heuristic) |
| Owning files | Section files own their rules; this file is the complete master snapshot rebuilt after every gate/batch. |
| Status line | **Design baseline signed off (DEC-021). Prototype result: `HOLD — awaiting prototype test results` (OQ-013). Release readiness: `HOLD — verification pending`.** |

**Build state:** Gate 1 (Understand), Gate 2 (Reuse audit), Gate 3 (Design, Batches A–D), Gate 5 (Production plan/traceability) and the mandatory `asset-engine.md` are complete. **The user confirmed all assumed defaults ("Confirm defaults", 2026-12-21 — DEC-021):** `ASM-001..ASM-018` are Confirmed, `OQ-001..OQ-012` are Resolved, `RSK-011` is Closed, the 32 requirements are Confirmed (design), and the **build-start gate is PASS at design (M0 may begin)**. Gate 4 and Gate 6 remain `HOLD` because no build, test, playtest, profiling, age rating, trademark search or legal sign-off exists; OQ-013 remains open for prototype evidence. **No code or runtime asset has been produced; this repository holds the design and build plan only.**

---

## 1. Executive summary

**Number Shift — The World Between Numbers** is a story-driven **2.5D side-scrolling number-shifting puzzle adventure** (puzzle primary + adventure/narrative). In **Numera**, every structure, creature, gravity field, clock and identity carries a number written into the ancient **Equation**, and that number is its law. **Zero**, a small forgotten numeral, wakes where the count runs out and discovers he can **Shift** a value by ±1 or **Zero Reset** it to 0 — lengthening a bridge from 2 to 4 or 5, lowering a platform's weight from 8 to 1 so it floats, dissolving a locked door at 0, or turning a projection dial to 0 so a ghost bridge becomes real. Every change resolves deterministically and visibly.

Across **4 chapters × 6 handcrafted rooms = 24 rooms**, Zero repairs fraying laws, meets the number personalities who left the Equation on purpose — **One** (wants everything to stand alone; grants **Solo**), **Two** (wants a twin for everything; grants **Twin Echo**), **Three** (loves surprising combinations; grants **Twist**) — and confronts **The Sum**, the Equation's courteous caretaker who deletes "remainders" to keep a collapsing balance. At the **Origin Lattice**, The Sum reveals the erased first term was the **Placeholder** — zero, the place that makes every other number possible. The player makes one final choice, **ANCHOR — Take Your Place** or **RENEW — Begin Again**, with two hopeful epilogues.

- **One thing that must be fun:** the systemic "aha" of Number Shift — changing one numeral and watching the world obey instantly (bridge grows, platform floats, door dissolves, ghost bridge appears at zero, structure rebuilds), then chaining those changes into a solution.
- **Largest design risk:** shifting becomes arithmetic busywork or "find the one key number", or too many law types / 2.5D depth cues make cause and effect opaque (RSK-001/002/003).
- **Largest technical risk:** deterministic simulation and headless solver over live geometry, timed Shuttles/Pulse Gates, companion gifts and Safe-Revert while holding 60 FPS with glow/reconstruction VFX on low-end mobile (RSK-005/006).
- **Smallest prototype:** Unity 2.5D greybox, 2 rooms (~6–8 min): **P1** "The First Step" (LVL-01-01 layout — Shift + Spanbridge) and **P2** "The Bridge That Isn't There" (LVL-01-04 layout — projection dial to 0, Spanbridge, Null Door reset), full minimal flow → 5-player Round 1 pass test (`test-notes.md` §4.1).
- **Business model (ASM):** premium one-off; no ads, no IAP, no live ops, no tracking, no account. **Platforms (ASM):** Android 8.0+ / iOS 15+ landscape touch-first + Windows 10 x64 / macOS 12+ desktop secondary. **English only** at launch. **Small team, 14–18 weeks to content-complete** (ASM-014).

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
| Status | Design package complete (Standard); **design baseline signed off by user 2026-12-21 (DEC-021)**; build-start gate PASS at design; prototype/release verification `HOLD` |

### 2.2 Player Needs Profile

- **Primary player types:** **mastery seeker** (systemic "aha" of changing one value and seeing every affected law respond) and **explorer** (what each number controls, who the number personalities are, what the Equation erased).
- **Secondary player types:** **relaxer** (untimed, no-fail, steady side-view pace) and **narrative-immersed player** (friendships with One, Two and Three; The Sum's quiet authority).
- **Top three needs served:** (1) **Competence** — deterministic, fair value-shifting puzzles, legible and reversible (Research: self-determination; Heuristic: flow/sawtooth); (2) **Curiosity** — the empty first space in every equation, what the companions hide, what was erased (Heuristic: information gap; Limited: narrative transportation); (3) **Relatedness / belonging** — Zero the forgotten number befriends number personalities whose gifts become puzzle verbs (Limited/Heuristic: narrative transportation; Research: relatedness in SDT).
- **Needs intentionally not targeted:** social comparison, leaderboards, competitive urgency, FOMO/streaks, gambling-style variable rewards, spending-driven status, grind.
- **Why this player chooses this game:** numbers are not tiles — they are the physical laws and characters of the world; one numeral change reshapes geometry, gravity, time and broken structures, and companions' personalities become abilities.
- **Thank You Test sentence:** *"The player will be glad tomorrow that they played because each room gave them a fair 'aha' — a moment where changing one number visibly reshaped the world — the number companions felt like real friends whose gifts changed how they could think, and they could stop at a clean point any time with no pressure to spend or hurry."*

### 2.3 Core experience

| Field | Value |
|---|---|
| Player fantasy | You are Zero — the forgotten number between all numbers — and you can rewrite the value that defines any object, reshaping bridges, doors, gravity, time and broken structures to mend a world made of arithmetic. |
| Player promise | *"Change one number and the world changes with it — and the number nobody counted turns out to be the one that holds everything in place."* |
| Core action | Read the room; walk Zero within reach; shift a value ±1 or Zero Reset to 0; use companion gifts at Solo Crest/Twin Frame/Twist Dial; move through what the changed values make possible. |
| Core rule | Every numbered object's integer deterministically controls a property (span length, weight against Gravity, door seal, gate equation, projection existence, operator result, reconstruction pattern, Shuttle speed, beat length). All laws resolve on a 28×13 side-view grid with pure integer rules and no fail state (ASM-008; `mechanics.md` §3). |
| Core loop | **Read** (plaques, law shapes, targets, terrain) → **Plan** values/order → **Move** Zero within reach → **Shift / Zero Reset / Use gift** → **Resolve** world → **Feedback** → **Consequence** (path opens, platform rises, structure rebuilds) → **Next decision**. |
| Win condition | Room: all `goal.allOf` conditions true and Zero enters the open Exit (LVL-04-06 Exit opens Final Choice → confirm ANCHOR/RENEW → epilogue). Chapter: all 6 rooms + closer beat. Game: epilogue card continued. |
| Fail condition | **None by design (ASM-007).** Untimed; no enemies, damage or death; live-geometry loss triggers gentle Safe-Revert; Undo (≥512), Reset Room (<1 s) and Restart always free. |
| Session length | 10–20 min = 2–4 rooms + one story beat (ASM-006); rooms 2–6 min (median 3.5). |
| Natural stopping points | Every Room Complete overlay (`SCR-PLAY-04`) and Chapter/Epilogue Card (`SCR-PLAY-07`). |

### 2.4 Classification (axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER |
| Secondary genre influences | adventure, narrative | FACT-USER |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters × 6 handcrafted rooms = 24 rooms | FACT-USER; ASM-005 |
| Dimension | **2.5D** (soft-3D-look 2D sprites on layered 2D planes; no runtime 3D meshes) | FACT-USER; ASM-015 |
| Camera | side-scrolling side view; 24×13 visible viewport over 28×13 rooms, pan ≤ 4 cells; cinematic transforms | FACT-USER; ASM-008 |
| Art style | luminous, geometric, tactile, surreal, hopeful; 3D-looking characters in layered 2.5D environments | FACT-USER; DEC-015 |
| Interaction model | move (walk + auto-step 1), select, shift ±1, Zero Reset, contextual interact | FACT-USER; ASM-010 |
| Narrative model | character-led linear cinematic story with one final binary choice and two hopeful epilogues | FACT-USER; ASM-011; DEC-012 |
| Complexity | layered (Shift → projection → combine → gravity → companion gifts → reconstruction → time sync → carry → final choice) | DEC-010 |
| Platform / input | mobile landscape touch-first (Android/iOS) + desktop secondary (Windows/macOS) mouse+keyboard | ASM-002; OQ-001 |
| Business model | premium one-off; no ads, IAP, live ops or tracking | ASM-003; OQ-002 |
| Production scale / preset | small team, 14–18 weeks; **Standard** preset | ASM-001/014; confirmed by user 2026-12-21 (DEC-021) |

### 2.5 Experience Hypothesis

> "For curious puzzle-adventure players aged 13+ who enjoy reshaping systems and meeting memorable characters, Number Shift delivers the feeling of being Zero, a forgotten number who can rewrite the value that defines any object, through shifting, zero-resetting, combining, synchronizing and reconstructing numbered objects, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal and shifting rule of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that changing a value or zero created the path they used, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

### 2.6 Smallest prototype

- **P1 — The First Step** (LVL-01-01 layout): select plaque, Shift Spanbridge 2→4, cross, Exit → Room Complete; `STB-003`.
- **P2 — The Bridge That Isn't There** (LVL-01-04 layout): Zero Reset projection dial 4→0, Spanbridge 2→3, Null Door 3→0, Safe-Revert check; `STB-006`.
- **Flow:** walk/auto-step, select, shift ±1, Zero Reset, Undo/Reset, Pause, room complete + beat, quit/return; greybox `TEMP-ASSET-001..020`; timed rooms out of prototype.
- **Pass thresholds (ASM):** ≥ 4/5 P1 comprehension, ≥ 4/5 want next room, median enjoyment ≥ 4/5, median fairness ≥ 4/5, ≥ 4/5 unprompted P2 zero-path explanation, 0 crashes/P0, input-to-feedback ≤ 100 ms.

---

## 3. Module Activation Report (owner: `module-activation.md`)

Preset **Standard** · **ACTIVE 18 · NOT APPLICABLE 5 · BLOCKED 0**

| Module | Status | Deliverable / reason |
|---|---|---|
| Game understanding and profile | ACTIVE | `profile.md` |
| Mechanics and interaction | ACTIVE | `mechanics.md` — 20 mechanics, 20 objects, 14 controls, 15 TUT |
| UI and screens | ACTIVE | `screens-and-ui.md` — 19 screens, components, tokens, Unity UI plan |
| Player experience | ACTIVE | Player Needs Profile + rationale per mechanic/gift |
| Prototype and validation | ACTIVE | Gate 4 protocol in `test-notes.md` §4 |
| Reuse audit | ACTIVE | `reuse-register.csv` — 22 candidates (18 NEW / 3 REUSE / 1 CONFIGURE) |
| Technical architecture | ACTIVE | `technical-plan.md` — Unity 6000.3 LTS + URP 2D, 19 systems |
| Art and asset pipeline | ACTIVE | `art-assets.md` — 132 AST IDs, 2.5D look, budgets |
| QA and playtesting | ACTIVE | `test-notes.md` — 118 TCs, 2-round playtest protocol |
| Accessibility and localization | ACTIVE | `accessibility-localization.md` — 15 measurable rules, English launch |
| Ethics | ACTIVE | `ethics-audit.md` — 36 rows PASS at design, 0 open FIX |
| Game feel and reward | ACTIVE | `reward-map.md` — 5-step colour ladder, 24 DM rows |
| Level and content design | ACTIVE | `levels.md` — 4×6 rooms, 8 full samples, 16 compact, `room-schema/1`, 2 JSON |
| Narrative and world | ACTIVE | `narrative.md` — 5 characters, 35 STB, 4 mystery boxes, final choice + 2 epilogues |
| Progression and economy | NOT APPLICABLE | No currency/upgrades/shops/resources; linear unlock in `levels.md`; gifts unlock by story order |
| Simulation and systems | NOT APPLICABLE | Gravity/time/reconstruction are deterministic puzzle rules in `mechanics.md`; no agents/schedules/physics |
| AI and procedural systems | NOT APPLICABLE | All 24 rooms handcrafted; no generation or adaptive opponent |
| Animation and audio | ACTIVE | `animation-audio.md` — 138 ANM, 78 SFX base/122 files, 16 MUS, 7 HAP |
| Monetization and live ops | NOT APPLICABLE | Premium one-off (ASM-003; OQ-002): no ads, IAP, events or live ops |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop, streaks or notifications |
| Analytics and privacy | ACTIVE | `analytics-privacy.md` — 28 consent-gated events, default off |
| Release and legal | ACTIVE | `release-legal.md` — policy, store, legal, production, licences |
| Asset prompts | ACTIVE | `asset-engine.md` — 352 prompts, coverage PASS, 0 missing |

Multiplayer/network/social: not requested; no module exists; not designed.

---

## 4. Narrative and world (owner: `narrative.md`)

**Premise.** The world of **Numera** is held together by **The Equation**, written into the **Origin Lattice**. Every thing carries a number that is its law. The Equation is losing its place: numbers drift, bridges fall short, doors seal, platforms grow heavy, clocks fall out of step and regions break into Fractures. **Zero**, a forgotten numeral, wakes in **Remainder Reach** able to Shift values and Zero Reset them; as the world's first term (the Placeholder, zero) was erased, no digit knows where it stands. **The Sum**, the Equation's courteous caretaker, deletes "remainders" to keep a collapsing balance. Zero's friendships with the divided numbers and the truth of the Origin Socket lead to one final choice — **ANCHOR ("Take Your Place")** or **RENEW ("Begin Again")** — and two hopeful epilogues.

**Cast (`CH-01..CH-05`):**

| ID | Name | Role / gift | Want / flaw / change | Visual token | Signature sound |
|---|---|---|---|---|---|
| `CH-01` | Zero | Protagonist; Shift/Zero Reset | Wants to belong; flaw: believes "nothing" means he doesn't matter; change: accepts zero is room/place and chooses the Equation's next form | Ink-blue `#243B6B` zero ring, cream `#FFE9B0` hollow, amber eyes, teal `#5CE1E6` scarf | `SFX-CHAR-001..005` hollow chime + chalk tick |
| `CH-02` | One | Keeper of the First Lamp; grants **Solo** (LVL-02-02) | Wants everything to stand alone; flaw: thinks needing others is weakness; change: learns standing alone and beside someone are not opposites | Gold `#FFC857` single stroke, indigo waistcoat, brass lamp | `SFX-CHAR-006..009` single bell + match strike |
| `CH-03` | Two | Twin acrobat; grants **Twin Echo** (LVL-02-03) | Wants a twin for everything; flaw: struggles to act alone; change: takes one brave step alone and shares Twin Frame | Coral/turquoise twin loops, magenta ribbon | `SFX-CHAR-010..013` two-note echo |
| `CH-04` | Three | Tinkerer; grants **Twist** (LVL-02-04) | Wants surprising combinations; flaw: ignores consequences; change: uses combinations to mend | Lime/sky/violet loops juggling cube, cone, sphere | `SFX-CHAR-014..017` marimba triad |
| `CH-05` | The Sum | Caretaker / friendly antagonist | Wants closed balance by deleting remainders; flaw: calls Zero a remainder; change: sees zero is the place, steps aside | Slate-violet ledger plates, gold "=" mask, orbiting abacus beads | `SFX-CHAR-018..019` warm organ + stamp |

**Chapters/regions:** CHP-01 **The Missing Zero** — Remainder Reach (`LVL-01-01..06`) · CHP-02 **The Divided Numbers** — The Divided Isles (`LVL-02-01..06`, midpoint revelations) · CHP-03 **The Impossible Equation** — The Unproven Deep (`LVL-03-01..06`; The Sum; erased-Placeholder reveal) · CHP-04 **Beyond Infinity** — The Origin Lattice (`LVL-04-01..06`; final choice + epilogues). **35 beats** `STB-001..035` (≤2 lines, ≤120 chars each, every beat mapped, skippable after 0.5 s except the no-timer Final Choice `STB-033`), **4 mystery boxes** `MYS-01..04` planted/recalled/answered, **Number Journal** replay. Both endings are equal, hopeful, no wrong answer; choice saved as `narrative.final_choice ∈ NONE|ANCHOR|RENEW`.

---

## 5. Core mechanics (owner: `mechanics.md`)

### 5.1 Model
- **Grid:** 28×13 cells, 80 px at 1920×1080, 24×13 visible viewport, camera pan ≤ 4 cells. **Tick:** 1/12 s; Zero step = 3 ticks (250 ms); hold-repeat per `CTRL`. **Reach:** |dx| ≤ 3, |dy| ≤ 2, clear line of sight. **Values:** 0–9 direct fields; 0–18 sums. **No Unity physics**; pure integer domain shared with solver.
- **Controls `CTRL-01..14`:** walk (hold pads / A-D / ←→), select (tap / Tab+Enter), Shift − (dial − / S/↓), Shift + (dial + / W/↑), Zero Reset (dial 0 / Q), Interact (frame/crest/dial/Exit / E/Space), deselect/back, Undo (Z), Reset Room (R / Pause double-tap), Hint (H), Pause (Esc/Back), Skip story, Map/Journal nav, Settings. Touch targets ≥ 96×96 px (pads 144×144, dial 112×112); full keyboard path; debounce rules §2.
- **Resolution precedence:** apply command → propagate Bound Links → evaluate Mend Frames (permanent repair) → compute dynamic solids → blocking states → timed devices from `t` → Safe-Revert check → update goal/Exit → feedback. **Safe-Revert:** last static safe cell, 0.25 s shimmer, no fail, no history event. **Undo:** ≥512 snapshots; Undo through a mend restores pre-mend and Safe-Reverts if needed.
- **No fail, no timers, no score/stars/currency.** Reset Room restores initial state ≤ 1 s.

### 5.2 Value-law objects `OBJ-001..020`
Spanbridge (length = `v` cells from anchor) · Ballast Platform (`w ≤ G` → high stop, else low; carries Zero) · Gravity Glyph (room-wide `G`, shiftable) · Null Door (`v > 0` blocks; 0 dissolves; cannot close on Zero) · Null Projection (ghost cells Solid iff control = 0) · Combine Seal (`A+B=T`, T 0..18; 10..18 = **Carry Sum**) · Weave Seal + Twist Dial (`A op B = T`, op ∈ `+ − ×`, subtraction needs A≥B; Twist cycles allowed ops with Three's gift) · Bound Link + Solo Crest (shared value; One's gift splits once) · Twin Frame + Twin Echo (mirrors Spanbridge/Ballast live; Two's gift) · Mend Frame + Fracture Region (SUM `a+b=T`, MATCH `a=b`, CHAIN `b=a+1,c=b+1`; permanent repair, nodes lock, 1.2 s reconstruction) · Shuttle (rail, dwell 18 ticks = 1.5 s, speed 1–4 cells/s, travel `T = L×12/s` ticks, period `2T+36`; carries Zero; speed change resets clock/Safe-Reverts) · Pulse Gate + Tempo Glyph (open iff `(t mod 12b) < 3b`, b 1..4; open-commit safe; change resets clock) · Exit Gate (open iff `goal`) · Origin Socket (narrative).

### 5.3 Time-sync table (b=4, D=18, Shuttle starts at far endpoint)
- L=1: s=1 full 12-tick overlap (t=96–107); s=2 never; s=3 2 ticks; s=4 3 ticks.
- L=2: s=1 full (48–59); s=2 full (96–107); s=3 4 ticks (144–147); s=4 never.
- L=3: s=1 6 ticks; s=2 6 ticks; s=3 full (96–107); s=4 3 ticks.
- L=4: s=1 6 ticks; s=2 full (48–59); s=3 4 ticks; s=4 full (96–107).
Authored sync rooms: 03-03 (L=2, s=2/1), 03-04 (S1 L=2 s=2/1; S2 L=1 s=1), 03-06 (L=2 s=2/1), 04-05 (L=2 s=2/1); solver verifies.

### 5.4 Mechanics `MECH-001..020`
001 Number Shift · 002 Zero Reset · 003 Spanbridge · 004 Null Door · 005 Null Projection · 006 Ballast & Gravity · 007 Combine Seal · 008 Bound Link · 009 One's Solo · 010 Two's Twin Echo · 011 Three's Twist & Weave · 012 Mend Frame & Reconstruction · 013 Shuttle & Speed · 014 Pulse Gate & Tempo · 015 Carry Sum · 016 Safe-Revert · 017 Undo/Reset/Restart · 018 Hints & auto-assist · 019 Story beats, companion gifts & final choice · 020 Number Journal. Every mechanic has first room, mastery arc, Psych rationale with evidence strength and UX risk/mitigation in `mechanics.md` §9.

### 5.5 Tutorial, hints, recovery
- **Tutorial `TUT-001..015`:** 001 Walk, 002 Select, 003 Shift +, 004 Zero Reset, 005 Null Door rule, 006 Null Projection, 007 Ballast/Gravity, 008 Combine, 009 Solo, 010 Twin Echo, 011 Twist, 012 Mend, 013 Shuttle, 014 Pulse sync, 015 Carry Sum; coach cards skippable, replayable via How to Play, wrong input gentle, accessibility variants; first 10 rooms covered.
- **Hints `MECH-018`:** free 3-tier solver-backed (Nudge / Direction / Exact next action) in every room; auto-assist pulse after 120 s without goal progress (max once/5 min/room); 3 self-resets quietly surface Tier 1 once; no paid/rewarded hints.
- **Recovery:** no fail screen, no near-miss percentages; truthful live equations; Undo/Reset/Restart free; Safe-Revert comfort.
- **State machine `SYS-001..014`:** LOADING, ROOM_INTRO, ACTIVE, RESOLVE, GIFT_INTERACT, MEND_SEQUENCE, ROOM_COMPLETE, STORY, PAUSED, ROOM_RESET, FINAL_CHOICE, EPILOGUE, ERROR, MAP/RETURN.

---

## 6. Levels and content (owner: `levels.md`)

- **4 chapters × 6 rooms = 24 rooms** (`LVL-01-01..LVL-04-06`), each 28×13; binary completion. **Types:** Tutorial 4 (01-01, 02-01, 03-01, 04-01) · Standard 10 · Story 4 (01-04, 02-03, 03-04, 04-03) · Relief 3 (02-05, 03-05, 04-04) · Finale 4 (01-06, 02-06, 03-06, 04-06). **8 full samples** ★: 01-01, 01-04, 01-06, 02-03, 02-06, 03-04, 04-03, 04-06; **16 compact specs** with complete object sets, goals and verified solutions.
- **Sawtooth first-try targets (ASM):** 95 % → 78 % in Ch1, 92 % → 70 % in Ch2, 86 % → 64 % in Ch3, 84 % → 58 % in Ch4; relief rooms 88/86/84 %; expected times 45–210 s.
- **Roster:** 01-01 The First Step (Tutorial; Shift, Spanbridge) · 01-02 A Door with a Number (Zero Reset, Null Door) · 01-03 Where Nothing Stands (Null Projection) · 01-04 The Bridge That Isn't There★ (Story) · 01-05 Feather and Stone (Ballast, Gravity) · 01-06 A Place to Stand★ (Finale) · 02-01 The Addition Gate (Tutorial; Combine; meet One) · 02-02 Standing Alone (Bound Link, Solo) · 02-03 Two of a Kind★ (Story; meet Two, Twin Echo) · 02-04 Three's Playground (meet Three, Twist/Weave) · 02-05 The Quiet Gallery (Relief) · 02-06 The Divided Equation★ (Finale) · 03-01 The Broken Staircase (Tutorial; Mend SUM) · 03-02 The Moving Step (Shuttle) · 03-03 Keeping Time (Pulse/Tempo sync) · 03-04 The Clockwork Choir★ (Story; two Shuttles + Weave) · 03-05 A Moment of Quiet (Relief) · 03-06 The Sum's Audit (Finale) · 04-01 The Tenth Place (Tutorial; Carry Sum) · 04-02 Twin Currents (Twin Echo + Ballast + Carry) · 04-03 The Weaver's Loom★ (Chain Mend + Solo + Weave ×) · 04-04 The Long Gallery (Relief) · 04-05 The Last Mechanism (Ballast + sync + Carry) · 04-06 Beyond Infinity★ (Expert/Finale; Final Choice).
- **`room-schema/1`:** fields `schema,id,chapter,order,title,tier,type,targetIntensity,grid,start,staticSolids,objects,links,goal,hints,{tier1..3},intendedSolution,storyBeat,music,tutorial,expectedTimeSec,firstTryTargetPct,accessibilityVariant`; object types and validation rules in `levels.md` §3. Machine examples: `data/rooms/LVL-01-04.json` and `data/rooms/LVL-04-06.json`.
- **Pipeline:** template → JSON → validator/solver/replay/hint-match CI (60 000-state cap) → two human play checks → rejection criteria → ~3–4 rooms/week; all 24 intended solutions were manually verified at design time; **machine validation is `HOLD`** (no harness/build). No paid hints, no fail states, no stars/score exist; 3 free backlog updates (`Room to Grow`, `Many Voices`, `The First Blank`).

---

## 7. Reward map and game feel (owner: `reward-map.md`)

- **Colour-combo ladder (5 steps):** 1 **Spark** `#FFC857→#FFE29A` G4 · 2 **Glow** `#FFB347→#FFE9B0` A4 · 3 **Flare** `#FFD166→#FFF3C4` C5 · 4 **Payoff** `#FFE066→#FFFFFF` (≤25 % screen, ≤2 flashes/s) D5 · 5 **Milestone** `#B388FF→#E3D4FF` + `#5CE1E6` accent E5. Escalate then reset; calm base palette; colour never the sole signal; 200 ms quiet dip before `DM-013/020/023/024`; ≤3 flashes/s, no full-screen white; every step has reduced-motion static alternative.
- **24 reward rows `DM-001..024`:** select · shift tick · shift-chain Glow · shift-chain Flare · Zero Reset pulse · structure responds · door dissolves/projection appears · Combine balances · Weave opens · Companion Gift unlock (One/Two/Three) · Solo split · Twin Echo on · Mend + Reconstruction · Shuttle dock · Pulse Gate opens · timed crossing · Safe-Revert comfort · invalid nudge · Exit opens · Room Complete (Clean Shift variant) · beat archived · hint pulse · chapter milestone · Final Choice + Epilogue (ANCHOR/RENEW). No reward tied to payment or chance.

---

## 8. Screens and UI (owner: `screens-and-ui.md`)

- **19 screens:** `SCR-BOOT-01` Splash/Loading · `SCR-MENU-01` Main Menu · `SCR-MENU-02` Equation Map · `SCR-MENU-03` Number Journal · `SCR-SYS-01` Pause · `SCR-SYS-02` Settings · `SCR-SYS-03` Privacy & Consent · `SCR-SYS-04` Credits & Licences · `SCR-SYS-05` Dialog · `SCR-SYS-06` How to Play · `SCR-PLAY-01` Room Intro Card · `SCR-PLAY-02` Gameplay Room + HUD · `SCR-PLAY-03` Story Beat Overlay · `SCR-PLAY-04` Room Complete · `SCR-PLAY-05` Hint Popup · `SCR-PLAY-06` Final Choice · `SCR-PLAY-07` Chapter/Epilogue Card · `SCR-PLAY-08` Companion Gift Card · `SCR-TUT-01` Tutorial Coach. **N/A screens:** shop, purchase/restore, ads, daily/streak/events, notifications, rate prompt, lose/retry, language picker, leaderboards, achievements, cloud save, photo mode, parent gate (no purchases/ads/external links beyond OS browser from Privacy).
- **Tokens:** bg-deep `#0B1020`, bg-panel `#141B2E`, surface `#1E2740`, raised `#2A3654`, border `#566A9C` (3.2–3.5:1), text-primary `#F4EFE2` (16.5/14.9:1), text-secondary `#B9C2D6` (10.6/9.6:1), disabled-text `#8A94AD` (6.2/5.6:1), accent-cyan `#5CE1E6`, accent-gold `#FFC857`, accent-violet `#B388FF`, accent-coral `#FF8A7A`, accent-lime `#B9F26A`, success `#6EDB8F`, warning `#FFB454`, error `#FF7A7A`, focus-ring `#7FD8FF` (11.9:1), selected `#FFE29A`, pressed `#C99B3E`. **Law families** (shape+pattern+name+colour): Span `#5CE1E6`/`#56B4E9`, Ballast `#FFB454`/`#E69F00`, Seal `#FFD166`/`#F0E442`, Zero `#8EA2FF`/`#FFFFFF`, Mend `#6EDB8F`/`#009E73`, Time `#E36BFF`/`#CC79A7`.
- **Typography:** Fraunces (display & numerals, OFL 1.1, tabular digits 0–18; `AST-FONT-001`) + Nunito Sans (body/UI, OFL 1.1; `AST-FONT-002`); Title 64/76, Heading 40/50, Chapter 56/68, Body 28/38, Caption 22/30, Button 30/38, Numeral 72/72 (two-digit 56/64); 100 %/150 %.
- **Layout & 2.5D look:** 1920×1080 landscape reference; CanvasScaler 0.5; safe-area root; 4:3–21:9 desktop, 16:9–21:9 mobile, 7-case × 100/150 % matrix; 8 px grid; touch ≥96 px. Look: top-left 45° light, bevels 10/8/6/8 px, 3–4 layers, E1 0/6/12 35 % · E2 0/12/24 45 % · E3 0/16/32 50 % `#050814`, 2–3 stop gradients, 4 px `#0B1020` outline, 3° tilt/8 % top-face, 3 % grain, parallax far 0.15/mid 0.40/near 0.80/foreground 1.20, pressed travel = bevel px ≤80 ms, spring-back 160 ms 6 % overshoot. Components with full state sets; UI/MAP inventory 42 IDs (33 UI + 9 MAP) detailed in `art-assets.md`.

---

## 9. Art direction and assets (owner: `art-assets.md`)

- **Five adjectives:** luminous, geometric, tactile, surreal, hopeful. **Pillars:** numbers as architecture; soft-3D wonder on a 2D stage; calm readability; laws have shapes; repair is visible. **Materials:** chalk-porcelain characters, brass/wood glyphs and rails, slate/frosted-glass terrain, luminous ink digits, ledger/paper for The Sum. **Six reference images in words** and full art direction in `art-assets.md` §1; 13+ family-safe, no gore/horror/gambling/IP look-alikes; no baked text except brand marks/logos.
- **Four chapter worlds:** Ch1 Remainder Reach (`#12263A/#1B3A4B/#2A5A63`, accent `#FFB454`) · Ch2 Divided Isles (`#102A2A/#18443B/#2B6B57`, accent `#FFD166`) · Ch3 Unproven Deep (`#1A1236/#2D1E5C/#45308A`, accent `#5CE1E6`) · Ch4 Origin Lattice (`#0B0B1E/#1A1640/#2E2568`, accent `#FFE066`); each has far/mid/near/foreground layers + architecture kit + restoration kit.
- **Asset register `AST-*`:** **132 IDs** = UI 33 (87 outputs) · MAP 9 (19) · CHAR portraits 5 · ENV 24 · OBJ 36 · VFX 15 · TUT 3 · STORE 5 generated + 6 captured screenshots source-only · FONT 2 source-only. Generated image outputs: **194 AST outputs + 20 character sheets = 214**.
- **Budgets (ASM):** boot ≤40 MB, chapter ≤60 MB, runtime textures ≤150 MB desktop/high / ≤96 MB low-end, UI+MAP ≤22 MB, ENV ≤24 MB/chapter, OBJ+VFX ≤14 MB, CHAR ≤16 MB, download target ≤220 MB Android / ≤260 MB iOS. **Placeholders:** `TEMP-ASSET-001..020` prototype only, mapped to final IDs, none ship.

---

## 10. Animation, audio and haptics (owner: `animation-audio.md`)

- **138 animations** `ANM-*`: UI 30 · MAP 8 · OBJ 32 (idle/action/spawn-remove for every object) · CHAR 20 generated sheets (Zero 6, One 4, Two 4, Three 3, The Sum 3) · VFX 15 · PLAY 7 · TUT 6 · AMB 16 (4 layers × 4 chapters) · CAM 4. **20 generated sprite sheets + 118 procedural rows.** Full button state set `ANM-UI-001..008/018`; colour-combo animations `ANM-VFX-001..005`; Room Complete timeline `ANM-PLAY-007` 1800 ms; reduced-motion alternatives for every row; photosensitivity limits in §1.5.
- **Audio:** 78 SFX base IDs / **122 variant files** (UI 15/21, MAP 3/4, OBJ 27/47, CHAR 19/30, VFX 12/18, TUT 2/2); **16 music tracks/layers** `MUS-001..016` (main theme, map, 4 chapters × base+melody, reconstruction, room complete, chapter complete, final choice, 2 epilogues); **7 haptics** `HAP-001..007` default off. Mixer Master 0 / Music −4 / SFX −2 / UI −6 / Characters −4 dB; −16 LUFS integrated, peaks < −1 dBTP; 24 voices with priority stealing; 3–5 variants with ±2–4 % pitch; 200 ms quiet dip; sound-off complete; captions/story text always; audio focus/background rules.

---

## 11. Technical plan (owner: `technical-plan.md`)

- **Baseline:** Unity **6000.3 LTS** (exact patch at project start; org references `6000.3.30f1`), URP 2D Renderer + 2D Lights, IL2CPP, Android 8.0+ (API 26 min; target per `POL-002`), iOS 15+, Windows 10 x64, macOS 12+, Input System 1.x, TextMeshPro, UTF EditMode/PlayMode, Addressables, JSON `room-schema/1` + ScriptableObject config, Git + LFS. Build via CI; optional `ORG-PIPE-01` `pubpipe` packaging later.
- **Layers:** `Game.Domain` (pure C#, no UnityEngine; `ResolveRoom`, `TickDevices`, solver, hint gen, save model) · `Game.Application` · `Game.Infrastructure` · `Game.Presentation` · `Game.Content` · `Game.Tests` · `Tools.DomainHarness`. **19 systems:** `GAME-CORE-01`, `GAME-GRID-01`, `GAME-RULES-01`, `GAME-TIME-01`, `GAME-SOLVER-01`, `GAME-INPUT-01`, `GAME-SAVE-01`, `GAME-PROGRESS-01`, `GAME-UI-01`, `GAME-AUDIO-01`, `GAME-ANALYTICS-01`, `GAME-CONSENT-01`, `GAME-TUT-01`, `GAME-HINT-01`, `GAME-CAM-01`, `GAME-VFX-01`, `ASSETS-01`, `ORG-PIPE-01` (later), `ORG-SKILLS-01` (reference). No ad/IAP/cloud/notification/economy systems exist.
- **Save (`GAME-SAVE-01`):** `save.json` schema v1 ≤64 KB; atomic tmp→backup→replace; `save.bak`; migration chain; corruption fallback; saves on room/chapter/gift/beat/setting/consent/choice/pause; in-room state not persisted; no timers/streaks so clock manipulation has no effect.
- **Determinism:** pure integer; no Unity physics; 100-run two-device state-hash proof; solver shares domain; clock frame-rate independent (catch-up clamped); no RNG.
- **Budgets (`ASM`):** low-end Android 60 FPS target/≥30 floor, ≤90 draw calls, ≤450 MB RAM, ≤120 MB AAB, cold start ≤3.5 s, room load ≤0.8 s, Reset ≤1 s (goal 0.5 s), 0 B/frame GC, textures ≤96 MB, audio ≤24 MB, 30-min soak ≥55 FPS; mid/high/desktop rows in `technical-plan.md` §5. WebGL N/A (not a target).
- **Build/CI:** domain-validate → EditMode → PlayMode → asset audit → builds → size/perf gate → artifact; cheats compile-gated + CI scan (`TC-BLD-001`); rollback via `content.roomPack=stable` and previous binary.

---

## 12. Accessibility and localization (owner: `accessibility-localization.md`)

- **15 measurable rules:** contrast 4.5:1 text / 3:1 UI & gameplay boundaries; colour-blind-safe palette + shape/icon/pattern/name backup for every law/gate/node/reward; sound-off complete; reduced motion removes shake/zoom/parallax/particles/bounce/glides/sweeps; photosensitivity ≤3 flashes/s and no full-screen white; 150 % text across 7 layout cases; screen-reader labels/roles/announcements; full keyboard-only desktop path; ≥48 dp (96 px) targets + one-hand reach; haptics toggle default off; high contrast; captions/story text always; accessible tutorials; pause/exit safe; independent persisted settings.
- **Localization:** English only at launch; every string externalised (`stb.*`, `room.*`, `tut.*`, `hint.*`, `ui.*`, `choice.*`, `epilogue.*`, `journal.*`, `dialog.*`, `setting.*`); Fraunces + Nunito Sans OFL; 30–40 % expansion; RTL N/A at launch; digits 0–18 rendered as digits; pseudo-localization test; no text baked in art.
- **Tests `TC-A11Y-001..015` specified; 0 executed (`HOLD`).**

---

## 13. Analytics and privacy (owner: `analytics-privacy.md`)

- **Consent-gated, default OFF, PII-free.** No event queued/sent before consent; optional first ask only after first Room Complete; equal accept/reject; withdrawal deletes queue; offline queue cap 200, batch ≤20, backoff 5→60 s; random `install_id` + `session_id` only; 13-month raw retention (ASM); no vendor names.
- **28 events `ANL-001..028`:** app_open, first_open, session_start, session_end, room_start, room_complete, room_quit, chapter_start, chapter_complete, tutorial_step, tutorial_complete, shift_used, zero_reset_used, companion_ability_used, mend_completed, reconstruction_skipped, hint_used, undo_used, reset_used, story_completed, story_skipped, journal_viewed, auto_hint_shown, final_choice_made, epilogue_complete, setting_changed, consent_changed, error_logged (includes `save_failed` error_code). No ad/purchase/daily/notification events.
- **KPIs & decision rules (`ASM`):** first-room start ≥95 %, first-room complete ≥90 %, tutorial complete ≥85 %, room completion within ±15 pts of target, room time 0.6–1.6× target, hints ≤1.0/room, gift use ≥85 %, Zero Reset use ≥80 % by 01-06, resets ≤1/room, undo ≤3/room, timed-room attempts ≤3 & auto-hint ≤20 %, story skip ≤35 %, crash-free ≥99.5 %, save failure ≤0.5 %. D1/D7 informational only. **Warning signs → fix the design; never add pressure/ads/grind.**

---

## 14. QA, validation and gate outcomes (owner: `test-notes.md`)

- **118 test cases specified, 0 executed:** UI 14, INP 5, GP 26, DAT 3, TUT 4, SAV 6, PRG 4, PLT 4, ERR 1, ANI 8, AUD 12, A11Y 15, ANL 6, ETH 3, PRF 6, BLD 1; plus 12-case P0 smoke list. **Playtest protocol:** Round 1 prototype (5 players, P1/P2 greybox, thresholds §4.1); Round 2 vertical slice/beta (5–8 players + ≥2 accessibility/low-skill testers, Ch1 + gift rooms). Device matrix low/mid/high Android, iPhone, Windows, macOS; layout matrix L1–L7.
- **Gate 4 outcome: `HOLD — awaiting prototype test results`** (OQ-013; no build/playtest; DEC-020).
- **Gate 6 outcome: `HOLD — verification pending`** — design-stage checks PASS (manifest, 18 modules, ethics 36/36, traceability 170, asset-engine 352 prompts 0 missing, ID audit); 11 verification items pending (prototype, 118 tests on devices, domain harness, performance/soak, accessibility, save, analytics, ethics re-audit, policy re-check/ratings/privacy URL/store assets, trademark/legal/licences, release build audit).

---

## 15. Release, legal and production (owner: `release-legal.md`)

- **Policy `POL-001..010`** checked 2026-12-21 (all 10 URLs HTTP 200): Google Play policies/target API/data safety/listing assets; Apple review guidelines/privacy/product page; IARC; ESRB; PEGI — conservative values; next review 2027-03-21 / submission day.
- **MVP scope:** 24 rooms, 4 chapters, 19 screens, 5 characters, 35 beats, 138 ANMs, 78 SFX base/122 files, 16 MUS, 7 HAP, 132 AST IDs (214 image outputs), English, premium one-off, Android/iOS + Win/macOS. **Cut list order:** haptics → desktop builds → ambient richness → reduce rooms 24→20 → fewer audio variants; never cut core Shift/Zero laws, companion gifts, reconstruction, time-sync at least 2 rooms, story/final choice, accessibility, consent, save integrity, 8 samples. **Out of MVP:** VO, extra languages, daily/endless/sandbox, achievements, cloud save, leaderboards, photo mode, web, ads/IAP/live ops, gamepad, consoles.
- **Roles:** designer/product owner, Unity developer, artist/UI (1–2), contract audio designer, QA/playtest lead, producer/business owner, contract legal/privacy reviewer. **Milestones (`ASM`):** M0 prototype 2 days + playtest 3–5 days · M1 design baseline sign-off 1 day · M2 vertical slice 2 weeks · M3 content production 6 weeks · M4 beta + Round 2 2 weeks · M5 soft launch 2–4 weeks · M6 launch prep 1 week · M7 90 days → **14–18 weeks** + soft launch. Budget assumptions in `release-legal.md` §2.7. **Build-start gate = PASS at design (user sign-off 2026-12-21, DEC-021)** — M0 may begin; Gate 4 remains `HOLD` pending prototype evidence (`OQ-013`).
- **Store assets/copy:** `AST-STORE-001` app icon, `AST-STORE-002` feature graphic, `AST-STORE-003` key art, `AST-STORE-004` press logo, `AST-STORE-005` preview thumbnail; screenshots `AST-STORE-011..016` captured from release build; 18 s preview video storyboard; short description "Shift one number. Reshape the world. A 2.5D puzzle adventure about Zero."; long description, keywords, What's New, differentiation, trademark note.
- **Soft launch:** 2–4 weeks closed testing 20–50 testers (English markets) with Proceed/Tune/Fix/Stop gates; 90-day plan weeks 1–2 monitor/hotfix, 3–4 tune, 5–8 Update 1 "Room to Grow", 9–12 Update 2/3 prep + review; rollback/kill switches (`content.roomPack=stable`, staged rollout halt, previous binary).
- **Privacy & legal:** no ads/IAP/tracking/account; data inventory: random install_id, session_id, anonymous usage events, local save, consent state, sanitised error codes — **no PII**; privacy policy outline; consent flow; regional laws flagged (GDPR, CCPA/CPRA, COPPA, LGPD/PIPL/APPI if distributed) for legal review; age rating 13+ target with IARC questionnaire (expect ESRB E10+/Teen, PEGI 7/12 — verify); **licence register `LIC-001..014`** (Fraunces, Nunito Sans OFL; Unity packages; original audio/art/code; Git LFS, Krita/Blender/GIMP, Python tools — verifications pending where noted); **IP clearance:** trademark/similarity search pending (`RSK-013`), original assets only, contractor IP assignments required; support email + 3-business-day response target + incident process.

---

## 16. Reuse and asset engine (owners: `reuse-register.csv`, `asset-engine.md`)

- **Gate 2 reuse audit (22 rows): 18 NEW · 3 REUSE · 1 CONFIGURE.** `ORG-PIPE-01` `unity-publishing-pipeline` → `CONFIGURE` later for packaging/store profiles; `ORG-SKILLS-01` `game-dev-unity-skills` → `REUSE` as reference docs/handbook (its 50 `.cs` are web-platform ad/state examples, not a puzzle framework); `ORG-DESIGN-01` sibling WaterWheel design packages → `REUSE` conventions only (0 runtime code/art/audio in 10 inspected game repos); `ORG-GLOWCATCH-01` `glowcatch` single-file microgame → fails capability match; `FONT-SRC-01` OFL fonts → `REUSE`; all 16 game systems + `ASSETS-01` → `NEW` with reuse-failure rationales. No component claimed without evidence.
- **`asset-engine.md`:** **352 generated outputs** — 194 AST visual outputs, 20 character animation sheets, 122 SFX variant files, 16 music tracks/layers — each with its own standalone prompt, negative prompt and acceptance check; plus **118 procedural animation implementation rows** (no generated file) and **8 source-only rows** (2 OFL fonts, 6 captured screenshots). Every visual prompt repeats style adjectives, 2.5D look tokens (top-left 45°, 4 px `#0B1020` outline, layered gradients, soft shadows, not a 3D render), palette hexes, exact size/grid, composition and negatives; every audio prompt states type, moment, instruments, length, pitch/key, loop points, loudness/mix and avoid list. **Coverage audit: PASS — zero missing prompts; prompt check failures 0; no `TEMP-ASSET` rows.**

---

## 17. Registers snapshot

### 17.1 Requirements (`registers/requirements.md`, 32)
`REQ-001` deterministic value resolution · `REQ-002` Shift ±1 within bounds · `REQ-003` Zero Reset to 0 · `REQ-004` Spanbridge length + Safe-Revert · `REQ-005` Null Door blocks >0, dissolves at 0 · `REQ-006` Null Projection walkable iff linked value 0 · `REQ-007` Ballast weight ≤ Gravity floats, Glyph shiftable, Zero rides · `REQ-008` Combine Seal A+B=T (0..18; Carry 10..18) · `REQ-009` Bound Link + One's Solo · `REQ-010` Two's Twin Frame/Twin Echo · `REQ-011` Three's Twist + Weave (+,−,×; A≥B for −) · `REQ-012` Mend Frame SUM/MATCH/CHAIN permanent reconstruction · `REQ-013` Shuttle speed 1–4, 1.5 s dwell, re-sync · `REQ-014` Pulse Gate `(t mod 12b)<3b`, safe commit · `REQ-015` ≥3 timing-sync rooms · `REQ-016` untimed no-fail, Undo ≥512/Reset/Restart free · `REQ-017` free 3-tier hints + 120 s auto-assist · `REQ-018` 4×6 rooms sequential + final choice · `REQ-019` teach before test, TUT-001..015 · `REQ-020` 35 story beats, every room has story role · `REQ-021` Number Journal · `REQ-022` colour never sole signal (law shapes) · `REQ-023` flash ≤3/s, reduced motion · `REQ-024` sound-off complete + text · `REQ-025` save/resume/atomic/backup/migration · `REQ-026` no ads/IAP/paid randomness · `REQ-027` consent-gated PII-free analytics · `REQ-028` performance budgets + 30-min soak · `REQ-029` final choice fairness · `REQ-030` room validation/solver/8 samples · `REQ-031` accessibility (48 dp, 150 %, keyboard, screen reader, independent toggles) · `REQ-032` English-only externalised strings, 30–40 % expansion. Priorities: all P0 except `REQ-015`, `REQ-017`, `REQ-021`, `REQ-032` (P1). **All 32 Confirmed (design) by DEC-021; 0 Verified** (build verification `HOLD`).

### 17.2 Assumptions (`registers/assumptions.md`, 18 — all Confirmed 2026-12-21, DEC-021)
ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4×6 = 24 rooms · ASM-006 session 10–20 min · ASM-007 untimed no-fail · ASM-008 deterministic 28×13 grid, values 0–18, tick 1/12 s · ASM-009 law-family shapes, numerals 0–18 · ASM-010 walk + direct value manipulation · ASM-011 binary final choice ANCHOR/RENEW + two hopeful epilogues · ASM-012 no VO, text-first · ASM-013 English-only launch · ASM-014 small team, 14–18 weeks · ASM-015 soft-3D-look sprites on layered 2D stage · ASM-016 companion gifts One→Solo, Two→Twin Echo, Three→Twist · ASM-017 3-tier solver hints + 120 s auto-assist · ASM-018 haptics default off, full sound-off/reduced-motion/high-contrast. **All 18 confirmed by the user on 2026-12-21 ("Confirm defaults" — DEC-021)**; the numbers remain starting values validated in prototype/playtest.

### 17.3 Decisions (`registers/decision-log.md`, 21 `DEC-001..021`)
DEC-001 Standard default · DEC-002 repo search (76 org repos) + created `WaterWheelSite/number-shift`, output root `C:\Work\number-shift\.docs\gameplan\` · DEC-003 title/slug · DEC-004 classification axes · DEC-005 values-as-laws north star · DEC-006 4×6 rooms, 8 samples · DEC-007 fresh supporting cast The Sum + lore · DEC-008 checkpointed mode · DEC-009 reuse audit outcome (18 NEW/3 REUSE/1 CONFIGURE) · DEC-010 deterministic 28×13/tick/reach/precedence/Safe-Revert/Undo/Shuttle/Pulse model · DEC-011 companion gifts Solo/Twin Echo/Twist · DEC-012 narrative canon + ANCHOR/RENEW final choice · DEC-013 24-room roster, 8 samples, `room-schema/1`, JSON examples · DEC-014 3-tier hints + 120 s auto-assist · DEC-015 art direction, soft-2.5D, Fraunces+Nunito Sans, 132 AST/214 image outputs · DEC-016 138 ANM/78 SFX base/122 files/16 MUS/7 HAP, mixer/loudness · DEC-017 28 consent-gated ANL events · DEC-018 Unity 6000.3 LTS + URP 2D, pure domain/solver, save v1, budgets · DEC-019 release/legal scope, POL/LIC, store copy/soft launch/90-day · DEC-020 gate outcomes: G1/G2/G3/G5 PASS (design), G4 HOLD, G6 HOLD · **DEC-021 user confirmed all assumed defaults ("Confirm defaults", 2026-12-21): ASM-001..018 Confirmed, OQ-001..012 Resolved, RSK-011 Closed, requirements Confirmed (design), design baseline signed off, build-start gate PASS at design; Gate 4/6 remain HOLD.**

### 17.4 Open questions (`registers/open-questions.md`, 13 — 12 Resolved, 1 Open)
OQ-001 platform targets/orientation/min device · OQ-002 business model · OQ-003 preset confirmation · OQ-004 control model · OQ-005 final decision structure · OQ-006 content size/team/time · OQ-007 art approach · OQ-008 target age band · OQ-009 launch languages/VO · OQ-010 collapsing-world hazard vs no-fail · OQ-011 supporting cast/ending canon · OQ-012 companion abilities — **all 12 Resolved 2026-12-21 by user confirmation of defaults (DEC-021)**. **OQ-013** prototype test results (Gate 4 `HOLD`) — **Open**.

### 17.5 Risks (`registers/risk-register.md`, 13 Open, 1 Closed; mitigations active)
RSK-001 shifting becomes busywork (Med/High) · RSK-002 law/plaque overload (Med/High) · RSK-003 2.5D depth ambiguity (Med/High) · RSK-004 scope exceeds small team (High/Med) · RSK-005 solver/simulation edge cases (Med/High) · RSK-006 glow/reconstruction VFX perf (Med/Med) · RSK-007 photosensitivity (Med/High) · RSK-008 colour-blind/low-vision confusion (High/High) · RSK-009 reconstruction/world-state art cost (Med/High) · RSK-010 text-only companions feel thin (Med/Med) · **RSK-011 wrong platform/business assumption — Closed 2026-12-21 (DEC-021)** · RSK-012 solvability/soft-lock regressions (Med/Med) · RSK-013 title/IP/licence risk (Low/High) · RSK-014 time-sync/carry difficulty spikes (Med/Med).

### 17.6 Policy (`registers/policy-register.md`, 10)
POL-001 GP policies · POL-002 GP target API · POL-003 Apple review guidelines · POL-004 IARC · POL-005 GP data safety · POL-006 Apple app privacy details · POL-007 GP store listing · POL-008 Apple product page assets · POL-009 ESRB · POL-010 PEGI — all checked 2026-12-21 (HTTP 200); next review 2027-03-21 / submission day.

### 17.7 Other registers
Ethics audit: 36 rows `ETH-001..036`, all PASS at design, 0 open FIX. Analytics: 28 events `ANL-001..028`. Rewards: 24 `DM-001..024`. IDs: `registers/id-registry.md` (all families and counts; 132 AST, 138 ANM, 78 SFX base/122 files, 16 MUS, 7 HAP, 118 TC, 170 trace rows). Traceability: `registers/traceability.csv` (170 rows).

---

## 18. Traceability

`registers/traceability.csv` — **170 rows** linking requirement → design section → system → component → asset/data → test: 32 requirement rows; 19 screens; 24 rooms; 24 reward rows; 28 analytics events; 10 policy rows; 4 chapter groups; 9 animation groups; 6 SFX groups + MUS + HAP; 8 asset groups; 3 ethics groups; 1 tutorial group. **All `Specified` in the signed-off design baseline (DEC-021); no row is `Tested`** — verification is `HOLD` until tests run on a build. Every linked ID resolves in `registers/id-registry.md`.

---

## 19. Deliverable manifest summary (owner: `deliverable-manifest.md`)

| Status | Deliverables |
|---|---|
| Written | DEL-001 `GAME-DESIGN.md` · DEL-002 `PROGRESS.md` · DEL-003 `profile.md` · DEL-004 `module-activation.md` · DEL-005 `reuse-register.csv` · DEL-006 `mechanics.md` · DEL-007 `reward-map.md` · DEL-008 `ethics-audit.md` · DEL-009 `test-notes.md` · DEL-010 `screens-and-ui.md` · DEL-011 `levels.md` · DEL-012 `narrative.md` · DEL-016 `art-assets.md` · DEL-017 `animation-audio.md` · DEL-020 `technical-plan.md` · DEL-021 `accessibility-localization.md` · DEL-022 `analytics-privacy.md` · DEL-023 `release-legal.md` · DEL-024 `asset-engine.md` · DEL-025 `registers/*` incl. `traceability.csv` · DEL-026 `deliverable-manifest.md` · DEL-027 `data/rooms/LVL-01-04.json`, `data/rooms/LVL-04-06.json` |
| N/A — reason | DEL-013 `economy.md` (no currency/economy) · DEL-014 `simulation.md` (gravity/time/reconstruction are puzzle rules in `mechanics.md`) · DEL-015 `ai-procedural.md` (all 24 rooms handcrafted) · DEL-018 `monetization.md` (premium one-off, ASM-003) · DEL-019 `retention.md` (no daily loop) |
| Planned (verification, not design files) | Prototype build + Round 1 5-player playtest; vertical slice + Round 2; 118 tests on device matrix; profiling/soak; accessibility passes; policy/age rating/privacy URL; trademark/similarity/legal sign-off; release build + store assets/screenshots; staged rollout + 90-day plan |

---

## 20. Final self-check

### 20.1 Gate status

| Gate | Status | Evidence |
|---|---|---|
| 1 Understand | **PASS** | `profile.md`; `module-activation.md` (23/23 modules routed); Checkpoint 1 delivered and user replied "Continue"; **design baseline signed off 2026-12-21 (DEC-021: user confirmed all assumed defaults)** |
| 2 Reuse audit | **PASS** | `reuse-register.csv` 22 rows (18 NEW / 3 REUSE / 1 CONFIGURE); GitHub inspection of 13 org repos; no component claimed without evidence |
| 3 Design | **PASS (design, signed off)** | All 18 active modules specified; 32 REQ Confirmed (design), 20 MECH, 20 OBJ, 14 CTRL, 15 TUT, 35 STB, 4 MYS, 24 DM, 36 ETH, 19 SCR, 24 LVL, 28 ANL, 132 AST, 138 ANM, 78 SFX base/122 files, 16 MUS, 7 HAP; ethics 0 open FIX; no decision violates ethics; DEC-021 |
| 4 Prototype | **HOLD — awaiting prototype test results** | No build, no Round 1 playtest; OQ-013 open; protocol + thresholds ready in `test-notes.md` §4.1/§5; DEC-020 |
| 5 Production plan & traceability | **PASS (design)** | `traceability.csv` 170 rows; `asset-engine.md` 352 prompts + 118 procedural + 8 source-only, coverage PASS, 0 missing; manifests/registers current; all IDs resolve |
| 6 Release | **HOLD — verification pending** | Design-stage checks PASS (manifest all Written/N/A; ethics 36/36 design PASS; traceability; asset-engine); 11 verification items pending (`test-notes.md` §6.2): prototype, tests, harness, performance, a11y, save, analytics, ethics build re-audit, policy/ratings/privacy/store assets, trademark/legal/licences, release build audit |

### 20.2 "Done when" checklist (SKILL)

- [x] Output root defaulted to the new game repo `.docs/gameplan/` (`C:\Work\number-shift\.docs\gameplan\`) and recorded in `PROGRESS.md`; existing `laser-escape` package untouched (DEC-002).
- [x] Gates processed in checkpoints (Gate 1 at Checkpoint 1; Gate 2–6 and Checkpoint 2/3 assessment after user "Continue"; sign-off after user "Confirm defaults"), with honest `HOLD` outcomes and verification lists.
- [x] Every Deliverable Manifest item is `Written` or `N/A — reason`.
- [x] Every linked reference used by active modules exists in the skill map; every active module has its file; rules/numbers stated once and cross-referenced.
- [x] All registers are current; traceability meets Standard level (170 rows); Ethics Audit has 0 open FIX (design-stage PASS; build re-audit pending).
- [x] `GAME-DESIGN.md` is the complete current master document; `asset-engine.md` exists with coverage audit `PASS — zero missing prompts` (352/352, 0 failures).
- [x] Final handoff lists open `POL`, `OQ`, `DEC`, `RSK`, `LIC` counts with owners and next actions, plus `ASM` confirmed.
- [x] No build, test, playtest, profiling, age rating, trademark search or legal sign-off is claimed; assumptions were explicitly confirmed by the user ("Confirm defaults", 2026-12-21 — DEC-021), not silently marked confirmed.

### 20.3 Open items summary and next actions

- **ASM 18 Confirmed by user 2026-12-21 (DEC-021)**; numerical values still validated in prototype/playtest. **OQ: 12 Resolved (OQ-001..012, DEC-021); 1 Open (OQ-013 prototype test results, owner user/QA lead).** **DEC 21 recorded (DEC-001..021).** **RSK: 13 Open with mitigations active; 1 Closed (RSK-011 by DEC-021).** **POL 10 checked 2026-12-21**, re-verify on submission day (owner producer/legal). **LIC 14 rows**, verifications/assignments pending (owner producer/legal). **REQ 32 Confirmed (design), 0 Verified. TC 118 specified, 0 executed.**
- **Next actions:** (1) legal/producer complete trademark/similarity search, licence proofs/assignments, privacy policy/regional legal review and policy re-check (`RSK-013`, `LIC-*`, `POL-*`); (2) build team **starts M0 now that the build-start gate is PASS at design**: create Unity 6000.3 LTS + URP 2D project, CI skeleton, `Tools.DomainHarness`, greybox P1/P2, run **Round 1 5-player playtest** → Gate 4 outcome (`OQ-013`); (3) M2 vertical slice (Ch1) + Round 2 planning; (4) M3 content production with room validation in CI; (5) M4 beta + Round 2 + full 118-test/device/accessibility/performance/save/analytics passes + ethics/legal re-audit; (6) M5 soft launch gates → M6 launch → M7 90-day plan.

**Design baseline signed off by the user on 2026-12-21 (DEC-021). Checkpoint 2 (Design complete) and Checkpoint 3 assessment (Prototype `HOLD` / Release `HOLD`) delivered. No further "continue" is required unless the user asks for changes.**
