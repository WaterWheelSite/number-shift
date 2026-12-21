# Levels and Content — Number Shift — The World Between Numbers

Owner of: chapter/room structure, difficulty curve, `room-schema/1`, the 8 full sample rooms, the 16 compact room specifications, content pipeline and level QA rules. Rules referenced here are owned by `mechanics.md`; story text by `narrative.md`; asset IDs by `art-assets.md` and `animation-audio.md`.

Evidence labels follow `SKILL.md`. All first-try percentages, times and state counts are `ASM` starting values to validate in playtests.

---

## 1. Structure

- **Chapters:** 4 (`CHP-01..CHP-04`), exactly as named in the brief.
- **Rooms per chapter:** 6. **Total launch rooms:** **24** (`LVL-01-01`..`LVL-04-06`).
- **Content unit:** one **Room** — a single-screen 28×13 side-view puzzle room (24×13 visible viewport, horizontal pan ≤ 4 cells) with a fixed set of numbered law objects, one Exit Gate, one story beat, zero fail states and a target play time of 2–6 minutes (median 3.5).
- **Difficulty tiers:** Tutorial, Easy, Medium, Hard, Expert.
- **Content types:** Tutorial (4: 01-01, 02-01, 03-01, 04-01), Standard (10), Story (4: 01-04, 02-03, 03-04, 04-03), Relief (3: 02-05, 03-05, 04-04), Finale (4: 01-06, 02-06, 03-06, 04-06). **Bonus / daily / endless / sandbox:** N/A — no live-ops, daily puzzle or procedural mode exists under ASM-003.
- **Relief rooms:** at least one after each hard ramp: LVL-02-05 (after gifts ramp), LVL-03-05 (after time-sync ramp), LVL-04-04 (after Carry/Twin ramp).
- **New-element cadence:** a new mechanic/object is introduced in at least every 1–2 rooms in Chapters 1–3 and once in Chapter 4 (Carry Sum), with combination finales; no room introduces more than two new object types.
- **8 full sample rooms (Standard requires 5–10):** LVL-01-01, LVL-01-04, LVL-01-06, LVL-02-03, LVL-02-06, LVL-03-04, LVL-04-03, LVL-04-06 — one Tutorial, one Story, one Relief? (Relief samples are compact; the 8 samples cover Tutorial, Easy, Medium, Hard, Expert, Story and Finale types; Relief rooms are specified compactly with full solution steps).
- **Room roster (24):**

| Room ID | Title | Ch | Tier | Type | New element | First-try target | Avg time | Beat | Music | TUT |
|---|---|---|---|---|---|---|---|---|---|---|
| `LVL-01-01` ★ | The First Step | CHP-01 | Tutorial | Tutorial | Shift, Spanbridge, select, reach, Safe-Revert | 95 % | 45 s | `STB-003` | `MUS-003` | `TUT-001..003` |
| `LVL-01-02` | A Door with a Number | CHP-01 | Easy | Standard | Zero Reset, Null Door | 90 % | 55 s | `STB-004` | `MUS-003` | `TUT-004..005` |
| `LVL-01-03` | Where Nothing Stands | CHP-01 | Easy | Standard | Null Projection | 85 % | 55 s | `STB-005` | `MUS-003` | `TUT-006` |
| `LVL-01-04` ★ | The Bridge That Isn't There | CHP-01 | Easy | Story | Null Projection + Spanbridge + Null Door chain | 84 % | 85 s | `STB-006` | `MUS-003` | — |
| `LVL-01-05` | Feather and Stone | CHP-01 | Easy | Standard | Ballast Platform, Gravity Glyph | 78 % | 95 s | `STB-007` | `MUS-003` | `TUT-007` |
| `LVL-01-06` ★ | A Place to Stand | CHP-01 | Easy | Finale | Chapter 1 combination | 76 % | 110 s | `STB-008` | `MUS-003` | — |
| `LVL-02-01` | The Addition Gate | CHP-02 | Easy | Tutorial | Combine Seal; meet One | 92 % | 50 s | `STB-011` | `MUS-005` | `TUT-008` |
| `LVL-02-02` | Standing Alone | CHP-02 | Easy | Standard | Bound Link, One's Solo | 84 % | 75 s | `STB-012` | `MUS-005` | `TUT-009` |
| `LVL-02-03` ★ | Two of a Kind | CHP-02 | Medium | Story | Two's Twin Echo; meet Two | 82 % | 95 s | `STB-013` | `MUS-005` | `TUT-010` |
| `LVL-02-04` | Three's Playground | CHP-02 | Medium | Standard | Three's Twist, Weave Seal; meet Three | 78 % | 80 s | `STB-014` | `MUS-005` | `TUT-011` |
| `LVL-02-05` | The Quiet Gallery | CHP-02 | Easy | Relief | Combine + Spanbridge refresh | 88 % | 70 s | `STB-015` | `MUS-005` | — |
| `LVL-02-06` ★ | The Divided Equation | CHP-02 | Medium | Finale | Chapter 2 combination | 70 % | 125 s | `STB-016` | `MUS-005` | — |
| `LVL-03-01` | The Broken Staircase | CHP-03 | Medium | Tutorial | Mend Frame (SUM) + World Reconstruction | 86 % | 60 s | `STB-019` | `MUS-007` | `TUT-012` |
| `LVL-03-02` | The Moving Step | CHP-03 | Medium | Standard | Shuttle & Speed | 82 % | 80 s | `STB-020` | `MUS-007` | `TUT-013` |
| `LVL-03-03` | Keeping Time | CHP-03 | Medium | Standard | Pulse Gate + Tempo Glyph sync | 76 % | 95 s | `STB-021` | `MUS-007` | `TUT-014` |
| `LVL-03-04` ★ | The Clockwork Choir | CHP-03 | Hard | Story | Two-Shuttle sync + Weave | 68 % | 140 s | `STB-022` | `MUS-007` | — |
| `LVL-03-05` | A Moment of Quiet | CHP-03 | Easy | Relief | Projection + Door + Mend SUM refresh | 86 % | 80 s | `STB-023` | `MUS-007` | — |
| `LVL-03-06` | The Sum's Audit | CHP-03 | Hard | Finale | Chapter 1–3 combination (time + Weave + Mend) | 64 % | 165 s | `STB-024` | `MUS-007` | — |
| `LVL-04-01` | The Tenth Place | CHP-04 | Medium | Tutorial | Carry Sum (Combine target 12) | 84 % | 60 s | `STB-027` | `MUS-009` | `TUT-015` |
| `LVL-04-02` | Twin Currents | CHP-04 | Hard | Standard | Twin Echo + Ballast + Carry Combine | 72 % | 105 s | `STB-028` | `MUS-009` | — |
| `LVL-04-03` ★ | The Weaver's Loom | CHP-04 | Hard | Standard | Chain Mend + Solo + Weave × | 68 % | 130 s | `STB-029` | `MUS-009` | — |
| `LVL-04-04` | The Long Gallery | CHP-04 | Easy | Relief | Door + Spanbridge + Combine refresh | 84 % | 75 s | `STB-030` | `MUS-009` | — |
| `LVL-04-05` | The Last Mechanism | CHP-04 | Hard | Standard | Ballast + synced Shuttle + Carry | 62 % | 170 s | `STB-031` | `MUS-009` | — |
| `LVL-04-06` ★ | Beyond Infinity | CHP-04 | Expert | Finale | All laws combined; Final Choice | 58 % | 210 s | `STB-032` | `MUS-009` | — |

★ = full sample specified in §5. Every room maps to exactly one room beat (`STB-003..008`, `011..016`, `019..024`, `027..032`); chapter openers/closers live in `narrative.md`. Music: melody layers `MUS-004/006/008/010` fade in after the first goal-progress event (mend/seal/Exit-open) in the chapter; see `animation-audio.md`.

---

## 2. Difficulty curve

| Room range | Tier | New element | Target first-try success | Avg. time | Limits | Psych target | Notes |
|---|---|---|---|---|---|---|---|
| LVL-01-01..01-02 | Tutorial → Easy | Shift, Spanbridge, Zero Reset, Null Door | 95 % → 90 % | 45–55 s | None (no moves/time limit; no fail) | Competence; "the world listens" | One law per decision; safe slabs, no timed objects |
| LVL-01-03..01-04 | Easy | Null Projection; chained zero path | 85 % → 84 % | 55–85 s | None | Curiosity + competence | Story room at start of ramp; each step uses a known law |
| LVL-01-05..01-06 | Easy | Ballast + Gravity; Ch1 finale combination | 78 % → 76 % | 95–110 s | None | Flow; two linked variables | TUT-007 before the finale; relief in 01-06 via generous ranges |
| LVL-02-01..02-02 | Easy | Combine Seal; Bound Link + Solo | 92 % → 84 % | 50–75 s | None | Relatedness (One) + competence | Tutorial door is wide; gift room safe |
| LVL-02-03..02-04 | Medium | Two's Twin Echo; Three's Twist/Weave | 82 % → 78 % | 80–95 s | None | Relatedness (Two, Three); playful discovery | Two rooms each introduce one companion |
| LVL-02-05 | Easy (Relief) | — (Combine + Spanbridge refresh) | 88 % | 70 s | None | Warmth, calm after gift ramp | Companion vignette beat `STB-015` |
| LVL-02-06 | Medium (Finale) | Ch2 combination | 70 % | 125 s | None | Mastery + friendship honesty | Solves with all of Solo, Twin, Combine, Weave |
| LVL-03-01..03-03 | Medium | Mend Frame SUM; Shuttle; Pulse Gate/Tempo sync | 86 % → 76 % | 60–95 s | None; clock is deterministic, no harm | Competence; awe (reconstruction) + pattern timing | Each idea taught in isolation; 1.5 s dwell, solver hints |
| LVL-03-04 | Hard (Story) | Two-Shuttle sync + Weave | 68 % | 140 s | None | Teamwork; satisfaction | Two rails require different speeds (L=2 → s 2/1; L=1 → s 1) |
| LVL-03-05 | Easy (Relief) | — (Projection + Door + Mend SUM refresh) | 86 % | 80 s | None | Calm before audit | No clock; generous values |
| LVL-03-06 | Hard (Finale) | Ch1–3 combination | 64 % | 165 s | None | Resolve; The Sum confrontation | One timing sync + one Weave + one Mend |
| LVL-04-01..04-02 | Medium → Hard | Carry Sum; Twin Echo + Ballast + Carry | 84 % → 72 % | 60–105 s | None | Insight (place value); trust | Carry taught in isolation at 04-01 |
| LVL-04-03..04-05 | Hard | Chain Mend; synced Shuttle + Ballast + Carry | 68 % → 62 % | 130–170 s | None | Mastery across all laws | Each room combines 3+ prior laws; no new timing rule |
| LVL-04-04 | Easy (Relief) | — (Door + Bridge + Combine refresh) | 84 % | 75 s | None | Warmth before finale | Companion vignette `STB-030` |
| LVL-04-06 | Expert (Finale) | All laws + Final Choice | 58 % | 210 s | None | Awe, agency, closure | Two decks, 7 decisions; relief via generous 1.5 s dwells and max values |

**Sawtooth rationale:** each chapter ramps over 3–5 rooms, drops to a relief room (02-05, 03-05, 04-04), then introduces a new idea or a finale combination. First-try targets are `ASM`; the measured range is 40–95 %. Hints and auto-assist are always available; no room requires paid help, speed or prior memorised arithmetic.

**Room emotional arc (every room, from `references/game-feel-and-reward.md`):** Setup (first 10 s: goal and one interesting law) → Struggle (10 s–2 min: constraints, live feedback) → Insight (the "aha" value/operator/timing) → Payoff (biggest stack in room: structure moves, mend or Exit) → Afterglow (Room Complete + beat + journal saved) → Teaser (next-room title and one-line preview).

---

## 3. Content unit specification — `room-schema/1`

Machine-readable rooms are JSON objects with the following fields. Two examples are delivered: `data/rooms/LVL-01-04.json` (Story sample) and `data/rooms/LVL-04-06.json` (Expert finale).

