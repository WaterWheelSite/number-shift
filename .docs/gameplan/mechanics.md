# Mechanics and Interaction — Number Shift — The World Between Numbers

Owner of: core loop, controls `CTRL-01..14`, value-law rules, tick/time rules, state machine `SYS-001..014`, objects `OBJ-001..020`, determinism, tutorial prompts `TUT-001..015`, hints, undo, safe-revert, mechanics `MECH-001..020`, prototype acceptance criteria. Other files reference rules here instead of restating them.

Evidence labels follow `SKILL.md`. All numbered values are starting values (`ASM`) until validated in prototype/playtest.

---

## 1. Core loop and play layers

**Core loop:** **Read** the room (plaques, law shapes, targets, terrain) → **Plan** which values must change and in what order → **Move** Zero within reach → **Shift / Zero Reset / Use a companion gift** → **Resolve** the world (geometry, gravity, gates, time, mending) → **Feedback** (numeral morph, structure moves, glow, sound) → **Consequence** (a path opens, a bridge spans, a platform rises, a structure rebuilds) → **Next decision**.

```text
READ ──► PLAN ──► MOVE Zero within reach ──► SHIFT ±1 / ZERO RESET / INTERACT
  ▲                                                │
  └── NEXT DECISION ◄── CONSEQUENCE ◄── FEEDBACK ◄─ RESOLVE world
```

| Layer | Time scale | Goal | Core action | Feedback / reward | Needs served | Psych rationale and evidence strength |
|---|---|---|---|---|---|---|
| Micro | 0.1–3 s | Feel a value take hold | Select a plaque; tap +, − or 0; step one cell | Numeral morph + tick + world response within 100 ms | Competence, autonomy | Immediate causal feedback builds a sense of control (Research: self-determination; Heuristic: feedback loop) |
| Level / room | 2–6 min | Open the path and reach the Exit | Read, plan and execute a chain of value changes | Structure moves, gate opens, mend sweep, Room Complete | Competence, curiosity | Fair, deterministic puzzle insight produces the "aha" (Heuristic: flow; Research: competence) |
| Chapter sitting | 10–20 min (2–4 rooms + beat) | Complete a chapter and meet a number personality | Solve a sawtooth sequence of rooms; use a new companion gift | Companion Gift Card, chapter closer, map region mends | Relatedness, curiosity | Narrative transportation and relationship building (Limited/Heuristic) |
| Session | 10–20 min | Stop cleanly at a natural boundary | Solve a room and read its beat | Saved journal entry, next-room preview | Autonomy, closure | Clear stopping point (Heuristic: Zeigarnik closure / peak-end) |
| Daily | 1 day | N/A — no daily loop, streak, event or notification exists (premium story adventure, ASM-003) | — | — | — | — |
| Long-term | Weeks | N/A — the story ends after Chapter 4's epilogue; no meta progression, currency or collection grind | — | — | — | — |

**Second-by-second loop (0–3 s):** tap a plaque → selection ring + soft tick (≤100 ms) → tap `+`/`−`/`0` → numeral morph (180 ms) → resolution (≤1 tick) → world response animation (bridge extends 360 ms; platform glides 3 ticks per cell; door dissolves 320 ms) → Zero may walk as soon as resolution is committed (input buffered ≤ 1 step).

**Minute-by-minute loop (1–3 min):** survey the room → identify the goal gates/frames → solve sub-problem A (open a path/bridge/elevator) → traverse → solve sub-problem B (seal/weave/mend) → reach the Exit.

**Session loop:** Main Menu/Equation Map → Room Intro Card → room beat → solve → Room Complete → next room; after 6 rooms → chapter closer + Chapter Card → save and stop or continue.

**Natural stopping points:** every **Room Complete** overlay (`SCR-PLAY-04`) and every **Chapter/Epilogue Card** (`SCR-PLAY-07`).

---

## 2. Controls

Input maps to **intents** (`GAME-INPUT-01`), never directly to device events. Touch targets are ≥96×96 px (48 dp at 2× density) per `accessibility-localization.md`; primary actions sit in the lower third for one-hand reach. On-screen touch controls are visible by default and fade to 70 % opacity after 4 s without input (tap anywhere restores); keyboard equivalents work on desktop.

| Control ID | Action | Touch input | Mouse / keyboard / controller equivalent | Tolerance (drag threshold, snap distance, hit-box px) | Feedback (animation, sound, haptic) | Edge case |
|---|---|---|---|---|---|---|
| `CTRL-01` | Walk Zero left / right (auto-step up or down 1 cell) | Hold the left or right pad (lower-left, 144×144 px each, 24 px gap) | Hold `A`/`D` or `←`/`→`; left stick later | Liquid: begins within 1 tick (83 ms); repeats every 3 ticks (250 ms) while held; release cancels | `ANM-CHAR-002` walk, `SFX-CHAR-001`, `HAP-001` every second step | Holding into a wall/edge plays a soft blocked tap; step onto a moving Shuttle rides it; no jump/fall |
| `CTRL-02` | Select a numbered / interactive object within reach | Tap its plaque or body (hit area ≥96×96 px, expanded to 128×128 px for plaques) | `Tab` cycles reachable targets; `Enter`/`LMB` selects; mouse hover shows ring | Tap accepted within 96 px of plaque center; second tap on the selected object opens/keeps the Shift Dial focused | Selection ring `AST-UI-016`, `ANM-OBJ-001`, `SFX-OBJ-001`, `HAP-001` | Out-of-reach target: soft "too far" nudge, Zero glances toward it, no selection; closed gates not targetable except their visible source plaques |
| `CTRL-03` | Shift selected object **−1** | Tap the `−` button on the Shift Dial (lower-right, 112×112 px) | `S`, `↓` or `-` / mouse wheel down | One step per tap; hold repeats after 400 ms, then every 150 ms; debounce 80 ms | `ANM-OBJ-003` numeral morph down, `SFX-OBJ-002` (v1–v3), optional `HAP-001` | At `min`: value stays, soft invalid tick `SFX-OBJ-023`; cannot shift while a non-interruptible mend cinematic is playing (0.2 s settle) |
| `CTRL-04` | Shift selected object **+1** | Tap the `+` button on the Shift Dial (112×112 px) | `W`, `↑` or `+` / mouse wheel up | Same as `CTRL-03` | `ANM-OBJ-002` numeral morph up, `SFX-OBJ-002` (v1–v3), optional `HAP-001` | At `max`: stays, soft invalid tick; rapid taps resolve in order, ≤1 command per tick |
| `CTRL-05` | **Zero Reset** selected object to 0 | Tap the `0` button (112×112 px, separate from ±, 16 px gap) | `Q` or `Backspace` | Single tap; one undoable event; no long-press | `ANM-OBJ-004` zero pulse + ring, `SFX-OBJ-003`, optional `HAP-002` | If 0 is outside the object's [min,max], rejected with gentle cue; a door/frame occupied by Zero is never closed on Zero (command rejected) |
| `CTRL-06` | Context **Interact**: activate Twin Frame, use Solo Crest, cycle Twist Dial, open/enter Exit, confirm final choice | Tap the highlighted frame/crest/dial/Exit (≥112×112 px) or the contextual action chip that appears when one is in reach | `E` or `Space`; `Enter` on focused control | Single tap; debounce 250 ms | Object-specific `ANM-OBJ-*` + `SFX-OBJ-*`; `HAP-002` | Without the required gift, interact shows a soft locked shake + "Not yet" tooltip; Exit closed shows lock glyph; final choice requires explicit confirm |
| `CTRL-07` | Deselect / dismiss top overlay | Tap empty world space or the `×` on the popup | `Esc` closes the top popup/deselects; `Back` (Android) does the same | Tap outside a popup ≥64 px from its edge; debounce 200 ms | Selection ring fades 120 ms, `SFX-UI-002` | In gameplay, first `Back` closes popup, second opens Pause; never discards progress |
| `CTRL-08` | **Undo** last shift/interact/mend event | Tap Undo (HUD top-left, 112×112 px) | `Z` or `Ctrl+Z` | Single tap; repeat after 350 ms every 180 ms; 80 ms debounce | Reverse world response 220 ms, `SFX-UI-001`, optional `HAP-001` | History ≥512 events; at room start Undo is disabled; Undo through a mend reverses the mend (documented); Undo does not refund or cost anything |
| `CTRL-09` | **Reset Room** to initial state | Pause menu → Reset Room (primary) or long-press Undo 600 ms (with ring) | `R` | Single tap in pause; long-press 600 ms on HUD | Room reset transition 240 ms fade, `SFX-UI-006` | No confirmation needed in-room (Undo cannot recover a Reset; progress within room lost, completed rooms unaffected); target <1 s to playable |
| `CTRL-10` | **Hint** | Tap Hint lamp (HUD top-right, 112×112 px) | `H` | Single tap; opens `SCR-PLAY-05`; 250 ms debounce | Hint lamp `ANM-UI-*`, `SFX-UI-005`, `SFX-TUT-001` | No cost, unlimited; tier advances per open; tier 3 shows exact next solver action and highlights target |
| `CTRL-11` | **Pause** | Tap Pause (HUD top-right, 112×112 px) | `Esc` (in gameplay) or `P`; Android `Back` in gameplay | Single tap; 200 ms debounce | Pause panel `ANM-UI-012`, `SFX-UI-005`, music ducks −6 dB | Auto-pauses on focus loss/app background; clock and timers pause; resume restores exact state |
| `CTRL-12` | **Skip / advance story beat** | Tap Skip chip or anywhere on the story overlay after 0.5 s | `Space`, `Enter` or `Esc` | Single tap; 300 ms debounce | Overlay out 160 ms, `SFX-UI-012` | Final choice prompt has no timer and no skip; beats replayable in Journal |
| `CTRL-13` | **Equation Map / Journal** navigation | Tap nodes, tabs, back | Arrow keys/Tab + `Enter`; `Esc` back | Standard focus ring; 300 ms navigation debounce | `SFX-UI-001`, `SFX-UI-007` | Locked nodes shake softly and show "Solve the previous room"; Journal entries only for discovered beats |
| `CTRL-14` | **Settings / accessibility quick access** | Tap gear on menu/map/pause | `Esc` from menu or Settings button; keyboard focus | 300 ms debounce | `SFX-UI-005` | Settings pause gameplay and save changes immediately (debounced 300 ms) |

