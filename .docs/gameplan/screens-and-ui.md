# Screens and UI — Number Shift — The World Between Numbers

Owner of: screen map and flow, 19 screen specifications `SCR-*`, N/A screen list, system UI rules, design tokens, typography, layout/resolution rules, 2.5D look application, component library, UI/MAP asset inventory, Unity scene/prefab plan. Visual-depth rules are owned by `modules/art-and-asset-pipeline.md` and instantiated here; reward colours are owned by `reward-map.md`; motion/audio IDs are defined in `animation-audio.md`.

Evidence labels follow `SKILL.md`. Reference resolution 1920×1080 landscape; all pixel sizes are at that reference.

---

## 1. Screen map

Listed every screen, popup, overlay and state for the game (N/A screens in §1.1).

| Screen ID | Name | Area | Purpose | First reachable | Back / Esc behaviour |
|---|---|---|---|---|---|
| `SCR-BOOT-01` | Splash / Loading | Boot | Studio mark, title splash, short loading animation, asset warm-up | App launch | No back during boot; resumes to `SCR-MENU-01` |
| `SCR-MENU-01` | Main Menu | Menu | Play/Continue, Equation Map, Number Journal, Settings; first-launch prologue `STB-001` | After boot | Android back → exit confirm (`SCR-SYS-05`); desktop Esc → exit confirm |
| `SCR-MENU-02` | Equation Map | Menu | Chapter/room map with nodes, region landmarks, mended markers, mystery markers, next-room preview | Play/Continue / Menu | Back → `SCR-MENU-01` |
| `SCR-MENU-03` | Number Journal | Menu | Story beats, companions & gifts, mended rooms, mysteries; replay beats | Menu / Pause / Room Complete | Back → caller (Menu or Pause) |
| `SCR-SYS-01` | Pause | System | Resume, Reset Room, Hint, Journal, Settings, Quit to Map; current objective recap | Pause button/Back in gameplay | Back → resume exact state |
| `SCR-SYS-02` | Settings | System | Sound, music, haptics, reduced motion, high contrast, text size, language (English), How to Play, Credits, Privacy & Consent, reset save (confirm) | Menu/Map/Pause | Back → caller; changes saved immediately (debounced 300 ms) |
| `SCR-SYS-03` | Privacy & Consent | System | Analytics consent (default off), plain-language explanation, withdraw, privacy policy link | Settings / first launch (optional card after first Room Complete, never before play) | Back → Settings; reject is equal to accept; no gameplay change |
| `SCR-SYS-04` | Credits & Licences | System | Credits, font/audio licences, version/build, support contact | Settings / Main Menu footer | Back → caller |
| `SCR-SYS-05` | Dialog (error / storage / confirm / exit) | System | Generic modal for save failure, corrupted save recovery, exit/quit confirmation, reset save confirmation | Any system event | Back = Cancel/Stay; primary = safe action (Retry/Continue) |
| `SCR-SYS-06` | How to Play | System | Control reference (touch + keyboard), law-family legend, 3-tier hint explanation, tutorial replay picker | Settings / Pause / tutorial skip | Back → caller |
| `SCR-PLAY-01` | Room Intro Card | Play | Room number, title, one-line goal ("Open the Weave Seal and reach the Exit") and law icons present; 0.8 s minimum or tap Continue | Entering any room | Continue/Skip → story beat or Gameplay |
| `SCR-PLAY-02` | Gameplay Room + HUD | Play | Side-view room, Zero, numbered objects, Shift Dial, HUD, beat/dock previews, story overlay trigger | Room loaded | Back/Pause → `SCR-SYS-01`; popups close first |
| `SCR-PLAY-03` | Story Beat Overlay | Play | Skippable 2-line beat with speaker chip and medallion, auto-advance after 4.5 s or on tap after 0.5 s | Authored room triggers / chapter/room flow | Tap Skip/anywhere after 0.5 s; clock paused |
| `SCR-PLAY-04` | Room Complete | Play | Closure: room title, mended stamp, stats-free summary ("Room mended · Journal updated"), Continue, Replay Beat | Entering the open Exit | Continue → next room / chapter card; Back = Continue |
| `SCR-PLAY-05` | Hint Popup | Play | Three-tier hint card: idea / direction / exact step, highlight target in room, "Show me" highlight, Close | Hint button or auto-assist | Back/Close → exact paused state |
| `SCR-PLAY-06` | Final Choice | Play | ANCHOR / RENEW cards with equal prominence, descriptions, defer ("Not yet"), explicit Confirm | Exit entry in LVL-04-06 | Back/Not yet → defer (returns to Exit doorstep); no timer |
| `SCR-PLAY-07` | Chapter / Epilogue Card | Play | Chapter opener/closer card or epilogue text card with emblem/vista, Continue | Chapter start/end; after final choice | Continue/Skip (after 0.5 s) → map/next room; choice epilogue has Continue visible at 1.8 s |
| `SCR-PLAY-08` | Companion Gift Card | Play | Modal announcing One/Two/Three's gift: medallion, ability sentence, gesture icon, Continue | `DM-010` beats in LVL-02-02 / 02-03 / 02-04 | Continue after 0.5 s; Back = Continue; auto-advance disabled |
| `SCR-TUT-01` | Tutorial Coach | Play overlay | Coach bubble, highlight ring, hand/arrow, Skip chip, wrong-input nudge; `TUT-001..015` | First entry to each tutorial trigger | Skip chip; wrong input nudges, no penalty; never blocks Exit/Pause |

### 1.1 N/A screens and states (recorded, never silently omitted)

| Screen / state | Status | Reason |
|---|---|---|
| Shop, Purchase/Restore, IAP, Parent Gate, Start-screen purchase | N/A | Premium one-off (ASM-003); no purchases exist. |
| Ad offer popups, rewarded ads, interstitials, banners, ad-consent management | N/A | No ads exist (ASM-003); analytics consent only. |
| Daily Reward, Daily Puzzle, Streak calendar, Event hub | N/A | No retention/live-ops loop; story-driven premium adventure. |
| Notification Settings | N/A | No notifications exist. |
| Rate prompt | N/A | Not included; store rating flows stay native platform behaviour. |
| Lose / Retry screen, revive offer | N/A | No fail state (ASM-007); Safe-Revert covers losses, Undo/Reset always free. |
| Language picker | N/A | English-only launch (ASM-013); Settings shows "Language: English (launch)". |
| Leaderboards, friends, chat, UGC, cloud save, achievements, photo mode | N/A | Single-player offline story; not requested and no module exists. |
| Web browser-specific states (tab focus, resize, fullscreen) | N/A | Web is not a target platform (ASM-002; OQ-001). Desktop focus loss is handled (pause + audio duck). |
| Tutorial picker as separate screen | N/A | Tutorial replay is a section inside `SCR-SYS-06` How to Play. |

### 1.2 Flow diagram

```text
SCR-BOOT-01 ──► SCR-MENU-01 ◄──────────────┐
                  │  │  │                  │
      Play/Cont.  │  │  └─► SCR-MENU-03 (Journal, replay beats) ─► back
                  │  └────► SCR-SYS-02 (Settings) ─► SCR-SYS-03 Consent / SCR-SYS-04 Credits / SCR-SYS-06 How to Play
                  ▼
             SCR-MENU-02 Equation Map ──(node)──► SCR-PLAY-01 Room Intro
                                                      │
                                                      ▼
                      SCR-MENU-03 ◄──(Pause)── SCR-PLAY-02 Gameplay + HUD ◄──► SCR-PLAY-05 Hint
                                                      │  │  │  ▲
                                     SCR-TUT-01 ◄─────┘  │  └──► SCR-PLAY-03 Story Beat ─► back
                                                          ├─────► SCR-PLAY-08 Gift Card ─► back
                                                          ▼
                                                   SCR-PLAY-04 Room Complete ──► SCR-PLAY-07 Chapter Card ──► SCR-MENU-02
                                                                                      │
LVL-04-06 Exit ──► SCR-PLAY-06 Final Choice ──(Confirm)──► SCR-PLAY-07 Epilogue ──► SCR-MENU-02 (post-game)
```

**Back rules:** Android `Back` / desktop `Esc` closes the top popup/overlay first, then (in gameplay) opens `SCR-SYS-01` Pause; it never discards unsolved in-room state instantly. Exit from `SCR-MENU-01` opens `SCR-SYS-05` confirm. During `SYS-011 FINAL_CHOICE`, Back = "Not yet" defer (no state lost). Navigation/popup buttons debounce ≥ 300 ms; purchase/claim debounce N/A (none exist); room completion claim is idempotent keyed by `LVL` ID. Focus loss/app background auto-pauses and ducks audio; no timers punish while paused (`mechanics.md` §3.8).

---

## 2. Screen specifications

For compactness each screen uses the same field table; "—" means not applicable and is stated where N/A. All `ANM`/`SFX`/`MUS`/`AST` IDs resolve in `animation-audio.md` and `art-assets.md`.

### `SCR-BOOT-01` — Splash / Loading

| Field | Content |
|---|---|
| Purpose | Show studio + title mark, load core assets, route to Main Menu |
| Requirement IDs | `REQ-025`, `REQ-028`, `REQ-032` |
| Preconditions | App launch / cold start / return from error retry |
| Layout | Full-screen bg-deep `#0B1020`; centred logo `AST-UI-021` (560×280) at 42 % height; below, thin numeral loading orbit `ANM-UI-027`; version `vX.Y.Z` caption bottom-right inside safe area; no buttons |
| Elements | `AST-UI-021` title mark, `ANM-UI-027` procedural numeral-orbit spinner (no extra sprite needed beyond `AST-UI-020`), caption text, progress dots |
| States | Loading (default), slow-load caption after 4 s ("Still waking the numbers…"), error → `SCR-SYS-05` |
| Actions | None; auto-advance to `SCR-MENU-01` when load ≥ 95 % and ≥ 1.2 s elapsed |
| Animations in/out | `ANM-UI-030` fade in/out; `ANM-UI-027` loading orbit |
| Sounds | `MUS-001` fades in 600 ms; `SFX-UI-005` optional soft open |
| Back behaviour | None during boot (system back ignored); after 3 s a tap shows "Loading…" |
| Edge cases | Cold start > 3.5 s shows progress caption; asset error → `SCR-SYS-05` Retry/Quit; background during boot pauses loading visuals |
| Accessibility | Title mark has alt text "Number Shift — The World Between Numbers"; loading announced to screen reader; reduced motion: static logo + text "Loading" (no orbit); high contrast: logo on `#0B1020` |
| Analytics | `ANL-001 app_open`; `ANL-002 first_open` on the first run only (consent-gated; nothing fires before consent) |

### `SCR-MENU-01` — Main Menu

