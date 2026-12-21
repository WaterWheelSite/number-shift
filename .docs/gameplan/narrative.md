# Narrative and World — Number Shift — The World Between Numbers

Owner of: premise, world rules, cast `CH-01..CH-05`, chapter arc, story beats `STB-001..STB-035`, mystery boxes `MYS-01..MYS-04`, exact beat text, dialogue/localization format, narrative state variables and continuity rules. Story beats reference rooms/levels owned by `levels.md` and screens owned by `screens-and-ui.md`.

Evidence: cast names Zero, One, Two, Three and the four chapter titles come from the user brief (FACT-USER). **The Sum**, the regions, the exact beat text and the ANCHOR/RENEW final choice are fresh proposals (DEC-007; OQ-011).

---

## 1. Premise, role, tone and setting

**Premise.** The world of **Numera** is held together by **The Equation**, an ancient numerical system written into the **Origin Lattice**. Every structure, creature, gravity field, clock and identity carries a number, and that number is its law. One day the Equation begins losing its place: numbers drift, bridges end too early, doors seal themselves, platforms grow too heavy, clocks fall out of step and whole regions break into missing terms and **Fractures**.

**Player role.** The player is **Zero** — a small, forgotten numeral who wakes in **Remainder Reach** with no place on the Equation. Zero can do what no other character can: **Shift** the value written into an object, **Zero Reset** it to 0, and — at 0 — erase a barrier or wake a possibility where nothing existed. Zero is helped by three number personalities who have deliberately separated themselves from the Equation and by a skeptical caretaker who is deleting "remainders" to keep a broken balance.

**Tone.** Warm, wondrous, gently funny, sincere. The world is surreal and vast but never cruel; the antagonist is courteous and tired, not monstrous; the stakes are a world losing its place, not a war. Family-safe for 13+ with all-ages visual appeal. No gore, no horror imagery, no mockery, no guilt, no scary permanence; every ending is hopeful.

**Setting.** Numera's physical plane is **The Lattice**. Regions in story order:

| Chapter ID | Chapter title (FACT-USER) | Region (proposed) | Look and laws |
|---|---|---|---|
| `CHP-01` | The Missing Zero | **Remainder Reach** | Floating dusk-teal terraces where uncounted things drift; short bridges, dissolving doors, ghostly gaps; amber numerals. |
| `CHP-02` | The Divided Numbers | **The Divided Isles** | Three floating islands joined by counted bridges; One's lamp-tower isle, Two's mirrored garden isle, Three's workshop isle; jade and brass. |
| `CHP-03` | The Impossible Equation | **The Unproven Deep** | Ledger-canyon clockworks under the Equation: moving Shuttles, pulse gates, fractured stairs, The Sum's audit hall; violet, cyan, gold. |
| `CHP-04` | Beyond Infinity | **The Origin Lattice** | Beyond the highest terrace: an endless number line rising from an empty **Origin Socket**; indigo and molten gold-white; place-value towers. |

**World rules.**

1. Every important object carries a visible integer. Its numeral *is* its law (`mechanics.md` §3): bridge length, platform weight against the room's gravity value, door seal, gate equation, projection existence, Shuttle speed, beat length, or reconstruction pattern.
2. Only Zero can Shift or Zero Reset a value directly; companions can do only what their gifts allow (One: let bound objects stand alone; Two: mirror a structure; Three: twist an operator).
3. Zero (the integer 0) is not "nothing": it is the **place** that lets other numbers have position. Removing zero makes place value, carrying and resetting fail — the cause of the Equation's collapse. This is foreshadowed in every chapter and confirmed in Chapter 3–4.
4. The Equation is not evil and The Sum is not a villain; the Equation was built by founders who erased zero because they feared what zero did to products and totals. Every number in Numera is, in a sense, looking for its place.
5. Nothing in the story can hurt the player; collapse is shown as wonder and repair, never as punishment.

---

## 2. Cast