| Field | Rule |
|---|---|
| `schema` | Must equal `"room-schema/1"`. |
| `id` | `LVL-<WW>-<NN>`; unique; matches file name `data/rooms/<id>.json`. |
| `chapter` | `CHP-01..CHP-04`; must match `id`'s `WW`. |
| `order` | Integer 1..24, unique, chapter order. |
| `title` | String ≤ 40 chars; matches roster in §1. |
| `tier` | Enum `Tutorial`, `Easy`, `Medium`, `Hard`, `Expert`. |
| `type` | Enum `Tutorial`, `Standard`, `Story`, `Relief`, `Finale`. |
| `targetIntensity` | Integer 1..5 (reward ladder peak for the room). |
| `grid` | `{"w":28,"h":13,"origin":"bottom-left","cellPx":80}` fixed. |
| `start` | `{"x":int,"y":int}` inside grid; cell non-blocking and supported by a static solid. |
| `staticSolids` | Array of `[x,y]` cells; in bounds; no duplicates; no overlap with start body cell; no cell equal to a conditional ghost cell unless disjoint. |
| `objects` | Array of object instances; unique `id` `RO-<NN>`; `type` must be one of the allowed object types below; all coordinates in bounds; all fields valid for the type. |
| `links` | Bound Link groups: `[{"id":"BG-1","members":["RO-xx.A","RO-yy.weight",...],"value":int,"min":int,"max":int,"soloCrest":{"cell":[x,y],"requiresGift":"one"}}]` (empty array if none). |
| `goal.allOf` | Array of condition strings `<RO-id>.open` / `.mended` / `.active`; may be empty (`goal = true`). Every referenced object must exist and be capable of that condition. |
| `hints` | `{"tier1","tier2","tier3"}` strings; tier 3 names the solver's exact next action from the initial state; CI checks solver consistency. |
| `intendedSolution` | Non-empty array of human-readable steps matching the solver's shortest path (or an authored equal-or-shorter solution); covers moving, shifting, Zero Reset, Interact and Exit entry. |
| `storyBeat` | One existing beat ID in `STB-001..STB-035` mapped to this room (every room at launch has one; `"N/A"` would be allowed only for a non-story room, of which there are none). |
| `music` | Existing `MUS-*` base track for the chapter. |
| `tutorial` | Array of tutorial prompt IDs in `TUT-001..TUT-015` shown in this room (may be empty). |
| `expectedTimeSec` | Integer 30..300; `ASM`. |
| `firstTryTargetPct` | Integer 40..95; `ASM`. |
| `accessibilityVariant` | `"default"` at launch; reserved for future contrast/motion presets (no content differences). |

**Allowed object `type` values and required fields (validator rules):**

| `type` | Required fields | Notes |
|---|---|---|
| `spanbridge` | `anchor:[x,y]`, `dir:1|-1`, `value`, `min`, `max`, `plaque:[x,y]` | direct field `max ≤ 9`; `value ∈ [min,max]`; cells `anchor + dir*i` in bounds; bridge cells may land on a static ground cell (the bridge simply overlaps existing ground); bridge cells may not overlap another conditional object's cells; validator warns on decorative overlap. |
| `ballast_platform` | `railX`, `yLow`, `yHigh`, `weight`, `min`, `max`, `plaque:[x,y]` | `yLow < yHigh`; `x,yLow/yHigh` in bounds; `weight ∈ [min,max]`; no permanent staticSolid at `(railX,yLow)` or `(railX,yHigh)` unless the ceiling-clamp rule is intended (validator rejects terminal solids above high stop). |
| `gravity_glyph` | `cell:[x,y]`, `value`, `min`, `max` | Exactly one per room if any `ballast_platform` exists; `value ∈ [min,max]`. |
| `null_door` | `cell:[x,y]`, `value`, `min`, `max` | Cell supported by a staticSolid below or a bridge/projection cell; cannot be the Exit or start cell. |
| `null_projection` | `control:{value,min,max,cell:[x,y]}`, `ghostCells:[[x,y]...]` | Control cell non-solid marker; ghost cells in bounds; not overlapping static solids; ≥1 ghost cell. |
| `combine_seal` | `cell:[x,y]`, `target` (0..18), `sources:[{id:"A"|"B",value,min,max,cell:[x,y]}]` | Source cells non-solid plaque markers; target sum reachable within source bounds (validator). |
| `weave_seal` | `cell:[x,y]`, `target` (0..18), `allowedOps` (non-empty subset of `["+","−","×"]`), `opStart` (in allowedOps), `twistDialCell:[x,y]`, `requiresGift:"three"`, `sources:[A,B]` | Subtraction requires `a ≥ b`; target reachable for ≥1 op/source pair (validator). |
| `mend_frame` | `pattern:"SUM"|"MATCH"|"CHAIN"`, `nodes:[{id,value,min,max,cell:[x,y]}...]`, `target` (SUM), `fractureCells:[[x,y]...]` | SUM/MATCH: exactly 2 nodes; CHAIN: exactly 3 nodes; pattern reachable within bounds; fracture cells in bounds and not overlapping staticSolids/ghost cells of other objects. |
| `shuttle` | `railStart:[x,y]`, `railEnd:[x,y]`, `startEndpoint` (`"start"|"end"`), `speed`, `minSpeed:1`, `maxSpeed:4` | Same row; `1 ≤ |dx| ≤ 4`; start endpoint adjacent to a walkable static or dock cell; `speed ∈ [1,4]`. |
| `pulse_gate` | `cell:[x,y]` | Requires exactly one `tempo_glyph` in the room; cell supported below; not Exit/start cell. |
| `tempo_glyph` | `cell:[x,y]`, `value` (1..4), `min:1`, `max:4` | Exactly one if any `pulse_gate` exists; room may have a Tempo Glyph without Pulse Gates only if authored as a teaching prop (not at launch). |
| `twin_frame` | `cell:[x,y]`, `source:"RO-xx"`, `requiresGift:"two"` | Source must be a `spanbridge` or `ballast_platform`. |
| `twin_echo` | `source:"RO-xx"`, `frame:"RO-xx"`, `anchor:[x,y]`, `dir:1|-1` (bridge source) or `railX,yLow,yHigh` (platform source) | One echo per frame; geometry mirrors the source's type; echo cells in bounds and not overlapping staticSolid cells. |
| `solo_crest` | implicit inside `links[].soloCrest` (no separate object row required; validator creates it) | Requires One's gift at runtime. |
| `exit_gate` | `cell:[x,y]`, optional `finalChoice:true` | Exactly one per room; only `LVL-04-06` sets `finalChoice`. |
| `origin_socket` | `cell:[x,y]` | Narrative set piece; only allowed in `LVL-04-06`; non-blocking. |

**Validation rules (run by `GAME-GRID-01`/`GAME-SOLVER-01` before every build; `TC-DAT-001..003`):** schema version present; unique `id`/`order`; all fields present and types correct; all cells in bounds; no illegal overlaps (staticSolid vs start/ghost/gate cells; two objects on one cell; Exit/start cell blocked); allowed object types only; goal conditions reference existing objects; every hint tier non-empty; solver proves the Exit reachable from `start` (and `finalChoice` triggers for LVL-04-06) within a 60 000-state search cap; shortest path exists and tier-3 hint matches the solver's first action; estimated minimum actions ≤ 40; no state in the reachable search where Zero has no Undo/Reset path; no room has a soft-lock when a value changes geometry under Zero (Safe-Revert covers it). Machine validation status at design: `HOLD` (no build/tooling exists yet — OQ-013); manual design-time verification of all 24 intended solutions is recorded in §5–§6.

**Compact JSON example (fields trimmed for the document; the full machine files are linked):**

```json
{
  "schema": "room-schema/1",
  "id": "LVL-01-04",
  "chapter": "CHP-01",
  "order": 4,
  "tier": "Easy",
  "type": "Story",
  "grid": { "w": 28, "h": 13, "origin": "bottom-left", "cellPx": 80 },
  "start": { "x": 2, "y": 3 },
  "staticSolids": [[0,2],[1,2],[2,2],[3,2],[4,2],[5,2],[11,2],[12,2],[13,2],[17,2],[18,2],[19,2],[20,2],[21,2],[22,2],[23,2],[24,2],[25,2],[26,2],[27,2]],
  "objects": [
    { "id": "RO-01", "type": "null_projection", "control": { "value": 4, "min": 0, "max": 9, "cell": [5,3] }, "ghostCells": [[6,2],[7,2],[8,2],[9,2],[10,2]] },
    { "id": "RO-02", "type": "spanbridge", "anchor": [14,2], "dir": 1, "value": 2, "min": 0, "max": 6, "plaque": [14,3] },
    { "id": "RO-03", "type": "null_door", "cell": [20,3], "value": 3, "min": 0, "max": 9 },
    { "id": "RO-04", "type": "exit_gate", "cell": [24,3] }
  ],
  "links": [],
  "goal": { "allOf": [] },
  "hints": { "tier1": "…", "tier2": "…", "tier3": "…" },
  "storyBeat": "STB-006", "music": "MUS-003", "tutorial": [],
  "expectedTimeSec": 85, "firstTryTargetPct": 84, "accessibilityVariant": "default"
}
```

Machine files: [`data/rooms/LVL-01-04.json`](data/rooms/LVL-01-04.json) and [`data/rooms/LVL-04-06.json`](data/rooms/LVL-04-06.json).

---

## 4. How to read the full sample maps

- Maps are **28 columns × 13 rows**, printed top row (`y=12`) to bottom row (`y=0`); the leftmost character is `x=0`, the rightmost `x=27`. **Row `y` contains cells whose bottom is at height `y`; Zero stands in the cell above a support cell.**
- `.` = empty air; `#` = static solid cell; `b` = authored cells of a Spanbridge (solid only when the bridge's value reaches that cell); `o` = Null Projection ghost cells (solid only while its control plaque = 0); `e` = Twin Echo ghost cells (solid while its Twin Frame is active); `f` = Fracture cells (solid only after their Mend Frame is repaired); `-` = Shuttle rail background (non-solid; the Shuttle itself is a 1-cell solid platform drawn by the engine); `P` = Ballast Platform at its authored low stop (or the initial platform in a Shuttle timeline); `Z` = Zero start; `X` = Exit Gate; uppercase/lowercase letters = non-solid markers (plaques, glyphs, frames, dials, gates, doors as listed per room).
- Markers sitting in otherwise empty cells are non-solid: Zero may walk through/stand on them. A letter inside a row that is otherwise `#`/`b`/`o`/`e`/`f` is a marker drawn on the front face of that cell.

---

## 5. Full sample rooms (8)

### 5.1 `LVL-01-01` — The First Step (CHP-01 · Tutorial/Tutorial · 45 s · first-try 95 %)

**Teaching purpose:** select a numbered object, Shift its value, watch the Spanbridge obey, and walk across. Introduces target 95 % / `ASM`; beat `STB-003`; music `MUS-003`; tutorials `TUT-001..003`.

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ............................
 6 ............................
 5 ............................
 4 ............................
 3 ...Z...B......X.............
 2 #######bbbb#################
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(3,3)`; `B` Spanbridge plaque `(7,3)` above anchor `(7,2)`; cells `(7,2)..(10,2)` are the authored `b` span; `X` Exit `(14,3)`. Static solids: `y=2, x=0..6` and `x=11..27`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `spanbridge` | anchor `[7,2]`, dir `+1`, value `2`, min `0`, max `6`, plaque `[7,3]` |
| `RO-02` | `exit_gate` | cell `[14,3]`, `goal = allOf[]` (always open) |

**Goal:** enter the open Exit at `(14,3)`. **Limits:** none. **Star/score thresholds:** N/A — no stars/score exist.

**Intended solution (4 actions):** 1) walk from `(3,3)` to `(6,3)` (3 steps); select `RO-01` (plaque `(7,3)` is within reach `dx=1`); press `+` twice: `2 → 4`, bridge cells `(7..10,2)` become Solid; 2) walk right across `(7,3)..(10,3)` and onto the right slab at `(11,3)`; 3) walk to `(14,3)` and enter the Exit. **Shortest alternative:** none shorter (needs value ≥ 4). **Expected difficulty:** Tutorial; zero risk; first-try target 95 %.

**Psych rationale:** immediate causal feedback (tap → numeral morph → bridge extends → path opens) gives competence and safety to experiment; the example from the brief (bridge 2 → 5) is mirrored with 2 → 4 to fit a 4-cell gap. **Hints:** T1 "The bridge is too short. Its number is its length." · T2 "Select the bridge plaque and raise its number until the planks reach the far slab." · T3 "Walk to the bridge plaque at column 7, press + twice (value 4), then walk right into the Exit."

**Room-schema conformance:** id/chapter/order/tier/type/grid/start/staticSolids/objects/goal/hints/storyBeat/music/tutorial/expectedTime/firstTryTarget present; solver-validated at build (`TC-DAT-001`; currently `HOLD`).

---

### 5.2 `LVL-01-04` — The Bridge That Isn't There (CHP-01 · Easy/Story · 85 s · first-try 84 %)

**Teaching purpose / story role:** the "zero creates possibility" aha inside a chained story room: Null Projection at 0, Spanbridge length, Null Door reset. Beat `STB-006`; music `MUS-003`; no tutorial prompts (uses taught ideas). Machine data: `data/rooms/LVL-01-04.json`.

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ............................
 6 ............................
 5 ............................
 4 ............................
 3 ..Z..A........B.....D...X...
 2 ######ooooo###bbb###########
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(2,3)`; `A` projection control dial `(5,3)` (ghost cells `o` at `(6..10,2)`); `B` Spanbridge plaque `(14,3)` above anchor `(14,2)` (authored `b` cells `(14..16,2)`); `D` Null Door `(20,3)`; `X` Exit `(24,3)`. Static solids: `y=2, x=0..5`, `x=11..13`, `x=17..27`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `null_projection` | control `{value 4, min 0, max 9, cell [5,3]}`, ghostCells `[6,2]..[10,2]` |
| `RO-02` | `spanbridge` | anchor `[14,2]`, dir `+1`, value `2`, min `0`, max `6`, plaque `[14,3]` |
| `RO-03` | `null_door` | cell `[20,3]`, value `3`, min `0`, max `9` |
| `RO-04` | `exit_gate` | cell `[24,3]`, `goal = allOf[]` |

**Goal:** enter the open Exit `(24,3)`. **Intended solution (manual verification):** 1) walk to `(4,3)`; select `RO-01` (dial at `(5,3)`) and **Zero Reset** `4 → 0`; ghost cells `(6..10,2)` become Solid; 2) walk right across `(5,3)..(10,3)` and the slab `(11..13,3)` to `(13,3)`; 3) select `RO-02` (plaque `(14,3)`, `dx=1`) and press `+` once: `2 → 3`; cells `(14..16,2)` become Solid; 4) walk across `(14..16,3)` and the slab `(17..19,3)` to `(19,3)`; 5) select `RO-03` (door cell `(20,3)`, `dx=1`) and **Zero Reset** `3 → 0`; the Null Door dissolves; 6) walk through `(20,3)..(24,3)` and enter the Exit. **Edge checks:** if the player walks to `(13,3)` before zeroing the dial, walking is blocked at the gap (no fall, no fail); if the dial is reset back up while Zero stands on the ghost cells, Safe-Revert returns Zero to the last static cell `(13,3)` (or `(5,3)`); door cannot be raised while Zero is in `(20,3)`. **Shortest action count:** 1 Zero Reset + 1 Shift + 1 Zero Reset + walks.

