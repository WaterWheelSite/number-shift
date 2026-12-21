# Analytics and Privacy — Number Shift — The World Between Numbers

Owner of: analytics event schema `ANL-001..028`, consent gating, offline queue, funnels/healthy-engagement KPIs and decision rules, technical health, experiment safeguards. Consent and privacy hard rules are owned by `references/ethics.md` (rule 14) and `modules/analytics-and-privacy.md`; legal disclosure/data inventory live in `release-legal.md`.

**Activation status:** ACTIVE — Standard preset with minimal, consent-gated, privacy-respecting funnel analytics used only to validate difficulty curve, readability of the shift/timing mechanics, hint effectiveness and pacing. **No ads, no IAP, no purchases, no notifications, no retention loops, no account, no social features** exist under ASM-003, so no ad/purchase/notification/streak events exist.

Evidence labels follow `SKILL.md`. All KPIs/targets below are `ASM` starting values verified during soft launch/beta. **No analytics event is queued, stored for sending, or transmitted before the user grants consent; analytics consent defaults OFF.**

---

## 1. Principles and consent

- **Collect only what answers a stated question.** No personal data: no name, email, account ID, contacts, precise/coarse location, ad ID, device fingerprint, free text, photos, microphone or camera. A random per-install identifier (`install_id`, UUID v4 generated on device, not derived from hardware) and per-launch `session_id` are the only identifiers.
- **Default off, consent first.** On first launch, no analytics event is collected. After the first Room Complete, `SCR-SYS-03` may be shown once as an optional card; the game is fully playable whether the player accepts, declines, closes the app, or never opens it. Accept and decline have equal prominence; "Not now"/back declines without penalty.
- **Withdrawal is real.** Settings → Privacy & Consent can switch sharing off at any time; switching off immediately deletes the unsent offline queue and stops all collection. Consent state itself is stored locally (`save.json`) and is respected offline.
- **Offline queue:** events are stored in a local file-backed queue capped at **200 events** (drop oldest at cap), each with a client timestamp (`event_ts_ms` relative to install or UTC epoch), `event_id` dedupe key, and `app_version`. Sending is batched (≤ 20 events per request) with exponential backoff 5 s → 10 → 20 → 40 → 60 s, stops on network failure, and never blocks gameplay. If consent is never granted, the queue stays empty.
- **No vendor names:** analytics sits behind `GAME-ANALYTICS-01` (`IAnalytics`, `IConsentStore`) and uses an abstract collector endpoint chosen at implementation; the event schema, batching, queue and sanitisation are owned here. Core gameplay never depends on it.
- **Child-directed rule:** audience 13+ (ASM-004; OQ-008). If OQ-008 later selects a younger band, analytics is reduced to the minimum permitted events and legal/COPPA review is recorded as a new DEC before launch.
- **Log hygiene:** no PII, no tokens, no full file paths, no raw exception strings; error events carry a whitelisted `error_code` and non-identifying context only. Logs are stripped in release builds except sanitised diagnostics behind `GAME-ANALYTICS-01`.
- **Warning signs → fix the design.** If any KPI warns, the response is a design/content/hint/readability fix — never added pressure, streaks, notifications, ads or grind (`references/ethics.md` rules 6–8, 15).

---

## 2. Event schema `ANL-001..028`

All events are version `1`, `snake_case`, routed through `GAME-ANALYTICS-01`, consent category **Analytics** unless stated, offline-allowed yes (queued while consent granted), dedupe key as listed. Parameters marked `R` required, `O` optional.