| Character ID | Name | Role / function | Want / flaw / change | Personality | Visual description | Signature behaviour | Signature sound |
|---|---|---|---|---|---|---|---|
| `CH-01` | **Zero** | Protagonist; the forgotten numeral (he/him, per brief). | **Wants** to find where he belongs and stop the world from fraying. **Flaw:** believes being "nothing" means he does not matter, so he hesitates to take space or change things. **Change:** accepts that zero is not absence but room — the place between numbers — and chooses how the Equation continues. | Quiet, curious, kind, observant, dry little jokes; asks small questions that turn out to be big. | Small soft-3D figure (~1 cell tall): ink-blue rounded zero-ring body with a hollow center glowing cream `#FFE9B0`, two amber eyes `#FFC857`, short teal scarf `#5CE1E6` trailing like a chalk mark, tiny gloved hands, no weapon. | Taps numerals with an open palm; ring body spins when casting Shift; leaves tiny chalk-dust footprints; tilts like a question mark when thinking. | Soft hollow chime + chalk tick (`SFX-CHAR-001..005`). |
| `CH-02` | **One** | Keeper of the First Lamp on the Divided Isles; companion; grants **Solo** (`MECH-009`). | **Wants** everything to stand alone so nothing can be taken from it. **Flaw:** thinks needing others is weakness and keeps every pair apart. **Change:** learns that standing alone and standing beside someone are not opposites; grants Zero the Solo Crest. | Formal, tidy, dry, secretly lonely, proud of small rituals; speaks in crisp single statements. | Tall slender soft-3D single-stroke figure (~1.5 cells): warm gold `#FFC857` vertical body with a round cream face, long indigo waistcoat `#3D4C74`, brass lamplighter pole topped with a small steady flame, neat cravat; long thin shadow. | Polishes the lamp, straightens crooked objects, bows slightly before speaking. | Single clear bell + soft match strike (`SFX-CHAR-006..009`). |
| `CH-03` | **Two** | Twin-like acrobat of the mirrored garden isle; companion; grants **Twin Echo** (`MECH-010`). | **Wants** a twin for everything so she is never alone. **Flaw:** struggles to act alone; duplicates first and thinks later. **Change:** learns to take one brave step by herself; shares the Twin Frame so Zero can mirror structures too. | Bubbly, playful, tender; speaks in pairs, repeats the important word twice. | Two soft-3D rounded "2"-shaped halves — coral `#FF8A7A` and turquoise `#5CE1E6` — joined at the hand by a glowing magenta ribbon `#E36BFF`; each half has one bright eye; they hop and hover as one character (~1.2 cells). | Cartwheels; briefly splits into two echoing outlines; high-fives herself. | Two-note echo chime, perfect fifth (`SFX-CHAR-010..013`). |
| `CH-04` | **Three** | Playful tinkerer/juggler of the workshop isle; companion; grants **Twist** and helps Chain Mends (`MECH-011`, `MECH-012`). | **Wants** to see what surprising things combinations make. **Flaw:** doesn't think about consequences; her games once scrambled the Equation. **Change:** learns to use playful combinations to mend rather than scramble; shares the Twist Dial. | Quick, mischievous, curious, warm; speaks in delighted triads, lists things in threes. | Three overlapping soft-3D looping "3"s — lime `#B9F26A`, sky `#6BC8FF`, violet `#B388FF` — juggling three small wooden geometric solids (cube, cone, sphere); one big winking eye (~1.3 cells). | Juggles while talking; spins into a triangle when excited; gasps with delight at new sums. | Playful three-note marimba/pluck triad (`SFX-CHAR-014..017`). |
| `CH-05` | **The Sum** | Caretaker of the Equation; friendly antagonist; guardian of the Unproven Deep and Origin Lattice. | **Wants** to keep the Equation closed and balanced by removing every "remainder" that does not fit. **Flaw:** believes a perfect equation has no leftovers, so he deletes the uncounted — including Zero — to stop the collapse. **Change:** realizes zero is not a remainder but the place that lets numbers stand and grow; steps aside to let Zero choose. | Courteous, weary, precise, paternal, never cruel; speaks like a careful ledger clerk ("Entry: …", "Let us balance…"). | Towering soft-3D figure (~2.2 cells): stacked slate-violet ledger plates `#4A3A78` with brass corners, orbiting abacus beads `#FFC857`, a golden "=" mask `#FFE066` with kind tired eyes, long coat of folded equation strips, brass audit stamp. | Stamps entries; abacus beads orbit when he thinks; tips his "=" mask in greeting; never raises his voice. | Low warm cello/organ hum + abacus click + stamp (`SFX-CHAR-018..019`). |

