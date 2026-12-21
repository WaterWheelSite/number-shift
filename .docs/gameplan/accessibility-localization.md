# Accessibility and Localization — Number Shift — The World Between Numbers

Owner of: measurable accessibility requirements and localization rules. Ethical hard rule 13 is owned by `references/ethics.md` (accessibility is part of ethics). UI tokens/layout are in `screens-and-ui.md`; animations/audio in `animation-audio.md`; tests in `test-notes.md` (`TC-A11Y-001..015`).

Target: **WCAG 2.2 AA** for UI + mobile platform accessibility guidance (Android TalkBack, iOS VoiceOver basics). Launch language: **English only** (ASM-013) with all strings externalised, ready for translation. Evidence labels follow `SKILL.md`; verification is `HOLD` until tests run on a build.

---

## 1. Accessibility requirements (measurable)

| # | Area | Requirement | Measurement / acceptance | Test IDs |
|---|---|---|---|---|
| 1 | Colour and contrast | Normal text ≥ **4.5:1**; large text and essential UI/gameplay boundaries ≥ **3:1**; colour is never the only signal. | Contrast check on every token pair in `screens-and-ui.md` §5: text-primary 16.5:1/14.9:1, text-secondary 10.6:1/9.6:1, disabled-text 6.2:1/5.6:1, accent text/on-accent ≥ 7:1, border 3.2–3.5:1, focus ring 11.9:1; gameplay law shapes/gates verified in high contrast and standard. | `TC-A11Y-001`, `TC-A11Y-002` |
| 2 | Colour-blind modes | Palette variant ("High-distinction colours") + shape, icon, pattern and name backup for every colour-coded gameplay element and state. | Protanopia, deuteranopia, tritanopia simulation passes on all 6 law families, 5 reward steps, open/closed gates, map node states, selected/unselected. Each law has unique glyph shape + pattern + label; gates differ in shape + text; top 3 reward steps differ in particle count/pattern. | `TC-A11Y-002`, `TC-A11Y-010` |
| 3 | Sound-off play | Whole game completable with sound and music off; every critical audio cue has a visual, text or haptic substitute. | Full sound-off playthrough of 3 rooms including a timed room (LVL-03-03) and the Final Choice; all 35 beats on-screen text; gate open/closed via shape+label+animation; dock via dock ring/dwell pips; beat via beat ring + progress bar; Safe-Revert via outline + tooltip; tutorial text+ring. | `TC-A11Y-004` |
| 4 | Reduced motion | Independent Settings toggle removes screen shake, flashes, zoom, rapid/looping motion, parallax, particles/confetti, bounce/overshoot and glides; replaces with static cues. | Compare every `ANM-*`/`DM-*` row against its reduced-motion alternative; no camera pan/zoom, no `ANM-AMB-*` drift, no particle bursts, no button travel/overshoot, no numeral roll, no reconstruction sweep/bloom; static rebuilt illustrations, fades only. | `TC-A11Y-005` |
| 5 | Photosensitivity | **≤ 3 flashes/s** (luminance change ≥ 10 % full scale), **no full-screen white flash**, no strobing; respect WCAG 2.3.1 and platform guidance. | Frame-by-frame luminance analysis of every `ANM-VFX-*`, `ANM-OBJ-025`, `ANM-PLAY-003/004/007`, `ANM-MAP-008`, `ANM-CHAR-009/013/017/020`, `DM-013/020/023/024`: no sequence > 3 flashes in any 1 s; white bloom ≤ 25 % screen and ≤ 2 flashes/s; reward hits local blooms. | `TC-A11Y-006` |
| 6 | Text size | Settings option **150 %** text without clipping, overlap or loss of actions; minimum body 22 px reference. | Layout matrix 7 cases × 100 %/150 % in `screens-and-ui.md` §7; all screens/overlays tested; buttons grow vertically; story plate/wrap ≤ 2 lines unless plate grows to 300 px; numbers on plaques auto-fit ≤ cell; no truncated button labels. | `TC-A11Y-007`, `TC-UI-009/010` |
| 7 | Screen reader and semantics | Every interactive element has accessible label, role and state; key state changes announced (selection, value, law, gate state, hint, pause, toasts, final choice). | TalkBack and VoiceOver pass on Main Menu, Equation Map, Journal, Gameplay HUD/targets, Settings, Privacy & Consent, Pause, dialogs, hints, Gift Cards, Room Complete; announcements for "Spanbridge, value 2, range 0 to 6, selected", "Gate open/closed", "Hint 1 of 3: …". | `TC-A11Y-008` |
| 8 | Keyboard and focus navigation | Complete play and navigation with keyboard only on desktop (and Bluetooth keyboard on mobile): visible focus ring, logical tab order, no focus trap except modals (with Esc/Back exit), shortcuts for every control. | Keyboard-only run: boot → menu → map → room → select/shift/reset/interact/undo/reset/hint/pause → complete → journal → consent → final choice; `Tab` cycles reachable targets, `←/→` move, `↑/↓/W/S/+/-` shift, `Q` zero reset, `E/Space` interact, `Z` undo, `R` reset, `H` hint, `Esc` pause/back; focus ring 3 px `#7FD8FF` on every control. | `TC-A11Y-009`, `TC-INP-004` |
| 9 | Touch targets and one-hand play | Minimum **48×48 dp** (96×96 px at reference) targets; ≥ 16 px separation; primary actions in lower third and reachable one-handed in landscape. | Measured bounds: pads 144×144 px, dial keys 112×112 px, HUD 112×112 px, nodes 96×96 px, skip chip ≥ 96×96 px; one-hand reach test on 6.1" and 6.7" phones (left/right pads + dial within thumb arcs in landscape). | `TC-A11Y-010`, `TC-UI-002` |
| 10 | Haptics toggle | Independent on/off, default off; haptics never the only feedback. | Toggle in Settings; with haptics off all `HAP-*` suppressed while visual/text feedback remains; one-hand test and toggle test. | `TC-A11Y-011` |
| 11 | High contrast | Optional high-contrast mode: flat fills, 6 px outlines, no gloss/grain/background grading behind gameplay, brighter text, law palette variant. | Visual check in low-light and bright-light (simulated) scenarios on gameplay + menus + Final Choice + timed rooms; tokens pass 4.5:1/3:1; background lane clean. | `TC-A11Y-012` |
| 12 | Captions and text alternatives | Story/dialogue always on screen as text; every meaningful audio cue has a visual/text/pictogram alternative; no meaning carried only by sound. | Review all 78 `SFX-*` rows' sound-off substitutes in `animation-audio.md`; all 35 `STB` lines displayed as text; character sounds paired with animation/visual; timed cues paired with beat ring/dock ring; no audio-only tutorial. | `TC-A11Y-004`, `TC-AUD-011` |
| 13 | Accessible tutorial | Tutorial follows `mechanics.md` §6: skippable, replayable, one idea per prompt, wrong input gentle, accessibility variants for 150 % text, sound-off, reduced motion and keyboard. | Run `TUT-001..015` under standard, sound-off, reduced-motion and 150 % text; all prompts have text + static ring/arrow; keyboard labels shown on desktop; How to Play replays all prompts. | `TC-A11Y-013`, `TC-TUT-001..004` |
| 14 | Pause and exit | Pause/leave safely without losing completed progress; back never discards unsolved state instantly; auto-pause on focus loss. | Navigate every screen with Back/Esc; gameplay Back closes popup then opens Pause; focus loss/app background pauses clock and ducks audio; final choice Back = Not yet with no loss. | `TC-A11Y-014`, `TC-UI-003/004`, `TC-PLT-001..004` |
| 15 | Independent settings and persistence | Sound, music, haptics, reduced motion, high contrast, text size, colour-blind palette and analytics consent are independent and persist across restarts. | Toggle each one independently; restart app; verify state persists and applies on boot before gameplay; rejecting analytics consent has no effect on any accessibility setting or gameplay. | `TC-A11Y-015`, `TC-SAV-003` |