| Event ID | Event name | Ver | When fired | Parameters (name: type, R/O) | Consent category | Offline allowed? | Dedupe key | Purpose / decision |
|---|---|---|---|---|---|---|---|---|
| `ANL-001` | `app_open` | 1 | App process starts (cold/warm) after consent | `app_version: string R`, `platform: enum android/ios/windows/macos R`, `cold: bool R`, `low_memory: bool O` | Analytics | Yes | `{session_id}:app_open` | Technical health, platform mix; not used for pressure |
| `ANL-002` | `first_open` | 1 | Very first launch after install, after consent | `install_id: uuid R`, `app_version: string R` | Analytics | Yes | `{install_id}:first_open` (sent once) | Funnel start; never re-sent |
| `ANL-003` | `session_start` | 1 | Menu becomes interactive (new session > 30 s gap) | `session_id: uuid R`, `session_index: int R` | Analytics | Yes | `{session_id}:session_start` | Session length, frequency (informational) |
| `ANL-004` | `session_end` | 1 | Session ends (app background/quit) or 10 min idle in menu | `session_id: uuid R`, `duration_s: int R`, `reason: enum level_complete/session_goal/user_quit/app_backgrounded/error R`, `rooms_completed: int R` | Analytics | Yes | `{session_id}:session_end` | Session length distribution, clean-stop behaviour |
| `ANL-005` | `room_start` | 1 | Room Intro Card shown first time in a session attempt | `room_id: enum LVL-01-01..LVL-04-06 R`, `chapter: enum CHP-01..04 R`, `attempt: int R`, `first_time: bool R`, `from: enum map/continue/next R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:room_start` | Funnel start; drop-off by room |
| `ANL-006` | `room_complete` | 1 | Room Complete overlay opens (non-final rooms) | `room_id R`, `time_in_room_s: int R`, `shifts: int R`, `zero_resets: int R`, `hints: int R`, `undos: int R`, `resets: int R`, `clean_shift: bool R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:room_complete` | Difficulty and hint tuning; clean-shift rate |
| `ANL-007` | `room_quit` | 1 | Quit to Map from Pause in an unsolved room | `room_id R`, `time_in_room_s: int R`, `shifts: int R`, `hints: int R`, `resets: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:room_quit` | Abandon analysis by room |
| `ANL-008` | `chapter_start` | 1 | Chapter opener card shown for the first room of a chapter | `chapter: enum CHP-01..04 R`, `first_time: bool R` | Analytics | Yes | `{install_id}:{chapter}:chapter_start` | Chapter funnel |
| `ANL-009` | `chapter_complete` | 1 | Chapter closer card shown | `chapter R`, `session_time_s: int R`, `rooms_completed: int R` | Analytics | Yes | `{install_id}:{chapter}:chapter_complete` | Milestone pacing |
| `ANL-010` | `tutorial_step` | 1 | Tutorial prompt shown/completed/skipped | `tut_id: enum TUT-001..TUT-015 R`, `room_id R`, `action: enum shown/completed/skipped R` | Analytics | Yes | `{session_id}:{tut_id}:{action}` (first per session) | Tutorial clarity; which prompts confuse |
| `ANL-011` | `tutorial_complete` | 1 | All tutorial prompts for the first 10 rooms have been seen/completed/skipped | `rooms_seen: int R`, `skipped_count: int R` | Analytics | Yes | `{install_id}:tutorial_complete` | Onboarding KPI |
| `ANL-012` | `shift_used` | 1 | A shift ±1 is accepted (batched per room attempt at complete/quit; sent at session end) | `room_id R`, `object_type: enum spanbridge/ballast/gravity/null_door/projection/combine/weave/mend/shuttle/tempo/twist R`, `direction: enum plus/minus R`, `count: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:shift:{object_type}:{direction}` | See whether Shift is understood/used; aggregate only at room end |
| `ANL-013` | `zero_reset_used` | 1 | A Zero Reset is accepted (aggregated at room complete/quit/session end) | `room_id R`, `object_type R`, `count: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:zero_reset:{object_type}` | Signature verb adoption; teaching check |
| `ANL-014` | `companion_ability_used` | 1 | Solo/Twin/Twist is successfully used the first time in a room attempt | `room_id R`, `ability: enum solo/twin/twist R`, `first_in_room: bool R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:ability:{ability}` | Gift comprehension; untried-gift warning |
| `ANL-015` | `mend_completed` | 1 | Mend Frame becomes repaired | `room_id R`, `pattern: enum SUM/MATCH/CHAIN R`, `mend_index: int R`, `time_to_mend_s: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:mend:{mend_index}` | Reconstruction clarity; difficulty check |
| `ANL-016` | `reconstruction_skipped` | 1 | Player taps to skip reconstruction visual (after logic applied) | `room_id R`, `mend_index: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:mendskip:{mend_index}` | Pacing/comfort signal (not used to shorten first-time sparkle unless high) |
| `ANL-017` | `hint_used` | 1 | Hint popup opened or advanced, or Show-me used | `room_id R`, `tier: int 1-3 R`, `auto: bool R`, `time_in_room_s: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:hint:{tier}:{auto}:{seq}` | Hint effectiveness; room clarity warnings |
| `ANL-018` | `undo_used` | 1 | Undo accepted | `room_id R`, `time_in_room_s: int R` (count aggregated per room at complete/quit) | Analytics | Yes | `{session_id}:{room_id}:{attempt}:undo_count` | Frustration/experimentation signal |
| `ANL-019` | `reset_used` | 1 | Reset Room confirmed (Pause) | `room_id R`, `time_in_room_s: int R`, `resets_in_room: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:reset:{n}` | Confusion/soft-lock signal |
| `ANL-020` | `story_completed` | 1 | A story beat is watched to the end | `beat_id: enum STB-001..STB-035 R`, `context: enum room/chapter_card/choice_epilogue R` | Analytics | Yes | `{install_id}:{beat_id}:story_completed` | Story engagement |
| `ANL-021` | `story_skipped` | 1 | A story beat is skipped after 0.5 s | `beat_id R`, `context R`, `visible_ms: int R` | Analytics | Yes | `{install_id}:{beat_id}:story_skipped` (first per install) | Skip rate ≤35 % warning; pacing |
| `ANL-022` | `journal_viewed` | 1 | Number Journal opened | `tab: enum story/friends/mended R`, `from: enum menu/pause/room_complete R` | Analytics | Yes | `{session_id}:journal:{tab}:{n}` | Journal usefulness |
| `ANL-023` | `auto_hint_shown` | 1 | Auto-assist pulse/toast fires after 120 s without progress | `room_id R`, `time_in_room_s: int R`, `resets_in_room: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:auto_hint` | Stuck-room detection |
| `ANL-024` | `final_choice_made` | 1 | Player confirms ANCHOR or RENEW | `choice: enum ANCHOR/RENEW R`, `time_on_choice_s: int R` | Analytics | Yes | `{install_id}:final_choice_made:{seq}` | Ending mix (informational; never used to bias choice or copy) |
| `ANL-025` | `epilogue_complete` | 1 | Epilogue card continued | `choice: enum ANCHOR/RENEW R`, `watched_ms: int R`, `skipped: bool R` | Analytics | Yes | `{install_id}:epilogue_complete:{choice}` | Ending completion, pacing |
| `ANL-026` | `setting_changed` | 1 | Setting toggled/slider committed (debounced 300 ms) | `setting: enum music/sfx/haptics/reduced_motion/high_contrast/text_size/colour_palette/reset_progress R`, `value_category: string R` (no free text) | Analytics | Yes | `{session_id}:setting:{setting}:{value_category}:{n}` | Accessibility adoption (e.g., reduced motion usage), tuning |
| `ANL-027` | `consent_changed` | 1 | Consent granted, declined or withdrawn (queued only when granted; if declined/withdrawn, no event is transmitted; withdrawal deletes queue) | `state: enum granted/withdrawn R`, `surface: enum first_ask/settings R` | Consent | Yes | `{install_id}:consent:{state}:{n}` | Consent flow health (only for consenting users) |
| `ANL-028` | `error_logged` | 1 | Sanitised error/exception/important failure caught (including save failure with `error_code=save_failed`) | `error_code: enum save_failed/save_corrupt/room_data/asset_load/audio_init/analytics_queue_full/other R`, `context_screen: enum boot/menu/map/gameplay/pause/overlay R`, `app_version R`, `platform R` | Technical | Yes | `{session_id}:{error_code}:{context_screen}:{n}` (max 20/session) | Technical health; P0/P1 triggers |