| Field | Content |
|---|---|
| Purpose | Start/continue the story; reach Map, Journal, Settings |
| Requirement IDs | `REQ-018`, `REQ-021`, `REQ-026`, `REQ-029` |
| Preconditions | Boot complete |
| Layout | 1920×1080; background = live-ambient Origin Lattice vista (Ch4 far layer dimmed; static in reduced motion). Left-of-centre title block (x 140, y 200): logo `AST-UI-021` + tagline `tagline.main`. Lower-left column (x 140, y 560–960, width 560): **Continue / Play** `AST-UI-001` 560×112, then `Equation Map` `AST-UI-002` 560×96, `Number Journal` `AST-UI-002` 560×96, `Settings` `AST-UI-002` 560×96 with 24 px gaps. Top-right: sound toggle icon chip `AST-UI-003` + version caption. If save exists, "Continue — Chapter N: title · Room X/6" caption above the primary button; if new, prologue `STB-001` plays once before Ch1 card |
| Elements | Primary button, 3 secondary buttons, icon button, chapter caption, version caption, `AST-UI-019-zero` decorative medallion |
| States | New game (primary "Begin the Equation"); Continue (primary "Continue"); all-complete (primary "Revisit the Origin", secondary "Equation Map"); loading disabled state while Scene loads |
| Actions | Primary → `SCR-PLAY-07` CHP-01 opener (new) or `SCR-MENU-02` (continue, focused next room); Map → `SCR-MENU-02`; Journal → `SCR-MENU-03` (`ANL-022 journal_viewed`); Settings → `SCR-SYS-02` (`room_start` fires when a room actually loads, not on the menu) |
| Animations in/out | `ANM-UI-030` fade in 300 ms; buttons `ANM-UI-001/002/003/004`; title idle shimmer only in full motion |
| Sounds | `MUS-001`; `SFX-UI-001` buttons; `SFX-UI-005` panel open |
| Back behaviour | Back/Esc → `SCR-SYS-05` exit confirm ("Leave Numera?" / "Stay" primary, "Quit" secondary) |
| Edge cases | Rapid taps: 300 ms debounce; Continue without save impossible (button disabled with label "Begin"); save corrupted → `SCR-SYS-05` recovery before menu; 4:3 letterbox centres layout; 150 % text wraps tagline and increases button height, spacing preserved |
| Accessibility | 560×112 primary (≥96 px), all targets ≥112 px; focus order primary → Map → Journal → Settings → sound; screen-reader labels/roles; keyboard `Tab`/`Enter`; no colour-only state |
| Analytics | `ANL-003 session_start` on entering the menu; `ANL-022 journal_viewed` when Journal opens; no artificial screen-view events |

### `SCR-MENU-02` — Equation Map