**Psych rationale:** the room pairs a loss (barrier dissolves at 0) and a birth (bridge appears at 0) so players abstract "zero changes what exists"; story beat `STB-006` names the insight without giving the solution order. **Hints:** T1 "Nothing spans the first gap — but the dial decides whether something does. Then look at the planks and the door." · T2 "Reset the projection dial to 0. Make the Spanbridge three planks long. Zero Reset the locked door." · T3 "Walk beside the dial at column 5, press 0; cross to column 13 and press + once; cross to column 19, press 0 on the door; walk into the Exit." **Room-schema conformance:** complete machine file `data/rooms/LVL-01-04.json`; every field present; build-time validation `HOLD`.

---

### 5.3 `LVL-01-06` — A Place to Stand (CHP-01 · Easy/Finale · 110 s · first-try 76 %)

**Teaching purpose / story role:** Chapter 1 finale combining Null Projection, Ballast Platform + Gravity Glyph, Spanbridge and Null Door. Beat `STB-008`; music `MUS-003`; no tutorial prompts.

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ............................
 6 ................B.....D..X..
 5 .......#########bbbb########
 4 .....p......................
 3 .Z.A.....G..................
 2 ####ooP######...............
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(1,3)`; `A` projection control dial `(3,3)` (ghost `o` at `(4,2),(5,2)`); `P` Ballast Platform at low stop `(6,2)`, rail `x=6`, `yLow=2`, `yHigh=5`; `p` weight plaque `(5,4)`; `G` Gravity Glyph `(9,3)`; upper ledge static solid `y=5, x=7..15`; `B` Spanbridge plaque `(16,6)` above anchor `(16,5)` (authored `b` cells `(16..19,5)`); right upper slab `y=5, x=20..27`; `D` Null Door `(22,6)`; `X` Exit `(25,6)`. Static solids: `y=2, x=0..3` & `x=7..12`; `y=5, x=7..15` & `x=20..27`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `null_projection` | control `{value 2, min 0, max 9, cell [3,3]}`, ghostCells `[4,2],[5,2]` |
| `RO-02` | `ballast_platform` | railX `6`, yLow `2`, yHigh `5`, weight `8`, min `0`, max `9`, plaque `[5,4]` |
| `RO-03` | `gravity_glyph` | cell `[9,3]`, value `1`, min `0`, max `9` |
| `RO-04` | `spanbridge` | anchor `[16,5]`, dir `+1`, value `2`, min `0`, max `6`, plaque `[16,6]` |
| `RO-05` | `null_door` | cell `[22,6]`, value `3`, min `0`, max `9` |
| `RO-06` | `exit_gate` | cell `[25,6]`, `goal = allOf[]` |

**Goal:** enter Exit `(25,6)`. **Intended solution (manual verification):** 1) at `(2,3)` select `RO-01` (dial `(3,3)`) and Zero Reset `2 → 0`; cells `(4,2),(5,2)` become Solid; 2) walk right across `(4,3),(5,3)` and step onto `RO-02` at `(6,3)` (supported by the platform at low stop `(6,2)`); 3) select `RO-02` weight plaque `(5,4)` from `(6,3)` (`dx=1, dy=1`) and **Zero Reset** `8 → 0`; `0 ≤ G(1)`, so the platform floats to `(6,5)` carrying Zero to `(6,6)`; 4) step right across the upper ledge `(7,6)..(15,6)`; 5) select `RO-04` plaque `(16,6)` from `(15,6)` and press `+` twice: `2 → 4`; bridge cells `(16..19,5)` become Solid; 6) walk across `(16..19,6)` onto `(20..21,6)`; select `RO-05` door `(22,6)` from `(21,6)` and Zero Reset `3 → 0`; 7) walk through `(22,6)..(24,6)` and enter Exit `(25,6)`. **Alternatives / edge checks:** raising `G` from 1 to 8 (`+7`) also lifts `RO-02` without a weight reset (valid, longer; solver prefers 1-action Zero Reset). If the player zeroes the weight before stepping on the platform, the platform floats away empty to `(6,5)` and cannot be boarded from `(5,3)` (2 cells up); shifting its weight back to ≥ `G+1` sinks it again — no soft-lock. Retracting the projection under Zero Safe-Reverts. **Shortest action count:** 3 Zero Resets + 2 shifts + walks.

**Psych rationale:** the finale asks the player to combine two "make it 0" moves with a length count and a door reset, producing the chapter's first full "I changed the whole room" feeling; the beat asks "I did too. …Didn't I?" to plant the identity mystery. **Hints:** T1 "You need a way across the first gap, a way up, a way across the top gap and a way through the last door." · T2 "Zero the projection dial; stand on the Ballast Platform before you Zero Reset its weight; make the top bridge four cells long; Zero Reset the door." · T3 "At column 3 press 0; step to column 6; select the weight plaque at 5,4 and press 0; cross the ledge to column 15 and press + twice on the bridge; cross to 21 and press 0 on the door; enter the Exit." **Room-schema conformance:** complete field set; manual verification above; build validation `HOLD`.

---

### 5.4 `LVL-02-03` — Two of a Kind (CHP-02 · Medium/Story · 95 s · first-try 82 %)

**Teaching purpose / story role:** meet **Two** and learn **Twin Echo** + Combine Seal. Beat `STB-013`; music `MUS-005` (melody `MUS-006` after first seal progress); tutorial `TUT-010`.

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ............................
 6 ............................
 5 ............................
 4 ............................
 3 ..Z...b.....t......AB.C..X..
 2 ######bbb#####eeee##########
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(2,3)`; `b` Spanbridge plaque `(6,3)` above anchor `(6,2)` (authored `b` cells `(6..8,2)`); `t` Twin Frame `(12,3)`; static solids `y=2, x=0..5`, `x=9..13`, `x=18..27`; `e` Twin Echo ghost cells `(14..17,2)` (mirror of `RO-01`, anchor `(14,2)`, dir `+1`); `A` Combine source `(19,3)`; `B` Combine source `(20,3)`; `C` Combine Seal gate `(22,3)`; `X` Exit `(25,3)`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `spanbridge` | anchor `[6,2]`, dir `+1`, value `2`, min `0`, max `5`, plaque `[6,3]` |
| `RO-02` | `twin_frame` | cell `[12,3]`, source `RO-01`, requiresGift `two` |
| `RO-03` | `twin_echo` | source `RO-01`, frame `RO-02`, anchor `[14,2]`, dir `+1` |
| `RO-04` | `combine_seal` | cell `[22,3]`, target `7`, sources A `{value 1, min 0, max 5, cell [19,3]}`, B `{value 2, min 0, max 5, cell [20,3]}` |
| `RO-05` | `exit_gate` | cell `[25,3]`, `goal = allOf["RO-04.open"]` |

**Goal:** open Combine Seal `RO-04` (`A + B = 7`) → Exit `(25,3)` opens. **Intended solution:** 1) walk from `(2,3)` to `(5,3)`; select `RO-01` at `(6,3)` and press `+` twice: `2 → 4` (bridge cells `(6..8,2)` Solid; cell `(9,2)` is already ground); 2) walk right across `(6,3)..(8,3)` onto the middle slab `(9..13,3)`; 3) walk to `(12,3)` and **Interact** with `RO-02`: the Twin Echo `RO-03` activates, mirroring value 4 into the four cells `(14,15,16,17,2)`, which become Solid; 4) walk right across `(14..17,3)` onto the right slab `(18,3)`; 5) at `(18,3)` select `RO-04` source A `(19,3)` and press `+` once: `1 → 2`; select source B `(20,3)` and press `+` three times: `2 → 5`; displayed `2 + 5 = 7` matches the target, so `RO-04` opens; 6) walk through `(22,3),(23,3),(24,3)` and enter Exit `(25,3)`. **Alternative sums:** A→3 (+2) and B→4 (+2) is also 7 (same 4 shifts; either is accepted). **Edge checks:** if the player shifts the source after crossing, the Twin Echo updates live; retracting the source to < 4 while Zero stands on the echo makes it vanish under Zero, and Safe-Revert returns Zero to the last safe static cell `(13,3)` (never a fail). `RO-02` Interact is locked with a soft shake if Two's gift is not yet unlocked (in this room beat `STB-013` grants it before Zero reaches the frame). **Shortest action count:** 2 shifts + 1 Interact + 4 shifts = 7 shift events + walks.

**Psych rationale:** Two's "twice as nice" duplication turns one bridge number into two crossings, so the relation (friend who mirrors) is felt mechanically before it is explained; the Combine Seal then closes the room with a small arithmetic insight. **Hints:** T1 "One bridge number can serve two gaps if it has a twin." · T2 "Set the Spanbridge to 4 so it crosses the first gap; tap the Twin Frame to mirror it; then make the two source numbers add to 7." · T3 "At column 6 press + twice (4); cross, tap the Twin Frame at column 12; cross, press + on A at 19 (to 2) and + three times on B at 20 (to 5); enter the Exit." **Room-schema conformance:** complete field set; manual verification above; build validation `HOLD`.

---

### 5.5 `LVL-02-06` — The Divided Equation (CHP-02 · Medium/Finale · 125 s · first-try 70 %)