**Parameter rules:** no free-text user content, no file paths, no device names, no IP-derived location, no advertising IDs, no per-keystroke data. `object_type` values are enum-only. Room attempts are counted per `room_start`; aggregate counts fire at room complete/quit or session end so the event volume stays tiny. Total events per typical session ≤ 40.

---

## 3. Funnels and healthy-engagement KPIs

| KPI | Formula | Segment / window | Target range (`ASM`) | Decision use |
|---|---|---|---|---|
| Onboarding — first room start | `first_open` → `room_start(LVL-01-01)` | Install cohort, first session | ≥ 95 % | Below → inspect boot/menu/room intro for friction (not add prompts) |
| Onboarding — first room complete | `first_open` → `room_complete(LVL-01-01)` | Install cohort, first session | ≥ 90 % (prototype mirror: ≥ 4/5) | Below → check tutorial clarity, Shift Dial visibility |
| Tutorial completion | `first_open` → `tutorial_complete` | Install cohort, first 2 sessions | ≥ 85 % (of those reaching room 4) | Below → simplify prompts, shorten text |
| Room funnel completion | `room_start(room) → room_complete(room)` | Per room, all attempts | Within ±15 points of first-try target in `levels.md` §1, and ≥ 80 % overall completion across unlimited retries | Below → design/hint fix for that room; never paywall/help-sale |
| Room time vs target | median `time_in_room_s` / `expectedTimeSec` | Per room | 0.6×–1.6× target | > 1.6× → readability/instruction fix; < 0.6× → room too easy/obvious |
| Hints per room | mean `hint_used` per room attempt | Per room | ≤ 1.0 average; ≤ 2.0 on Hard/Expert | Above → Tier 1 clarity fix; verify hints match solver |
| First-use of companion gift | `companion_ability_used(first_in_room=true)` within the teaching/first-use room | Gift rooms 02-02/02-03/02-04 + next room | ≥ 85 % use in the next room that offers it | Below → Gift Card wording, highlight the toy, make the frame/crest more visible |
| Zero Reset adoption | share of players using `zero_reset_used` by LVL-01-06 | Cohort by room | ≥ 80 % by 01-06 | Below → TUT-004 clarity, make the 0 button visually distinct |
| Resets before solve | mean `reset_used` per room attempt | Per room | ≤ 1.0 average; ≤ 2.0 on Hard/Expert | Above → soft-lock/readability check with solver |
| Undo usage | mean `undo_used` per room attempt | Per room | ≤ 3.0 | Above → control/targeting clarity; not a failure |
| Timed-room struggle | median attempts on 03-03, 03-04, 03-06, 04-05 + `hint_used`/`auto_hint_shown` | Those rooms | Attempts ≤ 3 (median); auto-hint ≤ 20 % of attempts | Above → beat-ring/dock clarity, hint wording, relax authored sync if needed |
| Story skip rate | `story_skipped / (story_completed + story_skipped)` | Per chapter / overall | ≤ 35 % | Above → shorten beats, improve pacing/placement, strengthen character voice visually |
| Auto-assist frequency | `auto_hint_shown` per room attempt | Per room | ≤ 20 % overall; ≤ 35 % on Hard/Expert | Above → design fix/hint tier tuning |
| Session length | median `duration_s` | Sessions | 10–20 min | < 8 min → review pacing and next-room preview; > 25 min → informational only (long sessions are welcome; never framed as a failure or used to add pressure) |
| Rooms per session | `rooms_completed` in `session_end` | Sessions | 2–4 | Informational; no streak or daily-pressure mechanic |
| Abandon rate | `room_quit` + sessions ending mid-room / room_start | Per room | ≤ 8 % overall | Above → check specific room time/hint data |
| Crash-free sessions | sessions without fatal error / all sessions (platform vitals + `error_logged`) | Weekly | ≥ 99.5 % | Below → P0 stop-ship |
| Save failure rate | `error_logged(error_code=save_failed or save_corrupt)` per session | Weekly | ≤ 0.5 % | Above → storage/save fix before anything else |
| Accessibility adoption | `setting_changed` for reduced_motion/high_contrast/text_size/colour_palette | Weekly | Informational | Used to prioritize accessibility QA, never to restrict features |
| Epilogue completion | `epilogue_complete / final_choice_made` | Ending cohort | ≥ 70 %; `watched_ms` ≥ 2500 ms counts as watched | Below → epilogue pacing/length fix |
| Day 1 / Day 7 return | returning `install_id` / cohort | D1, D7, D30 | **Informational only** — no retention target and no loop is built to chase it | Used only to confirm the game is completed at a healthy pace, never to add pressure |
| Thank You Test | Optional in-playtest/soft-launch one-question yes/no ("Glad you played yesterday?") | Playtest/soft launch | ≥ 80 % yes among those who finished ≥ 2 rooms | Below → design review; never framed as a streak/pressure |