No other named characters exist. The "Equation founders" are referenced only in lore text; they are never shown as characters.

---

## 3. Chapter and beat arc

| Chapter | Rooms | Beats | What the player learns | Emotional purpose |
|---|---|---|---|---|
| `CHP-01` The Missing Zero | LVL-01-01..01-06 | `STB-001..STB-009` | Zero wakes, discovers Shift and Zero Reset; bridges, doors, ghost projections, ballast/gravity; makes a stand. Closer plants the empty first space in every equation (`MYS-01`). | Wonder, gentle curiosity, first mastery. |
| `CHP-02` The Divided Numbers | LVL-02-01..02-06 | `STB-010..STB-017` | Meets One (Combine, Bound/Solo), Two (Twin Echo), Three (Twist/Weave); learns they left the Equation on purpose (`MYS-02`); The Sum appears and calls Zero a remainder (`MYS-03`). | Friendship, playfulness, rising unease. |
| `CHP-03` The Impossible Equation | LVL-03-01..03-06 | `STB-018..STB-025` | Mend Frame reconstruction, Shuttles, Pulse Gates and Tempo sync; the world behaves unpredictably; The Sum's audit; **climax reveal:** the erased first term was the Placeholder — Zero (`MYS-01` answered). | Strain, awe, revelation, resolve. |
| `CHP-04` Beyond Infinity | LVL-04-01..04-06 | `STB-026..STB-035` | Carry Sum and place value; all gifts/laws combined; The Sum explains why zero was feared (`MYS-03` answered); the Origin Socket; **final choice** `ANCHOR` or `RENEW` and two hopeful epilogues (`MYS-04` answered). | Mastery, tenderness, agency, warm closure. |

**Midpoint twist (end of Chapter 2 / Chapter 3 opener):** the companions did not lose their powers — they **chose** to leave the Equation, and The Sum is not breaking the world; he is deleting "remainders" to keep a collapsing Equation balanced. **Climax (LVL-04-06):** every mechanic is combined to reach the Origin Lattice, where the hidden identity is confirmed: Zero was the erased first term, the place that makes every number possible. **Ending:** a binary choice with two hopeful epilogues and no wrong answer.

---

## 4. Mystery boxes