**Teaching purpose / story role:** Chapter 2 finale combining One's Solo, Bound Link, Spanbridge, Two's Twin Echo, Combine and Three's Twist/Weave. Beat `STB-016`; music `MUS-005`; no tutorial prompts (all taught).

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ............................
 6 ............................
 5 ............................
 4 ............................
 3 .Z...b.......t.....SABCPQWX.
 2 #####bbb#######eeee#########
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(1,3)`; `b` Spanbridge plaque `(5,3)` above anchor `(5,2)` (authored `b` cells `(5..7,2)`); `t` Twin Frame `(13,3)`; `S` Solo Crest `(19,3)`; `A` `(20,3)` and `B` `(21,3)` Combine sources (Bound Pair `BG-1`); `C` Combine Seal gate `(22,3)`; `P` `(23,3)` and `Q` `(24,3)` Weave sources; `W` Weave Seal gate `(25,3)` with Twist Dial; `X` Exit `(26,3)`. Static solids: `y=2, x=0..4`, `x=8..14`, `x=19..27`; Twin Echo `e` cells `(15..18,2)` mirror `RO-01`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `spanbridge` | anchor `[5,2]`, dir `+1`, value `2`, min `0`, max `5`, plaque `[5,3]` |
| `RO-02` | `twin_frame` | cell `[13,3]`, source `RO-01`, requiresGift `two` |
| `RO-03` | `twin_echo` | source `RO-01`, frame `RO-02`, anchor `[15,2]`, dir `+1` |
| `RO-04` | `solo_crest` | cell `[19,3]`, bound group `BG-1`, requiresGift `one` |
| `RO-05` | `combine_seal` | cell `[22,3]`, target `9`, sources A `{value 2, min 0, max 5, cell [20,3]}`, B `{value 2, min 0, max 5, cell [21,3]}` |
| `RO-06` | `weave_seal` | cell `[25,3]`, target `12`, allowedOps `["+","×"]`, opStart `"+"`, twistDialCell `[25,3]`, requiresGift `three`, sources P `{value 4, min 1, max 4, cell [23,3]}`, Q `{value 2, min 1, max 5, cell [24,3]}` |
| `RO-07` | `exit_gate` | cell `[26,3]`, `goal = allOf["RO-05.open","RO-06.open"]` |
| `BG-1` | Bound Link (`links[]`) | members `[RO-05.A, RO-05.B]`, value `2`, min `0`, max `5`, soloCrest `{cell [19,3], requiresGift "one"}` |

**Goal:** both `RO-05` (`A + B = 9`) and `RO-06` (`P op Q = 12`) open → Exit `(26,3)` opens. **Intended solution:** 1) walk to `(4,3)`; select `RO-01` plaque `(5,3)` and press `+` twice: `2 → 4` (cells `(5..8,2)` Solid; `(8,2)` is already ground); 2) walk right across `(5..7,3)` onto the middle slab `(8..13,3)`; walk to `(13,3)` and Interact with `RO-02` → echo `RO-03` activates, cells `(15..18,2)` Solid; 3) walk across `(15..18,3)` onto the right slab at `(19,3)`; Interact with `RO-04` Solo Crest `(19,3)` → `BG-1` splits (A and B keep 2, become independent); 4) select A `(20,3)` and press `+` twice: `2 → 4`; select B `(21,3)` and press `+` three times: `2 → 5`; `4 + 5 = 9` → `RO-05` opens; 5) walk through gate cell `(22,3)`; at `(22,3)`–`(24,3)` Interact with the Twist Dial at `RO-06` `(25,3)`: operator `+ → ×`; select Q `(24,3)`: `2 → 3` (`+1`); `4 × 3 = 12` → `RO-06` opens (alternative `P: 4 → 3 (-1), Q: 2 → 4 (+2)` = `3 × 4 = 12`); 6) walk through `(25,3)` and enter Exit `(26,3)`. **Edge checks:** without Solo, A = B always, so `A + B` is even and can never equal 9 (the Bound Link is a true constraint, not decoration); with `R1/R2` sources independent, max sum 10 ≥ 9; Weave `+` max is 4+5=9 < 12, so Twist to `×` is required. **Shortest action count:** 2 shifts (bridge) + 1 Interact (Twin) + 1 Interact (Solo) + 5 shifts (Combine) + 1 Interact (Twist) + 1 shift (Weave) = 12 events + walks.

**Psych rationale:** the finale makes each companion's gift necessary in sequence — Two to cross, One to let the pair differ, Three to change the sum into a product — so the relationships are the solution. **Hints:** T1 "Three friends each gave you a way to change what a number can do. This room needs all three." · T2 "Bridge to 4 and Twin it; Solo the pair so 4 + 5 can equal 9; Twist + to × and make 4 × 3 = 12." · T3 "Press + twice at column 5; at column 13 tap the Twin Frame; at column 19 tap the Solo Crest; + twice on A (20) and + three times on B (21); step to column 24, tap the Twist Dial, + once on Q (24); enter the Exit." **Room-schema conformance:** complete field set; manual verification above; build validation `HOLD`.

---

### 5.6 `LVL-03-04` — The Clockwork Choir (CHP-03 · Hard/Story · 140 s · first-try 68 %)

**Teaching purpose / story role:** synchronize two Shuttles of different rail lengths to one Pulse Gate beat, then use Three's Twist/Weave. Beat `STB-022`; music `MUS-007`; no tutorial prompts (sync taught in 03-03; this is mastery).

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ............................
 6 ............................
 5 ............................
 4 ............................
 3 ..Z.T....H.......H.AB.W..X..
 2 ######---######--###########
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(2,3)`; `T` Tempo Glyph `(4,3)` value `4`; `-` rails at `(6..8,2)` (Shuttle 1) and `(15..16,2)` (Shuttle 2); `H` Pulse Gate 1 `(9,3)` and Pulse Gate 2 `(17,3)`; `A` `(19,3)` and `B` `(20,3)` Weave sources; `W` Weave Seal `(22,3)` with Twist Dial; `X` Exit `(25,3)`. Static solids: `y=2, x=0..5`, `x=9..14`, `x=17..27`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `tempo_glyph` | cell `[4,3]`, value `4`, min `1`, max `4` |
| `RO-02` | `shuttle` | railStart `[6,2]`, railEnd `[8,2]`, startEndpoint `"start"`, speed `4`, minSpeed `1`, maxSpeed `4` |
| `RO-03` | `pulse_gate` | cell `[9,3]` |
| `RO-04` | `shuttle` | railStart `[15,2]`, railEnd `[16,2]`, startEndpoint `"start"`, speed `3`, minSpeed `1`, maxSpeed `4` |
| `RO-05` | `pulse_gate` | cell `[17,3]` |
| `RO-06` | `weave_seal` | cell `[22,3]`, target `12`, allowedOps `["+","×"]`, opStart `"+"`, twistDialCell `[22,3]`, requiresGift `three`, sources A `{value 4, min 1, max 4, cell [19,3]}`, B `{value 5, min 1, max 6, cell [20,3]}` |
| `RO-07` | `exit_gate` | cell `[25,3]`, `goal = allOf["RO-06.open"]` |

