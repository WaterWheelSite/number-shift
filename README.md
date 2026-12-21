# Number Shift — The World Between Numbers

Complete game design and build plan for **Number Shift — The World Between Numbers**, a 2.5D story-driven number-shifting puzzle adventure about **Zero**, a forgotten numeral who can change the value that defines any object, repairing a world made of arithmetic and discovering that zero is the place that makes every other number possible.

This repository holds the design and production package produced with the WaterWheel gameplay design workflow (`/gameplay`, Standard preset) — **design and build plan documents only; no game code, runtime assets or build artifacts**.

- **Status:** **Design baseline signed off 2026-12-21** — user confirmed all assumed defaults ("Confirm defaults", DEC-021): `ASM-001..018` Confirmed, `OQ-001..012` Resolved, `RSK-011` Closed, 32 requirements Confirmed (design), **build-start gate PASS at design (M0 may begin)**. Design package complete at Standard depth (Gates 1, 2, 3, 5 PASS at design). **Gate 4 prototype result: `HOLD — awaiting prototype test results`** (`OQ-013`). **Gate 6 release readiness: `HOLD — verification pending`** (11-item verification list). No build, test, playtest, profiling, age rating, trademark search or legal sign-off is claimed.
- **Master document:** [`.docs/gameplan/GAME-DESIGN.md`](.docs/gameplan/GAME-DESIGN.md)
- **Progress, next actions and open items:** [`.docs/gameplan/PROGRESS.md`](.docs/gameplan/PROGRESS.md)
- **Package root:** `.docs/gameplan/`

## What the package contains

- **Profile and routing:** `profile.md` (game profile, separate classification axes, falsifiable Experience Hypothesis, 2-room prototype), `module-activation.md` (18 ACTIVE / 5 NOT APPLICABLE / 0 BLOCKED), `reuse-register.csv` (22 candidates: 18 NEW / 3 REUSE / 1 CONFIGURE).
- **Core play and content:** `mechanics.md` (deterministic 28×13 integer value-law model, 20 mechanics, 20 objects, 14 controls, 15 tutorial prompts, tick/time-sync rules, Safe-Revert, no-fail), `levels.md` (4 chapters × 6 rooms = 24 rooms, 8 full samples, 16 compact specs, `room-schema/1`, machine examples in `data/rooms/`), `narrative.md` (Zero, One, Two, Three, The Sum; 35 story beats; 4 mystery boxes; final choice ANCHOR/RENEW with two epilogues), `reward-map.md` (5-step colour ladder, 24 reward rows), `ethics-audit.md` (36 rows, all PASS at design, 0 open FIX).
- **Presentation:** `screens-and-ui.md` (19 screens, tokens, 2.5D look, components, UI/MAP inventory, Unity prefab plan), `art-assets.md` (art direction, 4 chapter worlds, law-family shapes, 132 `AST` IDs → 214 image outputs), `animation-audio.md` (138 animations = 20 generated character sheets + 118 procedural; 78 SFX base / 122 variant files; 16 music tracks/layers; 7 haptics).
- **Operations, technical and release:** `analytics-privacy.md` (28 consent-gated, default-off, PII-free events), `technical-plan.md` (Unity 6000.3 LTS + URP 2D, pure C# domain shared with headless solver, 19 systems, save v1, budgets, CI, cheats strip), `accessibility-localization.md` (15 measurable rules, English launch), `test-notes.md` (118 test cases, 2-round playtest protocol, prototype scope/placeholders, honest Gate 4/6 `HOLD` outcomes), `release-legal.md` (policy `POL-001..010`, licences `LIC-001..014`, MVP/cut list, roles, milestones M0–M7, budget assumptions, store copy, 18 s video storyboard, 6 screenshot plan, soft launch, 90-day plan, privacy inventory, IP clearance), `asset-engine.md` (mandatory final prompt pack: 352 generated prompts + 118 procedural rows + 8 source-only rows; coverage PASS — zero missing prompts).
- **Registers:** `requirements.md` (32 Confirmed at design by DEC-021, 0 Verified), `id-registry.md`, `assumptions.md` (18 Confirmed by user 2026-12-21), `decision-log.md` (21, incl. DEC-021 design-baseline sign-off), `open-questions.md` (OQ-001..012 Resolved; OQ-013 Open), `risk-register.md` (13 Open with mitigations; RSK-011 Closed), `policy-register.md` (10 checked 2026-12-21), `traceability.csv` (170 rows, all `Specified`).

## Next step

1. Build team: start **M0** now that the build-start gate is PASS at design (DEC-021) — create the Unity 6000.3 LTS + URP 2D project, CI skeleton and `Tools.DomainHarness`, build the 2-day greybox prototype P1/P2 (`TEMP-ASSET-001..020`), then run the **Round 1 5-player playtest** (`.docs/gameplan/test-notes.md` §4.1) to convert Gate 4 from `HOLD` (`OQ-013`).
2. Producer/legal: trademark/similarity search, licence proofs and contractor IP assignments, privacy policy, age ratings and regional legal review; re-check policy URLs on submission day.
3. Designer: support M0/M2 with room validation, hint/tutorial tuning and playtest analysis; route any scope change through the Decision Log.