| World | Mystery ID | Mystery question | Planted at | Recalled at | Answered at |
|---|---|---|---|---|---|
| `CHP-01` / `CHP-03` | `MYS-01` | "Why is there an empty first space before every equation?" | `STB-009` (Chapter 1 closer; arch top shows an empty socket before "1") | `STB-018` (Chapter 3 opener: fragments of the first line all begin with a blank) | `STB-025` (The Sum: the first term was the Placeholder — zero — erased) |
| `CHP-02` | `MYS-02` | "Why did One, Two and Three leave the Equation?" | `STB-011` (LVL-02-01: One's lamp inscription reads "STAND ALONE") | `STB-016` (LVL-02-06: the three admit they left on purpose) | `STB-016` (same beat: apart felt safer, but apart their numbers began to drift) |
| `CHP-03` | `MYS-03` | "What does The Sum delete when he says 'remainder'?" | `STB-017` (Chapter 2 closer: "All uncounted pieces will be removed.") | `STB-024` (LVL-03-06: The Sum calls Zero an unproven remainder) | `STB-032` (LVL-04-06: "You were the space we could not count.") |
| `CHP-04` | `MYS-04` | "What was Zero before he was forgotten?" | `STB-026` (Chapter 4 opener: the number line begins before 1) | `STB-031` (LVL-04-05: The Sum: "the last mechanism guards the first place") | `STB-033` (Final Choice: Zero names himself the Placeholder and chooses how to stand) |

---

## 5. How the world visibly changes

| Milestone | Visible change in world / UI |
|---|---|
| Room complete (any) | The room's Exit and its local structure settle into a repaired state; the Equation Map node switches to **mended** with a small landmark tick; the Number Journal records the beat. |
| `STB-008/009` — Chapter 1 closer | Remainder Reach's floating arch stitches whole above the gap; its empty first socket glows and remains visibly blank. |
| `STB-016/017` — Chapter 2 closer | The three Divided Isles join by counted bridges; One's lamp, Two's mirrored arbor and Three's workshop light up; The Sum's audit seal appears at the horizon. |
| `STB-025` — Chapter 3 closer | The Unproven Deep's ledger shelves align; clock rings synchronize; the missing first term is shown as a glowing empty socket in the sky-line equation. |
| `STB-032/033` — Chapter 4 final room | The Origin Lattice fully wakes; the Origin Socket glows; the Final Choice overlay opens over the revealed number line. |
| `STB-034` — Epilogue ANCHOR "The Place Between" | Zero settles into the Origin Socket; place-value towers rise (ones, tens, hundreds), the number line extends upward; numbers remain themselves with room to grow. |
| `STB-035` — Epilogue RENEW "The First Blank" | The Equation clears to a luminous blank page; Zero writes himself as the first mark; fresh small numbers wake and begin counting again, with Zero remembered at the start. |

---

## 6. Story delivery table — exact text (`STB-001..STB-035`)

Every beat is max **2 short lines**, each ≤ **120 characters**, on-screen text, skippable after **0.5 s** (except `STB-033`, the final choice prompt, which has no timer and can be deferred), replayable in the Number Journal (`SCR-MENU-03`). String keys: `stb.<NNN>.l1`, `stb.<NNN>.l2`, `stb.<NNN>.speaker`.

| Story beat ID | Screen / room | Character | Line 1 (`l1`) | Line 2 (`l2`) | Skippable? | Emotional purpose | Difficulty pairing |
|---|---|---|---|---|---|---|---|
| `STB-001` | `SCR-MENU-01` (first new game, prologue card) | Zero (thought) | "Every number has a place. Every place has a number." | "…Mine is missing." | Yes | Hook; establish identity mystery | Before any room |
| `STB-002` | `SCR-PLAY-07` (CHP-01 card) | Zero | "The Equation is fraying. Bridges end too soon; doors forget their names." | "Zero wakes where the count runs out." | Yes | Set wonder and stakes | Before LVL-01-01 |
| `STB-003` | LVL-01-01 (after bridge reaches 4; coach holds beat until shift) | Zero | "Two little steps. Not enough." | "If I nudge the number… the whole world listens!" | Yes | First "aha" and delight | Tutorial — safe |
| `STB-004` | LVL-01-02 (after first Null Door dissolves) | Zero | "A locked door with a number of its own." | "Numbers can be unmade, too. Zero it — and it's gone." | Yes | Wonder at Zero's power | Easy — new Zero Reset |
| `STB-005` | LVL-01-03 (when projection dial reaches 0) | Zero | "There is nothing across the gap." | "But where nothing is… maybe something can begin." | Yes | Theme of zero as possibility | Easy — new projection |
| `STB-006` | LVL-01-04 (on entering the projection bridge) | Zero | "The dial says four, so the bridge stays a ghost." | "Set it to zero, and the ghost becomes a way." | Yes | Story room; zero creates path | Easy — Story |
| `STB-007` | LVL-01-05 (when a Ballast Platform floats) | Zero | "Eight is too heavy to float. One is light as breath." | "Or maybe gravity itself just needs a bigger number." | Yes | Playful systems thinking | Easy — new gravity |
| `STB-008` | LVL-01-06 (after Exit entered) | Zero | "Up, across, through — every number held its place." | "I did too. …Didn't I?" | Yes | Quiet pride, first doubt | Easy — Finale |
| `STB-009` | `SCR-PLAY-07` (CHP-01 closer) | Zero | "The arch is whole again." | "At its top, an empty space before the first mark. Who stood there?" | Yes | Plant `MYS-01`; chapter closure | After LVL-01-06 |
| `STB-010` | `SCR-PLAY-07` (CHP-02 card) | One | "Halt. This is the First Lamp. Everything here stands alone." | "Especially me." | Yes | Introduce One with dry humour | Before LVL-02-01 |
| `STB-011` | LVL-02-01 (on meeting One; lamp inscription visible) | One | "Nothing joins unless it adds up." | "Two numbers, one sum — make the gate agree." | Yes | Teach Combine; plant `MYS-02` | Easy — Tutorial |
| `STB-012` | LVL-02-02 (before Solo Crest used) | One | "Those two platforms share one number. If one rises, both rise." | "Tap the crest. Let them stand alone — I'll allow it." | Yes | One's gift: Solo | Easy — Standard |
| `STB-013` | LVL-02-03 (on meeting Two; on middle island) | Two | "A bridge for you, and a bridge for me! Twice as nice!" | "Tap the Twin Frame — now your bridge has a twin!" | Yes | Introduce Two and Twin Echo | Medium — Story |
| `STB-014` | LVL-02-04 (on meeting Three) | Three | "Plus is polite. Times is a party!" | "Tap the Twist Dial. Let's see what 3 and 4 can do together." | Yes | Introduce Three and Twist | Medium — Standard |
| `STB-015` | LVL-02-05 (after Exit entered; relief vignette) | Two, then Three | Two: "One lamp, two bridges, three friends." | Three: "Four is greedy. Let's stay three!" | Yes | Warm breather after the gift ramp | Easy — Relief |
| `STB-016` | LVL-02-06 (after both seals open, at the Exit) | One, then Two | One: "We divided ourselves from the Equation because it felt safer." | Two: "But apart, our numbers began to drift." | Yes | Recall/answer `MYS-02`; friendship honesty | Medium — Finale |
| `STB-017` | `SCR-PLAY-07` (CHP-02 closer) | The Sum | "Ledger entry: Remainder Reach, unbalanced." | "All uncounted pieces will be removed." | Yes | Introduce The Sum; plant `MYS-03` | After LVL-02-06 |
| `STB-018` | `SCR-PLAY-07` (CHP-03 card) | Zero, then The Sum | Zero: "The islands are gone. The numbers won't hold still." | The Sum: "Come to the audit, little nothing. We will balance the books." | Yes | Recall `MYS-01`; stakes rise | Before LVL-03-01 |
| `STB-019` | LVL-03-01 (when Mend Frame solved) | Zero | "The staircase is broken into missing numbers." | "Mend the pattern, and the stone remembers its shape." | Yes | Teach reconstruction; wonder | Medium — Tutorial |
| `STB-020` | LVL-03-02 (first Shuttle board) | Zero | "The Shuttle is parked at the far end. Step on when it docks." | "Its number is its speed. Small numbers take their time." | Yes | Teach Shuttle speed | Medium — Standard |
| `STB-021` | LVL-03-03 (Pulse Gate synced) | Zero | "The gate opens on one beat of every four." | "If the Shuttle docks on that beat, the way stays open." | Yes | Teach timing sync | Medium — Standard |
| `STB-022` | LVL-03-04 (when both Shuttles are synced; before Weave opens) | Three, then Zero | Three: "Two rails, two speeds, one beat! I love a choir!" | Zero: "Then let's keep every voice on time." | Yes | Playful teamwork | Hard — Story |
| `STB-023` | LVL-03-05 (after Exit entered; relief) | Zero | "Even here, there's a quiet corner." | "Mend one thing. Then the next." | Yes | Relief before finale | Easy — Relief |
| `STB-024` | LVL-03-06 (after Weave Seal opens; The Sum appears) | The Sum, then Zero | The Sum: "I remove the remainder so the whole can stand." | Zero: "Then I'll prove what nothing is worth." | Yes | Recall `MYS-03`; Zero's resolve | Hard — Finale |
| `STB-025` | `SCR-PLAY-07` (CHP-03 closer) | The Sum | "The Equation's first term was erased: the Placeholder." | "Without zero, no digit knows where it stands. That was you." | Yes | Answer `MYS-01`; identity revelation | After LVL-03-06 |
| `STB-026` | `SCR-PLAY-07` (CHP-04 card) | Zero | "Beyond the highest number, the number line begins." | "Time to see what stood before One." | Yes | Awe; plant `MYS-04` | Before LVL-04-01 |
| `STB-027` | LVL-04-01 (when Carry Seal opens at 10+) | Zero | "Nine is the last single mark." | "Ten is nine plus a place to stand. I can be that place." | Yes | Place-value insight | Medium — Tutorial |
| `STB-028` | LVL-04-02 (when Twin Echo platform floats with Zero) | Two, then Zero | Two: "A twin flowing with you — two platforms, one number!" | Zero: "As long as you stay beside me, Two." | Yes | Two's arc of companionship | Hard — Standard |
| `STB-029` | LVL-04-03 (when Chain Mend repairs the bridge) | Three, then Zero | Three: "One, two, three — a chain! See how the steps line up?" | Zero: "Every number one step from the next. That's a path." | Yes | Three's gift used to mend | Hard — Standard |
| `STB-030` | LVL-04-04 (after Exit entered; relief) | One, then Three | One: "A long gallery. Nothing to prove. Just walk." | Three: "Three steps! I win!" | Yes | Light breather before the last rooms | Easy — Relief |
| `STB-031` | LVL-04-05 (when Carry Seal opens; The Sum at the Exit) | The Sum, then Zero | The Sum: "The last mechanism guards the first place." | Zero: "Then let's set every number right." | Yes | Recall `MYS-04` | Hard — Standard |
| `STB-032` | LVL-04-06 (after Weave Seal opens, before Exit entry) | The Sum, then Zero | The Sum: "You were never a mistake, Zero. You were the space we could not count." | Zero: "And without space, nothing can begin." | Yes | Answer `MYS-03`; reconciliation | Expert — Finale |
| `STB-033` | `SCR-PLAY-06` (final choice prompt; no timer) | Zero (prompt text) | "I can take my place at the start of every number, or begin the Equation again." | "Either way… I am here." | **No** — explicit confirm or "Not yet" (defer) | Agency; answer `MYS-04` | After LVL-04-06 Exit |
| `STB-034` | `SCR-PLAY-07` (epilogue — `ANCHOR` / "The Place Between") | Zero | "I take my place before One. Every number rises from here." | "Room to stand. Room to grow. Room for what comes next." | Yes (Continue) | Hopeful closure through place and belonging | Post-choice |
| `STB-035` | `SCR-PLAY-07` (epilogue — `RENEW` / "The First Blank") | Zero | "I clear the page and write myself first." | "The Equation begins again — open, unfinished, and full of room." | Yes (Continue) | Hopeful closure through renewal and possibility | Post-choice |

**Line-length check:** every line above is ≤ 120 characters (CI check `TC-DAT-003` in `test-notes.md`); every beat has exactly 2 lines; all beats except `STB-033` can be skipped after 0.5 s. Beat lines never mention a mechanic before it is taught in that room; the coach/gift card supplies the how-to text.

---

## 7. Final choice and epilogues

| Element | ANCHOR — "Take Your Place" | RENEW — "Begin Again" |
|---|---|---|
| Choice title | **Take Your Place** | **Begin Again** |
| Choice description (`choice.<id>.desc`) | "Step into the Origin Socket as the zero before every number. The Equation keeps every number it has — and gains room to grow." | "Reset the Equation to its first blank page and write yourself in first. Every number wakes fresh, and zero is remembered at the start." |
| What the player sees | Origin Socket closes around Zero with a warm ring; place-value towers rise (ones, tens, hundreds); the number line extends upward; companions stand beside Zero. | The Equation's pages turn blank and luminous; Zero writes himself as the first mark; new small numbers wake and begin counting; companions wave from the first page. |
| Epilogue title | "The Place Between" (`STB-034`) | "The First Blank" (`STB-035`) |
| Tone and hope | Belonging, place, room to grow; Zero stays as the quiet space between numbers. | Renewal, possibility, a fresh start; Zero is remembered first. |
| Saved state | `narrative.final_choice = "ANCHOR"`, `epilogue_seen = true` | `narrative.final_choice = "RENEW"`, `epilogue_seen = true` |
| Equal prominence rules | Both choices are the same card size, same typography, same button style; no default highlight on either; no countdown; "Not yet" is available and returns to the room's Exit doorstep with no penalty; choice is confirmed by a single explicit Confirm step and saved immediately. Neither option is described as better, smarter or "correct". | Same. |

`ANCHOR` and `RENEW` cannot both be taken in one playthrough; after the epilogue, the player returns to the Equation Map (post-game) where the Number Journal can replay beats and the Final Choice can be revisited from the Chapter 4 node ("Revisit the Origin") to view the other epilogue without erasing the first record (`narrative.final_choice` updates to the latest confirmed choice; `epilogues_seen[]` keeps both).

---

## 8. Dialogue/localization format and narrative state

- **String keys:** `stb.<NNN>.l1`, `stb.<NNN>.l2`, `stb.<NNN>.speaker` (speaker name key maps to `char.<id>.name`), `choice.anchor.title|desc|confirm`, `choice.renew.title|desc|confirm`, `choice.defer`, `epilogue.anchor.title|body`, `epilogue.renew.title|body`, `journal.*`, `ui.*`, `tut.*`, `hint.*`, `room.*.title`, `room.*.hint1|2|3`. No story text is baked into images. Speaker names come from `char.<id>.name`; narration uses the `narrator` style (no speaker chip).
- **Formatting:** plain text, sentences separated normally; no concatenation of sentence fragments; numerals inside prose use Western Arabic digits 0–9 as authored; quotes use curly quotes where space allows. English launch (ASM-013); all strings externalised with 30–40 % expansion allowance; RTL N/A at launch.
- **Narrative state variables (saved by `GAME-SAVE-01`):**

| Variable | Type | Set when | Used by |
|---|---|---|---|
| `narrative.beats_seen[]` | array of beat IDs (`STB-001..STB-035`) | Beat first finishes or is skipped after display | Journal replay, skip-on-replay, `TC-DAT-003` |
| `narrative.chapters_completed[]` | array of `CHP-01..04` | Chapter closer beat finishes | Equation Map, unlock, post-game |
| `narrative.rooms_completed{}` | map `LVL-* → true` | Room Complete (or final choice for LVL-04-06) | Unlock, map nodes, Journal |
| `narrative.mended_rooms[]` | array of `LVL-*` | Room complete with at least one Mend Frame or reconstruction | Equation Map landmarks, Journal "Mended" tab |
| `narrative.gifts{one,two,three}` | booleans | Gift Cards `DM-010` confirmed | Mechanics availability (`MECH-009/010/011`) |
| `narrative.tutorial_seen[]` | array of tutorial prompt IDs (`TUT-001..TUT-015`) | Tutorial prompt dismissed/completed | Tutorial skip, How to Play replay |
| `narrative.final_choice` | `NONE` / `ANCHOR` / `RENEW` | Final Choice confirmed | Epilogue, post-game map |
| `narrative.epilogues_seen[]` | array of `ANCHOR`/`RENEW` | Epilogue card finishes/continues | Post-game "Revisit the Origin" |
| `narrative.mysteries{answered[]}` | array of `MYS-01..04` | Answer beat seen | Journal "Mysteries" notes (read-only) |

- **Continuity rules:** chapter closer beats play on `SCR-PLAY-07` after the sixth room's Room Complete; chapter opener beats play on the chapter card before the first room; room beats play as `SCR-PLAY-03` overlays at authored triggers in the room JSON (`trigger`: `on_enter`, `on_value`, `on_seal_open`, `on_mend`, `on_exit`). A beat never blocks mechanics: it pauses the clock, and after skip/continue the exact pre-beat state resumes. A skipped beat still counts as `seen` and is replayable.
- **Replay:** `SCR-MENU-03` Number Journal lists all discovered beats by chapter with speaker medallion, first line, and a Replay button; replaying shows the same two lines over the dimmed current screen and returns.

---

## 9. Acceptance checklist (Narrative module)

- [x] Premise, player role, tone, setting and five world rules stated.
- [x] Every character (`CH-01..CH-05`) has a want, flaw and change, plus personality, visual description, signature behaviour and sound.
- [x] Story arc covers hook, rising action, midpoint reveal (companions left deliberately; The Sum is deleting remainders), climax (identity + all mechanics), final choice and two epilogues.
- [x] Every beat `STB-001..STB-035` maps to a room or screen, is skippable (except the choice prompt) and is at most two short lines (≤120 chars each); exact text given.
- [x] Four mystery boxes planted, recalled and answered; table complete.
- [x] World visibly changes at milestones, including both epilogues.
- [x] Story text lives in localization keys, not baked into art.
- [x] Characters `CH-01..CH-05` appear in animation and sound tables (`animation-audio.md` `ANM-CHAR-*`, `SFX-CHAR-*`).
- [x] No guilt, shame, panic, horror or content beyond the 13+ family-safe rating; both endings are hopeful and equal.
- [x] Dialogue format, state variables and continuity rules specified.

**Compliance note:** This file owns story text and narrative state. Screens own presentation of overlays, mechanics own triggers and clock-pause rules, and `levels.md` binds each `STB` ID to its room.
