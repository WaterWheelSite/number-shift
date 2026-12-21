# Number Shift — The World Between Numbers

Complete game design and build plan for **Number Shift — The World Between Numbers**, a 2.5D story-driven number-shifting puzzle adventure about Zero, a forgotten numeral who can change the value that defines any object, repairing a world made of arithmetic and discovering that zero is the place that makes every other number possible.

This repository holds the design and production package produced with the WaterWheel gameplay design workflow (`/gameplay`, Standard preset) — **design and build plan documents only; no game code or build artifacts**.

- **Status:** Gate 1 (Profile, Checkpoint 1) complete and awaiting `"continue"` — the full Gate 2–6 design package is not yet written. Assume defaults are listed as open `ASM-001..018` and `OQ-001..013` in the registers.
- **Master document:** [`.docs/gameplan/GAME-DESIGN.md`](.docs/gameplan/GAME-DESIGN.md)
- **Progress, next action and open items:** [`.docs/gameplan/PROGRESS.md`](.docs/gameplan/PROGRESS.md)
- **Package root:** `.docs/gameplan/`

## What exists at Checkpoint 1

- **Profile and routing:** `profile.md` (game profile, separate classification axes, falsifiable Experience Hypothesis, smallest 2-room prototype), `module-activation.md` (18 ACTIVE / 5 NOT APPLICABLE / 0 BLOCKED).
- **Registers:** `requirements.md` (32 drafted requirements), `assumptions.md` (18 open), `decision-log.md` (8 Gate 1 decisions), `open-questions.md` (13 open), `risk-register.md` (14 risks), `policy-register.md` (planned rows), `id-registry.md`.
- **Control:** `GAME-DESIGN.md` (Gate 1 master snapshot), `PROGRESS.md`, `deliverable-manifest.md`.

## Planned after `"continue"` (Gate 2–6)

- **Reuse audit:** `reuse-register.csv`.
- **Core play and content:** `mechanics.md` (deterministic 28×13 value-law model, 20 mechanics, 20 objects, 14 controls), `levels.md` (4 chapters × 6 rooms = 24 rooms, 8 full samples, `room-schema/1`, JSON examples), `narrative.md` (Zero, One, Two, Three, The Sum; 35 story beats; final choice with two epilogues), `reward-map.md` (24 reward rows), `ethics-audit.md` (full audit).
- **Presentation:** `screens-and-ui.md` (19 screens), `art-assets.md` (2.5D look, chapter worlds, law-family shapes, asset register), `animation-audio.md` (animation, SFX, music, haptics).
- **Operations, technical and release:** `analytics-privacy.md`, `technical-plan.md`, `accessibility-localization.md`, `test-notes.md` (test cases + 2-round playtest protocol + honest Gate 4/6 HOLD assessment), `release-legal.md`, `asset-engine.md` (every generated asset prompt; coverage audit).
- **Registers:** `traceability.csv` and finalised requirements/IDs/decisions/risks.

## Next step

Reply `"continue"` (or `"Keep defaults"`) at Checkpoint 1, or answer OQ-001 (platforms), OQ-002 (business model), OQ-003 (preset), OQ-011 (supporting cast/ending canon) or OQ-012 (companion abilities) first to adjust the defaults before the design package is written.