**N/A funnels (no feature exists):** ad funnel (offer shown → accepted → completed), purchase funnel (shop → purchase → restore), daily reward/streak, notifications, rate prompt, booster usage. These are N/A under ASM-003; do not add placeholder events for them.

### 3.1 Decision rules

| KPI | Warning threshold (`ASM`) | Likely cause | Design action | Owner | Review cadence |
|---|---|---|---|---|---|
| Onboarding first room start | < 95 % | Boot/load error, hidden Continue, confusing first screen | Fix boot/error dialog/button prominence; check `error_logged` | Unity developer + designer | Weekly in soft launch |
| First room complete | < 90 % | Shift Dial unclear, TUT-001..003 too subtle, bridge value confusing | Strengthen highlight/text, test 150 % layout; never add purchase/help prompts | Designer | Weekly |
| Room completion below target − 15 pts | e.g., LVL-01-05 < 63 %, LVL-03-04 < 53 %, LVL-04-06 < 43 % | Rule unreadable, too many steps, hint mismatch, timing unclear | Add/clarify TUT/Gift wording, verify solver hint, simplify authored values, add relief beat after room; re-test with 3+ players | Designer + QA | Per room, weekly |
| Hints per room > 2.0 | Any room | Unclear goal or law display | Rewrite Tier 1/2, add live law chip, improve law shape/legend; do not hide hints or sell them | Designer | Weekly |
| Companion gift not used next room | < 85 % | Frame/crest/dial not noticed or gift card unclear | Increase frame glow/shape, contextual Interact chip, gift card sentence rewrite, TUT timing | Designer + art | Per gift, weekly |
| Timed-room auto-hint > 35 % or resets > 2.0 | 03-03, 03-04, 03-06, 04-05 | Sync concept unclear, beat ring not read, window too tight | Enlarge beat ring/dock preview, add TUT-014 examples, widen overlap (change speed/authored rail length) with a DEC, re-run solver | Designer | Per timed room, weekly |
| Story skip > 35 % | Chapter or overall | Beat too long/frequent, placement interrupts flow, text unclear | Shorten to 1–2 lines, move beat trigger, reduce overlay frequency, strengthen medallion/portrait; keep skip | Narrative designer | Weekly |
| Abandon > 8 % on a room | Per room | Frustration, perceived unfairness, bug/soft-lock | Check reset/quit/hint/error events; reproduce with solver; fix design/bug; test with players | QA lead + designer | Weekly; immediate for P0 |
| Crash-free < 99.5 % or save failures > 0.5 % | Any platform | Technical defect | Stop-ship; hotfix P0; kill-switch content update if room data related | Unity developer / producer | Daily during launch window |
| Session length < 8 min median | Overall | Pacing, teaser/closure weak, too many overlays | Improve room-complete clarity and next-room preview; no pressure tactics | Designer | Monthly |
| Epilogue watched < 70 % or < 2.5 s | Finale cohort | Overlay too long, Continue unclear, save issue | Shorten epilogue card, ensure Continue visible, verify save, test on device | Designer + narrative | After beta |

