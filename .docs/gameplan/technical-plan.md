# Technical Plan — Number Shift — The World Between Numbers

Owner of: Unity baseline, architecture and system boundaries, save/load, determinism, performance budgets, platform adaptation, build/CI/release/rollback, debug/cheat menu and coding standards. General engineering principles live in `references/unity-production-standards.md`; rules/state machine in `mechanics.md`; room data in `levels.md`; UI plan in `screens-and-ui.md`; test cases in `test-notes.md`.

Evidence labels follow `SKILL.md`. All budgets are `ASM` starting values to be measured on real devices before release. **No build, profiling, soak or device test has been run yet — technical verification is `HOLD`.**

---

## 1. Technical baseline

| Item | Decision | Exact version or rule | Reason | Owner |
|---|---|---|---|---|
| Unity version | LTS policy | **Unity 6000.3 LTS**; record exact patch at project start (org tooling references `6000.3.30f1`); verify current LTS patch before install | Stability, long support | Unity developer |
| Render pipeline | **URP 2D Renderer** + 2D Lights + post-processing (bloom/vignette limited by flash budget) | URP package version matching Unity 6000.3 LTS | 2.5D look, pooled VFX, mobile performance | Unity developer |
| Scripting backend | IL2CPP (Android ARM64 + ARMv7 if store requires, iOS ARM64, Windows x64, macOS universal) | IL2CPP release; Mono only for Editor | Performance/stripping | Unity developer |
| Minimum OS | Android 8.0 (API 26) minimum, target API per `POL-002` at build time; iOS 15+; Windows 10 x64+; macOS 12+ | Verify current store policy (`POL-001..003`) | Compatibility | Unity developer |
| Input | Unity **Input System 1.x** behind `GAME-INPUT-01` intent layer; touch, mouse+keyboard; gamepad optional later (not in scope) | Touch + keyboard parity; no legacy Input Manager gameplay calls | Touch/keyboard parity, testability | Unity developer |
| UI text | **TextMeshPro** (UGUI) with Fraunces + Nunito Sans font assets (`AST-FONT-001/002`), dynamic SDF atlases | 100 % / 150 % text scaling; no baked text | Crisp text, localization | UI developer |
| 2D tools | Sprite Renderer, 2D sorting layers, orthographic camera, custom integer domain; **no Physics2D for puzzle outcomes** | 80 px cells, PPU 100 | Determinism, 2.5D staging | Unity developer |
| Data format | Room files `room-schema/1` JSON (streaming data under `Assets/Data/Rooms` / Addressables); tunable config in ScriptableObjects (`GameConfig`, `AudioConfig`, `AccessibilityConfig`); strings in keyed JSON string tables | Validated before build; IDs stable | Designer workflow, validation | Unity developer + designer |
| Testing | **Unity Test Framework** EditMode + PlayMode; headless domain harness (`GAME-SOLVER-01`) runnable outside Unity in CI | NUnit; 118 planned test cases (`test-notes.md`) | Automated regression | QA lead |
| Localization | Keyed string table (`Strings/en.json`), generated `Strings` C# accessors; no Unity Localization package required at launch | English only (ASM-013); expansion-ready | Simple, testable, pseudo-loc ready | UI developer |
| Version control | **Git** + **Git LFS** for art/audio/fonts (`.png`, `.psd`, `.wav`, `.ogg`, `.ttf`, `.otf`) | Main branch protected in org; PR review for code/content | Team workflow, binary assets | Producer |
| Vendor naming | Analytics/consent behind abstract interfaces; no ad/IAP/notification SDK exists; platform services referenced by function only | N/A for ads/IAP | Privacy/portability | Unity developer |

---

## 2. Architecture and key systems

### 2.1 Layers and assemblies