**Accessibility is part of the Ethics Audit (`ETH-019..022`, `ETH-033`, `ETH-034`; `EQ-19`) and the Thank You Test.** Accessibility settings are never monetized, hidden behind progress, or reset by gameplay.

---

## 2. Localization

- **Launch languages:** **English (en)** only (ASM-013; OQ-009). Rationale: small-team launch scope; the brief is in English; all strings externalised so later languages are translation-only work. **N/A:** RTL layouts, plural-rule complexity beyond English one/other, locale-specific number names, localized voice-over (no VO at launch, ASM-012).
- **String keys:** every player-facing string has a unique key: `stb.<NNN>.l1|l2|speaker`, `char.<id>.name|role|journal`, `room.<id>.title|goal|hint1|hint2|hint3`, `tut.<NNN>.text`, `choice.anchor.title|desc|confirm`, `choice.renew.title|desc|confirm`, `choice.defer`, `epilogue.anchor.title|body`, `epilogue.renew.title|body`, `ui.<screen>.<element>`, `journal.<tab>.<label>`, `dialog.<type>.title|body|primary|secondary`, `setting.<name>.label|help`, `hint.tier.1|2|3`, `mystery.<NNN>.question|answer`, `store.*` (store copy managed separately). No text is baked into images except brand logo/wordmark and store key art lockup.
- **Fonts:** `AST-FONT-001` Fraunces (display + numerals) and `AST-FONT-002` Nunito Sans (body) — both SIL OFL 1.1 (recorded `LIC-001/002`; verify licence files at download). Latin script coverage for English/digits 0–18; tabular lining numerals verified; fallback fonts Georgia/Noto Serif and Segoe UI/Noto Sans. **Glyph coverage:** English Latin-1 + punctuation + curly quotes + × − + symbols (minus U+2212, multiplication × U+00D7, plus +) must exist in both fonts; if a glyph is missing in a font, TMP dynamic fallback is configured to the other font and verified (`TC-A11Y-014`). No missing-glyph boxes allowed.
- **Text expansion:** allow **30–40 %** expansion on body and button text; test with a long German-like pseudo-locale string set; buttons grow vertically, panels scroll; no fixed-width text truncation except numeric plaques (which are digits only). Story beat lines authored ≤120 chars and must fit in 2 visual lines at 150 % within the plate (auto-wrap, plate grows if needed).
- **Right-to-left:** **N/A at launch** — no RTL language included. If Arabic or Hebrew is added later, mirrored layouts (HUD corners, move pads; the dial keeps numeric order `− 0 +` with LTR digits), RTL text shaping, font fallback and bidi tests must be designed in a new DEC before adding such a language.
- **Formatting:** numerals on plaques use Western Arabic digits 0–18 with no leading zeros, rendered as digits (not locale numerals) because the puzzle logic is the numeral value; in prose, `{count}` placeholders use English plural rules (one/other) via keys; no dates, currency, times or percentages are displayed in gameplay (timers are visual rings/bars and ticks, not wall-clock text); story/dialogue sentences are whole strings, never concatenated fragments.
- **Workflow:** author keys in `Strings/en.json` + `UiStrings` generated accessors → key extraction audit (no raw literals in UI/story) → pseudo-localization test (`[!! … !!]` + 40 % length) → translation (future) → in-context screenshot QA per screen → store metadata localization (future) → age-appropriate language review per language. Current launch: authoring + pseudo-localization + in-context QA only.
- **Content check:** English copy reviewed for 13+ family-safe tone, no insults/shame/scary content, consistent character voice (Zero curious, One formal, Two paired words, Three triads, The Sum ledger clerk); store copy makes no guaranteed claims (`references/ethics.md` rule 15).