**Warning-sign rule (explicit):** any warning is answered with a **design fix** (clarity, pacing, hint text, room data, accessibility) — never with added pressure, streaks, notifications, ads, purchase prompts, grind or hidden hints.

---

## 4. Technical health

Tracked via `ANL-001/004/028` plus platform vitals (abstract, consent-gated where required):
- crash-free sessions, ANR/hang rate, cold start time (`app_open`→menu-ready), room load time (`room_start`→playable), FPS bucket (60 target / 30 floor), memory warnings (low-memory events), save failures (`error_code=save_failed/save_corrupt`), asset load errors, analytics queue drops (`analytics_queue_full`), settings/consent persistence failures.
- Sanitised logging only: whitelisted `error_code`, `context_screen`, build version; no stack traces with file paths, no user text, no device identifiers in logs. Release builds strip verbose logs (`TC-BLD-001`).
- Alerts (soft-launch daily): crash-free < 99.5 %, save failure > 0.5 %, room_data errors > 0.1 %, boot failure > 1 %, consent-before-consent violation = 0 tolerance (P0 privacy bug).

---

## 5. Experimentation and safeguards

- **Local feature flags / kill switches (`GAME-FLAGS-01`):** `analytics.enabled` (requires consent), `hints.autoAssist` (on/off), `content.roomPack` (`stable` default), `tutorial.replay` (on), `accessibility.highContrast` (on), `audio.haptics` (on/off per user), `flags.betaRoomFixes` (staged data). Core gameplay runs identically if analytics or any optional service is unavailable.
- **A/B tests allowed only on presentation/clarity**, e.g., Tier-1 hint wording, Gift Card copy, Room Intro goal line, beat timing; never on manipulative pressure, hidden costs, pay-to-win, difficulty spikes to sell help, or choice framing. Each experiment pre-declares: hypothesis, primary metric (e.g., room completion or hint use), guardrail metrics (crash-free, session length, skip rate, Thank You response), sample (soft-launch cohort until ≥ 100 users per arm or 2 weeks, `ASM`), rollback rule (revert if guardrail degrades > 5 % or any P0/P1 bug appears).
- **Every experiment result** is recorded in `registers/decision-log.md` with a `DEC` ID; losing variants are removed; no result is claimed without data.
- **No manipulation:** no dark patterns, no fake urgency, no variable-ratio rewards, no personalized pricing (none exists), no child-directed tracking; final choice data is reported only in aggregate and never used to change copy to steer players.