| Layer / assembly | Responsibility | Depends on |
|---|---|---|
| `Game.Domain` (asmdef, `noEngineReferences: true`) | Pure C# integer model: `RoomDefinition`, `RoomState`, `ResolveRoom`, `TickDevices`, `ApplyCommand`, `SafeRevert`, `GoalEvaluator`, `Solver`, `HintGenerator`, `SaveModel` (POCO). Shared by runtime and headless tests/solver. | .NET standard only |
| `Game.Application` | Use cases: room session lifecycle, progress/journal/unlock, gift unlock, hint tiers, tutorial step, consent state, analytics decision; orchestrates Domain + interfaces. | Domain |
| `Game.Infrastructure` | Save file IO (atomic + backup + migration), analytics queue/collector adapter, consent store, string table loader, clock service, error logging. | Domain, Application |
| `Game.Presentation` | MonoBehaviours, scene flow, input adapter, room view binder, animation/tween runner, VFX pool, camera rig, audio manager, haptics, UI (uGUI/TMP), tutorial coach. | Application, Infrastructure |
| `Game.Content` | ScriptableObjects for config, addressable labels, room JSON assets, audio/art references, ID constants generated from registry. | Domain (data types) |
| `Game.Tests` (EditMode + PlayMode) | Rule-table tests, solver/replay validation, save/migration, UI flow, input/intent, analytics adapter, perf smoke. | All |
| `Tools.DomainHarness` (CI console, C# net8.0 or python-compatible) | Loads all 24 room JSONs, validates schema + solves, checks hints/solutions/line-lengths and prints a report; no Unity dependency. | Domain |

**Dependency rule:** `Game.Domain` never references `UnityEngine`; presentation/physics/animation can never change puzzle outcomes. `Game.Presentation` subscribes to domain events; it never mutates `RoomState` directly.

### 2.2 Scene and load strategy

- **Scenes:** `Empty` (persistent services: save, input, audio, analytics, consent, flags, UI manager), `Boot` (splash + warm-up), `MainMenu`, `Map`, `Gameplay` (additive: `RoomStage` built from JSON, HUD canvas, overlay canvases). On `Gameplay` exit, the room stage is destroyed and the chapter's addressable group is released when leaving the chapter.
- **Loading thresholds:** boot → menu when core config/fonts/UI atlas + save loaded (≥ 1.2 s splash). Map → room when `room-schema/1` validated + chapter sprites/audio handles resolved; `SCR-PLAY-01` covers load (target ≤ 0.8 s). Chapter change preloads the next chapter's ENV/MUS group asynchronously while the Chapter Card is shown.
- **Addressables groups:** `Core`, `UI`, `Map`, `Chapter1`, `Chapter2`, `Chapter3`, `Chapter4`, `Characters` (portraits + per-chapter character sheets), `Audio_SFX`, `Audio_Music`. Unload chapter group on leaving chapter; never unload `Core`/`UI` until app quit.
- **Seeded randomness:** none in domain logic. Presentation-only random variation (particle jitter, SFX variant pick) uses a non-gameplay `System.Random`/Unity random seeded per session from `clock`, logged in dev builds only; it never feeds `Resolve`.
- **Event subscriptions:** all presenters bind in `OnEnable` and unbind in `OnDisable`; pooled objects are reset on release; no static event leaks; 0 B GC per frame steady-state target.

### 2.3 Key system table

| System | Responsibilities | Interface / events | Failure and offline behaviour | Test hooks |
|---|---|---|---|---|
| `GAME-CORE-01` | App bootstrap, scene loading, state machine `SYS-001..014`, pause/resume, lifecycle (background/foreground), global error boundary | `IGameFlow`, `EnterRoom`, `CompleteRoom`, `OpenChoice`, `ResumeFromPause`; events `StateChanged` | Failed boot/room load → `SCR-SYS-05` Retry/Back; offline fully playable | EditMode state-transition tests; PlayMode flow smoke |
| `GAME-GRID-01` | Parse + validate `room-schema/1`; build `RoomDefinition`; static solids; object instances; IDs; authoring errors | `IRoomLoader.Load(id) -> RoomDefinition`; `RoomValidator.Validate(def)` | Invalid room → `SYS-013` error dialog with Retry/Map, logged as `room_data`; never crashes | Validator tests on 24 rooms (`TC-DAT-001`) |
| `GAME-RULES-01` | Pure integer `ResolveRoom(state)`: Shift ±1, Zero Reset, Spanbridge, Ballast/Gravity, Null Door/Projection, Combine/Weave, Bound/Solo, Twin Frame/Echo, Mend/Fracture, Exit goal, Safe-Revert, undo snapshots | `ApplyCommand(state, cmd) -> ResolveResult`; `Undo(state)`; snapshot/hash | Pure functions never throw on valid states; rejected commands return reason codes | Rule-table + property tests; 100-run repeatability (`TC-GP-001`); hash dump |
| `GAME-TIME-01` | Integer tick clock (1/12 s); Shuttle position/dwell/speed; Pulse Gate window; Tempo change and re-sync; pause clock | `Tick(state, ticks)`; `TimedParamsChanged` | Clock cannot be affected by frame rate/time scale; resumes exact tick after pause | Boundary tests b=1..4, s=1..4, L=1..4; solver compare (`TC-GP-014..017`) |
| `GAME-SOLVER-01` | Headless BFS/A* over `(zero cell, values, bound/solo flags, twin frame flags, repaired flags, clock phase)`; shortest path; 3-tier hint extraction; replay validator; CI room report | `Solve(def, state) -> Solution?`; `NextHint(def, state, tier)`; CLI `--validate-all` | If no solution within 60 000-state cap → build fails with room ID; never runs in player builds except dev menu | All 24 rooms solve; hints match first action; 8 sample solutions verified (`TC-DAT-001/002`, `TC-GP-003`) |
| `GAME-INPUT-01` | Device input → intents (`MoveLeft/Right`, `Select`, `ShiftMinus/Plus`, `ZeroReset`, `Interact`, `Deselect`, `Undo`, `Reset`, `Hint`, `Pause`, `Skip`, `Navigate`, `FocusNext`); debounce/hold; touch layout; keyboard focus | `IInputSource` → `InputIntent` events | Input disabled during non-interruptible overlay; focus loss cancels holds; touch cancel on pointer exit | PlayMode input tests; keyboard-only flow; touch target map |
| `GAME-SAVE-01` | Versioned atomic save `save.json` (schema v1), backup `save.bak`, migration chain, corruption recovery, debounced writes, size cap ≤ 64 KB | `ISaveStore.Load()/Save(model)`; `SaveResult`; `Migrate(json)` | Write failure → keep old save, show `SCR-SYS-05` save_failed, continue current session in memory; corrupt main → load `.bak`; both corrupt → fresh save with warning, completed progress reported honestly | Kill mid-write simulation, storage-full mock, corrupted JSON, migration v0→v1, rapid saves (`TC-SAV-001..006`) |
| `GAME-PROGRESS-01` | Room/chapter unlock, room completion, journal entries, gift flags (ASM-016 order), tutorial flags, mysteries, final choice, epilogues; in-room undo history is NOT saved | `ProgressService` (`CompleteRoom`, `DiscoverBeat`, `GrantGift`, `RecordChoice`, `CanEnter`) | Pure logic; persists through save service; idempotent completed-room claims | EditMode progress tests; PlayMode flow tests (`TC-PRG-001..004`) |
| `GAME-UI-01` | Screen stack (19 screens), popup stack, back handling, focus rings, HUD binding, Shift Dial, Journal, Gift Cards, Final Choice, dialogs, toasts, text scaling, screen-reader metadata | `IUiRouter.Show(screen, args)`, `Back()`, `IUiView` bindings; events `Intent` | Missing asset → placeholder or hidden element with error log; never blocks Pause/Back; rapid taps guarded 300 ms | PlayMode navigation/back/focus/layout tests (`TC-UI-001..014`, `TC-INP-001..005`) |
| `GAME-AUDIO-01` | Music base/melody layers, stingers, ducking, SFX pool (24 voices, priorities), variant/pitch rotation, quiet dip, haptics toggle, audio focus/lifecycle | `IAudioService.PlaySfx/PlayMusic/SetLayer/Duck/PauseAll`; `IHaptics` | Missing audio asset → silently skip + log once, gameplay unaffected; focus loss pauses/mutes and restores; offline N/A | Trigger log test, variant rotation, sound-off playthrough, mix/loudness checks (`TC-AUD-001..012`, `TC-ANI-008`) |
| `GAME-ANALYTICS-01` | Event schema `ANL-001..028`, consent gate, offline queue cap 200, dedupe, batch ≤ 20, backoff 5→60 s, PII sanitisation, withdrawal purge | `IAnalytics.Track(eventId, params)`, `SetConsent(bool)`, `Withdraw()` | Never blocks or fails gameplay; queue dropped oldest at cap; no adapter/vendor at launch → events can stay local/discarded safely; no event before consent | Recorder-adapter tests (`TC-ANL-001..006`) |
| `GAME-CONSENT-01` | Consent state (default off), first-ask eligibility (after first Room Complete only), settings change, withdrawal → queue clear, persistence | `IConsentStore` (`State`, `Grant`, `Decline`, `Withdraw`) | Offline-safe; rejecting blocks nothing; state persisted | EditMode + PlayMode consent tests |
| `GAME-TUT-01` | Prompt state machine `TUT-001..015`, triggers, highlight/hand/arrow, wrong-input nudge, skip/replay, `tutorial_seen[]`, accessibility variants | `ITutorialCoach.Show(tutId)`, `NotifyIntent(intent)`, `Skip()` | Missing prompt content → skip gracefully; replay from How to Play | Tutorial tests (`TC-TUT-001..004`) |
| `GAME-HINT-01` | 3-tier hint generation from solver, hint popup content, highlight targeting, 120 s auto-assist pulse (max once / 5 min), 3-reset nudge | `IHintService.GetHint(tier)`, `TickAssist(dt, focused)` | If solver yields no path (should be impossible in valid rooms) shows Tier-1 authored text only; never blocks; no purchase path | Hint matches solver, auto-assist timing (`TC-GP-020..022`) |
| `GAME-CAM-01` | Side-scroll follow pan within 4-cell spare width, chapter/reconstruction/choice camera moves, reduced-motion static framing, foreground/parallax factors | `ICameraRig.SetTarget`, `PlayTransition(kind)` | Camera cannot affect logic; loss of focus pauses tweens | PlayMode camera tests |
| `GAME-VFX-01` | Pooled particle bursts, numeral morph helper, bloom/sweep/streak pools, colour-combo ladder visuals, quiet dip, reduced-motion static substitutions, flash-budget guard | `IFeedback.Play(eventId, context)` backed by `DM-*`/`ANM-*` IDs | Pool exhaustion drops newest low-priority particle (never P1 gameplay clarity); reduced motion bypasses motion; flash guard clamps sequences | Pooling, flash review, reduced-motion tests (`TC-ANI-001..008`, `TC-A11Y-006`) |
| `ASSETS-01` | Runtime art, animation sheets, SFX, music, fonts, store art; addressable loading/unloading; placeholder gate | Addressables keys + generated ID constants | Missing asset → placeholder in dev, error in release validation; asset audit blocks build if `TEMP-ASSET` present | Asset audit test (`TC-BLD-001`) |
| `ORG-PIPE-01` | Adopted later as build/publishing tooling: profile config, plan+audit dry run, artifact packaging; not a runtime dependency | CLI (`pubpipe`) via CI job | If unavailable, Unity CLI batch build fallback remains | Pipeline dry-run at build start |
| `ORG-SKILLS-01` | Reference standards only (architecture, requirements, verification, release) | Docs | None | None |

**No systems exist for:** ads, IAP, cloud save, accounts, leaderboards, multiplayer/networking, notifications, daily rewards, economy. They are N/A under ASM-003 and the premium offline scope.

---

## 3. Save system

- **File:** `save.json` in `Application.persistentDataPath` (UTF-8 JSON, schema version `1`), max **64 KB**; backup `save.bak` (previous good save); temp `save.tmp` for atomic replace.
- **Saved data (schema v1):**

```json
{
  "schema_version": 1,
  "install_id": "uuid-v4",
  "created_at_utc": "2026-12-21T00:00:00Z",
  "progress": {
    "rooms_completed": {"LVL-01-01": true},
    "chapters_completed": [],
    "current_room": "LVL-01-02",
    "mended_rooms": []
  },
  "narrative": {
    "beats_seen": ["STB-001", "STB-002", "STB-003"],
    "gifts": {"one": false, "two": false, "three": false},
    "tutorial_seen": ["TUT-001", "TUT-002"],
    "mysteries_answered": [],
    "final_choice": "NONE",
    "epilogues_seen": []
  },
  "settings": {
    "music": true, "sfx": true, "haptics": false,
    "reduced_motion": false, "high_contrast": false,
    "text_scale": 1.0, "colour_palette": "standard",
    "music_volume": 7, "sfx_volume": 8
  },
  "consent": {"analytics": false, "decided": false, "decided_at_utc": null},
  "flags": {"tutorial_auto_skip": true}
}
```

- **Not saved:** unsolved in-room state (values, positions, undo stack, clock, twin/solo/mend states within a room). A relaunch reopens the room at its initial state; completed rooms, journal, gifts, settings and choice persist. This is stated to players as "Your mended rooms are saved. Rooms still being solved start fresh."
- **When saved:** room complete (before Room Complete overlay), chapter complete, gift granted, beat seen (debounced 300 ms), final choice confirmed (immediate), settings/consent changes (debounced 300 ms), pause/background (debounced flush), tutorial flag change (debounced 300 ms).
- **Atomic write:** write `save.tmp` → flush/close → if `save.json` exists replace `save.bak` with previous `save.json` → move `save.tmp` to `save.json` (replace). On load: try `save.json`; on parse/schema failure try `save.bak`; if backup succeeds, continue and surface a gentle `SCR-SYS-05` notice ("We restored your backup — your mended rooms are safe.") logged as `save_corrupt`; if both fail, start fresh with notice (never crash, never lose earlier data silently).
- **Size guard:** serialise, then check ≤ 64 KB. State is bounded (typically < 8 KB), so an over-cap result is not expected; if it occurs, the save is refused with a logged error and the previous file is kept.
- **Migration chain:** `Migrate(json)` applies `v0→v1`… sequentially based on `schema_version`; unknown newer version → load backup or fresh with notice. Example: future v2 adding a field gets default via `v1→v2` step; current launch ships v1 only, with migration framework unit-tested using a synthetic v0 fixture.
- **Clock manipulation:** no timers, streaks, daily rewards, offline earnings or time-based unlocks exist, so device clock changes have **no gameplay effect**. `created_at_utc` is informational only and never used for gating. Timed rooms use the integer session tick clock only.
- **Offline / reinstall:** fully offline. Reinstall starts a fresh save (no cloud save at launch); no purchases to restore. Uninstall deletes local save.
- **Tests (`TC-SAV-001..006`):** kill mid-write (tmp exists → main intact/backup good), storage full write failure (keeps previous save, shows dialog, session continues), corrupted main (backup recovery), both corrupt (fresh + notice), migration fixture v0→v1, rapid saves (debounced, no partial file).

---

## 4. Determinism and repeatability

- **No physics-dependent outcomes.** `ResolveRoom` and `TickDevices` are pure integer functions on `long`/`int` state; no floats, no UnityEngine APIs, no Random, no DateTime, no culture-dependent parsing/formatting in the domain. Visual interpolation is presentation-only.
- **Single source of truth:** `Game.Domain` is compiled into both the player and the `Tools.DomainHarness`; the solver uses the same code. CI rejects any room whose solver path does not replay identically through `ApplyCommand`+`Tick`.
- **Clock:** integer ticks (1/12 s). At runtime `GameApplication` calls `Tick(state, ticksElapsed)` with `ticksElapsed = floor(accumulated_seconds × 12)` where accumulator uses `Time.unscaledDeltaTime` clamped per frame to ≤ 0.25 s (to avoid catch-up spikes after hitches); pause/overlays/ad-free/focus loss stop accumulation. No `Time.timeScale` dependence; reduced-motion/hit-stop are visual only and never change tick count for logic.
- **Repeatability test `TC-GP-001`:** 20 representative states (including LVL-01-04, LVL-02-06, LVL-03-04, LVL-04-03, LVL-04-06) × 100 runs × 120 ticks on two device classes (low-end Android + desktop) must yield identical state hashes (`FNV-1a 64` over canonical state fields) and identical solver paths. `TC-PRF-003` repeats on the minimum device for performance.
- **Settled/stuck/out-of-bounds:** no floating physics; values clamped by rules; steps into blocked cells rejected; out-of-bounds impossible by validator + step rule. Safe-Revert defined in `mechanics.md` §3.5. Solver guarantees solution from every authored room's start; Undo/Reset always available.
- **Low FPS / high speed / resume:** logic tick count is frame-rate-independent: process accumulated whole ticks; if more than 24 ticks behind, clamp and drop the excess rather than spiral; tests cover 15/30/60 FPS. Resume restores stored tick and device positions exactly. No background timers.
- **RNG:** none in domain; solver deterministic tie-breaking by canonical action order (MoveLeft, MoveRight, Shift−, Shift+, ZeroReset, Interact, Undo) and state hash ordering for priority ties.
- **Timed-room search:** solver explores clock phase modulo `LCM(shuttle periods, gate period)` bounded ≤ 288 ticks for authored rooms; Wait macro advances to next dwell/window boundary; 60 000-state cap per room; all 24 rooms must solve (build fails otherwise).

---

## 5. Performance budgets

Target **60 FPS, never below 30 FPS**. Budgets below are `ASM` starting values measured on real devices. WebGL is **N/A — not a target platform (ASM-002; OQ-001)**; if a web target is later requested, add a WebGL budget row and `POL` entries before design.

| Metric | Low-end Android (2 GB RAM class) | Mid Android | High Android / iPhone | Desktop (Win10/macOS 12) | Notes |
|---|---|---|---|---|---|
| Target FPS | 60 target / ≥ 30 floor | 60 | 60 | 60 (uncapped option) | Measured in Ch3 timed room + reconstruction |
| Draw calls | ≤ 90 | ≤ 120 | ≤ 150 | ≤ 180 | SRP batcher, atlases, pooled particles |
| Working memory | ≤ 450 MB | ≤ 650 MB | ≤ 800 MB | ≤ 1.2 GB | Texture ≤ 96 MB low-end; audio ≤ 24 MB |
| Initial download / build size | ≤ 120 MB AAB | ≤ 140 MB | ≤ 160 MB | ≤ 260 MB | Verify store limits via `POL-001/003` |
| Cold start time | ≤ 3.5 s | ≤ 2.8 s | ≤ 2.2 s | ≤ 2.0 s | Boot → menu interactive |
| Room load time | ≤ 0.8 s | ≤ 0.6 s | ≤ 0.5 s | ≤ 0.4 s | Covered by `SCR-PLAY-01` |
| Restart / Reset Room | ≤ 1.0 s (goal ≤ 0.5 s) | ≤ 0.5 s | ≤ 0.4 s | ≤ 0.3 s | Tap Reset → playable (`TC-GP-012`) |
| GC allocation per frame (gameplay) | 0 B steady-state | 0 B | 0 B | 0 B | Pooled VFX/events; no LINQ in hot path |
| Texture / audio memory | ≤ 96 MB / ≤ 24 MB | ≤ 120 MB / ≤ 24 MB | ≤ 150 MB / ≤ 24 MB | ≤ 220 MB / ≤ 32 MB | Chapter atlases unloaded on chapter exit |
| Input-to-feedback latency | ≤ 100 ms | ≤ 100 ms | ≤ 100 ms | ≤ 100 ms | Press-down anim + SFX start; measured on low-end |
| 30-minute soak | No leaks; ≥ 55 FPS avg; memory stable ± 5 % after warm-up; safe thermal | Required | Required | Required | Run in Ch3 timed room with repeated reconstruction resets |

**Battery/heat check:** low-end Android 20-min play at 60 FPS target; surface temperature ≤ 38 °C ambient 25 °C (`ASM`); if exceeded, lower ambient particle caps/disable far-layer animation on low-end tier via quality tier setting. **Memory warnings:** on `OnLowMemory`/low-memory warning, drop unused chapter atlases and VFX pools; log `low_memory` on `app_open`; never crash on allocation failure (graceful fallback to static backgrounds). **Scene warm-up:** pre-warm reconstruction/confetti pools during Room Intro Card to avoid hitches.

---

## 6. Platform adaptation

| Platform | Build format & size rule | Session expectation | Features trimmed | Input | Ad flow differences | Save/lifecycle notes |
|---|---|---|---|---|---|---|
| Android 8.0+ (mobile landscape touch-first) | AAB (ARM64 + ARMv7 as required by store), target API per `POL-002`, size per budgets; verify current platform policy (`POL-001/002/005/007`) | 10–20 min **landscape** sessions; safe-area/notch aware | Low-end quality tier (fewer ambient particles, simplified parallax animation, static fallback on low memory); no ads/IAP | Touch pads + Shift Dial; gestures not required | N/A — no ads | Auto-save on background; process death → room restarts from initial state, completed rooms kept; Back = Pause/close popup; immersive landscape lock |
| iOS 15+ (mobile landscape touch-first) | IPA (ARM64), size per budgets; house icon; verify current platform policy (`POL-003/004/006/008`) | Same | Same low-end tier on older devices; no ATT prompt (no tracking) | Touch | N/A | Auto-save on resign active; audio obeys the hardware mute switch; haptics optional and default off |
| Windows 10 x64 (desktop secondary) | Standalone x64 build/direct download or store if later chosen; size per budgets; add `POL` rows if store chosen | Longer sessions up to 45 min possible | Full quality default; windowed 16:9/4:3 resizable with letterbox | Mouse + keyboard (`CTRL-01..14` keyboard equivalents); focus rings | N/A | Save on focus loss; fullscreen/window toggle at OS level; Alt-F4 → confirm? OS close triggers save flush first (best effort) |
| macOS 12+ (desktop secondary) | Universal (Apple Silicon + Intel) standalone; notarised if distributed outside store (legal) | Same | Same | Mouse + keyboard | N/A | Same as Windows; Cmd+Q flushes save |

**Platform notes:** orientation locked to landscape on mobile; Android back mapped to close popup → Pause; web/private-browsing/context loss N/A; no deep links/notifications/network dependency; game fully playable in airplane mode. If OQ-001 changes targets (desktop-only, portrait, console, web), this table and budgets are updated with a `DEC` and new `POL` rows.

---

## 7. Build, CI, release and rollback

- **Versioning:** `MAJOR.MINOR.PATCH` + build number (`versionName 1.0.0`, `versionCode` monotonic); build metadata includes git SHA; annotated tags `v1.0.0` mark release commits.
- **Signing:** Android keystore + passwords stored in org secret store (never in repo); iOS certificates/profiles in org CI secret store; desktop unsigned for internal, signed/notarised for public as needed. Secrets not in client; no API keys embedded.
- **Reproducible build steps:**
  1. `git lfs pull` on tagged commit; verify `ProjectSettings/ProjectVersion.txt` matches pinned Unity 6000.3 LTS patch.
  2. Restore Unity packages from `Packages/packages-lock.json`.
  3. Run `Tools.DomainHarness --validate-all` (schema, solver, hints, line lengths, solution replay) → fail build on any error.
  4. Run Unity EditMode tests (domain rules, save, content).
  5. Run Unity PlayMode smoke tests (boot→menu→room P1→complete→map, pause, hint, final choice stub).
  6. Asset audit: every referenced ID exists; no `TEMP-ASSET`; atlases within budget; audio files present; build report.
  7. Build player per platform (IL2CPP, release, stripped, addressables built).
  8. Size/perf gate: artifact size within budget; startup/room-load report attached.
  9. Upload artifact + checksums; create release notes; attach CI report.
  10. Optional `ORG-PIPE-01` `pubpipe` profile step for packaging/store metadata once profiles for Android/iOS/desktop are configured (Gate 2 CONFIGURE).
- **CI pipeline:** GitHub Actions (or org CI) jobs: `domain-validate` (fast, every push), `unity-editmode`, `unity-playmode` (nightly/PR), `build-android`, `build-ios`, `build-desktop` (main/tags), `asset-audit`. `ORG-PIPE-01` integrates at packaging. Cache Unity Library by lockfile hash.
- **Release checklist:** all P0/P1 tests pass on device matrix; crash-free soak; save migration verified; accessibility passes; ethics re-audit PASS; policy register re-checked on submission day; store assets/screenshots captured from release build; legal/trademark sign-off; privacy policy live; support contact set.
- **Staged rollout:** Android closed testing 20–50 testers → staged 10 % → 50 % → 100 % if gates hold (Proceed/Tune/Fix/Stop per `release-legal.md`); iOS TestFlight then phased release; desktop direct update channel.
- **Rollback / kill switches:** `content.roomPack = stable` selects last-known-good room data bundle; any bad content release can revert to previous data bundle in the next update (no remote config/live ops at launch under ASM-003). App rollback = store version halt (Android halt rollout; iOS remove new version from sale) + hotfix; save schema v1 is forward-compatible via migration framework; never downgrade saves destructively (backup kept). Kill switches in `GameConfig` flags: `hints.autoAssist`, `tutorial.enabled`, `analytics.enabled` (still consent-gated), `qualityTierOverride`.

---

## 8. Debug and cheat menu (QA / development only)

**Gate:** `#if UNITY_EDITOR || DEVELOPMENT_BUILD` and a compile-time `ENABLE_CHEATS` define; stripped entirely from release builds. Access: long-press Pause for 2 s in dev builds only (not discoverable by players). **Proof of strip:** `TC-BLD-001` + CI `asset-audit` scans release IL2CPP assemblies/strings for `CheatMenu`, `UnlockAllRooms`, `JumpToRoom`, `CompleteRoom`, `SolverOverlay`, `ForceTimedValue`, `ResetSave`, `DumpResolve`; release build fails if any symbol/string exists; a smoke step attempts the long-press gesture in release and asserts no menu appears.

| Cheat | Function | Gate |
|---|---|---|
| `UnlockAllRooms` | Mark all 24 rooms available (dev profile only) | Editor / DEVELOPMENT_BUILD |
| `JumpToRoom(LVL-*)` | Load any room directly | Editor / DEVELOPMENT_BUILD |
| `CompleteRoom` | Force Exit/goal true and finish room | Editor / DEVELOPMENT_BUILD |
| `SolverOverlay` | Show solver shortest path, state hash, reach cells, object values | Editor / DEVELOPMENT_BUILD |
| `DumpResolve` | Write canonical state hash + resolved object table to log | Editor / DEVELOPMENT_BUILD |
| `ForceValue(objId,value)` / `SetTimed(speed,b,tick)` | Set any value / clock for edge-case tests | Editor / DEVELOPMENT_BUILD |
| `ForceGift(one/two/three)` / `ClearGifts` | Toggle companion gifts for testing locks | Editor / DEVELOPMENT_BUILD |
| `ForceMend(objId)` / `PreviewFracture` | Trigger/undo mend states | Editor / DEVELOPMENT_BUILD |
| `AutoSolveRoom` | Apply solver steps automatically | Editor / DEVELOPMENT_BUILD |
| `ResetSave` / `DumpSave` | Delete or print save (PII-free) | Editor / DEVELOPMENT_BUILD |
| `FpsGraph` / `PerfOverlay` | FPS, draw calls, memory HUD | Editor / DEVELOPMENT_BUILD |
| `DebugConsent` / `SimulateOffline` | Toggle consent and offline queue simulation | Editor / DEVELOPMENT_BUILD |
| `TEMP-ASSET` overlay | Highlight placeholder sprites in dev | Editor / DEVELOPMENT_BUILD (asset audit blocks release) |

No cheat is exposed in any release store build; no cheat affects saves created by release builds (dev builds use a separate `dev_save.json` path).

---

## 9. Coding standards and hygiene

- **Naming/folders:** assemblies as §2.1; `Assets/Scripts/Domain/{Model,Rules,Time,Solver}`, `Application/{Room,Progress,Hint,Tutorial,Consent}`, `Infrastructure/{Save,Analytics,Strings,Logging,Clock}`, `Presentation/{Flow,Input,World,UI,Audio,VFX,Camera,Tutorial}`, `Assets/Content/{Rooms,Config,Audio,Art,Strings}`, `Assets/Art/...` per `screens-and-ui.md` §10. One class per file; file name = type name; namespaces follow `NumberShift.Domain.*`, `NumberShift.Application.*`, `NumberShift.Infrastructure.*`, `NumberShift.Presentation.*`.
- **No magic numbers:** tick length, grid size, value bounds, timing windows, budgets live in `GameConfig` ScriptableObject or `room-schema` data; UI colours/fonts/sizes live in `UiTheme` ScriptableObject generated from `screens-and-ui.md` tokens. Constants in domain for protocol rules (e.g., `TicksPerSecond=12`, `DwellTicks=18`).
- **Error handling:** domain returns explicit result codes (never exceptions for player input); infrastructure catches IO/parse errors and maps to `error_code`; no empty catch; no raw exceptions shown to players; logs sanitised (no PII/paths).
- **Logging levels:** `Dev` (editor/dev builds only), `Info` (lifecycle in dev), `Warn` (recoverable), `Error` (sanitised). Release builds keep only Error in a local ring buffer (≤ 50 entries) for support diagnostics; nothing is uploaded without consent.
- **Review rules:** every PR reviewed by one other developer/designer; domain PRs require a test; content PRs require `domain-validate` pass and designer sign-off; no direct pushes to `main` (PR + CI); god-objects and static service locators avoided; event subscriptions cleaned in `OnDisable`; allocations in hot paths forbidden.
- **Git:** small commits with imperative messages; Git LFS for binaries; tags for releases; no secrets/binaries > 50 MB in normal git (LFS); main protected; release branches from tags.
- **Third-party packages (initial list; versions pinned at M1 and recorded in `LIC-001..014`):** Unity Input System 1.x (Unity Companion License), TextMeshPro (Unity built-in package), Unity Test Framework (Unity Companion License), Addressables 2.x (Unity Companion License), URP 2D (Unity Companion License), Burst/Mathematics only if needed by URP (Unity Companion License). Fonts: Fraunces, Nunito Sans (SIL OFL 1.1). Tools: Git LFS (MIT), Krita/Blender/GIMP optional (GPL — output original art unaffected; verify tool licence rows). No third-party code copied from sibling repos.

---

## 10. Acceptance checklist (Unity Engineering module)

- [x] Unity version policy (6000.3 LTS, exact patch at start), URP 2D, packages and reproducible build steps recorded.
- [x] Scenes, assembly boundaries and 19 key systems with responsibility, interface/events, failure/offline behaviour and test hooks.
- [x] Ads, purchases, analytics, consent and notifications behind interfaces; no ads/IAP/notification systems exist; core gameplay never depends on optional services.
- [x] Save is atomic with backup, schema version, migration chain, size cap, clock-manipulation rule and recovery procedure.
- [x] Physics determinism approach explicit (no physics outcomes; pure integer domain shared with solver; 100-run two-device proof test specified).
- [x] Performance budgets for low/mid/high Android + desktop with 60 FPS target / 30 floor, memory, load time, build size, GC 0 B/frame and 30-minute soak; restart target references `mechanics.md`.
- [x] Platform adaptation table covers Android, iOS, Windows, macOS; policy entries referenced (`POL-001..010`); WebGL N/A with reason.
- [x] Debug/cheat menu listed and proven stripped by compile gate + CI scan/`TC-BLD-001`.
- [x] Multiplayer/network: not requested; no networking designed.
- [x] Coding standards, folder structure, logging, review and LFS rules recorded; third-party licences listed for `LIC-*`.
- [x] Build/CI/release/rollback/kill-switch plan recorded.
- [x] Honest status: no build, test, profile, soak or device measurement exists yet — Gate 6 verification `HOLD`.

**Compliance note:** This file owns technical architecture, save, determinism implementation, budgets, platform adaptation, CI and cheats. Rules/state machines live in `mechanics.md`; UI structure in `screens-and-ui.md`; content schema in `levels.md`; analytics schema in `analytics-privacy.md`; policy URLs in `registers/policy-register.md`; tests in `test-notes.md`.