---

## 3. Accessibility in UI, audio and animation (cross-references)

- **UI tokens and layout:** `screens-and-ui.md` §5 (contrast-checked tokens, colour-blind law palette with shapes/patterns/names) and §7 (7-case × 100 %/150 % layout matrix, 48 dp targets, safe areas, 8 px grid).
- **UI components:** focus ring `AST-UI-031`/`ANM-UI-018`, disabled tokens, toggles with ON/OFF text + shape, consent equal prominence, final-choice equal cards, text alternatives in screen-reader column of every screen.
- **Audio:** `animation-audio.md` §3 (sound-off substitutes per SFX, independent Sound/Music toggles, haptics default off, voice-limit/ducking, captions always on).
- **Animation:** `animation-audio.md` §1.4 reduced-motion list and §1.5 photosensitivity rules; every `ANM-*` and `DM-*` row has a reduced-motion alternative.
- **Tutorials:** `mechanics.md` §6 prompt variants (150 %, sound-off, reduced motion, keyboard) and replay from How to Play.
- **Time mechanisms:** `mechanics.md` §3.4/§8 — no harm, 1.5 s dwell, beat ring + dock ring + progress bar; visual cues never rely on colour or sound alone.

---

## 4. Test mapping (`TC-A11Y-001..015`, full cases in `test-notes.md`)