| Field | Content |
|---|---|
| Purpose | Navigate the 4 chapters and 24 rooms; see progress, mended regions, next-room preview and mystery markers |
| Requirement IDs | `REQ-018`, `REQ-021`, `REQ-030` |
| Preconditions | At least one save state (new save opens Map after CHP-01 opener) |
| Layout | Map background `AST-MAP-001`; four chapter regions arranged left→right along a rising number line: CHP-01 lower-left, CHP-02 mid-left islands, CHP-03 mid-right deep shelves, CHP-04 upper-right lattice (visible only when unlocked; locked regions show dim silhouette + padlock). Each region has landmark `AST-MAP-002..005` and 6 room node pins `AST-MAP-006` connected by `AST-MAP-007` path dashes. Top bar: back arrow (left), title "The Equation", Journal + Settings icon buttons (right). Bottom card (always visible, 480 px tall): selected/next room title, law-family icons, best-unknown time omitted, Mended ticks, "Enter Room" primary button; "Next: …" teaser |
| Elements | 24 node pins (`SCR-MENU-02`), 4 landmarks, Zero token `AST-MAP-008`, mystery markers `AST-MAP-009`, top-bar icons, bottom card, primary/secondary buttons |
| States | Node: locked, available (next), current, complete, mended; landmark: broken/dormant vs mended/open; markers hidden/revealed/answered; empty (new save: only LVL-01-01 available); all-complete (post-game: Revisit Origin node active) |
| Actions | Tap node → select, updates bottom card; Enter Room → `SCR-PLAY-01` (fires `ANL-005 room_start` at room load and `ANL-008 chapter_start` on the chapter's first room); Back → `SCR-MENU-01`; Journal/Settings icons → overlays |
| Animations in/out | `ANM-MAP-001` unlock, `ANM-MAP-002` path draw, `ANM-MAP-003` token move, `ANM-MAP-004` chapter reveal, `ANM-MAP-005` completion flourish, `ANM-MAP-006` mystery reveal, `ANM-MAP-007` ambient drift, `ANM-MAP-008` region mended; `ANM-UI-030` screen fade |
| Sounds | `MUS-002`; `SFX-MAP-001` node select, `SFX-MAP-002` room unlock, `SFX-MAP-003` chapter reveal; `SFX-UI-008` locked tap |
| Back behaviour | Back → `SCR-MENU-01`; locked node tap → soft shake + tooltip "Solve the previous room"; no confirm needed |
| Edge cases | Rapid taps debounced 300 ms; completed rooms are not replayed from the map at launch — a completed node shows a "Mended" card with "Replay Beat" only. Small landscape widths pan the map horizontally with drag; 150 % text bottom card grows upward and scrolls; no network needed |
| Accessibility | Nodes are 96×96 px minimum with 16 px gaps; keyboard arrows move focus, Enter selects/enters; screen reader "Room 3 of 6, Where Nothing Stands, available/complete/mended/locked"; state uses icon + label + pattern, not colour alone; reduced motion: no token walk/ambient drift, instant state changes |
| Analytics | Selecting a node fires nothing; Enter Room fires `ANL-005 room_start` at load and `ANL-008 chapter_start` on a chapter's first room (see `analytics-privacy.md`) |

### `SCR-MENU-03` — Number Journal

| Field | Content |
|---|---|
| Purpose | Replay discovered story beats, review companions & gifts, mended rooms and answered mysteries |
| Requirement IDs | `REQ-020`, `REQ-021`, `REQ-032` |
| Preconditions | Reachable from Menu, Pause (resumes after) and Room Complete |
| Layout | Full-screen panel `AST-UI-011`; header with title + back; 3 tabs `AST-UI-009`: **Story**, **Friends**, **Mended**. Story tab: chapter sections with beat rows `List Item` (speaker medallion `AST-UI-019-*`, beat line 1 preview, stamp `AST-UI-026` discovered/unseen, Replay button). Friends tab: 5 companion cards with portrait `AST-CHAR-001..005`, want/flaw/change summary, gift explanation and gesture icon (gift card disabled/locked until unlocked). Mended tab: per-chapter list of mended rooms with room title + one-line description + mystery note when answered |
| Elements | Tabs, list rows, medallions, portraits, stamp sprites, Replay buttons, back icon |
| States | Empty (no beats yet: "Your story will gather here."); locked beats hidden (not shown as blanks); discovered; replayed (no change); 4 chapters complete; mystery note hidden until answered |
| Actions | Tab switch (`SFX-UI-007`); Replay → `SCR-PLAY-03` overlay of that beat (no extra analytics event); Back → caller |
| Animations in/out | `ANM-UI-009` tab, `ANM-UI-015` list bounce, `ANM-UI-025` number tile flip, `ANM-UI-030`; story replay `ANM-PLAY-001/002` |
| Sounds | `MUS-001` low; `SFX-UI-001`, `SFX-UI-007`, `SFX-UI-002` |
| Back behaviour | Back → caller screen at exact previous scroll position |
| Edge cases | Long text wraps with 30–40 % expansion; 150 % text uses scroll; replaying a beat never changes save state; rapid tab taps debounced 200 ms |
| Accessibility | Rows ≥ 96 px tall; screen-reader "Story beat 6, discovered, Replay"; replay captions always on; reduced motion: no tile flip, static rows |
| Analytics | `ANL-022 journal_viewed` with `tab` param |

### `SCR-SYS-01` — Pause

| Field | Content |
|---|---|
| Purpose | Safe interruption: resume, reset, hint, journal, settings, quit to map |
| Requirement IDs | `REQ-016`, `REQ-025`, `REQ-031` |
| Preconditions | `SYS-003..006` gameplay active, or app backgrounded/focus lost |
| Layout | Dim scrim 60 % `#050814`; centred panel `AST-UI-011` 720×820: title "Paused", current room title, objective line; buttons (vertical, 560×96): **Resume** (primary), **Hint**, **Reset Room** (secondary; first tap changes its label to "Tap again to reset" for 2 s, second tap resets), **Journal**, **Settings**, **Quit to Map** (secondary; shows "Completed rooms are kept. This room restarts." caption) |
| Elements | Panel, title, buttons, close icon |
| States | Default; backgrounded (same panel, auto-opened); quitting disabled while save is writing (≤ 150 ms) |
| Actions | Resume → previous state (`SFX-UI-015`); Reset Room → `SYS-010` (`ANL-019 reset_used`; clock reset); Hint → `SCR-PLAY-05` (`ANL-017 hint_used`); Journal → `SCR-MENU-03`; Settings → `SCR-SYS-02`; Quit to Map → confirm inline second tap → `SCR-MENU-02` (`ANL-007 room_quit`) |
| Animations in/out | `ANM-UI-011` open 180 ms; `ANM-UI-012` close 140 ms; `ANM-UI-003/004` buttons |
| Sounds | `SFX-UI-014` enter pause, `SFX-UI-015` exit pause; music ducked −6 dB (attack 80 ms, release 200 ms) |
| Back behaviour | Back/Esc → Resume exact state; Android Back from background does nothing destructive |
| Edge cases | App focus loss auto-opens Pause and pauses clock; repeated pause taps debounced 250 ms; Reset Room confirm resets after second tap within 2 s or auto-cancels; no progress is lost on Resume |
| Accessibility | Focus lands on Resume; focus trap within panel; Escape/Enter work; screen reader announces "Paused, Room X"; reduced motion uses 120 ms fade instead of panel scale |
| Analytics | `ANL-017 hint_used`, `ANL-019 reset_used`, `ANL-007 room_quit` (see `analytics-privacy.md`) |

### `SCR-SYS-02` — Settings

| Field | Content |
|---|---|
| Purpose | Audio, comfort, accessibility, controls reference, account-free privacy/consent and credits |
| Requirement IDs | `REQ-023`, `REQ-024`, `REQ-027`, `REQ-031`, `REQ-032` |
| Preconditions | From Menu, Map or Pause |
| Layout | Panel 1280×920 with header + back; left column tabs/sections: **Audio**, **Accessibility**, **Controls**, **Privacy**, **About**; right content scrolls. Audio: Music, SFX, Haptics toggles + Music/SFX volume sliders (10 steps), all independent. Accessibility: Reduced Motion, High Contrast, Text Size (100 % / 150 %), Colour-blind palette (Standard / High-distinction), Haptics toggle (also here), Captions always on (fixed label). Controls: link to How to Play. Privacy: link Privacy & Consent, data summary. About: Credits & Licences, version, support. Bottom on Menu context: "Reset progress" secondary → `SCR-SYS-05` confirm |
| Elements | Tabs, toggles `AST-UI-008`, sliders, labels, secondary buttons, back icon |
| States | Default; toggled on/off; disabled during save write; reset progress destructive confirm; text-size 150 % layout scrolls |
| Actions | Toggle/change → immediate apply + save debounce 300 ms (`ANL-026 setting_changed`); Privacy link → `SCR-SYS-03`; How to Play → `SCR-SYS-06`; Credits → `SCR-SYS-04`; Reset progress → dialog → `ANL-026 setting_changed` + save reset → `SCR-BOOT-01` |
| Animations in/out | `ANM-UI-009` toggle, `ANM-UI-010` tab, `ANM-UI-011/012` panel |
| Sounds | `SFX-UI-003` toggle on, `SFX-UI-004` toggle off, `SFX-UI-013` slider tick; `MUS-001` ducked |
| Back behaviour | Back → caller; changes already saved |
| Edge cases | Slider drag debounced; toggles usable with keyboard (`Space`); rapid taps debounced 150 ms; haptics toggle off disables all `HAP-*` instantly |
| Accessibility | Every control has label + role + state; 96 px rows; focus order top-to-bottom; Text Size toggle live-updates layout preview; screen reader passes `TC-A11Y-012`; independent toggles verified |
| Analytics | `ANL-026 setting_changed` with sanitised setting name and value category only |

### `SCR-SYS-03` — Privacy & Consent

| Field | Content |
|---|---|
| Purpose | Honest, granular analytics consent (default off); withdrawal; plain-language data summary |
| Requirement IDs | `REQ-027`, `REQ-032` |
| Preconditions | From Settings, or optional card after the first Room Complete (never before play) |
| Layout | Panel 960×820: title "Your privacy"; 3 short bullets (what is collected: anonymous usage events and a random install ID; what is never collected: name, email, location, contacts, ad ID; why: to see where rooms are unclear); one toggle **Share anonymous usage data** (default off `AST-UI-008`); buttons **Save choice** (primary) and **Not now** (secondary, equal size/weight); links "Privacy policy" (opens the system browser, external link only from this screen; no purchase link) and "Withdraw / delete queued data" when on |
| Elements | Panel, bullets, consent toggle, primary/secondary buttons, links |
| States | First ask (off), granted, declined, withdrawn; offline allowed |
| Actions | Save choice → consent store (if granted, `ANL-027 consent_changed` is queued; if declined, the choice is stored locally and no analytics event is sent); Not now → off and return; Withdraw → queue cleared and local state updated |
| Animations in/out | `ANM-UI-011/012`, `ANM-UI-026` confirm check |
| Sounds | `SFX-UI-011` consent choice; no reward jingle for accepting |
| Back behaviour | Back = Not now/close (no consent change, fully playable) |
| Edge cases | Offline: choice saved locally; no event sent; queue stays empty while off; tapping Save twice debounced 300 ms |
| Accessibility | Toggle has explicit on/off text + switch shape; focus order bullets → toggle → Save → Not now; reject has equal prominence; screen-reader text states default off; no dark pattern |
| Analytics | Consent state change itself is stored locally; only after consent is granted may `consent_changed` (with category, state) be queued; before consent, zero analytics events are queued/sent |

### `SCR-SYS-04` — Credits & Licences

| Field | Content |
|---|---|
| Purpose | Credit contributors, licences (fonts/audio/code), version/build, support contact |
| Requirement IDs | `REQ-032`, `LIC-*` (release-legal) |
| Preconditions | From Settings / Menu footer |
| Layout | Panel 1100×900 scrollable; sections: Game design & code, Art & animation, Music & sound, Fonts (Fraunces OFL 1.1; Nunito Sans OFL 1.1), Tools & packages, Support contact placeholder (`support@…` filled before release), Version `vX.Y.Z (build N)` |
| Elements | Scrolling text list, back icon, licence expandable rows |
| States | Default; scroll; no external links except support mailto (copy button; opens mail app only on explicit tap) |
| Actions | Back → caller; copy support email (`SFX-UI-001`) |
| Animations in/out | `ANM-UI-011/012`, `ANM-UI-015` |
| Sounds | `SFX-UI-002` |
| Back behaviour | Back → caller |
| Edge cases | Long credits scroll; 150 % text wraps; offline credits always available |
| Accessibility | Scrollable list with screen-reader labels; focus returns to Credits row in Settings |
| Analytics | None |

### `SCR-SYS-05` — Dialog (error / storage / confirm / exit)

| Field | Content |
|---|---|
| Purpose | Plain-language modal for exit confirm, reset confirm, save failure, corrupted-save recovery, room-data error |
| Requirement IDs | `REQ-025`, `REQ-026`, `REQ-031` |
| Preconditions | Any trigger |
| Layout | Centred panel `AST-UI-011` 760×auto (max 560): icon (info/warning/storage), title, 1–3 lines body, 2 buttons side by side (primary left, secondary right) or one button |
| Elements | Panel, icon, title, body, buttons |
| States | Exit confirm ("Leave Numera? Your place is saved."), Reset progress confirm ("Reset all progress? Completed rooms, journal and choice will be cleared." primary "Keep my progress", secondary "Reset"), Save failed ("Progress is saved, but the file could not be written. Free some space and try again." Retry / Continue), Corrupted main save ("We couldn't read your latest save. Your backup is safe." Restore backup / Back to Map), Room data error ("This room couldn't be opened." Retry / Back to Map) |
| Actions | Buttons route per state; dismiss with safe choice; error states fire `ANL-028 error_logged` with a sanitised `error_code` (including `save_failed` for save errors) |
| Animations in/out | `ANM-UI-011/012`; error icon static |
| Sounds | `SFX-UI-005/006`; `SFX-UI-009` soft error (no harsh buzzer) |
| Back behaviour | Back = safe secondary (Cancel/Stay/Continue); never destructive |
| Edge cases | Rapid double-tap debounced 300 ms; modal blocks gameplay input; app background keeps dialog; no raw error codes; never shows purchase/ad |
| Accessibility | Focus trapped with safe action focused; screen reader reads title/body/buttons; 48 dp; high contrast; text 150 % wraps with auto height |
| Analytics | `ANL-028 error_logged` with `error_code` (`save_failed`, `save_corrupt`, `room_data`, `dialog_exit`), sanitised; no PII |

### `SCR-SYS-06` — How to Play

| Field | Content |
|---|---|
| Purpose | Teach controls, law-family legend, Shift Dial, hints; replay tutorial prompts |
| Requirement IDs | `REQ-019`, `REQ-024`, `REQ-031` |
| Preconditions | From Settings/Pause or tutorial skip ("How to Play") |
| Layout | Panel 1280×920 with 3 tabs: **Controls** (diagram of touch pads/Shift Dial + keyboard table), **Law shapes** (6 law cards with glyph shape, name, one-line rule, example 0/5 numbers), **Tutorials** (list of `TUT-001..015` with room title + Replay card button; locked prompts replay any discovered one, all replayable after first shown) |
| Elements | Tabs, illustration diagrams (UI diagrams are text + `AST-UI-033` legend card + law plaques `AST-OBJ-027..032`), list rows, Replay buttons |
| States | Default; replaying tutorial (replays as a card-only coach overlay over the dimmed How to Play panel) |
| Actions | Tab switch; Replay card; Back → caller |
| Animations in/out | `ANM-UI-010` tab, `ANM-UI-011/012`, `ANM-UI-025` |
| Sounds | `SFX-UI-007`, `SFX-TUT-001` |
| Back behaviour | Back → caller |
| Edge cases | 150 % text scroll; diagrams use shape + text labels; no timers |
| Accessibility | Text alternatives for every diagram; keyboard navigable tabs; screen-reader rule sentences; reduced motion no flip |
| Analytics | None (`ANL-010 tutorial_step` fires only for first-time in-room prompts, not How-to-Play replays) |

### `SCR-PLAY-01` — Room Intro Card

| Field | Content |
|---|---|
| Purpose | Orient the player: room number/title, one-line goal, law-family icons present, beat teaser |
| Requirement IDs | `REQ-010`, `REQ-012`, `REQ-018` |
| Preconditions | Room load from Map/Continue/next |
| Layout | Full-screen scrim over dimmed room; centred card `AST-UI-014` 820×420: "Chapter N · Room K of 6", room title (Heading), one-line goal ("Open the Weave Seal and reach the Exit"), 1–4 law-family plaques `AST-OBJ-027..032`, tiny input hint ("Tap a plaque; + / − / 0"), Continue button + "Skip" after 0.8 s (auto-advances after 2.4 s or on tap; auto-advance is disabled when reduced motion is on) |
| Elements | Card, title, goal, law icons, Continue |
| States | Default; loading (text "Unrolling room…" ≤ 0.8 s); final room (goal line "Open the Weave Seal, reach the Origin, and choose") |
| Actions | Continue/tap → `SCR-PLAY-03` room beat if trigger on_enter, else `SYS-003`; fires `ANL-005 room_start` at first entry and `ANL-008 chapter_start` on the chapter's first room |
| Animations in/out | `ANM-PLAY-006` card in/out; `ANM-UI-030` room fade |
| Sounds | `SFX-UI-005/006`; `MUS-003/005/007/009` starts per chapter |
| Back behaviour | Back = Continue (no cancel of loaded room) |
| Edge cases | Double tap debounced 300 ms; 150 % text auto height + scroll; reduced motion no auto-advance, no animation |
| Accessibility | Screen reader reads room title + goal + law names; Continue focused; card text all on-screen; no audio-only info |
| Analytics | `ANL-005 room_start`, `ANL-008 chapter_start` |

### `SCR-PLAY-02` — Gameplay Room + HUD

| Field | Content |
|---|---|
| Purpose | Core play: read, move Zero, select, Shift/Zero Reset/Interact, solve, reach Exit |
| Requirement IDs | `REQ-001..REQ-018`, `REQ-022..REQ-024`, `REQ-028`, `REQ-031` |
| Preconditions | Room Intro complete, no blocking overlay |
| Layout | World viewport 1920×1040 (24×13 cells at 80 px; camera pans up to 4 cells to show 28×13 room), HUD overlays in top safe band and lower corners: **Top-left**: Undo icon button `AST-UI-003` 112×112 + Reset? Reset in Pause only (HUD holds Undo, Hint, Pause). **Top-right**: Hint lamp `AST-UI-017` 112×112 and Pause 112×112 with 24 px gaps. **Top-centre**: objective chip (room title + goal icon) and, when a timed room is active, Beat Ring `AST-UI-024` (four segments, first = open) + dock marker. **Bottom-left**: Move pads (left/right, 144×144 each, 24 px gap, 32 px margin, inside safe area). **Bottom-right**: Shift Dial unit `AST-UI-023` 440×176 plate holding selection summary (selected object name + law line), `−` `AST-UI-005`, `0` `AST-UI-007`, `+` `AST-UI-006` each 112×112; Interact chip appears above dial when a frame/crest/dial/Exit is in reach (`CTRL-06`). **World markers**: selection ring `AST-UI-016`, reach line, law plaque glyphs `AST-OBJ-027..032`, live expression board `AST-UI-025` above seals, beat ring/dock ring in world. **Bottom-centre**: optional one-line tooltip ("Weight 4 ≤ Gravity 4 → floats") when a Ballast/Glyph is selected |
| Elements | World sprites `AST-ENV-*`, `AST-OBJ-*`, character sheets `ANM-CHAR-*`, HUD components above, tutorial overlay `SCR-TUT-01` when active |
| States | `SYS-003..006` active; no selection; selected in reach; selected out-of-reach auto-deselect; gesture locked (gift not yet); timed room idle/running; goal met (Exit glowing); tutorial active; room error → `SCR-SYS-05` |
| Actions | `CTRL-01..14` per `mechanics.md` §2; selecting/hint/pause/undo emit listed analytics; Exit entry → `SCR-PLAY-04` (or `SCR-PLAY-06`); gift triggers → `SCR-PLAY-08`; beat triggers → `SCR-PLAY-03` |
| Animations in/out | All `ANM-OBJ-*`, `ANM-CHAR-*`, `ANM-VFX-*`, `ANM-CAM-*`, `ANM-AMB-*`, `ANM-UI-017/019/023`; room fade `ANM-UI-030` |
| Sounds | `MUS-003/005/007/009` base + `MUS-004/006/008/010` melody layer on first goal progress; all `SFX-OBJ-*`, `SFX-CHAR-*`, `SFX-VFX-*`, `SFX-UI-*` per event |
| Back behaviour | Back/Esc → close top popup/overlay first; else open Pause (`SCR-SYS-01`), never instant loss |
| Edge cases | Rapid taps → 1 command/tick + 1 buffered; multi-touch pads + dial simultaneously allowed (move + shift buffered); 4:3/21:9 letterbox/safe-area keeps pads inside; app focus loss auto-pauses and pauses clock; Shuttle/chase glides pause; overlaid story pauses clock; 150 % text enlarges chips upward, never covers pads (chips hide law line first) |
| Accessibility | All controls ≥ 96 px; keyboard-only play (`mechanics.md` §2); screen-reader announces selection, value, law, gate state, reach; shift/zero/gate states have shape + text icons; reduced motion disables parallax/glide/particles/shake, keeps numeral changes + instant state swaps; high contrast thickens outlines & uses colour-blind palette; photosensitivity caps per `accessibility-localization.md`; sound-off complete |
| Analytics | `ANL-005 room_start`, `ANL-006 room_complete`, `ANL-007 room_quit`, `ANL-010 tutorial_step`, `ANL-011 tutorial_complete`, `ANL-012 shift_used`, `ANL-013 zero_reset_used`, `ANL-014 companion_ability_used`, `ANL-015 mend_completed`, `ANL-016 reconstruction_skipped`, `ANL-017 hint_used`, `ANL-018 undo_used`, `ANL-019 reset_used`, `ANL-020 story_completed`, `ANL-021 story_skipped`, `ANL-023 auto_hint_shown` (full schema in `analytics-privacy.md`) |

### `SCR-PLAY-03` — Story Beat Overlay

| Field | Content |
|---|---|
| Purpose | Deliver 2-line story beats, skippable and replayable |
| Requirement IDs | `REQ-020`, `REQ-021`, `REQ-024` |
| Preconditions | Authored beat trigger (on_enter / on_value / on_seal_open / on_mend / on_exit) or Journal replay or chapter card flow |
| Layout | Bottom lower-third plate `AST-UI-030` 1500×220 (8 % bottom margin, inside safe area): speaker medallion 96 px `AST-UI-019-*` + speaker name chip + two lines of 36 px Fraunces/Nunito text (left-aligned, max 2×110 chars); top-right Skip chip (after 0.5 s) + progress numeral; dim world overlay 35 % (clock paused); tap anywhere after 0.5 s advances |
| Elements | Plate, medallion, speaker label, line 1, line 2, Skip chip |
| States | Entering (0–500 ms, skip disabled), readable, exit; replay mode (no new `stb_seen` change) |
| Actions | Tap/Skip/Space/Enter → next or close (`SFX-UI-012`); first display marks `narrative.beats_seen[]`; fires `ANL-020 story_completed` when the beat finishes or `ANL-021 story_skipped` if skipped |
| Animations in/out | `ANM-PLAY-001` in 200 ms (plate rises 16 px + fade), `ANM-PLAY-002` out 160 ms |
| Sounds | `SFX-UI-012` advance; speaker motif soft (`SFX-CHAR-006..019` low mix), no VO |
| Back behaviour | Back = Skip/Advance after 0.5 s; before 0.5 s ignored |
| Edge cases | Long line wraps to max 2 lines at 150 % (line breaks authored per sentence; if a line exceeds 2 visual lines at 150 %, plate grows to 300 px); rapid taps debounced 300 ms; beat queues (openers/closers) chain without dropping; app background pauses auto-advance |
| Accessibility | Captions always on (text is the content); speaker name + medallion labelled; skip chip ≥ 96×96; auto-advance 4.5 s in full motion, off when reduced motion is on |
| Analytics | `ANL-020 story_completed`, `ANL-021 story_skipped` |

### `SCR-PLAY-04` — Room Complete

| Field | Content |
|---|---|
| Purpose | Warm, clear closure; save progress; offer next step |
| Requirement IDs | `REQ-016`, `REQ-018`, `REQ-021` |
| Preconditions | Zero enters open Exit (non-final rooms) |
| Layout | Scrim over settled room; centred card `AST-UI-014` 880×560: check-pattern rune emblem `AST-OBJ-035`, "Room Mended" Heading, room title, truthful summary lines: "Story beat saved to Journal" (if new), "Mended region x/y" (if any), optional "Clean Shift" tag (0 hints, ≤1 Reset); **Next Room** primary (or **Chapter Card** on room 6), **Replay Beat** secondary, **Map** text button. No stars, scores, coins, timers or percentages |
| Elements | Card, rune, title, summary, primary/secondary buttons, `ANM-UI-022` stamp |
| States | Default; clean-shift variant; chapter-final variant; final room variant (skips this card: Exit → `SCR-PLAY-06` Final Choice) |
| Actions | Next Room → `SCR-PLAY-01` next room (`ANL-006 room_complete` fired at entry, before card); Replay Beat → `SCR-PLAY-03`; Map → `SCR-MENU-02` |
| Animations in/out | `ANM-PLAY-007` 1800 ms timeline: quiet dip → rune burst `ANM-VFX-009` → title rise → stamp → buttons at 1400 ms; `ANM-UI-022` stamp; reduced-motion static card 400 ms fade |
| Sounds | quiet dip 200 ms → `SFX-VFX-007` room chord → `SFX-UI-010` stamp; music continues low; `MUS-012` stinger layer |
| Back behaviour | Back = Next Room/Chapter Card (never blocks) |
| Edge cases | Double tap Next debounced 300 ms; if save fails → `SCR-SYS-05` save failed with Retry/Continue; rooms are not replayed from Room Complete at launch; completed node stays mended |
| Accessibility | Focus on Next Room after 1.4 s (or immediately in reduced motion); summary read by screen reader; no colour-only "Clean Shift" (text + badge shape); 150 % text card grows/scrolls |
| Analytics | `ANL-006 room_complete` (with local hint count, reset count and clean-shift flag as aggregate params) |

### `SCR-PLAY-05` — Hint Popup

| Field | Content |
|---|---|
| Purpose | Free 3-tier solver hint with world highlight |
| Requirement IDs | `REQ-017`, `REQ-019`, `REQ-031` |
| Preconditions | Hint button tapped or auto-assist fired (in gameplay) |
| Layout | Right-side card `AST-UI-011` 640×auto (max 720) docked above dial, 24 px margin: title "Hint" + tier pips (3 symbols), tier text (body 28 px), highlighted target icon/name, buttons: **Show me** (Tier 3 only: closes popup, pulses target ring for 2.5 s), **Next hint** (if tier < 3), **Close**. Does not dim world; clock pauses while open |
| Elements | Card, pips, text, object name chip, buttons |
| States | Tier 1 / Tier 2 / Tier 3; auto-assist variant (Tier 1 toast + lamp pulse instead of full popup; tapping lamp opens popup); no hints remain (tier 3 already shown: Show me only) |
| Actions | Next hint → advances tier (`ANL-017 hint_used` with tier); Show me → highlight; Close/Back → resume exact state; solver re-evaluates on open from current state |
| Animations in/out | `ANM-UI-011/012`; `ANM-UI-017` lamp; highlight ring uses `ANM-UI-018` focus/highlight ring (reduced motion static outline) |
| Sounds | `SFX-TUT-001` appear, `SFX-TUT-002` tier 3 / complete |
| Back behaviour | Back = Close; clock resumes |
| Edge cases | Auto-assist while another popup is open is deferred; rapid Next taps debounced 250 ms; hint text recomputed after Undo/move; never blocks movement once closed |
| Accessibility | Focus trapped in card; text 150 % scrolls; tier pips have text ("Hint 1 of 3"); Show me highlights with shape + arrow, not only glow; screen reader reads full hint text |
| Analytics | `ANL-017 hint_used` with `tier` (1–3), `auto` boolean; auto-assist fires `ANL-023 auto_hint_shown` |

### `SCR-PLAY-06` — Final Choice

| Field | Content |
|---|---|
| Purpose | Present ANCHOR and RENEW with equal prominence; accept an explicit, unhurried choice |
| Requirement IDs | `REQ-029`, `REQ-020`, `REQ-031` |
| Preconditions | Zero enters the open Exit at LVL-04-06 `(26,7)`; Origin Socket glowing |
| Layout | Full-screen cosmic backdrop (Origin Lattice + Origin Socket `AST-VFX-014/015` idle glow); prompt plate `STB-033` lines top-centre; two equal cards `AST-UI-028-anchor` and `AST-UI-028-renew` side by side (each 640×460, identical size/typography/button style, 48 px gap): card title (**Take Your Place** / **Begin Again**), description (`choice.anchor.desc` / `choice.renew.desc`), equal **Choose** primary button inside each card; below both: "Not yet — stay a little longer" secondary. Selecting a card highlights it with shape + outline (no default highlight), then shows inline confirm: "Confirm: Take Your Place?" [Confirm] [Back]. No timer, no close X |
| Elements | Prompt plate, two cards, descriptions, equal primary buttons, defer button, inline confirm |
| States | Default (neither selected); card selected; confirm pending; confirming (300 ms transition); resumed after Not yet shows same state |
| Actions | Card Choose → select; Confirm → fires `ANL-024 final_choice_made` with `choice` (`ANCHOR`/`RENEW`) and saves `narrative.final_choice`; Not yet/Back → close overlay, return Zero to `(25,7)` with no state change |
| Animations in/out | `ANM-PLAY-003` cards in (stagger 120 ms, equal), `ANM-PLAY-004` confirm transition, `ANM-UI-029` subtle equal-glow idle (disabled in reduced motion), `ANM-VFX-011/012` on confirm only |
| Sounds | quiet dip 200 ms into `MUS-014` (Final Choice theme, loopable, soft); `SFX-VFX-009` confirm; no default option jingle |
| Back behaviour | Back = Not yet (defer), never selects |
| Edge cases | Spam taps debounced 300 ms; app background pauses music; if save fails on confirm → `SCR-SYS-05` Retry/Continue, choice stays pending; both buttons never visually differ in size/contrast |
| Accessibility | Focus starts on "Not yet" then cards in reading order (or on prompt) so no accidental choice; each card is a labelled group; descriptions read fully; 150 % text cards grow/scroll equally; reduced motion static cards + 200 ms fade; colour not used to prefer either option |
| Analytics | `ANL-024 final_choice_made`; `ANL-025 epilogue_complete` fires from `SCR-PLAY-07` when the epilogue card is continued |

### `SCR-PLAY-07` — Chapter / Epilogue Card

| Field | Content |
|---|---|
| Purpose | Chapter opener/closer milestone cards and epilogue text cards |
| Requirement IDs | `REQ-018`, `REQ-020`, `REQ-029` |
| Preconditions | Chapter start (before first room intro), chapter finish (after sixth Room Complete + closer beat), or after Final Choice confirm |
| Layout | Full-screen illustrated backdrop per chapter/epilogue (`AST-ENV-*` landmark + `AST-MAP-*` region; epilogue uses `AST-VFX-014/015` still). Centred: chapter emblem `AST-UI-018` (160 px) or epilogue emblem `AST-UI-019-zero`, kicker ("Chapter 2" / "Epilogue"), title (Heading 56 px: chapter title or "The Place Between" / "The First Blank"), 1–2 epilogue summary lines (for epilogues), Continue button (primary) – for openers auto-advance after 2.8 s or Continue; for epilogue Continue visible from 1.8 s |
| Elements | Backdrop, emblem, kicker, title, body, Continue |
| States | Chapter opener; chapter closer (with "Chapter complete" line + Continue to next chapter/map); epilogue ANCHOR; epilogue RENEW; post-game map hint; all-complete |
| Actions | Continue/Skip (after 0.5 s on openers) → next flow; epilogue Continue → `SCR-MENU-02` (fires `ANL-025 epilogue_complete`; `final_choice` already saved); fires `ANL-008 chapter_start` on openers and `ANL-009 chapter_complete` on closers |
| Animations in/out | `ANM-UI-024` emblem reveal, `ANM-PLAY-005` epilogue reveal, `ANM-VFX-010/011/012`, `ANM-UI-030` fade |
| Sounds | `MUS-013` chapter theme; `MUS-015` ANCHOR epilogue; `MUS-016` RENEW epilogue; `SFX-VFX-010` epilogue bloom |
| Back behaviour | Opener/closer: Back = Continue; epilogue: Back ignored (Continue only) |
| Edge cases | Auto-advance off in reduced motion; double tap debounced 300 ms; 150 % text wraps/scrolls; the chapter closer beat plays as a normal `SCR-PLAY-03` overlay before this card, so nothing is skipped unseen |
| Accessibility | Kicker/title/body read by screen reader; Continue 96 px+; backdrop text-free illustration with alt summary; reduced motion static emblem/vista, 300 ms fade |
| Analytics | `ANL-008 chapter_start`, `ANL-009 chapter_complete`, `ANL-025 epilogue_complete` |

### `SCR-PLAY-08` — Companion Gift Card

| Field | Content |
|---|---|
| Purpose | Announce and teach One/Two/Three's gift; celebrate the friendship |
| Requirement IDs | `REQ-012`, `REQ-020`, `REQ-021`, `REQ-031` |
| Preconditions | Story trigger in LVL-02-02 (One → Solo), LVL-02-03 (Two → Twin Echo), LVL-02-04 (Three → Twist) when the beat completes |
| Layout | Centred card `AST-UI-014` 860×620: ribbon banner `AST-UI-027` + companion medallion `AST-UI-019-*` (128 px) + portrait `AST-CHAR-002..004` (160 px), title ("One's Gift: Solo" / "Two's Gift: Twin Echo" / "Three's Gift: Twist"), 2-line ability explanation in plain language, gesture icon + what to tap ("Look for the golden Solo Crest" / "Look for the Twin Frame" / "Look for the Twist Dial"), Continue primary (enabled after 0.5 s); stamp `ANM-UI-020` plays once |
| Elements | Card, ribbon, medallion, portrait, title, ability text, gesture icon, Continue |
| States | One / Two / Three variants; already-seen replay from Journal (no `ANM-UI-020` burst, Continue immediate) |
| Actions | Continue/Space/Enter → close, set flag `narrative.gifts.*` (already granted at beat start; `ANL-014 companion_ability_used` fires on first actual use in a room), resume `SYS-003`; journal entry added |
| Animations in/out | `ANM-UI-011` open 220 ms, `ANM-UI-020` stamp at 300 ms, `ANM-UI-021` medallion glow (static in reduced motion), `ANM-UI-012` close |
| Sounds | `SFX-CHAR-009/013/017` gift motif + `SFX-VFX-005` milestone; quiet dip 200 ms before |
| Back behaviour | Back = Continue (after 0.5 s); no accidental skip before shown |
| Edge cases | Incoming story beats queue behind the card; save happens at Continue; rapid taps debounced 300 ms; 150 % text card grows to max 760 px and scrolls |
| Accessibility | Focus on Continue after 0.5 s; all ability text on-screen; medallion labelled; reduced motion no stamp bounce/glow animation, static card; screen-reader reads title + ability sentence + what to look for |
| Analytics | None beyond `ANL-020 story_completed` from the preceding beat |

### `SCR-TUT-01` — Tutorial Coach

| Field | Content |
|---|---|
| Purpose | Teach one idea in context with highlight, hand/arrow, skip and gentle wrong-input nudge |
| Requirement IDs | `REQ-012`, `REQ-019`, `REQ-031` |
| Preconditions | First entry into an authored tutorial trigger when `narrative.tutorial_seen[]` lacks the `TUT` ID (or replayed from How to Play) |
| Layout | Non-modal overlay: highlight ring `AST-TUT-003` around the target object/control (96 px+), hand sprite `AST-TUT-001` or arrow `AST-TUT-002` pointing, coach bubble `AST-UI-029` positioned on the opposite side of the target (never covering the Shift Dial or pads), text = exact prompt from `mechanics.md` §6 (≤80 chars), Skip chip top-right of bubble; for `TUT-001` (Move) bubble sits top-centre and waits for 2 moves |
| Elements | Bubble, highlight ring, hand/arrow, prompt text, key-label chip on desktop, Skip chip |
| States | Showing; completed (ring fades, `SFX-TUT-002`); skipped (same as completed, added to `tutorial_seen`); wrong input (gentle nudge `ANM-TUT-004`, prompt stays); replay (card only, no input gating) |
| Actions | Complete the taught action → advance/close; Skip → mark seen, close; wrong input → nudge; no other input is blocked (player may ignore and solve anyway) |
| Animations in/out | `ANM-TUT-001` hand tap, `ANM-TUT-002` arrow path, `ANM-TUT-003` highlight ring, `ANM-TUT-004` wrong-input nudge, `ANM-TUT-005` skip chip pulse, `ANM-TUT-006` coach card in/out |
| Sounds | `SFX-TUT-001` appear, `SFX-TUT-002` complete; all prompts also textual |
| Back behaviour | Back = Pause (tutorial stays pending and reappears on resume) |
| Edge cases | Trigger target not yet on screen → ring hides, arrow points off-screen direction; multiple prompts queue one at a time; skipping all prompts never blocks progress; returning player with flag skips by default |
| Accessibility | 150 % text bubble grows/wraps; keyboard key labels replace hand on desktop; sound-off uses static ring + arrow; reduced motion replaces hand tap/ring pulse with static ring + arrow; screen reader announces prompt text; Skip ≥ 96 px |
| Analytics | `ANL-010 tutorial_step` with `tut_id`, `action` (shown/completed/skipped); `ANL-011 tutorial_complete` when all tutorial prompts for the first 10 rooms are seen |

---

## 3. System UI rules

- **Main menu:** 4 primary actions maximum (Play/Continue, Map, Journal, Settings); Play/Continue is the largest (560×112); chapter/progress caption visible; settings/sound reachable in one place; primary actions in the lower half for one-hand phone reach; no first-launch ad/purchase/rate prompt. First-launch sequence: `STB-001` prologue → `STB-002` CHP-01 card → `SCR-PLAY-01` LVL-01-01. Consent card is offered only after the first Room Complete and is fully declinable.
- **Back/navigation:** Android `Back`/desktop `Esc` closes the top popup first, then returns to the parent screen; in gameplay it opens Pause and never instant-discards progress. Exit confirm from Main Menu. Back during Final Choice = "Not yet".
- **Rapid taps:** navigation, popup, Continue, Next Room, Confirm and choice buttons debounce **≥ 300 ms** (settings toggles 150 ms; hint Next 250 ms); room-complete claim idempotent by room ID; no purchase/claim buttons exist.
- **Lifecycle:** focus loss/background auto-pauses (`SYS-009`), pauses clock and duck/mutes audio (−6 dB attack 80 ms; release 200 ms), saves completed progress; resume restores exact state; no timers punish while paused.
- **Popup/system rules:**

| Popup / system | Rule |
|---|---|
| Rate prompt | N/A — not implemented; no store rating prompt. |
| Consent / privacy | Analytics-only, default off, granular, reject = accept, reopen from Settings; no content blocked. |
| Parent gate | N/A — no purchases, external purchase links, ads or social features; privacy-policy link opens only from `SCR-SYS-03` via system browser. |
| Ad offers | N/A — no ads. |
| Offline / error | Friendly plain-language dialog `SCR-SYS-05` with Retry/Continue where possible; never raw error codes; `ANL-028 error_logged` sanitised. |
| Rapid taps / double click | ≥300 ms debounce on navigation/confirmation; idempotent room-complete save; buttons disabled while save writes (≤150 ms). |
| Toast / tooltip | Never blocks input; auto-dismiss 2.5 s (4 s for 150 % text); accessible announcement; static in reduced motion. |
| Gift Card / Story | Pause clock, no auto-advance for Gift Card; Story auto-advance 4.5 s only in full motion; never blocks Pause. |

---

## 4. Visual identity and 2.5D look

- **Five adjectives:** luminous, geometric, tactile, surreal, hopeful.
- **Six reference images in words (mood board):**
  1. A dusk-teal terrace made of stacked floating monoliths, each engraved with a huge warm-gold numeral, pale chalk dust drifting between them.
  2. A bridge of glowing planks clicking outward one cell at a time across a starry indigo chasm, its number plaque hovering above like a soft-lit lantern.
  3. Three overlapping number characters (a gold stroke, twin coral/turquoise twos, three lime/sky/violet loops) standing on a jade floating island, each lit from the top-left with soft clay-like volume.
  4. A violet ledger canyon of giant shelves and clock rings, cyan beat-rings pulsing in time, a moving platform sliding along a brass rail.
  5. A vast indigo lattice where an empty round socket at the start of an infinite number line glows cream-gold, place-value towers rising like organ pipes.
  6. A warm epilogue horizon: either towers of ones/tens/hundreds rising from the zero socket, or a blank luminous page with Zero written as the first small mark and tiny numbers waking.
- **Shape language:** rounded soft-3D bodies (Zero's ring, companion loops) against crisp geometric architecture (octagonal brackets, straight number-line rails, stepped ruins); plaques are rounded octagonal tablets; gates are bracketed frames; paper/ledger motifs use folded rectangles.
- **Materials:** chalk-porcelain (characters), brass and warm wood (glyphs, rails, dials), slate and frosted glass (terrain), luminous ink (digits, seams).
- **Line weights:** 4 px `#0B1020` outer outline on characters, objects, panels and buttons; 2 px inner contour dark line for depth; law glyphs and numerals 6 px at 80 px cell scale.
- **Lighting:** one fixed key light from **top-left at 45°**; cool ambient fill from bottom-right; every solid object has a lit top-left edge highlight and shaded bottom-right edge; numeral glow is local (small radius) and never blows out the value readability; contact shadow grounding under every interactive object.
- **Characters:** strong silhouettes and readable at 56–224 px tall; zero is a ring, One a single stroke + lamp, Two two joined loops, Three three loops + juggling solids, The Sum stacked ledgers + "=" mask. Faces use two eyes + simple mouth/eyebrow shapes; expressions readable in silhouette.
- **World progression:** each chapter has a distinct palette/architecture (below) and visibly accumulates mended landmarks on the map; the four chapter worlds are:
  - **Remainder Reach (Ch1):** far `#12263A`, mid `#1B3A4B`, near `#2A5A63`, accent `#FFB454`; broken terraces, floating uncounted fragments, half-arches.
  - **Divided Isles (Ch2):** far `#102A2A`, mid `#18443B`, near `#2B6B57`, accent `#FFD166`; three floating garden isles joined by counted plank bridges; lamp tower, mirrored arbor, workshop.
  - **Unproven Deep (Ch3):** far `#1A1236`, mid `#2D1E5C`, near `#45308A`, accent `#5CE1E6`; ledger-shelf canyons, giant clock rings, brass shuttle rails, audit seal.
  - **Origin Lattice (Ch4):** far `#0B0B1E`, mid `#1A1640`, near `#2E2568`, accent `#FFE066`; endless number line, place-value towers, the empty Origin Socket.
- **2.5D look system (mandatory application, `modules/art-and-asset-pipeline.md` §3):**

| Rule | Number Shift specification |
|---|---|
| Faux lighting | Key from top-left at 45°; lit highlight `#FFF6DC` (warm) on top/left edges; shadow edge `#050814` on bottom/right; consistent across sprites, backgrounds, UI and VFX. |
| Bevels and extrusion | Primary buttons 10 px; secondary/icon/dial buttons 8 px; panels 6 px; popups/cards 8 px; gameplay plaques/objects 8 px. Top highlight 2 px `#FFF6DC` at 60 %; side/bottom lip 2–3 px `#050814` at 55 %; bottom lip of buttons uses accent-dark. |
| Layered depth | Every sprite uses 3 layers minimum (back shadow, body gradient, inner highlight/detail) plus optional rim light; characters 4 layers (contact shadow, body, inner detail, rim). |
| Soft drop shadows | E0 none; E1 `0 6px 12px rgba(5,8,20,0.35)`; E2 `0 12px 24px rgba(5,8,20,0.45)`; E3 `0 16px 32px rgba(5,8,20,0.50)`; cast down-right matching the light. No flat harsh shadow as the only depth cue. |
| Gradients and gloss | 2–3 stop gradients: body top-left lighter, bottom-right darker; soft specular oval highlight at 25–35 % opacity on glossy/porcelain surfaces; flat fill only tiny icons/particles. |
| Ink and outline | 4 px `#0B1020` outer outline with rounded joins; 2 px darker inner contour on characters and large panels. |
| Perspective cues | 3° tilt on pressable buttons/cards; top face 8 % taller on dial/plaque tablets; squash perspective on node pins; no vanishing-point camera in UI. |
| Texture and material | 3 % grain overlay on backgrounds; faint chalk grain on characters; brass gets warm highlight arcs; slate gets 2-stop vertical gradients; glow is local and never text-obscuring. |
| Parallax and atmosphere | Far 0.15, mid 0.40, near 0.80, foreground 1.20 (ambient IDs `ANM-AMB-001..016`); camera pans ≤ 4 cells; background layers desaturate 20 % behind gameplay markers; interactive objects always on the gameplay layer with top-edge highlight and contact shadow. |
| Pressed / raised feel | Buttons look raised by bevel height, travel down exactly that many px on press in ≤ 80 ms (shadow shrinks, highlight dims), spring back 160 ms with 6 % overshoot (`ANM-UI-003/004`). |
| UI depth stack | E0 flat labels/icons; E1 cards, HUD chips, toasts (shadow E1, bevel 6–8); E2 panels, popups, dialogs (shadow E2, border 2 px `#566A9C`); E3 modal overlays (Final Choice, Gift Card, Room Complete, Pause) with shadow E3; toasts E1 above HUD but below modals. |
| Consistency guard | Every visual prompt in `asset-engine.md` repeats the 5 adjectives, 45° top-left light, bevel px, 4 px `#0B1020` outline, 2–3 stop gradient, soft shadow and palette tokens; review rejects off-style assets. |
| Accessibility guard | Depth effects never carry meaning alone; flat/high-contrast fallback removes bevel gloss and grain, thickens outlines, uses colour-blind palette + shapes; reduced motion removes tilt/travel/bounce/parallax; contrast ratios in §5 hold with and without depth layers. |

---

## 5. Colour tokens

Base palette (calm; reward-hit colours are owned by `reward-map.md` §1 and are never resting UI colours):

| Token | Hex | Usage | Contrast check (computed WCAG 2.2 relative luminance) |
|---|---|---|---|
| `bg-deep` | `#0B1020` | App background, letterbox, scrim base | — |
| `bg-panel` | `#141B2E` | Panel/screen background | text-primary 14.9:1; text-secondary 9.6:1 |
| `surface` | `#1E2740` | Cards, tiles, input fields | text-primary 12.9:1; text-secondary 8.3:1 |
| `raised` | `#2A3654` | Raised buttons/cards top gradient | text-primary 11.0:1 |
| `border` | `#566A9C` | Panel/dialog border (non-text boundary ≥3:1) | on bg-deep 3.5:1; on bg-panel 3.2:1 |
| `text-primary` | `#F4EFE2` | Titles, body, numerals | on bg-deep 16.5:1; on bg-panel 14.9:1 |
| `text-secondary` | `#B9C2D6` | Captions, labels | on bg-deep 10.6:1; on bg-panel 9.6:1 |
| `disabled-text` | `#8A94AD` | Disabled text (never < 4.5:1) | on bg-deep 6.2:1; on bg-panel 5.6:1 |
| `disabled-fill` | `#141B2E` | Disabled button fill with border `#3D4C74` | label 5.6:1 |
| `accent-cyan` | `#5CE1E6` | Primary accent, Zero, links, focus highlights | on bg-deep 12.1:1; on-accent `#06181C` 11.6:1 |
| `accent-gold` | `#FFC857` | Secondary accent, numerals, One, selection | on bg-deep 12.3:1; on-accent `#1A1206` 12.0:1 |
| `accent-violet` | `#B388FF` | Milestone accent, The Sum, mystery | on bg-deep 7.1:1; on-accent `#100A1F` 7.3:1 |
| `accent-coral` | `#FF8A7A` | Two identity (non-semantic) | decorative + labelled shapes |
| `accent-lime` | `#B9F26A` | Three identity (non-semantic) | decorative + labelled shapes |
| `success` | `#6EDB8F` | Positive confirmations, open-seal check | on bg-deep 11.0:1 |
| `warning` | `#FFB454` | Warnings, hint lamp caution | on bg-deep 10.7:1 |
| `error` | `#FF7A7A` | Error text/icons (always paired with icon + text) | on bg-deep 7.5:1 |
| `focus-ring` | `#7FD8FF` | Keyboard/touch focus ring (3 px) | on bg-deep 11.9:1 |
| `selected` | `#FFE29A` | Selected outline/tint | on bg-deep 15.0:1 |
| `pressed` | `#C99B3E` | Pressed lip for primary buttons | with on-accent text ≥ 7:1 |

**Law-family colour + shape/icon/pattern backup (colour is never the only signal):**

| Law family | Objects | Standard colour | Colour-blind-safe variant | Shape / glyph backup | Pattern backup | Name label |
|---|---|---|---|---|---|---|
| Span | `OBJ-002` | `#5CE1E6` | `#56B4E9` | Bridge glyph: two posts + horizontal plank `⌶`-like | Solid plank stripes | "SPAN" |
| Ballast | `OBJ-003`, `OBJ-004` | `#FFB454` | `#E69F00` | Weight + up-feather arrow glyph | Down-chevron hatch | "BALLAST" |
| Seal | `OBJ-006,007,008` | `#FFD166` | `#F0E442` | Bracket frame `[ ]` with operator dot | Checker corners | "SEAL" |
| Zero / Null | `OBJ-005,009` + Zero Reset | `#8EA2FF` | `#FFFFFF` | Hollow ring `○` with gap notch | Dashed ghost outline | "ZERO" |
| Mend | `OBJ-010,011` | `#6EDB8F` | `#009E73` | Three-step staircase rune | Cross-hatch seam | "MEND" |
| Time | `OBJ-012,013,014` | `#E36BFF` | `#CC79A7` | Four-segment beat ring | Clock-tick notches | "TIME" |

**Reward-hit colours** (`reward-map.md` §1) escalate Spark `#FFC857→#FFE29A` → Glow `#FFB347→#FFE9B0` → Flare `#FFD166→#FFF3C4` → Payoff `#FFE066→#FFFFFF` (≤25 % screen) → Milestone `#B388FF→#E3D4FF` + `#5CE1E6`. They never replace base tokens for resting UI.

**Colour-blind / high contrast:** Settings → "High-distinction colours" switches gameplay law families to the colour-blind-safe column above while keeping all shapes/patterns/labels; High Contrast mode raises text/background contrast, thickens outlines to 6 px, removes background grading behind gameplay markers, and disables parallax tinting. All checks pass protanopia, deuteranopia and tritanopia simulation (`accessibility-localization.md`).

---

## 6. Typography

| Role | Family | Licence | Fallback | Weight | Size/line at 1080p | Notes |
|---|---|---|---|---|---|---|
| Display / titles / numerals | **Fraunces** (variable optical-size serif; `AST-FONT-001`) | SIL OFL 1.1 (verify + record `LIC-001`) | Georgia / Noto Serif | 600–700 | Title 64/76; Heading 40/50; Chapter Title 56/68; Numeral 72/72 (two-digit 56/64) | Tabular lining numerals enabled (`tnum`/`lnum`) for plaques, dials, expressions; `0` has a clear counter and no slashed-zero ambiguity vs `O`. |
| Body / UI labels | **Nunito Sans** (`AST-FONT-002`) | SIL OFL 1.1 (verify + record `LIC-002`) | Segoe UI / Noto Sans | 400–700 | Body 28/38; Caption 22/30; Button 30/38; Small label 24/32 | High x-height; all sizes ≥ 22 px at 1080p. |

- **Minimum body text:** 22 px at 1080p (Caption); story lines 36/46; hint text 28/38. **Text size setting:** 100 % / 150 % scales all text (Caption 22→33, Body 28→42, Button 30→45, Title 64→96, numerals 72→108 on plaques or auto-fit ≤ 1 cell; two-digit numerals shrink to 56→84 fit). Layouts tested at both; buttons grow vertically, never lose labels.
- **Outlines/shadows on text:** only a 2 px `#0B1020` drop shadow at 0/2 px for text over world backgrounds; never outline body copy; numerals on plaques always sit on the plaque surface (contrast verified), not directly over scenery.
- **Number formatting:** plaques show Western Arabic digits 0–18 without leading zeros; expressions show "4 + 3 = ?" with spaces; sentence prose uses digits as authored; no currency/date/time formatting exists. Plural rules: minimal (`1 hint / 2 hints`, `1 room / 6 rooms`) via string keys with count placeholder.
- **Localization:** English-only launch (ASM-013); all text in externalised keys (`room.*`, `stb.*`, `choice.*`, `epilogue.*`, `tut.*`, `hint.*`, `ui.*`, `char.*`); 30–40 % expansion allowance; RTL N/A at launch; pseudo-localization test in `TC-A11Y-014`. **No text baked into images** (logo art `AST-UI-021`/`AST-STORE-*` are exempt brand marks; store copy localised separately).

---

## 7. Layout and resolution

- **Reference:** 1920×1080 landscape; CanvasScaler Scale With Screen Size, Match 0.5; safe-area root inset by device notch/rounded-corner/system bars; world viewport uses camera framing (not stretched) with 24×13 visible cells; HUD anchored to safe-area corners.
- **Supported ratios:** mobile landscape 16:9 → 21:9; desktop 4:3 → 21:9; outside range letterboxed with bg-deep bars (never distort). Smallest active canvas 1440×1080 (4:3) and widest 2520×1080 (21:9).
- **Grid:** 8 px base; spacing tokens 8 / 16 / 24 / 32 / 48 / 64 px; corner radii 12 px small, 20 px panels, 28 px cards/popups, 999 px pill (chips); borders 2 px panels/popups, 3 px focus ring.
- **Touch targets:** ≥ 96×96 px (48 dp at 2× density) for every interactive element; gameplay pads 144×144, dial keys 112×112, HUD icons 112×112, node pins 96×96; min 16 px between adjacent targets (24 px for dial keys). Primary actions in lower half. Desktop targets ≥ 48×48 px.
- **Layout test matrix (7 cases × 100 % / 150 % text):**

| Case | Canvas / aspect | Device class | Special checks |
|---|---|---|---|
| L1 | 1920×1080 (16:9) | Reference desktop / high Android | Baseline for all screens |
| L2 | 2400×1080 (20:9) | Long flagship Android | Safe-area sides; HUD corners; map pan |
| L3 | 2520×1080 (21:9) | Widest mobile | Extra side margin; no stretched cards |
| L4 | 1440×1080 (4:3) | Tablet / iPad landscape | Letterbox world; HUD stays inside; bottom card scrolls |
| L5 | 1280×720 (16:9) clamped | Low-end logical size | CanvasScaler keeps the 1920×1080 layout scaled to 720p; smallest caption is 22 px at reference (≈14.7 physical px at 720p), tested for legibility on device; layout identical to L1 |
| L6 | 2340×1080 (19.5:9) notched left | Notched Android | Safe-area inset top/left/right; pads ≥32 px from cutout |
| L7 | 1620×1080 (3:2) | Windows tablet / small desktop window | Letterbox edges; keyboard focus visible |

Checks per case: no clipped text, no overlap of HUD pads/dial/bubble, all actions reachable, scroll works when content exceeds height, focus order intact.

---

## 8. Components

Every interactive component has all applicable states (default, pressed, disabled, focused, hover for desktop pointer, selected, loading, error), exact dimensions, depth token, animation IDs and sound IDs. Press feedback starts within 80 ms (`ANM-UI-003`). 2.5D depth tokens: E0 0/0/0; E1 0/6/12/35 %; E2 0/12/24/45 %; E3 0/16/32/50 % (`#050814`).

| Component | Size (px) | Radius / bevel / depth | States | ANM IDs | SFX IDs |
|---|---|---|---|---|---|
| PrimaryButton | 560×112 standard (auto width, min 280×96) | 20 px radius; bevel 10; gradient `accent-cyan`→teal `#2FB8C4`; lip `#1E8C98`; text `#06181C`; E1 | default, pressed, disabled, focused, hover, selected | `ANM-UI-001` idle ambient (subtle 1 % sheen every 4 s), `ANM-UI-002` hover/focus highlight, `ANM-UI-003` press travel 10 px ≤80 ms, `ANM-UI-004` release 160 ms 6 % overshoot, `ANM-UI-005` disabled settle, `ANM-UI-007` success flash, `ANM-UI-018` focus ring | `SFX-UI-001` (v1–v3), `SFX-UI-008` disabled/locked |
| SecondaryButton | 560×96 standard (min 240×88) | 18 px radius; bevel 8; surface→raised gradient; border `#566A9C`; text `text-primary`; E1 | default, pressed, disabled, focused, hover, selected | `ANM-UI-001/002/003/004/005/018` | `SFX-UI-001`, `SFX-UI-008` |
| IconButton | 112×112 (min 96×96) | 24 px radius; bevel 8; surface gradient; E1 | default, pressed, disabled, focused, hover, toggled-on | `ANM-UI-001/002/003/004/005/018` | `SFX-UI-001`, `SFX-UI-008` |
| DialButton (`−`, `+`, `0`) | 112×112 | 28 px rounded-square plaque; bevel 8; `−` accent-violet tint, `+` accent-cyan tint, `0` accent-gold ring+dot (distinct shapes); E1 | default, pressed, disabled, focused, held-repeat, rejected | `ANM-UI-003/004/005/006` (locked wiggle), `ANM-UI-008` error nudge (rejected), `ANM-UI-018` | `SFX-UI-001`, `SFX-UI-008` |
| Shift Dial unit | 440×176 | 28 px panel; bevel 6; E2 | collapsed (no selection: shows "Select a number"), active (selection name + law line), disabled (no object in reach) | `ANM-UI-019` open/close, `ANM-UI-003/004` | `SFX-UI-005/006`, `SFX-OBJ-001` |
| Selection ring | 96×96 world-space | 8 px ring + 4 corner brackets, `selected`/`accent-gold`; E0; sprite `AST-UI-016` | idle (pulse 1.04 via `ANM-OBJ-001` on the selected plaque), locked (dashed + lock glyph), out-of-reach (fades) | `ANM-OBJ-001` (plaque idle + ring), `ANM-UI-006` (locked wiggle), `ANM-UI-018` (focus/highlight ring pulse) | `SFX-OBJ-001`, `SFX-OBJ-023` |
| Toggle | 112×64 track + 48×48 knob in 96 px row | pill; bevel 4; track `surface`, on `accent-cyan`; knob `text-primary`; E1 | off, on, focused, disabled, hover | `ANM-UI-009` | `SFX-UI-003` on, `SFX-UI-004` off |
| Slider | track 420×16, knob 56×56, row 96 | pill track; filled `accent-cyan`; knob bevel 6; E1 | default, focused, dragging, disabled | `ANM-UI-016`? progress fill; knob direct drag | `SFX-UI-013` tick per step |
| Tab | min 200×88 | 16 px radius top; selected uses accent underline + raised fill; E1 | default, selected, focused, disabled, hover | `ANM-UI-010` | `SFX-UI-007` |
| Panel | 9-slice 128×128 source, border 32 | 20 px radius; bevel 6; bg-panel→surface gradient; border `#566A9C`; E2 | default, disabled (loading dim) | `ANM-UI-011/012` | `SFX-UI-005/006` |
| Popup / Card | Card 9-slice 128×128, border 40; standard sizes 640–1280 wide | 28 px radius; bevel 8; E3 for modals, E2 docked popups | default, entering, exiting, loading | `ANM-UI-011/012` | `SFX-UI-005/006` |
| Toast | 560×72 auto, 9-slice | 16 px radius; bevel 6; surface; icon + one line; E1 | default, entering, exiting, queued | `ANM-UI-013` | `SFX-UI-005` soft |
| Tooltip | auto ≤ 420×auto, 9-slice | 12 px radius; bevel 4; bg-panel; caption 22/30; E1 | default, showing, hiding | `ANM-UI-014` | none |
| ProgressBar / BeatRing | Beat ring 176×176 world/HUD; bar 420×24 | Ring: 4 arc segments (open = thick + notch icon; closed = thin + lock tick); E0 | closed, open, dock-window, paused | `ANM-UI-016` | `SFX-OBJ-026` |
| RoomNode | 96×96 pin + label | 20 px octagon pin, bevel 8, E1; locked dim + padlock glyph, available glow dot, current double ring, complete check, mended rune tick | locked, available, current, complete, mended, focused | `ANM-MAP-001/005`, `ANM-UI-006` locked shake, `ANM-UI-018` | `SFX-MAP-001/002`, `SFX-UI-008` |
| JournalEntry / ListItem | 1120×112 auto (min 96) | 16 px radius; surface; E1 | default, discovered, focused, pressed, replaying | `ANM-UI-015` scroll bounce, `ANM-UI-022` stamp, `ANM-UI-025` flip | `SFX-UI-001`, `SFX-UI-010` |
| GiftCard | 860×620 | 28 px radius; bevel 8; E3 | One, Two, Three, replayed, disabled-until-0.5 s | `ANM-UI-020` stamp, `ANM-UI-021` medallion glow, `ANM-UI-011/012` | `SFX-CHAR-009/013/017`, `SFX-VFX-005` |
| HintCard | 640×auto | 24 px radius; bevel 8; E2 | tier 1, tier 2, tier 3, loading, no-more | `ANM-UI-011/012`, `ANM-UI-017` lamp | `SFX-TUT-001/002` |
| ConfirmDialog | 760×auto | 28 px radius; bevel 8; E3 | confirm, destructive confirm, error, save-failed | `ANM-UI-011/012` | `SFX-UI-005/006/009` |
| ConsentToggle | 1120×128 row + Toggle | 16 px radius; E1 | off (default), on, focused, disabled | `ANM-UI-009`, `ANM-UI-026` confirm | `SFX-UI-011` |
| LoadingSpinner | 160×160 numeral orbit | E0 | loading, reduced-motion static | `ANM-UI-027` | none |
| ExpressionBoard | 9-slice 96×96, border 24; in-world 280×96 | 16 px radius; bevel 6; E1; live text `a op b = ?` | unresolved, near-target (one source differs), matched | `ANM-OBJ-002/003/015/018` | `SFX-OBJ-002/013/016` |
| ValueKey legend card | 1120×720 | 20 px radius; bevel 6; E2 | default, high-contrast | `ANM-UI-025` | `SFX-UI-007` |

**Button full state animation set:** `ANM-UI-001` (idle ambient sheen) → `ANM-UI-002` (hover/focus 120 ms highlight lift 2 px) → `ANM-UI-003` (press-down: translate down by bevel px [10 primary / 8 secondary] in ≤80 ms, shadow E1 → E0, highlight dims 30 %, accent darkens to lip) → `ANM-UI-004` (release: 160 ms spring-back with 6 % overshoot, shadow returns) → `ANM-UI-005` (disabled settle: 100 ms desaturate, no travel) → `ANM-UI-006` (locked tap wiggle ±3° damped 220 ms) → `ANM-UI-007` (success flash: circular check sweep 320 ms) → `ANM-UI-008` (error shake ±4 px 180 ms, icon + text) → `ANM-UI-018` (focus ring pulse 1.5 s breathing). Reduced-motion: no idle/travel/overshoot/wiggle/pulse; instant colour+outline+offset change and static focus ring.

---

## 9. Icon and asset inventory (UI/MAP scope)

The complete art register `AST-*` is owned by `art-assets.md`; this table lists every UI and MAP asset referenced by screens, with outputs. Character/environment/object/VFX/store/tutorial assets are listed there. Format: PNG with alpha, sRGB, sprite atlas page, import as Sprite (2D and UI) unless noted; 9-slice borders in px on the source.

| Asset ID | Name | Type | Size (px) | States / frames (outputs) | Format / atlas | Source / licence | Notes / screens |
|---|---|---|---|---|---|---|---|
| `AST-UI-001` | Primary button | UI 9-slice | 512×256 | default, pressed, disabled, focused, hover (5) | PNG, atlas `UI_Core` | Original (prompt in asset-engine) | `SCR-MENU-01`, `SCR-PLAY-04/06/07/08`, dialogs; 9-slice border 48/32 |
| `AST-UI-002` | Secondary button | UI 9-slice | 512×256 | default, pressed, disabled, focused (4) | PNG, `UI_Core` | Original | Menu, Pause, Settings, Room Complete; border 48/32 |
| `AST-UI-003` | Icon button | UI 9-slice | 256×256 | default, pressed, disabled, focused (4) | PNG, `UI_Core` | Original | HUD Undo/Hint/Pause, top bars; border 40 |
| `AST-UI-004` | Shift Dial hub | UI panel | 880×352 | idle, active, disabled (3) | PNG, `UI_Play` | Original | `SCR-PLAY-02` dial plate |
| `AST-UI-005` | Dial minus button | UI sprite | 224×224 | default, pressed, disabled, focused (4) | PNG, `UI_Play` | Original | `−` key (violet rim, minus glyph) |
| `AST-UI-006` | Dial plus button | UI sprite | 224×224 | default, pressed, disabled, focused (4) | PNG, `UI_Play` | Original | `+` key (cyan rim, plus glyph) |
| `AST-UI-007` | Dial zero button | UI sprite | 224×224 | default, pressed, disabled, focused (4) | PNG, `UI_Play` | Original | `0` key (gold ring, zero glyph) |
| `AST-UI-008` | Toggle switch | UI sprite | 224×128 | off, on, focused, disabled (4) | PNG, `UI_Core` | Original | Settings, Consent |
| `AST-UI-009` | Tab button | UI 9-slice | 400×176 | default, selected, focused, disabled (4) | PNG, `UI_Core` | Original | Journal, Settings, How to Play |
| `AST-UI-010` | Panel 9-slice | UI 9-slice | 256×256 | default (1) | PNG, `UI_Core` | Original | Pause/Settings/Journal panels; border 48 |
| `AST-UI-011` | Popup 9-slice | UI 9-slice | 256×256 | default (1) | PNG, `UI_Core` | Original | Hint popup, Pause, dialogs; border 48 |
| `AST-UI-012` | Toast 9-slice | UI 9-slice | 256×128 | default (1) | PNG, `UI_Core` | Original | Tooltips, auto-assist toast; border 32 |
| `AST-UI-013` | Tooltip 9-slice | UI 9-slice | 192×128 | default (1) | PNG, `UI_Core` | Original | Law chip/tooltips; border 24 |
| `AST-UI-014` | Card 9-slice | UI 9-slice | 256×256 | default (1) | PNG, `UI_Core` | Original | Room Intro, Room Complete, Gift Card; border 56 |
| `AST-UI-015` | Progress bar | UI sprite | 512×64 | track, fill (2) | PNG, `UI_Core` | Original | Slider/progress; 9-slice 24 |
| `AST-UI-016` | Selection ring | World/UI sprite | 192×192 | idle, locked (2) | PNG, `GP_Overlays` | Original | Reach ring / locked target |
| `AST-UI-017` | Hint lamp icon | UI icon | 224×224 | off, on (2) | PNG, `UI_Play` | Original | HUD hint button, auto-assist pulse |
| `AST-UI-018` | Chapter emblems | UI emblem | 384×384 | ch1, ch2, ch3, ch4 (4) | PNG, `UI_Map` | Original | `SCR-PLAY-07` |
| `AST-UI-019` | Companion medallions | UI emblem | 256×256 | zero, one, two, three, sum (5) | PNG, `UI_Map` | Original | Story beats, Journal, Gift Cards |
| `AST-UI-020` | HUD/system icons | UI icon | 128×128 | undo, reset, hint, pause, settings, journal, map, lock, check, back, close, sound, music, haptics (14) | PNG, `UI_Icons` | Original | All screens |
| `AST-UI-021` | Splash logo art | UI illustration | 1120×560 | default (1) | PNG, `UI_Boot` | Original | `SCR-BOOT-01`, `SCR-MENU-01` |
| `AST-UI-022` | Main menu backdrop frame | UI illustration | 1920×1080 | default (1) | PNG, `UI_Boot` | Original | Menu vignette behind buttons |
| `AST-UI-023` | Shift Dial unit plate | UI panel | 880×352 | default (1) | PNG, `UI_Play` | Original | Holds selection summary + 3 keys |
| `AST-UI-024` | Beat ring | UI sprite | 352×352 | closed, open, dock-window (3) | PNG, `UI_Play` | Original | HUD/world timed preview |
| `AST-UI-025` | Expression board 9-slice | UI 9-slice | 192×96 | default (1) | PNG, `UI_Play` | Original | Seal expressions; border 24 |
| `AST-UI-026` | Journal stamp | UI sprite | 192×192 | discovered, unseen (2) | PNG, `UI_Map` | Original | Journal, Room Complete |
| `AST-UI-027` | Gift ribbon banner | UI sprite | 768×192 | default (1) | PNG, `UI_Play` | Original | Gift Card |
| `AST-UI-028` | Final choice frame | UI panel | 1280×920 | anchor, renew (2) | PNG, `UI_Play` | Original | `SCR-PLAY-06` equal cards |
| `AST-UI-029` | Tutorial coach bubble | UI 9-slice | 256×192 | default (1) | PNG, `UI_Play` | Original | `SCR-TUT-01`; border 40 |
| `AST-UI-030` | Story lower-third plate | UI 9-slice | 512×192 | default (1) | PNG, `UI_Play` | Original | `SCR-PLAY-03`; border 48 |
| `AST-UI-031` | Focus ring | UI sprite | 192×192 | default (1) | PNG, `UI_Icons` | Original | All focusable elements; border 32 (9-slice) |
| `AST-UI-032` | Disabled overlay pattern | UI pattern | 128×128 | default (1) | PNG, `UI_Icons` | Original | Subtle diagonal hatch for disabled controls (tile) |
| `AST-UI-033` | Value-key legend card | UI illustration | 1120×720 | default (1) | PNG, `UI_Help` | Original | `SCR-SYS-06` Law shapes tab |
| `AST-MAP-001` | Equation Map background | Map bg | 1920×1080 | default (1) | PNG, `MAP` | Original | `SCR-MENU-02` |
| `AST-MAP-002` | Ch1 region landmark (arch) | Map prop | 640×480 | broken, mended (2) | PNG, `MAP` | Original | Remainder Reach |
| `AST-MAP-003` | Ch2 region landmark (isles) | Map prop | 640×480 | broken, mended (2) | PNG, `MAP` | Original | Divided Isles |
| `AST-MAP-004` | Ch3 region landmark (ledger/clock) | Map prop | 640×480 | broken, mended (2) | PNG, `MAP` | Original | Unproven Deep |
| `AST-MAP-005` | Ch4 region landmark (origin lattice) | Map prop | 640×480 | dormant, open (2) | PNG, `MAP` | Original | Origin Lattice |
| `AST-MAP-006` | Room node pin | Map UI sprite | 192×192 | locked, available, current, complete, mended (5) | PNG, `MAP` | Original | 24 nodes |
| `AST-MAP-007` | Path dash | Map tile | 96×48 | default (1) | PNG, `MAP` | Original | Connector line |
| `AST-MAP-008` | Zero map token | Map sprite | 128×128 | default (1) | PNG, `MAP` | Original | Current-room marker |
| `AST-MAP-009` | Mystery marker | Map sprite | 192×192 | hidden, revealed, answered (3) | PNG, `MAP` | Original | `MYS-01..04` markers (answered shows check-glyph) |

**Naming convention:** `ui_<group>_<name>_<state>.png` (e.g., `ui_btn_primary_pressed.png`, `ui_dial_zero_focused.png`), `map_<name>_<state>.png`, `char_<name>_<anim>_<NN>.png`, `env_ch<N>_<layer>.png`, `obj_<name>_<state>.png`, `vfx_<name>.png`, `tut_<name>.png`, `store_<name>.png`.

**Atlas plan:** `UI_Core` (≤ 2048×2048, padding 8, no mipmaps), `UI_Play` (≤ 2048×2048), `UI_Map` (≤ 2048×2048), `UI_Icons` (≤ 1024×1024), `UI_Boot/Help` (≤ 2048×2048), `MAP` (≤ 2048×2048), per-chapter `ENV_CH1..4` (≤ 4096×4096 or 2×2048 pages), `OBJ` (≤ 2048×2048), `VFX` (≤ 1024×1024), per-character sheet atlases (≤ 2048×2048). Full sprites no mipmaps; world layers generated with mipmaps only if camera zooms (it does not; no mipmaps). Max atlas 4096 for ENV only. Padding 8 px (4 px for 128 px icons). Compression: ASTC 6×6 (mobile) / BC7 (desktop) for UI/ENV/OBJ; ASTC 4×4 for character sheets; sprites PPU 100 (world) and UI pixels-per-unit reference 1; filter Bilinear for painted art, no point filtering. Colour profile sRGB; source layered PSD/Krita/vector files kept in `ArtSource/` (not shipped).

**Budgets (ASM):** UI atlases ≤ 12 MB; MAP ≤ 10 MB; each chapter ENV ≤ 24 MB (far/mid/near/foreground/kit/restoration); OBJ + VFX ≤ 14 MB; CHAR (5 portraits + 20 sheets) ≤ 16 MB; total runtime texture memory ≤ 150 MB (desktop/high) / ≤ 96 MB (low-end mobile with on-demand chapter atlases); boot bundle ≤ 40 MB; chapter bundle ≤ 60 MB.

**Import standard:** UI sprites import as Sprite (2D and UI), Tight mesh off (use Full Rect for 9-slice and rings; Tight for organic icons where advised), 9-slice borders per table, pixels-per-unit 100 (UI canvas reference 1080 height), pivot centre for icons/buttons and bottom-centre for world objects (anchor at cell bottom-centre), colour sRGB, alpha transparency on, read/write off, generate mipmaps off, compression per atlas. **Placeholder policy:** prototype uses `TEMP-ASSET-001..020` coloured rounded rectangles + default font numerals from `test-notes.md` §5; every placeholder maps to a final `AST-*`/`ANM-*` ID and none may exist in a release build (`TC-BLD-001` asset audit).

---

## 10. Unity scene and prefab plan

- **Scenes:** `Boot` (splash, service bootstrap, `GAME-CORE-01`), `MainMenu` (menu + backdrop ambient), `Map` (Equation Map + Journal/Journal as prefab canvases), `Gameplay` (one additive room scene loaded by data: `RoomStage` + `HUD` + `Overlays`), `Empty` persistence scene for services (save, audio, analytics, consent, input). Load strategy: Boot loads services → MainMenu (unload Boot UI) → Map (async, ≤ 0.5 s) → Gameplay (async, `SCR-PLAY-01` covers load, target ≤ 0.8 s; unload previous room on exit). No Addressables remote delivery at launch beyond local groups: `Core`, `Chapter1..4`, `UI`, `Map`, `Characters`; unload chapter bundle when leaving the chapter (retain Core/UI).
- **Prefabs (owner: Unity developer; UI prefabs under `Assets/Prefabs/UI`, gameplay under `Assets/Prefabs/Gameplay`):** `MainMenuCanvas`, `EquationMapCanvas`, `JournalCanvas`, `PauseCanvas`, `SettingsCanvas`, `ConsentCanvas`, `CreditsCanvas`, `DialogCanvas`, `HowToPlayCanvas`, `RoomIntroCard`, `GameplayHUDCanvas`, `ShiftDialUnit`, `DialButton`, `ReachRing`, `StoryOverlay`, `RoomCompleteCanvas`, `HintPopup`, `FinalChoiceCanvas`, `ChapterCardCanvas`, `GiftCardCanvas`, `TutorialCoachCanvas`, `BeatRingHUD`, `ExpressionBoard`, `ValuePlaque`, `ChapterLandmarkCard`, `PauseButton`, `IconButton`, `PrimaryButton`, `SecondaryButton`, `ToggleRow`, `TabBar`, `RoomNodeButton`, `JournalEntryRow`, `ToastStack`.
- **Canvas structure:** Screen Space – Overlay canvases (sort order): World HUD 10, Tutorial 20, Docked Hint/Toast 30, Story Overlay 40, Gift/Intro/Room Complete 50, Pause 60, Dialog 70, Chapter/Epilogue & Final Choice 80, Boot Fade 100. Each canvas has SafeAreaRoot → content; CanvasScaler Scale With Screen Size (1920×1080, match 0.5). The orthographic camera renders the world directly, and the Screen Space Overlay canvases draw above it; world HUD anchors to the camera viewport with cell-to-screen conversion. Popup stack LIFO; top modal blocks raycasts behind it; toasts non-blocking; back handled by `GAME-UI-01`.
- **Layer and animation hierarchy:** background layers in world (sorting order far 0, mid 10, near 20, gameplay 30, foreground 40, VFX 50, world markers 60); parallax factors far 0.15 / mid 0.40 / near 0.80 / foreground 1.20 applied by `GAME-CAM-01`; each layer has an `Animator`/tween driven by `ANM-AMB-*`; particles pooled under `VFXPool`; UI sorting as above; pause pauses Animator/particles/camera and clock.
- **Button/panel prefab components:** `SpriteRenderer`/`Image` (9-slice) + `Button`/`EventTrigger` intent adapter + `UISelectable` focus; `DepthStyle` authoring component (bevel, shadow E-level, outline); press transform handled by `ANM-UI-003/004` tween on a child `Visual` (never moves the raycast target); idle loop optional and disabled under reduced motion; focus ring child toggled by `ANM-UI-018`; hover via pointer events on desktop.
- **Folder structure:** `Assets/Scripts/{Domain,Application,Infrastructure,Presentation}/…`, `Assets/Prefabs/{UI,Gameplay,World}`, `Assets/Scenes/`, `Assets/Art/{UI,Map,Characters,Environment,Objects,VFX,Tutorial,Store,ArtSource}/`, `Assets/Audio/{Music,SFX,Haptics}/`, `Assets/Data/{Rooms,Config,Strings,Fonts}/`, `Assets/Resources/` (only bootstrap config/font fallback), `Assets/Addressables/{Core,Chapter1..4,UI,Map,Characters}`, `Assets/Tests/{EditMode,PlayMode}`, `Assets/ThirdParty/` (Input System, TextMeshPro, Test Framework only).
- **Layer/occlusion readability:** background layers desaturate/dim 20 % behind gameplay lane; interactive objects share gameplay sorting order by y-row then x; foreground layer opacity ≤ 35 % and never covers HUD or a 2-cell radius around Zero; reach/selection rings draw above foreground.

---

## 11. UI acceptance criteria

- [x] Every screen and popup has an ID (`SCR-*`), layout, elements, states, actions, back behaviour, edge cases, accessibility and analytics.
- [x] N/A screens listed with reasons (shop, ads, daily, lose, rate, notifications, language picker, leaderboards).
- [x] Every interactive element maps to an `AST-UI-*` asset or typography token; every button/state has `ANM-UI-*`/`SFX-UI-*` IDs.
- [x] Every component lists all required states including focus, pressed, disabled; 2.5D look applied consistently with no flat unshaded final rectangles.
- [x] Every background/foreground layer has ambient `ANM-AMB-*` IDs and parallax factors (owned in `animation-audio.md`).
- [x] Reward colour-combo ladder wired to HUD/VFX rows (see `reward-map.md` §1; `ANM-VFX-001..005`).
- [x] Layout test matrix with 7 cases and 100 %/150 % text checks specified; 48 dp targets measured; safe areas defined.
- [x] Colour is never the only signal; law-family shapes/patterns/names; flash/motion limits referenced to `accessibility-localization.md`.
- [x] All sounds, animations and analytics events use real IDs from `animation-audio.md`/`analytics-privacy.md`.
- [x] First-launch overlays comply with ethics: no ad/purchase prompts, consent optional and after first room, equal reject.
- [x] Back, debounce, focus-loss, pause, rapid-tap and popup rules specified; build tests listed in `test-notes.md` (`TC-UI-*`, `TC-INP-*`).

**Compliance note:** This file owns screens, tokens, components and UI/MAP inventory. Rules are referenced from `mechanics.md`; visual-depth rules from `modules/art-and-asset-pipeline.md`; reward colours from `reward-map.md`; animation/audio IDs from `animation-audio.md`; full `AST-*` register from `art-assets.md` and generation prompts from `asset-engine.md`. Build verification (layout, focus, flash, performance) is `HOLD` until tests run.