**Focus and keyboard path:** the HUD is a closed focus loop (hint → undo → reset → pause → Shift Dial − → + → 0 → world targets via `Tab`). Pressing `Tab` in gameplay cycles only reachable targets and announces "Target: Spanbridge, value 2, range 0 to 6" via the screen-reader label. Every actionable element has a visible focus ring (`AST-UI-031`).

---

## 3. Rules

### 3.1 Grid, solids, and movement

- **Room grid:** 28 columns × 13 rows (`x = 0..27` left→right, `y = 0..12` bottom→top, origin bottom-left). Cell = 80×80 px at 1920×1080; visible viewport = 24×13 cells; Horizontal camera follows Zero within the 4-cell spare width (`ANM-CAM-001`).
- **Zero's position:** Zero occupies one cell `(x,y)` — the body cell — and is supported by a **Solid** cell at `(x,y−1)` or by a **Shuttle** cell. Zero's art is 56×76 px inside the cell; feet rest on the top edge of the support cell.
- **Solid cells:** static `#` cells, active Spanbridge cells, a Ballast Platform cell, active Null Projection cells, a Shuttle cell, an active Twin Echo cell, and a Fracture cell after it is repaired. (The Mend Frame itself is a non-solid marker; only Fracture cells become solid.)
- **Blocking cells:** a Null Door with value > 0, a closed Combine Seal, a closed Weave Seal, a closed Pulse Gate, a closed Exit Gate, and any Solid cell. Blocking cells stop movement and line of sight.
- **Step rule:** on a left/right step, Zero tries target column `x ± 1` at `y' = y` first, then `y + 1` (step up one), then `y − 1` (step down one). The first candidate where `(x±1, y')` is non-blocking and `(x±1, y'−1)` is Solid (or a Shuttle) succeeds. If none succeeds, the step is blocked with a soft tap; Zero never jumps, climbs more than 1 cell, or falls. Designs never require falling; gaps are crossed only by solid structures or a Shuttle.
- **Riding:** if Zero stands on a Shuttle (Zero's body cell is directly above the Shuttle cell), Zero moves with the Shuttle each tick. Zero can step off only when adjacent terrain is reachable by the step rule. A Shuttle never moves into Zero; if an authored case would crush Zero (no valid body cell), Zero is Safe-Reverted.
- **Reach:** Zero can select or interact with an object whose **target cell** (its plaque center or object cell) satisfies `|dx| ≤ 3` and `|dy| ≤ 2`, and whose straight supercover line to the target crosses no Solid or closed Blocking cell strictly between the two cells. Non-solid markers (plaques, glyphs, frames, dials, crests) never block. The selected object is deselected automatically if a move makes it out of reach. **A closed Null Door or seal can be targeted from an adjacent cell** (the target cell itself is not treated as an obstruction); its linked source plaques use their own cells.
- **Out-of-reach tap:** shows a reach-line hint and soft nudge; no state change.

### 3.2 Values, Shift, Zero Reset

- Each shiftable object/plaque has an integer `value ∈ [min, max]` shown as a large numeral on its plaque (0–9 single digit; combined displays may show 10–18 as two digits). Directly shiftable fields are authored with `min ≥ 0`, `max ≤ 9`. Sum results may reach 18.
- **Shift ±1 (`MECH-001`):** changes the selected object's value by +1 or −1, clamped to `[min,max]`. At a bound the value is unchanged and a gentle invalid tick plays. Every accepted shift is one `ShiftEvent` in the undo stack.
- **Zero Reset (`MECH-002`):** sets the selected object's value to 0 in one `ShiftEvent` if `0 ∈ [min,max]`; otherwise rejected. A visual/value reset to 0 is the game's signature verb and is always highlighted with the `0` button's distinct shape.
- **Live resolution:** after every accepted command the world resolves immediately (same tick; no animation delay to logic). Animation duration never delays input; a move step is buffered for at most 1 step if started during a non-interruptible 0.2 s mend settle.

### 3.3 Value-law rules (authoritative per object type)

| Object type | ID | Value fields | Law (deterministic) | Notes / edge cases |
|---|---|---|---|---|
| **Spanbridge** | `OBJ-002` | `v ∈ [min,max]` (direct fields max ≤ 9), anchor `(ax,ay)`, `dir ∈ {+1,−1}` | Occupies exactly `v` cells: `(ax + dir·i, ay)` for `i = 0..v−1`; each is Solid while occupied. `v = 0` → no cells. | If Zero stands on a cell that disappears (retract/Zero Reset), Safe-Revert. Extending into a cell occupied by another Solid/Blocking object is disallowed at authoring validation. |
| **Ballast Platform** | `OBJ-003` | `w ∈ [min,max]`, rail `x`, `y_low < y_high` | After resolution, platform row = `y_high` iff `w ≤ G` (current Gravity Glyph value); else `y_low`. (A ballast platform floats when its weight is at or below the room's gravity value.) | Moves to its stop; 3 ticks per cell visual/logic glide (2 cells max = 6 ticks). Zero on the platform rides it; if a ceiling Solid/Blocking cell lies above before the high stop, the platform stops at the highest unblocked row below it (room validator rejects authored blocking ceilings unless intended). |
| **Gravity Glyph** | `OBJ-004` | `G ∈ [min,max]`, default 2 | Room-wide threshold used by every Ballast Platform in the room. | Shifting `G` affects all Ballast Platforms at once; 180 ms pulse (`ANM-OBJ-010`). Multiple glyphs in one room are invalid (validator). |
| **Null Door** | `OBJ-005` | `v ∈ [min,max]` | Blocks its cell while `v > 0`; at `v = 0` it is open (non-blocking, dissolved). | A command that would set a Null Door to > 0 while Zero occupies its cell is rejected (no crush). Reappears when value raised. |
| **Null Projection** | `OBJ-009` | control plaque `p ∈ [min,max]`; ghost cells list | Its authored ghost cells are Solid iff `p = 0`; otherwise absent/non-blocking. | Appears/disappears immediately in logic; if Zero is on a vanishing cell → Safe-Revert. The control plaque is itself a shiftable numbered object (targetable by Shift/Zero Reset). |
| **Combine Seal** | `OBJ-006` | sources A, B (each `vA, vB`; shiftable or fixed), target `T ∈ [0,18]` | Gate cell(s) open (non-blocking) iff `vA + vB = T`; closed (blocking) otherwise. Live expression shows `vA + vB = ?` and lights when equal. | `T ∈ 10..18` is the **Carry Sum** presentation (two-digit target, `MECH-015`). Sources may belong to a Bound Link. A source at a carried value always resolves live. |
| **Weave Seal** | `OBJ-007` + Twist Dial `OBJ-008` | sources A, B; target `T`; allowed ops subset of `{+,−,×}`; current op `op`; `twist_unlocked` | `eval(op)`: `+` → `vA+vB`; `−` → `vA−vB` if `vA ≥ vB` else undefined (never opens); `×` → `vA·vB`. Gate open iff `eval(op) = T`. | Op starts at authored `op_start`. Interacting with the Twist Dial cycles `op` through `allowed_ops` only if Three's gift is unlocked; otherwise locked shake. Display: `vA op vB = T`. |
| **Bound Link** | `OBJ-015` | `members[]`, shared value `v`, `[min,max]`, `solo_used=false` | While bound, all members share one value; shifting any member changes the shared value within the intersection of member ranges. Members move/resolve using the shared value. | After activating the linked Solo Crest, `solo_used=true`: every member keeps the current value and thereafter shifts independently using its own `[min,max]`. |
| **Solo Crest** | `OBJ-016` | `bound_group` | Interact toggles `solo_used` to true for its group, once per room. Requires One's gift (`gifts.one`). | Before One's gift: disabled soft shake + tooltip "One hasn't taught you yet". |
| **Twin Frame** | `OBJ-017` + Twin Echo `OBJ-018` | `source` object id (Spanbridge or Ballast Platform only), `active=false` | Interact toggles `active` (needs Two's gift `gifts.two`). While active, the Twin Echo mirrors the source's current resolved value/row at the authored ghost geometry (anchor+dir for a bridge; rail low/high for a platform). | Echo is Solid per the mirrored type; it is not shiftable and does not feed back into the source. Toggling off while Zero stands on the echo → Safe-Revert. |
| **Mend Frame** | `OBJ-010` + Fracture `OBJ-011` | `pattern ∈ {SUM, MATCH, CHAIN}`, nodes `a,b` (SUM/MATCH) or `a,b,c` (CHAIN), target `T` (SUM only), linked Fracture cells | **SUM:** `a+b=T`. **MATCH:** `a=b`. **CHAIN:** `b=a+1` and `c=b+1` (all three within their own bounds). When true and not yet `repaired`, sets `repaired=true` permanently for the run and its Fracture cells become Solid. | Once repaired, Mend Frame nodes lock (non-shiftable, glowing) and the frame shows a completed rune; Undo back past the mend event restores the pre-mend snapshot (nodes and fracture). No other action un-mends. Repairing triggers a 1.2 s reconstruction sequence (camera 0.6 s + sweep 0.6 s, skippable/reduced-motion variant `ANM-OBJ-025` static overlay); logic is immediate at the tick the condition becomes true; input is buffered. |
| **Shuttle** | `OBJ-012` | rail `(x_start, x_end)` at row `y_r`, `start_endpoint`, `s ∈ [1,4]` (cells/s), `L = |x_end − x_start|` | See §3.4. Occupies one cell `(x(t), y_r)` at integer tick `t`, Solid for stepping/riding. | Independent speed per Shuttle. Changing `s` resets room clock `t=0` and snaps to start endpoint; Zero on a moving device is Safe-Reverted to last static safe cell. |
| **Pulse Gate** | `OBJ-013` + Tempo Glyph `OBJ-014` | gate cell(s), `b ∈ [1,4]` room-wide | Open iff `(t mod 12b) < 3b` ticks; closed otherwise. Closed gates block movement; open gates are passable and non-blocking. | A move into a Pulse Gate cell that **starts while open** is committed: the gate remains visually open for that 3-tick step (no crush). Changing `b` resets clock `t=0`. |
| **Exit Gate** | `OBJ-019` | cell(s), `required[]` goal conditions | Open iff `goal = ALL(required conditions)`; closed = Blocking; open = non-blocking. Entering an open Exit Gate cell completes the room (or opens the Final Choice in LVL-04-06). | If `required` is empty, the Exit is open from room start. In LVL-04-06 entering the open Exit transitions to `SCR-PLAY-06` instead of Room Complete. |

**Goal formula:** `goal = allOf(required[])` where a required condition is one of `seal_open(id)`, `weave_open(id)`, `mend_repaired(id)`, `projection_active(id)`, `twin_active(id)`. Rooms with an empty `required[]` have `goal = true`. The Exit Gate opens immediately when `goal` becomes true and closes again if a live required seal later closes (`goal` is live, not latched; repaired mends are permanent). Authored exits keep their required seals satisfied until Exit entry, and the live rule is tested.

### 3.4 Time rules (Time Manipulation)

- **Tick:** 1 tick = 1/12 s (83.333 ms). All timed state is computed from an integer tick count `t`, starting at `t = 0` on room load and reset to `t = 0` whenever any Shuttle speed or Tempo value changes. The clock runs only in `SYS-003 ACTIVE`/`SYS-004 RESOLVE` (paused in Pause, Story, Gift Card, Room Complete, app background, popups). It is never tied to wall-clock time or frame rate: `t` advances by the integer ticks that elapsed.
- **Shuttle motion:** `D = 18` ticks (1.5 s) dwell at each endpoint. Travel ticks for one leg: `T = L × (12 / s)` (integer because `s ∈ {1,2,3,4}` divides 12, and `L ∈ {1..4}`). Full period `P = 2T + 36` ticks.
  - Phase `p = t mod P`. Let `start = x_start_endpoint`, `end = other endpoint`, `dir = sign(end − start)`.
  - `0 ≤ p < D`: at `start` (dwell).
  - `D ≤ p < D + T`: moving `start → end`; cell index `i = min(L−1, floor((p−D) / (12/s)))`, `x = start + dir·i`.
  - `D+T ≤ p < 2D+T`: at `end` (dwell; the **dock** adjacent to the Pulse Gate in authored rooms).
  - `2D+T ≤ p < P`: moving `end → start`; `i = min(L−1, floor((p−(2D+T)) / (12/s)))`, `x = end − dir·i`.
  - At an endpoint the Shuttle is stationary for the full dwell; Zero may board/step off at any tick of the dwell (step takes 3 ticks; docking design leaves the Shuttle adjacent to terrain at both ends).
- **Pulse Gate:** open window per beat value `b`: `b=1` → cycle 12 ticks (1.0 s), open 3 ticks (0.25 s); `b=2` → 24 ticks (2.0 s), open 6 ticks (0.5 s); `b=3` → 36 ticks (3.0 s), open 9 ticks (0.75 s); `b=4` → 48 ticks (4.0 s), open 12 ticks (1.0 s). Open ticks are `[0, 3b)` of each cycle.
- **Re-sync:** changing `s` on any Shuttle or `b` on the Tempo Glyph sets `t := 0`; all timed devices snap to their `t=0` state (Shuttles at start endpoint); Zero on a Shuttle is Safe-Reverted to the last safe static cell (0.25 s shimmer, `ANM-VFX-013`, `SFX-VFX-012`); the 0.2 s ripple `ANM-VFX-015` plays but logic is immediate at tick 0.
- **Authored sync table (b = 4, D = 18, Shuttle starts at the endpoint farthest from the Pulse Gate):** the dock dwell at the `end` endpoint overlaps the gate-open window as follows (ticks; 12 ticks = 1.0 s):
  - `L = 1`: `s=1` full 12-tick overlap (first at t=96–107, 8.0–9.0 s); `s=2` never; `s=3` 2 ticks; `s=4` 3 ticks.
  - `L = 2`: `s=1` full 12-tick overlap (t=48–59, 4.0–5.0 s); `s=2` full 12-tick overlap (t=96–107, 8.0–9.0 s); `s=3` 4 ticks (t=144–147); `s=4` never.
  - `L = 3`: `s=1` 6 ticks; `s=2` 6 ticks; `s=3` full 12-tick overlap (t=96–107); `s=4` 3 ticks.
  - `L = 4`: `s=1` 6 ticks; `s=2` full 12-tick overlap (t=48–59); `s=3` 4 ticks; `s=4` full 12-tick overlap (t=96–107).
  - The solver models exact ticks; hints use the solver's shortest path, so any valid overlap (even a 2–4 tick one achieved with a perfect input) is accepted, while authored hints point to the comfortable full-window choices.
- **No hazard:** Pulse Gates, Shuttles and clock re-syncs never damage or fail Zero; the only consequence of mistiming is waiting for the next cycle (max 4 s at b=4).

### 3.5 Resolution precedence (single source of truth for runtime and solver)

For every accepted command and every tick, run `Resolve(state)` in this order:

1. Apply the command to values/flags (`ShiftEvent` recorded); for timed-value changes set `t := 0`.
2. Propagate **Bound Links** (shared value) within member bounds.
3. Evaluate **Mend Frames** in authoring order: if pattern holds and not repaired → set `repaired=true`, lock nodes, mark mend feedback for this resolution. (Permanent for the run.)
4. Compute dynamic solids: Spanbridge cells, Ballast Platforms (`w ≤ G` → high row, else low; clamp below blocking ceiling), Null Projections (`p = 0`), Twin Echoes (active → mirror source), Fracture cells (`repaired` → solid).
5. Compute blocking states: Null Door (`v > 0` blocks; if v>0 and Zero is in its cell → the command is rejected before step 1 and nothing resolves), Combine/Weave Seals (equations), Pulse Gates (tick window), Exit Gate (`goal`).
6. Solve timed devices from `t` (Shuttle positions/riding; Pulse Gate open window).
7. **Safe-Revert check:** if Zero's body cell is invalid (support gone, cell became solid/blocking, Shuttle moved without Zero) → move Zero to last safe static cell (0.25 s shimmer, no history event). If Zero is riding a Shuttle, update Zero's column with it (never a revert unless blocked).
8. Update `goal`; if Exit Gate is open and Zero's cell is the Exit cell → complete room (or final choice in LVL-04-06).
9. Emit ordered feedback events for the presentation layer (animations, SFX, VFX, haptics).

Deterministic tie-breaks: object evaluation order = authoring order in room JSON; Bound propagation before all reads; visual durations never feed back into logic.

### 3.6 Win, fail, limits, scoring

- **Win condition:** `goal = true` and Zero enters the open Exit Gate cell (LVL-04-06: reaches Exit, then confirms `ANCHOR` or `RENEW` on `SCR-PLAY-06`, then epilogue resolves).
- **Lose condition:** **None** (ASM-007). There is no health, timer, enemy, fall, crush, ammo or move limit; no fail screen exists. Pressing Reset is not a fail; the game never scolds or counts resets.
- **Limits:** none on shifts, undos (history cap 512, oldest dropped silently), resets, time, hints. No timers count toward a result.
- **Scoring / stars:** **N/A — no score, stars, coins or currency exist.** Completion is binary (`rooms_completed[id] = true`). Boundary examples for scoring are therefore N/A; the only boundary semantics are value bounds `[min,max]` and equation targets, tested in `TC-GP-*`.
- **Combo / chain:** N/A as a scoring mechanic. The presentation "shift chain" (consecutive accepted shifts within 1.2 s of each other) only escalates feedback up to colour-combo step 3 and resets on idle ≥1.2 s or any move; it never changes rules or rewards (`reward-map.md`).
- **Simultaneous win/lose:** no lose state; if the Exit opens on the same tick Zero enters its cell, completion wins (step 8 after all resolution).
- **Restart / quit:** Reset Room from Pause; quitting to map from Pause keeps completed rooms and journal but discards unsolved in-room state (no confirmation needed unless a mend cinematic is playing, which pauses first). App background auto-saves completed progress and pauses.

### 3.7 State machine

| State ID | State | Entry condition | Events allowed | Exit → next |
|---|---|---|---|---|
| `SYS-001` | LOADING | App/room load start | none | load done → `SYS-002` ROOM_INTRO |
| `SYS-002` | ROOM_INTRO | Room loaded | Skip/Continue | 0.8 s or confirm → `SYS-008` STORY (if beat) else `SYS-003` ACTIVE |
| `SYS-003` | ACTIVE | Ready for input | Move, Select, Shift±, Zero Reset, Undo, Hint, Pause, Interact | Shift/Reset → `SYS-004`; Interact gift/dial → `SYS-005`; Goal+Exit → `SYS-007`; Pause → `SYS-009` |
| `SYS-004` | RESOLVE (≤1 tick + 200 ms settle) | Accepted shift/reset/undo | buffered next command (1) | done → `SYS-003`; mend triggered → `SYS-006` |
| `SYS-005` | GIFT_INTERACT (Twin/Solo/Twist) | Accepted interact on frame/crest/dial | buffered 1 | done → `SYS-004` |
| `SYS-006` | MEND_SEQUENCE (0.2 s settle + 1.2 s reconstruction, non-interruptible logic but skippable visual) | Mend Frame satisfied | reduce-motion uses static 0.4 s overlay | done → `SYS-003`; Exit reached after → `SYS-007` |
| `SYS-007` | ROOM_COMPLETE | Zero enters open Exit | Continue/Journal | record + complete beat → `SYS-008` STORY if any → `SYS-014` MAP/NEXT; LVL-04-06 → `SYS-011` FINAL_CHOICE |
| `SYS-008` | STORY (overlay) | Beat queued | Skip after 0.5 s, Continue | done → return to caller (`SYS-003`, `SYS-007`, or `SYS-014`) |
| `SYS-009` | PAUSED | Pause/back/background | Resume, Reset Room, Settings, Hint, Quit to Map | Resume → previous state; Reset → `SYS-010` |
| `SYS-010` | ROOM_RESET | Reset Room confirmed | — | initial state → `SYS-003` ACTIVE (≤1 s) |
| `SYS-011` | FINAL_CHOICE | Exit entered in LVL-04-06 | ANCHOR, RENEW, Not yet (defer) | confirm → `SYS-012` EPILOGUE |
| `SYS-012` | EPILOGUE | Choice confirmed | Continue | epilogue card → `SYS-014` MAP/RETURN |
| `SYS-013` | ERROR | Unrecoverable room data/asset load error | Retry, Back to Map | Retry → `SYS-001`; Map → `SYS-014` |
| `SYS-014` | MAP / RETURN | Room/chapter done or quit | Map/Journal/Menu | Map node → `SYS-001` for next room |

Pause-safe: every state stores a snapshot; backgrounding from `SYS-003/004/005/006` enters `SYS-009` and restores the exact prior state on resume.

### 3.8 Edge cases

| Case | Rule |
|---|---|
| Zero at a value bound | Shift rejected with soft invalid tick; value unchanged; no undo event |
| Zero Reset on a `min ≥ 1` field | Rejected with soft cue; no state change |
| Raising a Null Door while Zero is in its cell | Command rejected; value unchanged; tooltip "Zero is standing in the doorway" |
| Retracting a bridge / vanishing projection / echo off / clock re-sync under Zero | Safe-Revert to last safe static cell (0.25 s), no fail, no history event |
| Riding a Ballast Platform while its weight/G changes | Zero rides the glide; input buffered; resolves at the stop |
| Rapid taps on ± / 0 / Undo | At most 1 command per tick; queue length 1 (latest replaces), input feedback from the accepted command within 100 ms |
| Tap on out-of-reach object | Soft nudge + reach line, no selection |
| Timed-value change (speed/Tempo) while on a Shuttle | Clock resets to 0, Shuttle snaps to start, Zero Safe-Reverts to static ground |
| Zero on a Pulse Gate cell when it closes | Impossible: a move starting while open commits; gates never close on Zero |
| Pulse Gate closed when Zero tries to step in | Step blocked with a soft gate tap; Zero stays |
| Twin Echo active while its source is shifted | Echo mirrors new value/row on the next resolution; Zero on echo rides/keeps support if still solid, else Safe-Revert |
| Twin Echo toggled off under Zero | Safe-Revert |
| Bound Link shifted past one member's range | Shared value clamped to the intersection of member ranges |
| Mend Frame satisfied while Zero stands on a Fracture cell | Fracture cells are Solid supports, so Zero stands in the cell above them and can never occupy the Fracture cells themselves; no edge conflict exists. |
| Undo through a mend | Restores pre-mend snapshot (nodes unlock, Fracture disappears; if Zero was standing on repaired cells → Safe-Revert after restore) |
| Reset Room mid-mend | Immediate reset to initial snapshot; reconstructed progress in this room lost (completed rooms unaffected) |
| App backgrounded during a glide/clock | Pauses clock and animations; resumes with exact state |
| No valid moves | Impossible: every room has a solver-validated path from every reachable state back via Undo/Reset; validation rejects dead-state rooms (`TC-DAT-001`) |
| Invalid / tampered room data | `SYS-013` error dialog with Retry/Back to Map; no raw error codes shown |
| Full undo stack | Oldest event dropped silently at 512; Undo at room start disabled |
| Wrong input during tutorial | Gentle coach nudge (`ANM-TUT-004`), no penalty, prompt repeats |

---

## 4. Objects, obstacles and collectibles

**Physics note:** N/A — not a physics game; uses deterministic grid/state rules defined in §3. Every object below lists its visual/audio IDs (all exist in `animation-audio.md`).

| Object ID | Name | Category | First room | Behaviour and states | Physics values | Counter-play / constraints | Earning / use / limit | Psych rationale | Animation / sound IDs |
|---|---|---|---|---|---|---|---|---|---|
| `OBJ-001` | Zero | Player avatar | LVL-01-01 | States: idle, walk, select-point, shift-cast, zero-reset-cast, celebrate; moves 1 cell per 3 ticks; rides Shuttles; Safe-Reverts | N/A — grid rules | Cannot jump/fall; reach limits | Always available; no health/energy | Competence/autonomy (Research: self-determination) | `ANM-CHAR-001..006`, `SFX-CHAR-001..004` |
| `OBJ-002` | Spanbridge | Shiftable structure | LVL-01-01 | Value `v` = solid cells from anchor; idle/length states 0..max | N/A — grid rules | Retract under Zero = Safe-Revert; cannot overlap authored solids | Shift ±, Zero Reset; no cost | Curiosity/competence — bridge 2→5 from brief (Heuristic: causal feedback) | `ANM-OBJ-001/005/006`, `SFX-OBJ-002/004/005` |
| `OBJ-003` | Ballast Platform | Shiftable structure / elevator | LVL-01-05 | Weight `w ≤ G` → high stop; `w > G` → low stop; carries Zero | N/A — grid rules | Raising G affects all ballast platforms; ceiling clamp | Shift ±, Zero Reset; no cost | Competence — weight 8→1 from brief (Heuristic: flow) | `ANM-OBJ-007/008/009`, `SFX-OBJ-006/007` |
| `OBJ-004` | Gravity Glyph | Shiftable room law | LVL-01-05 | Value `G` sets float threshold for every Ballast Platform; one per room | N/A — grid rules | Global effect can lift/block other platforms | Shift ±, Zero Reset; no cost | Autonomy — changing a law, not just an object (Heuristic: agency) | `ANM-OBJ-010`, `SFX-OBJ-008` |
| `OBJ-005` | Null Door | Shiftable blocker | LVL-01-02 | Value >0 blocks; value 0 dissolves; cannot close on Zero | N/A — grid rules | Must be within reach; cannot raise while Zero inside | Shift ±, Zero Reset; no cost | Curiosity — "locked door disappears" from brief (Heuristic: surprise) | `ANM-OBJ-013/014`, `SFX-OBJ-009/010` |
| `OBJ-006` | Combine Seal | Value-combination gate | LVL-02-01 | Opens iff `A+B=T`; live sum display; Carry Sum when T 10..18 | N/A — grid rules | Sources may be bound or fixed; target fixed | Shift sources; no cost | Competence — Value Combination from brief (Heuristic: insight) | `ANM-OBJ-015/016`, `SFX-OBJ-013/014` |
| `OBJ-007` | Weave Seal | Operator gate | LVL-02-04 | Opens iff `A op B = T` for current op (`+`, `−`, `×`); subtraction needs A≥B | N/A — grid rules | Operator limited to authored allowed set; Twist needs Three's gift | Interact Twist Dial; shift sources | Playfulness/competence — "unexpected combinations" from brief (Heuristic: discovery) | `ANM-OBJ-017/018/019`, `SFX-OBJ-015/016/017` |
| `OBJ-008` | Twist Dial | Context interactable | LVL-02-04 | Cycles operator among allowed ops when Three's gift is unlocked; locked otherwise | N/A — grid rules | Locked before Three joins | Interact; one cycle per activation | Relatedness — Three's personality as a gameplay verb (Limited: narrative transportation) | `ANM-OBJ-017`, `SFX-OBJ-015` |
| `OBJ-009` | Null Projection | Conditional ghost structure | LVL-01-03 | Ghost cells are Solid iff its control plaque = 0 | N/A — grid rules | Vanishing under Zero = Safe-Revert | Control plaque Shift/Zero Reset | Curiosity/competence — "create possibilities where nothing exists" (Heuristic: delight) | `ANM-OBJ-011/012`, `SFX-OBJ-011/012` |
| `OBJ-010` | Mend Frame | Reconstruction mechanism | LVL-03-01 | Pattern SUM / MATCH / CHAIN; satisfied → repaired once, nodes lock | N/A — grid rules | Chain needs 3 nodes in ascending consecutive values; bounds limit seed | Shift nodes + matching pattern; no cost | Competence — Sequence Puzzles + World Reconstruction from brief (Heuristic: mastery) | `ANM-OBJ-024`, `SFX-OBJ-021` |
| `OBJ-011` | Fracture Region | Conditional permanent structure | LVL-03-01 | Cells missing/unwalkable until linked Mend Frame repaired; then Solid for the run | N/A — grid rules | Only its linked frame repairs it; no other interaction | Repaired by frame | Awe/ownership — World Reconstruction (Limited: ownership heuristic) | `ANM-OBJ-025`, `SFX-OBJ-022`, `SFX-VFX-006` |
| `OBJ-012` | Shuttle | Timed moving platform | LVL-03-02 | Moves on rail, dwell 18 ticks, speed 1–4 cells/s, carries Zero; speed shift resets clock | N/A — grid rules; tick math §3.4 | Must be at dock to board/exit; speed change re-syncs and Safe-Reverts Zero | Shift speed; no cost | Competence — Time Manipulation from brief (Heuristic: flow) | `ANM-OBJ-026/027`, `SFX-OBJ-025` |
| `OBJ-013` | Pulse Gate | Timed gate | LVL-03-03 | Open iff `(t mod 12b) < 3b`; blocks when closed; open-commit safe | N/A — grid rules | Only open in the first beat of four; timing via clock | Shift Tempo or Shuttle speed (re-sync) | Competence — synchronization (Heuristic: pattern recognition) | `ANM-OBJ-028/029`, `SFX-OBJ-026/027` |
| `OBJ-014` | Tempo Glyph | Shiftable room clock | LVL-03-03 | Value `b` 1–4 sets Pulse Gate beat (cycle 12b ticks, open 3b ticks); change resets `t=0` | N/A — grid rules | One per room; affects all Pulse Gates | Shift ±; Zero Reset rejected because `min = 1` | Autonomy — changing time's number (Heuristic: agency) | `ANM-OBJ-030`, `SFX-OBJ-027` |
| `OBJ-015` | Bound Link | Value constraint | LVL-02-02 | Members share one value; shifting one shifts all; Solo splits | N/A — grid rules | Range = intersection until split | Solo Crest (One's gift); no cost | Relatedness — One's "stand alone" gift (Limited: narrative transportation) | `ANM-OBJ-023`, `SFX-OBJ-018` |
| `OBJ-016` | Solo Crest | Companion interactable | LVL-02-02 | Interact splits its Bound Link once per room (requires One's gift) | N/A — grid rules | Locked before One joins | Interact; one use per room | Relatedness/autonomy (Limited/Research: autonomy) | `ANM-OBJ-020`, `SFX-OBJ-018` |
| `OBJ-017` | Twin Frame | Companion interactable | LVL-02-03 | Toggles Twin Echo on/off (requires Two's gift) | N/A — grid rules | One source per frame (Spanbridge or Ballast only) | Interact toggle; unlimited | Relatedness — Two's gift (Limited: narrative transportation) | `ANM-OBJ-021/022`, `SFX-OBJ-019/020` |
| `OBJ-018` | Twin Echo | Mirrored structure | LVL-02-03 | While active, mirrors source value/row at ghost geometry; Solid per mirrored type | N/A — grid rules | Not shiftable; off under Zero = Safe-Revert | Controlled by Twin Frame | Competence/relatedness — duplication (Limited: narrative transportation) | `ANM-OBJ-022`, `SFX-OBJ-020` |
| `OBJ-019` | Exit Gate | Goal gate | LVL-01-01 | Closed while goal false; open when goal true; entering completes room (or Final Choice in LVL-04-06) | N/A — grid rules | Cannot enter while closed | Walk into open cell; no cost | Closure (Heuristic: peak-end) | `ANM-OBJ-031`, `SFX-OBJ-024` |
| `OBJ-020` | Origin Socket | Narrative interactable | LVL-04-06 | Visual/narrative set piece at the Origin Lattice: glows when the Exit opens; final choice triggers on Exit entry | N/A — grid rules | No mechanical value | Narrative only | Closure/meaning (Limited: narrative transportation) | `ANM-OBJ-032`, `SFX-CHAR-019` |

**Collectibles:** none (no coins, stars, shards or inventory). **Power-ups:** none; companion gifts are permanent story unlocks (not consumables). **Obstacles:** none that harm; closed gates/doors are constraints.

---

## 5. Physics and determinism

- **Physics engines:** **N/A — not a physics game.** Unity `Rigidbody2D`/`Physics2D` are not used for puzzle outcomes; no floating-point position or force affects rules. All state transitions are integer functions as defined in §3.
- **Fixed step:** logic advances on integer ticks (`1/12 s`); the presentation layer interpolates visuals between ticks. Zero steps take 3 ticks; a held direction submits one step intent per 3 ticks. Clock ticks continue in `SYS-003/004/005/006`; they stop in every menu/pause/story/gift-card state.
- **Repeatability:** `Resolve(state)` and `Tick(state, t)` are pure; the runtime and the headless solver share `GAME-RULES-01`/`GAME-TIME-01`. Test `TC-GP-001`: 100 repeated runs of 20 representative states on two device classes must be bit-identical; `TC-PRF-003` repeats on low-end device. No RNG exists in puzzle logic (all "random" presentation pitch variation is audio-only).
- **Settled / stuck / out-of-bounds:** values are clamped by rule; there are no out-of-bounds states (step rule rejects); stuck detection is N/A because Undo/Reset/Hint are always available and the solver guarantees a path from the initial state; after any reachable state, Undo can return to start.
- **Low FPS / high speed / resume:** the clock catches up by integer ticks (no frame-rate dependence); if app is suspended, clock is paused and resumes at the stored tick (no fast-forward); timers never run while backgrounded.
- **Pooling / active bodies:** static rooms contain ≤ 40 dynamic object cells; VFX pooled (≤ 64 active particles); rebuilt per room from the validated JSON. No physics bodies are simulated.
- **Timed-room solver:** the solver explores clock phases modulo the LCM of active Shuttle periods and Pulse Gate periods (bounded ≤ 288 ticks for authored rooms); Wait moves advance to the next interesting tick (dwell/window boundaries) to keep search small when no timing action is needed.

---

## 6. Tutorial and onboarding

Tutorials are **learn-by-doing coach cards** (`SCR-TUT-01`, `ANM-TUT-001..006`, `SFX-TUT-001/002`), anchored to the relevant object by a highlight ring and hand/arrow. One idea per prompt; never a modal blocker (except the first Move prompt which waits for input); skippable via a Skip chip; replayable from Settings → How to Play (`SCR-SYS-06`); returning players with `tutorial_seen[]` skip by default. Wrong input gets a gentle nudge (`ANM-TUT-004`) with no penalty and no timer. Every prompt has variants for 150 % text, sound-off (on-screen icon + caption), reduced motion (static ring/arrow) and keyboard equivalents (key labels shown on desktop).

| TUT ID | Room | One idea taught | Exact prompt text (≤ 80 chars) | Hand / highlight | Safe practice moment | Exit condition | Accessibility variants |
|---|---|---|---|---|---|---|---|
| `TUT-001` | LVL-01-01 | Walk | "Hold ← → to move Zero." | Hand on left/right pads; Zero highlighted | Walk freely on the start slab (no hazard) | Zero moves 2 cells | Keys `A/D` shown on desktop; sound-off icon arrows; reduced-motion static pads |
| `TUT-002` | LVL-01-01 | Select a numbered object | "Tap the glowing number to select it." | Ring on bridge plaque; hand over `B` | Tap 7,3 plaque; selection ring appears | Plaque selected | `Tab` cycles; screen reader announces "Spanbridge, value 2, 0 to 6"; keyboard focus ring |
| `TUT-003` | LVL-01-01 | Shift +1 / −1 | "Tap + to shift the bridge's number." | Ring on `+`; pulse toward bridge planks | Shift 2→4 and see the span extend | Bridge reaches 4 | Key `W/↑/+`; 150 % text wraps to 2 lines; reduced-motion plank snap |
| `TUT-004` | LVL-01-02 | Zero Reset | "Tap 0 to reset the door's number." | Ring on `0` and on Null Door | Door 3→0 dissolves | Door at 0 | Key `Q`; caption "0 = reset"; distinct 0-button icon |
| `TUT-005` | LVL-01-02 | Null Door rule | "A door with 0 lets Zero through." | Doorway highlight | Walk through the open doorway | Zero crosses door cell | Visual doorway icon; no sound dependency |
| `TUT-006` | LVL-01-03 | Null Projection | "Set the dial to 0 to wake the ghost bridge." | Ring on dial; ghost bridge dashed outline | Reset dial 4→0; ghost planks solidify | Ghost bridge spans gap | Key `Q`; static dashed→solid preview; caption "0 makes it real" |
| `TUT-007` | LVL-01-05 | Ballast + Gravity | "Weight 8 is too heavy. Lower it, or raise gravity's number." | Ring on platform plaque and Gravity Glyph | Lower platform weight while standing on it and ride up | Platform reaches high stop with Zero | 150 % text 2 lines; static weight-vs-gravity pictogram |
| `TUT-008` | LVL-02-01 | Combine Seal | "Make the two numbers add up to the gate's target." | Ring on both source plaques and sum display | Shift sources until display equals 6 | Gate opens | Expression read aloud "A plus B equals target" |
| `TUT-009` | LVL-02-02 | Bound Link + Solo | "Tap the Solo Crest to let each twin have its own number." | Ring on crest and linked platforms | Solo, then shift one platform only | Link splits (chain breaks) | Static broken-chain icon; key `E` for Interact |
| `TUT-010` | LVL-02-03 | Twin Echo | "Tap the Twin Frame to mirror the bridge." | Ring on frame and ghost bridge | Activate frame; echo bridge appears | Echo active | Key `E`; static mirrored-plank preview |
| `TUT-011` | LVL-02-04 | Twist + Weave | "Tap the Twist Dial to change + into ×." | Ring on Twist Dial and expression board | Twist to ×; shift to 4×3=12 | Weave opens | Key `E`; operator symbols +/−/× shown with words ("plus", "minus", "times") |
| `TUT-012` | LVL-03-01 | Mend Frame | "Make the broken stair's numbers follow its pattern." | Ring on frame nodes and pattern rune | Set 3+5=8; fracture sweeps into stairs | Fracture repaired | Pattern shown as pictogram and text; reduced-motion 0.4 s overlay |
| `TUT-013` | LVL-03-02 | Shuttle | "Step onto the Shuttle when it docks beside you." | Dock marker + platform highlight | Board at the dock; ride across gap | Zero reaches far side | Static dock icon; clock-free text; key `→` to step |
| `TUT-014` | LVL-03-03 | Pulse Gate sync | "Match the Shuttle's dock time to the open beat." | Beat ring (4 segments) + dock marker | Set speed 2 or 1 with Tempo 4; step through on open beat | Zero passes the Pulse Gate | 4-segment ring uses shape/count, not colour alone; sound-off ring opens visually; reduced-motion no pulse (static open/closed icon) |
| `TUT-015` | LVL-04-01 | Carry Sum | "Sums past 9 carry into a second digit." | Carry Seal display and tens digit highlight | Set 5+7=12; tens digit "1" appears | Seal opens at 12 | Digit-by-digit narration "one, two"; place-value columns graphic |

**First 10 rooms coverage:** LVL-01-01 (`TUT-001..003`), 01-02 (`004..005`), 01-03 (`006`), 01-04 (no new prompt; uses taught ideas), 01-05 (`007`), 01-06 (none), 02-01 (`008`), 02-02 (`009`), 02-03 (`010`), 02-04 (`011`). Later new mechanics get prompts `TUT-012..015` in 03-01, 03-02, 03-03, 04-01.

---

## 7. Hints, undo and assist

- **Hint button:** HUD top-right lamp (`CTRL-10`); opens `SCR-PLAY-05`. Free, unlimited, no ads, no purchases, never prompts a purchase (`references/ethics.md` rules 4–5, 10).
- **Three tiers**, generated from the validated solver (`GAME-SOLVER-01`) and authored text in the room JSON:
  - **Tier 1 — Nudge:** names the idea/goal without naming exact numbers (e.g., "A bridge can only reach so far. Something else must become a path."). Highlight: goal object(s).
  - **Tier 2 — Direction:** names the object/law to change next and the direction (e.g., "Lower the projection dial all the way to zero."). Highlight: target plaque and affected cells.
  - **Tier 3 — Exact step:** the solver's next action, including move steps if needed (e.g., "Walk to the dial at column 5, then press 0."). Highlight: Zero path arrow + target + button.
- **Hint validity:** tier text and target IDs are stored per room and checked in CI: executing the solver's next action from the current state must match the hint's highlighted target; hints are recomputed from the current state (not the initial state), so they remain correct after any move/shift/Undo.
- **Auto-assist:** if 120 s pass without a goal-progress event (goal condition toggling true, a mend repair, or a room-beat trigger) while `SYS-003 ACTIVE` and the game is focused, the Hint lamp gives one gentle pulse and a one-line Tier 1 toast appears. Max once per 5 min per room; never blocks input; never counts as a fail; dismissed by any input; never shown during the first 30 s of a room or during story/tutorial overlays.
- **Undo:** HUD top-left holding up to **512** `ShiftEvent` snapshots (shift, Zero Reset, gift interact, mend state included). Undo restores the exact prior snapshot with a 220 ms reverse visual and Safe-Revert check. Free, unlimited (within cap), never changes completion, never costs anything. Undo history is cleared on Reset/Restart and is not saved across app restarts (in-room state is not persisted; completed rooms are).
- **Reset Room:** restores the initial room snapshot immediately; target < 1 s from tap to playable (`TC-GP-012`); no confirmation needed in-room; completed rooms, journal and gifts are unaffected.
- **No paid hints, no rewarded hints, no hint currency** exist under ASM-003.

---

## 8. Failure and recovery

- **No fail state (ASM-007).** No lose screen, no "game over", no health, no timer, no lives. A lose/retry screen is N/A and listed as such in `screens-and-ui.md` §1.1.
- **Recovery tools:** Undo (single step), Reset Room (initial state, <1 s), Hint (three tiers), Safe-Revert (automatic on live-geometry loss, 0.25 s, `ANM-VFX-013`, `SFX-VFX-011`, `HAP-002`), and the companion Gift Card that re-explains a newly unlocked ability.
- **Near-miss feedback:** **N/A as a failure message** because no fail state exists. Truthful progress is shown only as live equation/pattern displays (e.g., `4 + 3` vs target `8`) and sealed doors' red/amber "not yet" state — never fake percentages or "one move short" prompts.
- **Rewarded continue-after-fail:** N/A — no fail state and no ads.
- **Self-resets / stuck players:** 3 self-resets in one room quietly surface the Tier 1 hint once (in addition to the 120 s auto-assist); never framed as failure. Player choice is recorded only as an anonymous `hint_used` event if they open the hint (consent-gated).

---

## 9. Mechanic list, rationale and mastery arc

| Mechanic ID | Name | Description and rules (see §3 for full rules) | Introduced | Mastery arc (learn → practise → expert) | Psych rationale (need, principle, evidence strength) | UX risk and mitigation |
|---|---|---|---|---|---|---|
| `MECH-001` | Number Shift | Select within reach; shift ±1 within bounds; world resolves | LVL-01-01 | Shift one bridge → shift while riding/under constraints → plan multi-object shift order | Competence, autonomy (Research: self-determination; Heuristic: immediate feedback) | Buttons hidden on small screens → Shift Dial always anchored lower-right, ≥112 px; wrap risk mitigated by 150 % layout tests |
| `MECH-002` | Zero Reset | Set selected shiftable value to 0 in one action | LVL-01-02 | Reset a door → reset while standing on the object → choose reset vs precise shift | Competence, curiosity (Heuristic: surprising power of "nothing") | Players forget the 0 button → distinct shape + TUT-004; bound rejections explained with soft cue |
| `MECH-003` | Spanbridge | Value = solid span from anchor | LVL-01-01 | Extend one bridge → shorten to use 0 or retract safely → combine with reach/twin | Competence (Heuristic: causal feedback; brief example 2→5) | Length up to 6 may overflow camera → rooms ≤ 28 cols, validator checks span in-bounds |
| `MECH-004` | Null Door | Blocking while >0; dissolves at 0; cannot crush Zero | LVL-01-02 | Open a door → open one from a ledge/within reach → sequence doors | Curiosity, competence (Heuristic: brief example) | Door target obscured by bars → plaque sits above door + hit area 128 px |
| `MECH-005` | Null Projection | Ghost cells Solid iff control plaque = 0 | LVL-01-03 | Zero a dial → use projection as bridge/step → reset while not standing on it | Curiosity, competence (Heuristic: "possibility where nothing exists") | Ghost vs background ambiguity → dashed cyan outline + hole in background + plank reveal; layers desaturated |
| `MECH-006` | Ballast Platform & Gravity Glyph | `w ≤ G` floats; else low; G shiftable room-wide; Zero rides | LVL-01-05 | Lower one platform → raise gravity for several platforms → tune both to make one rise and one sink | Competence, autonomy (Heuristic: flow; brief example 8→1) | Two-variable confusion → live inequality chip "weight 4 ≤ gravity 4 → floats" shown when a Ballast/Glyph is selected |
| `MECH-007` | Combine Seal + Carry Sum | Gate opens iff `A+B=T`; T 10..18 shows carry | LVL-02-01 (Carry 04-01) | Make a sum → sum with bounds and bound links → two-digit carry with place-value display | Competence (Heuristic: insight; brief Value Combination) | Arithmetic anxiety → display shows live sum and missing addend highlight; no typing required |
| `MECH-008` | Bound Link | Members share one value until Solo | LVL-02-02 | Recognise linked movement → avoid moving both → split with Solo | Competence (Heuristic: constraint puzzle) | Players miss why both moved → chain link visual + both objects pulse when either shifts |
| `MECH-009` | One's Solo | Solo Crest splits Bound Link (needs One's gift) | LVL-02-02 | Solo a pair → solo under a moving platform → pick which pair to split | Relatedness, autonomy (Limited/Heuristic: narrative transportation) | Crest not noticed → golden crest glow + contextual Interact chip appears when in reach |
| `MECH-010` | Two's Twin Echo | Twin Frame toggles a live mirrored copy of a bridge/platform | LVL-02-03 | Mirror one bridge across same gap → mirror a platform as second step → toggle while standing elsewhere | Relatedness, competence (Limited/Heuristic: narrative transportation) | Echo mistaken for shiftable → echo has dashed twin outline and cannot be selected; Tooltip "This is Two's echo" |
| `MECH-011` | Three's Twist & Weave Seal | Twist cycles operators in allowed set; gate opens iff op result = T | LVL-02-04 | Twist +→× → choose values for ×/− → choose operator + values with bounds | Playfulness, competence (Limited/Heuristic: discovery; brief "unexpected combinations") | Operator symbols confuse → words + symbols + live evaluation; Twist dial locked before Three |
| `MECH-012` | Mend Frame & World Reconstruction | SUM / MATCH / CHAIN pattern → permanent Fracture repair | LVL-03-01 | Mend stair (SUM) → match twins → chain three consecutive numbers | Competence, ownership/awe (Heuristic: ownership; brief Sequence Puzzles + World Reconstruction) | Reconstruction hides path state → logic immediate, repaired cells brighten; reduced-motion static overlay |
| `MECH-013` | Shuttle & Speed | Timed rail platform; speed 1–4 cells/s; 18-tick dwell; riding; re-sync | LVL-03-02 | Board at dock → set speed 4 for quick crossing → re-sync to change phase | Competence (Heuristic: flow; brief Time Manipulation) | Motion sickness → camera fixed; reduced-motion snaps the Shuttle to each cell with a 120 ms fade instead of gliding (logic and ticks unchanged). |
| `MECH-014` | Pulse Gate & Tempo Glyph | Gate open iff `(t mod 12b) < 3b`; b 1–4 shiftable; open-commit safe | LVL-03-03 | Watch the beat ring → sync one Shuttle → tune Tempo + two Shuttles | Competence, curiosity (Heuristic: pattern recognition; brief Time Manipulation) | Timing frustration → 1.5 s dwell, 1.0 s+ overlaps at authored solutions, no harm, beat ring + dock preview, solver hints; clock values directly visible |
| `MECH-015` | Carry Sum (variant of Combine Seal) | Combine target 10–18; two-digit place-value display | LVL-04-01 | Build a 10+ sum → carry with bounds → carry under time pressure? none | Competence, curiosity (Heuristic: insight; brief Beyond Infinity / place value) | Two-digit legibility → 96 px two-digit numerals on plaque; columns highlight tens digit on carry |
| `MECH-016` | Safe-Revert | Auto-return to last safe static cell when geometry vanishes/moves beneath Zero | LVL-01-01 (rule active) | Experience retract → trust Undo → exploit Safe-Revert deliberately in puzzles | Autonomy, competence (Heuristic: forgiving systems; Research: competence) | Players think it's a fail → warm shimmer + no sound scold; tooltip "Zero is safe — nothing lost" |
| `MECH-017` | Undo / Reset / Restart | 512-step Undo; Reset to initial state <1 s; free | LVL-01-01 | Single undo → undo a chain → reset then take a different idea | Autonomy (Research: self-determination; Heuristic: low-stakes experimentation) | Undo through mend surprises → preview glow shows what will revert; Safe-Revert covers Zero on repaired cells |
| `MECH-018` | Hints & auto-assist | Free 3-tier solver hints + 120 s auto-assist pulse | LVL-01-01 | Open hints → follow Tier 3 → self-serve Tier 1 | Competence (Heuristic: scaffolding; ethics rules 4–5) | Hint dependency → Tier 1 requires no numbers; first hint after 30 s only on request |
| `MECH-019` | Story Beats, Companion Gifts & Final Choice | 35 skippable beats mapped to rooms/screens; gifts unlock abilities; final ANCHOR/RENEW choice | LVL-01-01 / LVL-02-02 / LVL-04-06 | Meet Zero → meet companions and use gifts → make the final choice | Relatedness, curiosity, closure (Limited/Heuristic: narrative transportation; Heuristic: peak-end) | Story skipped → one-line HUD objective remains; Journal replays beats and gift explanations |
| `MECH-020` | Number Journal | Archive of discovered beats, gifts and mended rooms; replay beats | SCR-MENU-03 (from start) | Read discovered beats → replay a gift explanation → revisit mended rooms | Closure, relatedness (Heuristic: Zeigarnik closure) | Journal too text-heavy → tabs (Story / Friends / Mended) with emblem thumbnails and one-line summaries |

**Mastery cadence:** each mechanic is taught in a tutorial room, practised in the next 1–2 rooms, then combined; relief rooms after each chapter's hard ramp (LVL-02-05, 03-05, 04-04) use only known mechanics with generous values.

---

## 10. Prototype acceptance criteria

- [ ] The core mechanic (select → Shift ±1 / Zero Reset → world resolves → walk) is explainable in one sentence and playable in P1/P2.
- [ ] Player goal, law shapes, feedback and consequence are clear in P1 (LVL-01-01 layout) and P2 (LVL-01-04 layout).
- [ ] Pause, Undo, Reset, room complete, one story beat, and quit/return paths work; no fail state exists.
- [ ] The one thing that must be fun — one numeral change reshaping the world then chaining — is the first thing tested.
- [ ] Every prototype mechanic has a Psych Rationale and edge cases recorded (above).
- [ ] No genre-common feature is added without need: no jump, combat, timers, score, stars, currency, inventory, ads or IAP.
- [ ] Gate 4 prototype pass test is run with 5 target players per `test-notes.md` §5; outcome recorded honestly (`HOLD — awaiting prototype test results` until evidence exists, OQ-013).
- [ ] Input-to-feedback ≤ 100 ms and Reset-to-playable < 1 s measured on the minimum device class.

### Acceptance checklist (Mechanics module)
- [x] Core loop and existing play layers stated; missing layers marked `N/A — reason`.
- [x] Every input listed in `CTRL-01..14` with touch, keyboard/mouse, tolerance, feedback, edge cases; intents separated from device events.
- [x] Win and fail defined as exact testable rules; no timers/moves limits; scoring/star boundaries N/A with reason; combo rules stated; precedence order; state machine with entry/exit; edge-case table.
- [x] Objects `OBJ-001..020` tabled with behaviour, physics N/A + state rules, counter-play, Psych rationale, ANM/SFX IDs.
- [x] Physics/determinism plan explicit (`N/A — deterministic grid/state rules`) with tick model, repeatability test, low-FPS/resume rules.
- [x] Tutorial plan covers the first 10 rooms with exact prompts, teaching idea, practice moment, exit condition, accessibility variants; skippable and replayable.
- [x] Hints are free, 3-tier, solver-backed, with auto-assist rules; Undo/Reset rules stated.
- [x] Failure/recovery section states no-fail, Safe-Revert, Reset target, N/A rewarded continue.
- [x] Mechanics `MECH-001..020` each have description, first room, mastery arc, Psych rationale with evidence strength, UX risk and mitigation.
- [x] Prototype acceptance criteria listed; no unsupported genre features included.

**Compliance note:** This file owns all core rules and values. Other files reference the rule rows and IDs above rather than restating them. All IDs used here are registered in `registers/id-registry.md` and expanded in `screens-and-ui.md`, `art-assets.md`, `animation-audio.md`, `levels.md` and `test-notes.md`.