| TC ID | Check | Release rule |
|---|---|---|
| `TC-A11Y-001` | Token contrast audit (text 4.5:1, UI 3:1) on all screens | P0 |
| `TC-A11Y-002` | Colour-blind simulation (protanopia/deuteranopia/tritanopia) + greyscale state differences | P0 |
| `TC-A11Y-003` | High-contrast mode across gameplay/menus/final choice | P1 |
| `TC-A11Y-004` | Sound-off playthrough of 3 rooms incl. LVL-03-03 and Final Choice | P0 |
| `TC-A11Y-005` | Reduced-motion verification of every ANM/DM alternative | P0 |
| `TC-A11Y-006` | Frame-by-frame flash/photosensitivity review | P0 |
| `TC-A11Y-007` | Text 150 % layout at 7 cases × all screens | P0 |
| `TC-A11Y-008` | Screen-reader pass (TalkBack + VoiceOver) | P1 |
| `TC-A11Y-009` | Keyboard-only full flow on desktop | P0 |
| `TC-A11Y-010` | Touch target measurement + one-hand reach | P1 |
| `TC-A11Y-011` | Haptics toggle & fallback | P1 |
| `TC-A11Y-012` | Settings independence and persistence | P1 |
| `TC-A11Y-013` | Tutorial accessibility variants (sound-off, reduced motion, 150 %, keyboard) | P0 |
| `TC-A11Y-014` | Pseudo-localization 40 % expansion + glyph coverage | P1 |
| `TC-A11Y-015` | Captions/text alternatives for every SFX/story cue | P0 |

All 15 are specified; **0 executed at design time (`HOLD`)**.

---

## 5. Acceptance checklist (Accessibility and Localization module)

- [x] Every accessibility item has a measurable acceptance criterion and test case (`TC-A11Y-001..015`).
- [x] Sound-off playthrough and reduced-motion playthrough are in the test plan.
- [x] Colour-blind variant, high-contrast option and photosensitivity review specified with limits (≤ 3 flashes/s, no full-screen white).
- [x] Keyboard-only desktop flow and screen-reader labels/roles specified.
- [x] Launch language (English only), fonts (OFL), RTL N/A reason, text expansion 30–40 %, string-key workflow specified.
- [x] No text baked into images (brand marks excepted).
- [x] Settings contain independent sound, music, haptics, reduced-motion, high-contrast, text-size and palette controls.
- [x] Touch targets (≥ 48 dp / 96 px) and focus order measured/specified; one-hand play validated in tests.
- [x] All results still `HOLD` pending build verification — no test claimed as passed.

**Compliance note:** This file owns measurable accessibility and localization rules. UI layout/tokens and 2.5D look application live in `screens-and-ui.md`; audio/animation alternatives in `animation-audio.md`; tutorial rules in `mechanics.md`; ethics rule 13 in `references/ethics.md`; tests in `test-notes.md`; licence rows in `release-legal.md`.