---

## 6. Acceptance checklist (Analytics and Privacy module)

- [x] 28 events `ANL-001..028` defined with version, when fired, parameters, consent category, offline rule, dedupe key and purpose.
- [x] No event fires before required consent; reject/decline is as easy as accept and blocks nothing; withdrawal deletes the queue; consent state persisted.
- [x] Events are `snake_case`, versioned, routed through abstract `GAME-ANALYTICS-01`; no vendor named.
- [x] Funnels/KPIs have formulas, `ASM` targets and decision rules; N/A funnels listed with reasons.
- [x] Technical health events and log sanitisation specified.
- [x] Experiments limited to clarity/presentation with guardrails, sample and rollback; manipulative tests forbidden.
- [x] Explicit warning-sign rule: fix the design, never add pressure/ads.
- [x] `session_end` includes `level_complete`, `session_goal`, `user_quit`, `app_backgrounded`, `error` reasons.
- [x] Compliance with ethics rule 14 verified at design; runtime verification `HOLD` until build tests (`TC-ANL-001..006`).

**Compliance note:** This file owns analytics events, consent gating and KPI rules. Legal data inventory/privacy policy outline live in `release-legal.md`; consent UI lives in `screens-and-ui.md` `SCR-SYS-03`; technical adapter/interfaces live in `technical-plan.md`. No analytics claim or KPI is measured yet — all are `ASM`/design-stage.