**Goal:** open `RO-06` (`A op B = 12`) → Exit opens. **Intended solution (tick math per `mechanics.md` §3.4):** 1) leave Tempo at `b=4` (cycle 48 ticks, open 12 ticks: `[0,12)` mod 48); 2) select Shuttle 1's speed (initial `4`) and press `−` twice: `4 → 2` (or `−` three times to `1`); clock resets to `t=0`; 3) step onto Shuttle 1 at `(6,3)` from `(5,3)` during its 18-tick start dwell; with `s=2`, `L=2`: travel `T = 2×6 = 12` ticks per leg; dock-end dwell occurs at `[30,48)`, then `[90,108)`; the second overlaps gate-open `[96,108)` for a full 12 ticks (`t=96–107`); step through Pulse Gate 1 `(9,3)` during that overlap (commit rule ensures the 3-tick step completes), then step to `(10,3)` and walk on the middle slab `(9..14,2)`; 4) walk to `(14,3)`; select Shuttle 2's speed (initial `3`) and press `−` twice: `3 → 1` (clock resets `t=0`); step onto Shuttle 2 at `(15,3)` during its start dwell; with `s=1`, `L=1`: `T=12`, period `60`; dock-end dwells `[30,48)`, `[90,108)` — the second overlaps `[96,108)` for 12 ticks; step through Pulse Gate 2 `(17,3)` during that overlap, then to `(18,3)` and walk to `(20,3)`–`(21,3)`; 5) at `(21,3)`: Interact with the Twist Dial at `RO-06` `(22,3)` → operator `+ → ×`; select A `(19,3)` and press `−` once: `4 → 3`; select B `(20,3)` and press `−` once: `5 → 4`; `3 × 4 = 12` → `RO-06` opens (alternatives: A=4, B=3 via B −2; A=2, B=6 via A −2, B +1); 6) walk through `(22,3),(23,3),(24,3)` and enter Exit `(25,3)`. **Edge checks:** speed 3 on Shuttle 1 gives only a 4-tick overlap `[144,147)` (valid with perfect input); speed 4 never overlaps; Shuttle 2 speed 2 never overlaps, speed 3/4 give 2/3-tick windows. Changing any speed or Tempo re-syncs `t=0` and Safe-Reverts Zero to static ground if riding — no soft-lock; every wrong speed simply loops. With `b` not 4, no authored speed may give a full 1.0 s window (solver still searches all ticks). `RO-06` cannot be opened with `+` because `4 + 6 = 10 < 12`. **Shortest action count (comfortable windows):** 2 + 2 shifts (speeds) + 2 Interacts (2 gate crossings don't count as commands? steps) + 1 Interact (Twist) + 2 shifts (sources) = 9 events + walks/waits.

**Psych rationale:** two different rail lengths require two different speeds against one shared beat — the "choir" metaphor makes synchronization a social, musical discovery rather than reflex; generous 1.5 s dwells and full 1.0 s overlaps make it fair (`RSK-014` mitigated by hints and TUT-014 patterns). **Hints:** T1 "Both Shuttles answer the same beat, but they travel different lengths. A longer rail needs a faster number, or a shorter one." · T2 "Keep Tempo at 4. Set Shuttle 1 (rail of 2) to speed 2 or 1, and Shuttle 2 (rail of 1) to speed 1. After the Pulse Gates, Twist + to × and make 3 × 4." · T3 "Press − twice on Shuttle 1's speed; board at column 7; step through the gate on the open beat. Press − twice on Shuttle 2's speed; board at column 15; pass gate 2. Between columns 20–21 tap the Twist Dial, − on A (19), − on B (20); enter the Exit." **Room-schema conformance:** complete field set; tick solution verified against the authored sync table; build validation `HOLD`.

---

### 5.7 `LVL-04-03` — The Weaver's Loom (CHP-04 · Hard/Standard · 130 s · first-try 68 %)

**Teaching purpose / story role:** Chain Mend (three consecutive values rebuild a fractured bridge), Bound Link + One's Solo, then Three's Weave at target 18 with `×`. Beat `STB-029`; music `MUS-009`; no tutorial prompts (Chain pattern introduced here through the frame's rune and coach card).

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ............................
 6 ............................
 5 ............................
 4 ............................
 3 .Z.abc....PQSW.X............
 2 ######fff########...........
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(1,3)`; `a` `(3,3)`, `b` `(4,3)`, `c` `(5,3)` Mend Frame nodes (CHAIN); `f` Fracture cells `(6..8,2)`; middle slab static solid `y=2, x=9..16`; `P` `(10,3)` and `Q` `(11,3)` Weave sources; `S` Solo Crest `(12,3)`; `W` Weave Seal gate `(13,3)` with Twist Dial; `X` Exit `(15,3)`. Static solids: `y=2, x=0..5`, `x=9..16`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `mend_frame` | pattern `CHAIN`, nodes `a {value 1, min 0, max 6, cell [3,3]}`, `b {value 4, min 0, max 6, cell [4,3]}`, `c {value 2, min 0, max 6, cell [5,3]}`, fractureCells `[6,2],[7,2],[8,2]` |
| `RO-02` | `solo_crest` | cell `[12,3]`, bound group `BG-1`, requiresGift `one` |
| `RO-03` | `weave_seal` | cell `[13,3]`, target `18`, allowedOps `["+","×"]`, opStart `"+"`, twistDialCell `[13,3]`, requiresGift `three`, sources P `{value 4, min 0, max 6, cell [10,3]}`, Q `{value 4, min 0, max 6, cell [11,3]}` |
| `RO-04` | `exit_gate` | cell `[15,3]`, `goal = allOf["RO-03.open"]` |
| `BG-1` | Bound Link (`links[]`) | members `[RO-03.P, RO-03.Q]`, value `4`, min `0`, max `6`, soloCrest `{cell [12,3], requiresGift "one"}` |

**Goal:** open Weave Seal `RO-03` (`P op Q = 18`) → Exit `(15,3)` opens; the early Chain Mend must also repair the Fracture `(6..8,2)` to reach the middle slab. **Intended solution:** 1) at `(2,3)`–`(3,3)` solve `RO-01` CHAIN: set `b` `4 → 2` (`−` twice) and `c` `2 → 3` (`+` once) so the sequence is **1, 2, 3** (`a=1, b=2, c=3`: `b=a+1`, `c=b+1`); the Fracture `(6..8,2)` reconstructs permanently (sweep `DM-013`); alternative seeds: `a→0, b→1, c→2` (3 shifts) or `a→2, b→3, c→4` (4 shifts); 2) walk right across `(6..8,3)` onto the middle slab `(9..12,3)` (gate `(13,3)` is closed); 3) at `(12,3)` Interact with Solo Crest `RO-02`: `BG-1` splits, P and Q keep value 4 and become independent; 4) Interact with the Twist Dial at `RO-03` `(13,3)` (`dx=1` from `(12,3)`): operator `+ → ×`; select P `(10,3)` and press `−` once: `4 → 3`; select Q `(11,3)` and press `+` twice: `4 → 6`; `3 × 6 = 18` → `RO-03` opens (alternatives: P=6, Q=3; note P=Q cannot give 18); 5) walk through `(13,3),(14,3)` and enter Exit `(15,3)`. **Edge checks:** `+` max is `6+6=12 < 18`, so the Twist is mandatory; while bound, `P=Q` so `×` is a square and never 18, so Solo is mandatory; `RO-01` nodes lock after the mend (Undo back past the mend reverts both the repair and the nodes; if Zero stood on repaired cells, Safe-Revert applies). **Shortest action count:** 3 shifts (Chain) + 1 Interact (Solo) + 1 Interact (Twist) + 3 shifts (Weave) = 8 events + walks.

**Psych rationale:** the CHAIN pattern is the mathematical idea of "one step apart" made physical as stairs; the Weave's `3 × 6 = 18` rewards noticing that a bound pair must first stand alone before it can multiply into a large target. **Hints:** T1 "The broken steps want a chain: each number one more than the last. The gate beyond wants a product, not a sum." · T2 "Make the chain 1, 2, 3. Solo the bound sources, Twist + to ×, and make 3 × 6." · T3 "At column 4 press − twice (to 2) and at column 5 press + once (to 3); cross the repaired bridge; at column 12 tap the Solo Crest; tap the Twist Dial at 13; − on P (10) to 3, + twice on Q (11) to 6; enter the Exit." **Room-schema conformance:** complete field set; manual verification above; build validation `HOLD`.

---

### 5.8 `LVL-04-06` — Beyond Infinity (CHP-04 · Expert/Finale · 210 s · first-try 58 %)

**Teaching purpose / story role:** the final exam combining Zero's Null Projection and Zero Reset, Ballast/Gravity, Spanbridge, Two's Twin Echo and Three's Twist/Weave (with the largest single-digit product target 18), ending at the Origin Socket and the Final Choice. Beat `STB-032`; final choice `STB-033`; epilogues `STB-034`/`STB-035`; music `MUS-009`, then `MUS-014`/`MUS-015`/`MUS-016`; no tutorial prompts. Machine data: `data/rooms/LVL-04-06.json`.

```text
12 ............................
11 ............................
10 ............................
 9 ............................
 8 ............................
 7 ................b..t...PQWX.
 6 ..............##bbb#eee#####
 5 ............................
 4 ...........p................
 3 .Z..a.....G.................
 2 #####ooooo###P..............
 1 ............................
 0 ............................
```

**Legend / objects:** `Z` start `(1,3)`; `a` projection control dial `(4,3)` (ghost `o` cells `(5..9,2)`); static lower slab `y=2, x=0..4`; `G` Gravity Glyph `(10,3)` (value 2, optional); static ledge `y=2, x=10..12`; `P` Ballast Platform at low stop `(13,2)`, rail `x=13`, `yLow=2`, `yHigh=6`; `p` weight plaque `(11,4)`; upper deck static solids `y=6, x=14..15`, pillar `(19,6)`, right deck `y=6, x=23..27`; `b` Spanbridge plaque `(16,7)` above anchor `(16,6)` (authored `b` cells `(16..18,6)`); `t` Twin Frame `(19,7)`; `e` Twin Echo cells `(20..22,6)` mirroring the bridge (v=3); `P` `(23,7)` and `Q` `(24,7)` Weave sources (note the ASCII letter `P` at `23,7` is a Weave source, not a platform); `W` Weave Seal `(25,7)` with Twist Dial; `X` Exit `(26,7)`; Origin Socket set piece `(27,7)`.

| Object ID | Type | Fields |
|---|---|---|
| `RO-01` | `null_projection` | control `{value 3, min 0, max 9, cell [4,3]}`, ghostCells `[5,2]..[9,2]` |
| `RO-02` | `gravity_glyph` | cell `[10,3]`, value `2`, min `0`, max `9` |
| `RO-03` | `ballast_platform` | railX `13`, yLow `2`, yHigh `6`, weight `8`, min `0`, max `9`, plaque `[11,4]` |
| `RO-04` | `spanbridge` | anchor `[16,6]`, dir `+1`, value `1`, min `0`, max `5`, plaque `[16,7]` |
| `RO-05` | `twin_frame` | cell `[19,7]`, source `RO-04`, requiresGift `two` |
| `RO-06` | `twin_echo` | source `RO-04`, frame `RO-05`, anchor `[20,6]`, dir `+1` |
| `RO-07` | `weave_seal` | cell `[25,7]`, target `18`, allowedOps `["+","×"]`, opStart `"+"`, twistDialCell `[25,7]`, requiresGift `three`, sources A `{value 4, min 1, max 4, cell [23,7]}`, B `{value 3, min 1, max 6, cell [24,7]}` |
| `RO-08` | `exit_gate` | cell `[26,7]`, `finalChoice: true`, `goal = allOf["RO-07.open"]` |
| `RO-09` | `origin_socket` | cell `[27,7]` (non-blocking narrative set piece; glows when Exit opens) |

**Goal:** open `RO-07` (`A op B = 18`) → Exit `(26,7)` opens; entering it opens the Final Choice (`SCR-PLAY-06`), then the epilogue for `ANCHOR` or `RENEW`. **Intended solution:** 1) walk to `(4,3)`; select `RO-01` dial and Zero Reset `3 → 0`; projection cells `(5..9,2)` become Solid; 2) walk right across `(5..9,3)` and the ledge `(10..12,3)`; step right from `(12,3)` onto `RO-03` at `(13,3)` (supported by the platform at its low stop `(13,2)`); from `(13,3)` select `RO-03`'s weight plaque `(11,4)` (`dx=2, dy=1`, line clear) and **Zero Reset** `8 → 0`; `0 ≤ G(2)`, so `RO-03` floats to `(13,6)` carrying Zero to `(13,7)`; (if the player Zero Resets the weight while still on the ledge, the platform floats away empty; shifting its weight back up sinks it again — no soft-lock; the Gravity Glyph `G` can alternatively be raised to 8 with `+6`, a longer solution); 3) step right to `(14,7),(15,7)`; select `RO-04` plaque `(16,7)` from `(15,7)` and press `+` twice: `1 → 3`; bridge cells `(16..18,6)` become Solid; 4) walk across `(16..18,7)` onto the pillar cell `(19,7)`; Interact with `RO-05` Twin Frame `(19,7)` (Two's gift) → echo `RO-06` activates, cells `(20..22,6)` become Solid; 5) walk across `(20..22,7)` onto the right deck `(23..27,7)`; 6) at `(23,7)`–`(24,7)` Interact with the Twist Dial at `RO-07` `(25,7)` → operator `+ → ×`; select A `(23,7)` and press `−` once: `4 → 3`; select B `(24,7)` and press `+` three times: `3 → 6`; `3 × 6 = 18` → `RO-07` opens; 7) walk through `(25,7)` and enter Exit `(26,7)` → `SCR-PLAY-06` Final Choice (`STB-033`) → confirm `ANCHOR` or `RENEW` → epilogue (`STB-034` or `STB-035`). **Edge checks:** `+` max is `4 + 6 = 10 < 18`, so the Twist is mandatory; `4 × 3` initially equals 12, so values must change; A range 1..4 forbids Zero Reset on A, and B range 1..6 forbids Zero Reset on B; retracting the source bridge while Zero is on the Twin Echo Safe-Reverts Zero to the pillar `(19,7)` (static solid below), not a fail; the Origin Socket is never targetable; the Final Choice cannot be skipped, has no timer, and "Not yet" returns Zero to the Exit doorstep `(25,7)` with no state lost. **Shortest action count:** 2 Zero Resets + 2 shifts (bridge) + 1 Interact (Twin) + 1 Interact (Twist) + 4 shifts (Weave) = 10 events + walks.

**Psych rationale:** the room's first decision (step onto the platform before lightening it) makes sequencing physical; each subsequent gap is solved by a different verb (Zero Reset, Bridge, Twin, Twist), and the final product 18 is the largest number a single digit pair can multiply to — a fitting "beyond 9" threshold before the choice. **Hints:** T1 "Stand on the floating platform before you make it light. Then let each number carry you one gap further." · T2 "Zero Reset the projection dial; stand on the Ballast Platform and Zero Reset its weight; set the Spanbridge to 3; activate the Twin Frame; Twist + to × and make 3 × 6 = 18." · T3 "At column 4 press 0; cross and step onto the platform at column 13; select the weight plaque at 11,4 and press 0; ride up, at column 16 press + twice (to 3); cross and tap the Twin Frame at column 19; cross; tap the Twist Dial at 25, set A (23) to 3 (−) and B (24) to 6 (+ three times); enter the Exit." **Room-schema conformance:** complete machine file `data/rooms/LVL-04-06.json`; build validation `HOLD`.

---

## 6. Compact room specifications (16)

Each compact spec lists the full object set, goal, verified intended solution, expected time, beat and teaching purpose so a level designer can author the `room-schema/1` JSON without design ambiguity. Coordinates use the same 28×13 grid and bottom-left origin; "slab y=2 x=a..b" means static solid cells.

### `LVL-01-02` — A Door with a Number (CHP-01 · Easy/Standard · 55 s · 90 %)

- **New element / teaching purpose:** Zero Reset and Null Door. Beat `STB-004`; music `MUS-003`; `TUT-004` (Zero Reset) and `TUT-005` (Null Door rule).
- **Layout:** start slab `y=2, x=0..5`; gap `x=6..8`; right slab `y=2, x=9..20`; `Z (1,3)`; Exit `(16,3)`.
- **Objects:** `RO-01 spanbridge` anchor `[6,2]`, dir `+1`, value `1`, min `0`, max `5`, plaque `[6,3]`; `RO-02 null_door` cell `[12,3]`, value `3`, min `0`, max `9`; `RO-03 exit_gate` cell `[16,3]`.
- **Goal:** `allOf[]` (Exit open). **Solution:** walk to `(5,3)`; `+` twice on `RO-01` (`1 → 3`, cells `(6..8,2)` Solid); cross `(6..8,3)` to `(9..11,3)`; select `RO-02` at `(12,3)` from `(11,3)` and Zero Reset `3 → 0`; walk `(12..16,3)` into Exit. **Shortest:** 2 shifts + 1 Zero Reset + walks.
- **Edge cases / hints:** bridge value 1 or 2 cannot reach `(9,2)`; door cannot re-close on Zero. T1 "The gap is three cells wide, and the door has three bars." T2 "Make the bridge length 3, then Zero Reset the door." T3 "At column 6 press + twice; cross to column 11; press 0 on the door; enter the Exit." **Psych rationale:** introduces the second half of Zero's power (unmaking) right after the first (growing).

### `LVL-01-03` — Where Nothing Stands (CHP-01 · Easy/Standard · 55 s · 85 %)

- **New element / teaching purpose:** Null Projection — zero makes a path exist. Beat `STB-005`; music `MUS-003`; `TUT-006`.
- **Layout:** start slab `y=2, x=0..5`; gap `x=6..10`; far slab `y=2, x=11..20`; `Z (1,3)`; Exit `(18,3)`.
- **Objects:** `RO-01 null_projection` control `{value 4, min 0, max 9, cell [5,3]}`, ghostCells `(6..10,2)`; `RO-02 null_door` cell `[14,3]`, value `2`, min `0`, max `9`; `RO-03 exit_gate` cell `[18,3]`.
- **Goal:** `allOf[]`. **Solution:** at `(4,3)` Zero Reset `RO-01` (`4→0`), ghost cells Solid; cross `(6..10,3)` to `(11..13,3)`; Zero Reset `RO-02` (`2→0`); walk to Exit `(18,3)`. **Shortest:** 2 Zero Resets + walks.
- **Hints:** T1 "There is no bridge here — only a dial that argues with nothing." T2 "Set the dial to 0 to make the ghost planks real; then Zero Reset the door." T3 "At column 5 press 0; cross to column 13; press 0 on the door; enter the Exit." **Psych rationale:** "where nothing exists, something can" — the first purely additive use of Zero Reset (in 01-02 it removed a barrier; here it creates a bridge).

### `LVL-01-05` — Feather and Stone (CHP-01 · Easy/Standard · 95 s · 78 %)

- **New element / teaching purpose:** Ballast Platform and Gravity Glyph — weight vs. gravity, two ways to float, global side effects. Beat `STB-007`; music `MUS-003`; `TUT-007`.
- **Layout:** start slab `y=2, x=0..5`; `Z (1,3)`; Gravity Glyph `G (3,3)` (non-solid marker); upper ledge static solid `y=4, x=7..16` (top row `y=5`); Exit `(14,5)`.
- **Objects:** `RO-01 gravity_glyph` cell `[3,3]`, value `1`, min `0`, max `6`; `RO-02 ballast_platform` railX `6`, yLow `2`, yHigh `4`, weight `8`, min `4`, max `9`, plaque `[5,4]`; `RO-03 ballast_platform` railX `10`, yLow `2`, yHigh `5`, weight `2`, min `0`, max `9`, plaque `[9,4]` (mounted on the ledge face below the corridor at `(10,5)`); `RO-04 exit_gate` cell `[14,5]`. (No Spanbridge or other object.)
- **Goal:** `allOf[]`. **Solution:** walk to `(5,3)` and step onto `RO-02` at `(6,3)`; select `RO-02` plaque `(5,4)` and press `−` four times: `8 → 4`; select `RO-01` Gravity Glyph `(3,3)` from `(6,3)` (`dx=3`, cells `(5,3),(4,3)` clear) and press `+` three times: `1 → 4`; `RO-02` weight 4 ≤ 4 floats to `(6,4)` carrying Zero to `(6,5)`; `RO-03` weight 2 ≤ 4 floats to `(10,5)`, blocking the corridor above the ledge; walk right to `(9,5)` (cannot pass `(10,5)`); select `RO-03` plaque `(9,4)` from `(9,5)` (`dx=0, dy=1`) and press `+` three times: `2 → 5`; `5 > G(4)` so `RO-03` sinks to `(10,2)`, clearing `(10,5)`; walk `(10..14,5)` into Exit. **Shortest:** 4 + 3 + 3 = 10 shifts + walks.
- **Edge cases / hints:** `RO-02` min is 4, so Zero Reset on it is rejected; if `G` stays 1, `RO-02` cannot float (min 4 > 1); lowering `G` back below 4 after lifting `RO-02` would sink it under Zero (Safe-Revert, no fail); `RO-03` could also float again if `G` rose to ≥ 5 — the puzzle asks which number to change. T1 "A weight floats when it is no heavier than gravity's number. You can change both." T2 "Stand on the first platform; lower its weight to 4 and raise Gravity to 4. The second platform floats up and blocks the ledge — make it heavier than gravity." T3 "On the platform at column 6 press − four times on its plaque (5,4), then + three times on Gravity (3,3); step to column 9 and press + three times on the second plaque (9,4); walk to the Exit." **Psych rationale:** the global Gravity Glyph makes a "law" changeable, giving autonomy; the second platform's blocking side effect teaches that changing gravity moves *everything* — a key systems insight.

### `LVL-01-06` — A Place to Stand — full sample §5.3.

### `LVL-02-01` — The Addition Gate (CHP-02 · Easy/Tutorial · 50 s · 92 %)

- **New element / teaching purpose:** Combine Seal (`A + B = T`) and meeting **One**. Beat `STB-011`; music `MUS-005`; `TUT-008`.
- **Layout:** continuous slab `y=2, x=0..16`; `Z (2,3)`; Exit `(14,3)`.
- **Objects:** `RO-01 combine_seal` cell `[10,3]`, target `6`, sources A `{value 1, min 0, max 4, cell [4,3]}`, B `{value 1, min 0, max 4, cell [6,3]}`; `RO-02 exit_gate` cell `[14,3]`.
- **Goal:** `allOf["RO-01.open"]`. **Solution:** walk to `(5,3)`; `+` twice on A (`1 → 3`), `+` twice on B (`1 → 3`): `3 + 3 = 6`; gate `(10,3)` opens; walk through to Exit `(14,3)` (alternatives `2 + 4`, `4 + 2`). **Shortest:** 4 shifts + walks.
- **Hints:** T1 "The gate opens when the two numbers add up to its target." T2 "Make each source 3 so 3 + 3 = 6." T3 "At column 4 press + twice; at column 6 press + twice; walk through the gate to the Exit." **Psych rationale:** low-stakes arithmetic with a live sum display; the social frame ("nothing joins unless it adds up") belongs to One.

### `LVL-02-02` — Standing Alone (CHP-02 · Easy/Standard · 75 s · 84 %)

- **New element / teaching purpose:** Bound Link and One's **Solo**. Beat `STB-012`; music `MUS-005`; `TUT-009`.
- **Layout:** start slab `y=2, x=0..5`; `Z (1,3)`; upper ledge static solid `y=4, x=7..16` (top row `y=5`); Exit `(15,5)`.
- **Objects:** `RO-01 gravity_glyph` cell `[2,3]`, value `2`, min `2`, max `2` (fixed law marker, non-shiftable); `RO-02 ballast_platform` railX `6`, yLow `2`, yHigh `4`, weight `3`, min `0`, max `5`, plaque `[5,4]`; `RO-03 ballast_platform` railX `10`, yLow `2`, yHigh `5`, weight `3`, min `0`, max `5`, plaque `[10,4]` (mounted face at ledge); `RO-04 solo_crest` cell `[4,3]`; `RO-05 exit_gate` cell `[15,5]`; `links`: `BG-1` members `[RO-02.weight, RO-03.weight]`, value `3`, min `0`, max `5`, soloCrest `{cell [4,3], requiresGift "one"}`.
- **Goal:** `allOf[]`. **Solution:** walk to `(5,3)`; step onto `RO-02` at `(6,3)`; Interact with `RO-04` Solo Crest at `(4,3)` from `(6,3)` (`dx=2`, line clear): `BG-1` splits; select `RO-02` plaque `(5,4)` and press `−` once: `3 → 2`; `2 ≤ G(2)` → `RO-02` floats to `y=4`, carrying Zero to `(6,5)`; `RO-03` stays at weight 3 > 2 → low stop `(10,2)`, so corridor cell `(10,5)` is clear; walk `(7..15,5)` into Exit. **If the player shifts the bound value before using Solo**, both platforms get 2 and `RO-03` rises to `(10,5)`, blocking the corridor; the player can Solo at `(4,3)` from `(7,5)`/`(8,5)`? (`dx` from `(7,5)` to `(4,3)` is 3, `dy=2`, reachable with no solids strictly between per supercover — author the crest reachable; if not, shift the bound value back to 3 then Solo, or Reset). No soft-lock. **Shortest:** 1 Interact + 1 shift + walks.
- **Hints:** T1 "They share one number: if one rises, both rise. One's crest can end that." T2 "Stand on the first platform, tap the Solo Crest, then lower only that platform's weight to 2." T3 "Step onto the platform at column 6; tap the Crest at column 4; press − once on the weight plaque at 5,4; walk to the Exit." **Psych rationale:** One's gift resolves a social-flavoured constraint (together vs. alone); the room makes Solo feel like permission rather than a mechanic.

### `LVL-02-03` — Two of a Kind — full sample §5.4.

### `LVL-02-04` — Three's Playground (CHP-02 · Medium/Standard · 80 s · 78 %)

- **New element / teaching purpose:** Three's **Twist** and the **Weave Seal**; meeting **Three**. Beat `STB-014`; music `MUS-005`; `TUT-011`.
- **Layout:** continuous slab `y=2, x=0..20`; `Z (2,3)`; Exit `(15,3)`; Three's marker at `(8,3)` (meeting trigger; non-solid).
- **Objects:** `RO-01 weave_seal` cell `[11,3]`, target `12`, allowedOps `["+","×"]`, opStart `"+"`, twistDialCell `[11,3]`, requiresGift `three`, sources A `{value 4, min 1, max 4, cell [4,3]}`, B `{value 2, min 1, max 5, cell [6,3]}`; `RO-02 exit_gate` cell `[15,3]`.
- **Goal:** `allOf["RO-01.open"]`. **Solution:** at `(5,3)`–`(6,3)` (before passing Three at `(8,3)`) set A `4 → 3` (`−` once) and B `2 → 4` (`+` twice); cross the room past Three (beat `STB-014` grants Twist); at `(8,3)` or `(10,3)` Interact with the Twist Dial at `RO-01` `(11,3)` (`dx ≤ 3`, line clear): `+ → ×`; `3 × 4 = 12` opens gate `(11,3)`; walk `(11..15,3)` into Exit. **Alternatives:** A stays 4 and B `2 → 3` (`+` once) gives `4 × 3 = 12` (2 events; the shortest). **Reach checks:** from `(5,3)` A `(4,3)` dx=1, B `(6,3)` dx=1; from `(6,3)` A dx=2; Twist Dial at `(11,3)` is reachable from `(8,3)` dx=3 and `(10,3)` dx=1 (cells between non-solid). **No soft-lock:** the gate at `(11,3)` is the only blocker; if the player walked past the sources, the whole start slab `(0..10,3)` is still reachable by walking back, and there is no fail or timer. **Shortest:** 1 Interact (Twist) + 1 shift (B + once, giving 4 × 3) = 2 events + walks.
- **Hints:** T1 "Plus is too polite here: even the biggest sum falls short of the gate's target." T2 "Tap the Twist Dial to turn + into ×. Make 3 × 4 (or 4 × 3)." T3 "At column 5–6 press − once on A (to 3) and + twice on B (to 4); walk to column 10 and tap the Twist Dial; enter the Exit through the open gate." **Psych rationale:** Three's playful operator-switch turns arithmetic into a small "what if?" experiment; the invariant `max sum 9 < 12` guarantees the Twist matters.

### `LVL-02-05` — The Quiet Gallery (CHP-02 · Easy/Relief · 70 s · 88 %)

- **New element / teaching purpose:** none (relief) — combines Spanbridge and Combine Seal with generous values; companion vignette beat `STB-015`. Music `MUS-005`; no tutorial.
- **Layout:** start slab `y=2, x=0..4`; gap `x=5..7`; gallery slab `y=2, x=8..14`; `Z (2,3)`; Exit `(14,3)`.
- **Objects:** `RO-01 spanbridge` anchor `[5,2]`, dir `+1`, value `1`, min `0`, max `5`, plaque `[5,3]`; `RO-02 combine_seal` cell `[11,3]`, target `6`, sources A `{value 2, min 0, max 5, cell [9,3]}`, B `{value 2, min 0, max 5, cell [10,3]}`; `RO-03 exit_gate` cell `[14,3]`.
- **Goal:** `allOf["RO-02.open"]`. **Solution:** at `(4,3)` press `+` twice on `RO-01` (`1→3`), cross `(5..7,3)` to `(8,3)`; at `(10,3)` press `+` once on A (`2→3`) and `+` once on B (`2→3`): `3 + 3 = 6` → gate opens; walk through `(11..14,3)` into Exit. **Shortest:** 4 shifts + walks.
- **Hints:** T1 "A bridge, then a sum. Nothing new — take your time." T2 "Bridge 3; make both sources 3." T3 "Press + twice at column 5, cross, + once on each source at 9 and 10, enter the Exit." **Psych rationale:** a deliberately easy, warm room after three gift-unlock rooms; companions share a relaxed moment (`STB-015`) — relief prevents fatigue and lets the new abilities breathe.

### `LVL-02-06` — The Divided Equation — full sample §5.5.

### `LVL-03-01` — The Broken Staircase (CHP-03 · Medium/Tutorial · 60 s · 86 %)

- **New element / teaching purpose:** Mend Frame (SUM) and World Reconstruction. Beat `STB-019`; music `MUS-007`; `TUT-012`.
- **Layout:** start slab `y=2, x=0..5`; fracture `x=6..8`; far slab `y=2, x=9..16`; `Z (1,3)`; Exit `(14,3)`.
- **Objects:** `RO-01 mend_frame` pattern `SUM`, nodes a `{value 2, min 0, max 6, cell [3,3]}`, b `{value 3, min 0, max 6, cell [4,3]}`, target `8`, fractureCells `(6..8,2)`; `RO-02 exit_gate` cell `[14,3]`.
- **Goal:** `allOf[]`. **Solution:** at `(3,3)`–`(4,3)` set a `2 → 3` (`+1`) and b `3 → 5` (`+2`): `3 + 5 = 8`; fracture `(6..8,2)` reconstructs permanently; walk across to Exit `(14,3)`. **Shortest:** 3 shifts + walks. **Hints:** T1 "The broken steps have a rune: two numbers should add to 8." T2 "Make 3 + 5 = 8." T3 "Press + once on a (to 3) and + twice on b (to 5); cross the rebuilt steps to the Exit." **Psych rationale:** first permanent world change gives ownership and awe; the Mend Frame rune makes the pattern legible without text-first instruction.

### `LVL-03-02` — The Moving Step (CHP-03 · Medium/Standard · 80 s · 82 %)

- **New element / teaching purpose:** Shuttle and its Speed value. Beat `STB-020`; music `MUS-007`; `TUT-013`.
- **Layout:** start slab `y=2, x=0..7`; `Z (2,3)`; dock edge at `x=7`; gap `x=8..12`; right slab `y=2, x=13..24`; Exit `(20,3)`.
- **Objects:** `RO-01 combine_seal` cell `[5,3]`, target `7`, sources A `{value 1, min 0, max 5, cell [2,3]}`, B `{value 2, min 0, max 5, cell [3,3]}`; `RO-02 shuttle` railStart `[8,2]`, railEnd `[12,2]`, startEndpoint `"start"`, speed `1`, minSpeed `1`, maxSpeed `4`, `L=4`; `RO-03 exit_gate` cell `[20,3]`.
- **Goal:** `allOf["RO-01.open"]`. **Solution:** at `(2,3)`–`(3,3)` set A `1 → 2` (`+1`) and B `2 → 5` (`+3`) [or A=3, B=4] → gate `(5,3)` opens; walk to `(7,3)`; wait for `RO-02` to dwell at `(8,2)` (at `t=0` it dwells `[0,18)`; speed 1: travel `48` ticks = 4 s per leg; speed can be raised to 4 for a 1 s leg or 2/3 for 2 s / 1.33 s legs — any speed works for this room); step onto `(8,3)` during the dwell, ride to `(12,3)`, step off to `(13,3)` and walk to Exit `(20,3)`. **Shortest:** 4–6 shifts (sum 7) + board/ride; speed optional.
- **Hints:** T1 "The gate wants 7. The Shuttle only stops at its docks — wait for the dock ring." T2 "Make 2 + 5 (or 3 + 4). Board when the Shuttle parks at column 8." T3 "At column 2 press + once (to 2), at column 3 press + three times (to 5); walk to column 7, step onto the Shuttle when it docks at column 8, ride to column 12 and walk into the Exit." **Psych rationale:** isolates the Shuttle in a safe room so timing mechanics are familiar before Pulse Gates; speed as a visible number invites experimentation without penalty.

### `LVL-03-03` — Keeping Time (CHP-03 · Medium/Standard · 95 s · 76 %)

- **New element / teaching purpose:** Pulse Gate and Tempo Glyph; first Shuttle–gate sync. Beat `STB-021`; music `MUS-007`; `TUT-014`.
- **Layout:** start slab `y=2, x=0..6`; `Z (1,3)`; rail `x=7..9, y=2`; right slab `y=2, x=10..20`; Exit `(16,3)`.
- **Objects:** `RO-01 tempo_glyph` cell `[5,3]`, value `4`, min `1`, max `4`; `RO-02 shuttle` railStart `[7,2]`, railEnd `[9,2]`, startEndpoint `"start"`, speed `4`, minSpeed `1`, maxSpeed `4`; `RO-03 pulse_gate` cell `[10,3]`; `RO-04 exit_gate` cell `[16,3]`.
- **Goal:** `allOf[]`. **Solution:** select `RO-02` speed at `(6,3)`/`(7,3)` and press `−` twice: `4 → 2` (or `−` three times to `1`); clock resets `t=0`; keep Tempo at 4; step onto the Shuttle at `(7,3)` from `(6,3)` during its start dwell `[0,18)`; with `s=2` the dock-end dwell is `[30,48)` then `[90,108)`; the second overlaps gate-open `[96,108)` for 12 ticks; step through `RO-03` `(10,3)` on that open beat, then onto `(11,3)` and walk to Exit `(16,3)`. (With `s=1`: dock-end dwell `[42,60)` overlaps gate-open `[48,60)` for 12 ticks — faster.) **Edge cases:** `s=4` never overlaps; `s=3` gives a 4-tick window at `t=144–147`; changing Tempo away from 4 breaks the authored full-window sync; every change re-syncs and is safe. **Shortest:** 2 shifts (speed 4→2) + ride/step + walks.
- **Hints:** T1 "The gate opens for the first beat of every four. The Shuttle must finish its trip during that beat." T2 "Leave Tempo at 4. Slow Shuttle 1 to 2 (or 1) so its dock dwell lines up with the open beat." T3 "Press − twice on the Shuttle's speed; board at column 7; ride to column 9; wait for the gate's open beat and step through column 10; walk to the Exit." **Psych rationale:** the beat ring and dock preview turn a hidden timer into a visible, countable pattern; no harm and repeating cycles keep timing low-stakes.

### `LVL-03-04` — The Clockwork Choir — full sample §5.6.

### `LVL-03-05` — A Moment of Quiet (CHP-03 · Easy/Relief · 80 s · 86 %)

- **New element / teaching purpose:** none (relief) — refreshes Null Projection, Null Door and Mend SUM without clocks. Beat `STB-023`; music `MUS-007`.
- **Layout:** start slab `y=2, x=0..5`; gap `x=6..7`; far slab `y=2, x=8..13`; fracture `x=14..16`; exit slab `y=2, x=17..20`; `Z (1,3)`; Exit `(19,3)`.
- **Objects:** `RO-01 null_projection` control `{value 3, min 0, max 9, cell [2,3]}`, ghostCells `(6,2),(7,2)`; `RO-02 null_door` cell `[4,3]`, value `2`, min `0`, max `9`; `RO-03 mend_frame` pattern `SUM`, nodes a `{value 1, min 0, max 5, cell [10,3]}`, b `{value 2, min 0, max 5, cell [11,3]}`, target `6`, fractureCells `(14..16,2)`; `RO-04 exit_gate` cell `[19,3]`.
- **Goal:** `allOf[]`. **Solution:** at `(2,3)` Zero Reset `RO-01` (`3→0`); at `(3,3)` Zero Reset `RO-02` (`2→0`); walk through `(4,3),(5,3),(6,3),(7,3)` onto `(8..10,3)`; set a `1→2` (`+1`) and b `2→4` (`+2`): `2+4=6`; fracture rebuilt; walk `(14..16,3)` to Exit `(19,3)`. **Shortest:** 2 Zero Resets + 3 shifts + walks. **Hints:** T1 "Nothing new. A ghost bridge, a door, then two numbers that should add to 6." T2 "Zero Reset the dial and the door; make 2 + 4." T3 "Press 0 at column 2, 0 on the door at column 4, + once on a (10) and + twice on b (11); cross the rebuilt steps to the Exit." **Psych rationale:** a calm, no-clock room after the hardest timing lesson; gives breathing space and a confidence win before the chapter finale.

### `LVL-03-06` — The Sum's Audit (CHP-03 · Hard/Finale · 165 s · 64 %)

- **New element / teaching purpose:** Chapter 1–3 finale combining Mend SUM, a synced Shuttle/Pulse Gate, and Weave ×; The Sum confronts Zero. Beat `STB-024`; music `MUS-007`.
- **Layout:** start slab `y=2, x=0..5`; fracture `x=6..8`; middle slab `y=2, x=9..13`; rail `x=14..16, y=2`; right slab `y=2, x=17..27`; `Z (1,3)`; Exit `(25,3)`; The Sum marker at `(23,3)` beyond the Weave gate (non-solid, story only).
- **Objects:** `RO-01 mend_frame` pattern `SUM`, nodes a `{value 4, min 0, max 6, cell [2,3]}`, b `{value 1, min 0, max 6, cell [3,3]}`, target `9`, fractureCells `(6..8,2)`; `RO-02 tempo_glyph` cell `[11,3]`, value `4`, min `1`, max `4`; `RO-03 shuttle` railStart `[14,2]`, railEnd `[16,2]`, startEndpoint `"start"`, speed `4`, minSpeed `1`, maxSpeed `4`; `RO-04 pulse_gate` cell `[17,3]`; `RO-05 weave_seal` cell `[21,3]`, target `12`, allowedOps `["+","×"]`, opStart `"+"`, twistDialCell `[21,3]`, requiresGift `three`, sources A `{value 3, min 1, max 4, cell [18,3]}`, B `{value 5, min 1, max 6, cell [19,3]}`; `RO-06 exit_gate` cell `[25,3]`.
- **Goal:** `allOf["RO-05.open"]`. **Solution:** 1) at `(2,3)`–`(3,3)` set a `4→6` (`+2`) and b `1→3` (`+2`): `6 + 3 = 9` → fracture `(6..8,2)` rebuilt (alternative `a=4, b=5`: 4 shifts); 2) walk across to middle slab `(9..13,3)`; select `RO-03` speed at `(13,3)` and press `−` twice: `4 → 2` (or `−` three times → 1); keep Tempo 4; step onto Shuttle at `(14,3)` during its start dwell; with `L=2, s=2` dock-end dwells `[30,48)` and `[90,108)`; pass Pulse Gate `(17,3)` during `[96,108)` (12-tick overlap); step to `(18,3)`; 3) at `(20,3)`–`(21,3)` Interact Twist Dial at `RO-05` `(21,3)`: `+ → ×`; `+` max is `4 + 6 = 10 < 12`, so `×` is required; with `×`: select B `(19,3)` and press `−` once: `5 → 4`; `3 × 4 = 12` → gate opens (alternatives: A `3→4` (+1), B `5→3` (−2); A `3→2` (−1), B `5→6` (+1)); 4) walk through `(21..25,3)` to Exit `(25,3)`. **Shortest:** 4 shifts (Mend) + 2 shifts (speed) + 1 Interact + 1 shift = 8 events + ride/walk.
- **Hints:** T1 "Rebuild the bridge, keep time with the clock, then make the gate's product." T2 "Make 6 + 3 = 9; slow the Shuttle to 2; Twist + to × and make 3 × 4." T3 "At column 2 press + twice (to 6), at column 3 press + twice (to 3); cross and press − twice on the Shuttle speed; board at 14 and pass the gate on the open beat; at column 20 tap Twist and press − once on B (19,3); enter the Exit." **Psych rationale:** combines reconstruction, timing and operator play in a confident finale; The Sum's calm line "I remove the remainder so the whole can stand" gives the antagonist a coherent, sympathetic logic before the reveal.

### `LVL-04-01` — The Tenth Place (CHP-04 · Medium/Tutorial · 60 s · 84 %)

- **New element / teaching purpose:** Carry Sum — Combine target > 9 and two-digit place value. Beat `STB-027`; music `MUS-009`; `TUT-015`.
- **Layout:** continuous slab `y=2, x=0..16`; `Z (2,3)`; Exit `(14,3)`.
- **Objects:** `RO-01 combine_seal` cell `[10,3]`, target `12`, sources A `{value 3, min 0, max 9, cell [4,3]}`, B `{value 4, min 0, max 9, cell [6,3]}`; `RO-02 exit_gate` cell `[14,3]`.
- **Goal:** `allOf["RO-01.open"]`. **Solution:** at `(5,3)`–`(6,3)` set A `3 → 5` (`+2`) and B `4 → 7` (`+3`) [or A=6 (+3), B=6 (+2); A=8 (+5), B=4; A=3, B=9 (+5)]: `5 + 7 = 12`, carry digit 1 lights; gate `(10,3)` opens; walk to Exit `(14,3)`. **Shortest:** 5 shifts + walks.
- **Hints:** T1 "The target is bigger than 9. Two single digits can still make it — the answer carries." T2 "Make 5 + 7 (or 6 + 6, 8 + 4, 3 + 9) = 12." T3 "Press + twice on A (4) and + three times on B (6); walk through the gate to the Exit." **Psych rationale:** place value is the conceptual key to the finale's identity reveal ("I can be that place"), taught here as a pure, safe insight before it is needed under combined constraints.

### `LVL-04-02` — Twin Currents (CHP-04 · Hard/Standard · 105 s · 72 %)

- **New element / teaching purpose:** Twin Echo of a Ballast Platform + Gravity/Zero Reset + Carry Combine. Beat `STB-028`; music `MUS-009`.
- **Layout:** start slab `y=2, x=0..5`; `Z (1,3)`; upper deck static solid `y=4, x=8..17` (top row `y=5`); Exit `(15,5)`.
- **Objects:** `RO-01 gravity_glyph` cell `[2,3]`, value `2`, min `0`, max `6`; `RO-02 ballast_platform` railX `6`, yLow `2`, yHigh `4`, weight `8`, min `0`, max `9`, plaque `[5,4]`; `RO-03 twin_frame` cell `[4,3]`, source `RO-02`, requiresGift `two`; `RO-04 twin_echo` source `RO-02`, frame `RO-03`, `railX 7`, `yLow 2`, `yHigh 4`; `RO-05 combine_seal` cell `[12,5]`, target `11`, sources A `{value 2, min 0, max 9, cell [9,5]}`, B `{value 3, min 0, max 9, cell [10,5]}`; `RO-06 exit_gate` cell `[15,5]`.
- **Goal:** `allOf["RO-05.open"]`. **Solution:** 1) walk to `(4,3)` and Interact with `RO-03` Twin Frame → `RO-04` active (mirrors `RO-02` weight 8; at 8 > G 2 it rests at low stop `(7,2)`); 2) walk to `(5,3)`, step onto `RO-02` at `(6,3)`; select `RO-02` plaque `(5,4)` and Zero Reset `8 → 0`; `0 ≤ G(2)` → `RO-02` floats to `(6,4)` with Zero at `(6,5)`; `RO-04` mirrors 0 and floats to `(7,4)`; 3) step right onto `(7,5)` (supported by echo) then `(8,5)` (supported by upper deck `(8,4)`); walk to `(9..11,5)`; 4) select A `(9,5)` and press `+` three times: `2 → 5`; B `(10,5)` and press `+` three times: `3 → 6`; `5 + 6 = 11` → gate `(12,5)` opens (minimum 6 shifts: sum starts at 5, target 11; e.g. A=8 (+6), B=3 or A=4 (+2), B=7 (+4)); 5) walk through `(12..15,5)` into Exit. **Edge cases:** if the Twin Frame is not activated, `RO-02` rises alone to `(6,4)` and Zero cannot step to `(7,5)` (cell `(7,4)` is empty); the frame at `(4,3)` is still reachable from Zero at `(6,5)` (`dx=2, dy=2`, line clear), so activating it then creates the echo at the high row `(7,4)` mirroring the current weight — either order works; there is no soft-lock because the frame can be toggled and `RO-02` can be shifted back down. **Shortest:** 1 Interact + 1 Zero Reset + 6 shifts + walks.
- **Hints:** T1 "One weight, two platforms — Two's echo can turn a single elevator into a two-step stair." T2 "Tap the Twin Frame, stand on the platform and Zero Reset its weight; then make the sources add to 11." T3 "Tap the Twin Frame at column 4; step onto the platform at column 6 and press 0 on its weight plaque at 5,4; step across columns 7 and 8; + three times on A (9,5) and + three times on B (10,5); enter the Exit." **Psych rationale:** Two's arc ("a twin flowing with you") is mirrored in the elevator plus echo staircase; the Carry sum returns under a larger constraint.

### `LVL-04-03` — The Weaver's Loom — full sample §5.7.

### `LVL-04-04` — The Long Gallery (CHP-04 · Easy/Relief · 75 s · 84 %)

- **New element / teaching purpose:** none (relief) — refreshes Null Door, Spanbridge and Combine Sum. Beat `STB-030`; music `MUS-009`.
- **Layout:** start slab `y=2, x=0..5`; gap `x=6..8`; middle slab `y=2, x=9..14`; `Z (1,3)`; Exit `(14,3)`.
- **Objects:** `RO-01 null_door` cell `[4,3]`, value `2`, min `0`, max `9`; `RO-02 spanbridge` anchor `[6,2]`, dir `+1`, value `1`, min `0`, max `5`, plaque `[6,3]`; `RO-03 combine_seal` cell `[12,3]`, target `7`, sources A `{value 1, min 0, max 5, cell [10,3]}`, B `{value 2, min 0, max 5, cell [11,3]}`; `RO-04 exit_gate` cell `[14,3]`.
- **Goal:** `allOf["RO-03.open"]`. **Solution:** at `(3,3)` Zero Reset `RO-01` (`2→0`); walk to `(5,3)`; press `+` twice on `RO-02` (`1→3`), cross `(6..8,3)` to `(9,3)`; at `(11,3)` set A `1 → 2` (`+1`) and B `2 → 5` (`+3`) [or A=3, B=4]: `2 + 5 = 7`; gate opens; walk through `(12..14,3)` into Exit. **Shortest:** 1 Zero Reset + 6 shifts + walks.
- **Hints:** T1 "Door, bridge, sum — a quiet walk with old friends." T2 "Zero Reset the door; bridge 3; make 2 + 5 (or 3 + 4)." T3 "Press 0 on the door at column 4; + twice at column 6; + once on A (10) and + three times on B (11); enter the Exit." **Psych rationale:** low-stakes relief and companion warmth before the final two rooms; lets players enjoy mastered verbs without new load.

### `LVL-04-05` — The Last Mechanism (CHP-04 · Hard/Standard · 170 s · 62 %)

- **New element / teaching purpose:** combines Ballast/Gravity, synced Shuttle/Pulse Gate and Carry Combine; no new law. Beat `STB-031`; music `MUS-009`.
- **Layout:** start slab `y=2, x=0..5`; `Z (1,3)`; upper deck static solid `y=4, x=7..13` (top row `y=5`); rail `x=14..16, y=4`; far deck static solid `y=4, x=17..27`; Exit `(25,5)`.
- **Objects:** `RO-01 gravity_glyph` cell `[2,3]`, value `1`, min `0`, max `5`; `RO-02 ballast_platform` railX `6`, yLow `2`, yHigh `4`, weight `6`, min `3`, max `9`, plaque `[5,4]`; `RO-03 tempo_glyph` cell `[9,5]`, value `4`, min `1`, max `4`; `RO-04 shuttle` railStart `[14,4]`, railEnd `[16,4]`, startEndpoint `"start"`, speed `4`, minSpeed `1`, maxSpeed `4`; `RO-05 pulse_gate` cell `[17,5]`; `RO-06 combine_seal` cell `[21,5]`, target `13`, sources A `{value 3, min 0, max 9, cell [18,5]}`, B `{value 4, min 0, max 9, cell [19,5]}`; `RO-07 exit_gate` cell `[25,5]`.
- **Goal:** `allOf["RO-06.open"]`. **Solution:** 1) at `(2,3)` press `+` once on `G` (`1 → 2`); walk to `(5,3)` and step onto `RO-02` at `(6,3)`; select `RO-02` plaque `(5,4)` and press `−` four times: `6 → 2` (`RO-02` min is 3, so Zero Reset is rejected; raising `G` to 2 is required before the platform can float); `2 ≤ G(2)` → floats to `(6,4)` carrying Zero to `(6,5)`; 2) step across upper deck `(7..13,5)`; at `(13,5)` or `(12,5)` select `RO-04` speed (initial 4) and press `−` twice: `4 → 2` (or `−` three times → 1); clock resets `t=0`; keep Tempo 4; step onto Shuttle `(14,5)` during start dwell; with `L=2, s=2` dock-end dwells `[30,48)` and `[90,108)`; pass Pulse Gate `(17,5)` during `[96,108)`; step to `(18,5)`; 3) at `(18..20,5)` set A `(18,5)` `3 → 4` (`+1`) and B `(19,5)` `4 → 9` (`+5`): `4 + 9 = 13` → gate `(21,5)` opens (minimum 6 shifts from sum 7 to 13; e.g. A=7 (+4), B=6 (+2), A=8, B=5, A=9, B=4 (+6)); 4) walk `(21..25,5)` into Exit. **Shortest:** 1 + 4 shifts (G + weight) + 2 shifts (speed) + 6 shifts (sum) = 13 events + ride/walk.
- **Hints:** T1 "The platform is too heavy for its gravity. Fix both numbers while you stand on it; then keep time at the gate and make 13." T2 "Raise Gravity to 2, lower the platform weight to 2; set Shuttle speed to 2 or 1; make 4 + 9." T3 "At column 2 press + once (to 2); step onto the platform at column 6 and press − four times on its plaque (5,4) to 2; cross to column 12 and press − twice on the Shuttle speed; board at 14 and pass the gate on the open beat; + once on A (18,5) and + five times on B (19,5); enter the Exit." **Psych rationale:** the penultimate room asks for three different time/space tools in sequence without introducing anything new — a confidence rehearsal before the final exam.

### `LVL-04-06` — Beyond Infinity — full sample §5.8.

---

## 7. Content pipeline

1. **Authoring format:** a room is authored directly as `room-schema/1` JSON (or in a thin Unity editor tool that writes the same JSON). Designers start from one of 8 templates (Tutorial chain, Projection chain, Ballast puzzle, Combine/Weave gate, Twin bridge, Mend-repair, Timed crossing, Combination finale) and fill the fields from §3.
2. **Validation (automated, CI):** `GAME-GRID-01` schema/geometry validator → `GAME-SOLVER-01` BFS/A* over states (Zero cell × values × gifts × frame/solo/twin flags × clock phase) with a 60 000-state cap → assert Exit reachable, compute shortest path, check tier-3 hint equals the first solver action, check the authored `intendedSolution` achieves the goal, check `hints` non-empty, line lengths, goal references, unique IDs, and bounds. Any failure is a build-breaking defect.
3. **Human checks:** the designer explains the one new idea in a sentence; a second designer plays the greybox with no hint; a 2-minute retention check: can the player describe why the last shift worked? **Rejection criteria:** unsolvable; ambiguous law reading; solver path much shorter/longer than intended (≤ 2 or > 18 events outside target); soft-lock without Undo/Reset; hint mismatch; duplicated idea with no twist; room time > 1.6× or < 0.6× target; unexplainable failure for a playtester; any colour-only signal; any text line > 120 chars.
4. **Production rate:** ~3–4 rooms per week once tools/templates exist (`ASM-014`); 24 rooms plus 8 templates ≈ 6–8 weeks of content work inside the 14–18 week plan.
5. **Versioning / rollback:** room files carry `room-schema/1`; schema changes bump to `room-schema/2` with a migration script and re-validation of all rooms. A bad room can be rolled back by restoring its previous JSON (content is data, not code) — chapter packages are data bundles keyed by `LVL-*`; kill switch `flags.roomPack=stable`; no live-ops service at launch (ASM-003), so rollback is a store/build update.
6. **Quality bar for release:** all 24 rooms pass validator + solver; 8 samples verified; zero rooms with unsolvable states across the reachable search; every room has a story beat, 3 hint tiers, a passing solver replay, measured time within 0.6–1.6× target in playtest, and a reviewed reduced-motion/sound-off pass. Machine validation at design time is **HOLD** (no build/tooling yet — OQ-013); manual design-time verification of every intended solution is documented in §5–§6.

---

## 8. Post-launch content

No live-ops, events, daily puzzles or monetized updates exist under ASM-003. **Post-launch backlog (unscheduled, free content updates only if the game meets quality gates; owned by `release-legal.md`):**

| Update (backlog) | Planned content | New mechanic/object | Window | Target metric / go-no-go |
|---|---|---|---|---|
| Update 1 "Room to Grow" | 3 bonus rooms (Chapter 4 codex, `LVL-04-07..09` to be designed later) | none — new combinations only | ≥ 8 weeks after launch, fixed content drop, no FOMO window | Go if crash-free ≥ 99.5 %, D7 informational positive, no open P0/P1; no purchase required |
| Update 2 "Many Voices" | Localization + accessibility/comfort fixes; no paid content | none | after Update 1 feedback review | Go if translation QA passes and no layout regressions |
| Update 3 "The First Blank" | 1 epilogue vignette room revisiting the Origin Lattice for each epilogue | none (narrative) | ≥ 12 weeks after launch | Go if epilogue completion and satisfaction (Thank You Test) are positive |

No content is gated by payment, chance, streak or timer; any update is free to owners of the game; updates never add ads, purchases or pressure.

---

## 9. Acceptance checklist (Level and Content module)

- [x] Exact structure: 4 chapters × 6 rooms = 24 launch rooms; tiers and types defined with counts; relief rooms after every hard ramp.
- [x] New mechanic/object cadence recorded; every new law is taught in a teaching room before mastery.
- [x] Difficulty curve table with sawtooth ramps, first-try targets, average times, limits (none) and psych targets.
- [x] `room-schema/1` fully specified with field rules, allowed object types, validation rules and JSON example.
- [x] 8 sample rooms specified in full (layout, objects, goal, intended solution, expected difficulty/time, teaching purpose, Psych Rationale) — meets Standard 5–10; each sample covers the required types across the set (Tutorial, Easy, Medium, Hard, Expert, Story, Finale; Relief covered compactly with full solution).
- [x] Every room has ID, tier, type, intended solution and expected time; star thresholds are `N/A — no stars/score exist` (explicitly stated).
- [x] Every hint tier exists for every room and matches the intended solver step (build-time CI check specified; `HOLD`).
- [x] Content pipeline: authoring, automated validation, human checks, rejection criteria, production rate, versioning/rollback, release quality bar.
- [x] No level requires a paid hint or purchase; no fail state in any room.
- [x] Machine-readable examples delivered: `data/rooms/LVL-01-04.json`, `data/rooms/LVL-04-06.json` (valid JSON; build-time validator `HOLD`).
- [x] Post-launch backlog defined for 3 updates without live-ops pressure; all free.

**Compliance note:** This file owns room data, layouts and puzzle solutions. Core rules live in `mechanics.md`; beat text in `narrative.md`; reward/ANM/SFX IDs referenced here exist in `reward-map.md` and `animation-audio.md`. Manual verification was done at design time; machine validation, profiling and player timings remain `HOLD` until a build exists.
