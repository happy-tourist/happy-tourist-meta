# Delta: game/finish

Таблица мест в knowledge-модалке; провизорное vs финальное место по public delivered. Transfer knowledge / penultimate cut / travel — без смены экономики; `finishPlace` остаётся finished-gate, не monotonic ранг.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-FINISH-03 | modified — modal includes standings + provisional place |
| SC-FINISH-04 | modified — later finisher standings modal |
| SC-FINISH-05 | covered-by-reuse — room stays open |
| SC-FINISH-21 | modified — knowledge modal with standings; turn release |
| SC-FINISH-31 | modified — finish modal + standings table |
| SC-FINISH-32 | modified — cut modal + standings by delivered |
| SC-FINISH-33 | modified — solo modal omits standings table / place line |
| SC-FINISH-34 | modified — place from standings not finishPlace gate |
| SC-FINISH-40 | covered (client vitest — provisional place while others eligible) |
| SC-FINISH-41 | covered (client vitest — final standings when party over) |
| SC-FINISH-42 | covered (client vitest — i18n delivered copy phrasing) |

## ADDED Requirements

### Requirement: Full-finish modal shows provisional standings place

When a seated player’s last unfinished piece becomes finished and other eligible seats remain (`maxSeats ≥ 2`), that seat’s knowledge modal MUST include the **standings table** (same columns/order as the header standings table in `game/presence`) and MUST communicate a **provisional** place for the local seat based on **live** public delivered standings while the modal is open — product Russian sense «Пока {place}-е место — доставлено {n} очков знаний» (not a retired monotonic finish-order «Вы N-й!» from `finishPlace`; MUST NOT say bare «знаний» without «очков»). Schema `finishPlace` remains the finished/cut eligibility gate only. When the same authoritative apply also cuts the last other seat (penultimate cut → zero eligible left), the modal MUST use **final** wording instead (no «пока») with the same «очков знаний» phrasing.

#### Scenario [SC-FINISH-40]: First full finisher sees provisional first when leading

- **GIVEN** three seated players, none finished, seat A has the highest public delivered after banking the last piece finish, and seats B and C remain eligible
- **WHEN** A’s last piece becomes finished
- **THEN** A’s client shows the knowledge modal with the standings table
- **AND** the modal communicates provisional place 1 with A’s delivered total
- **AND** seats B and C remain eligible to play and can still overtake on delivered

### Requirement: Final standings when no eligible seats remain

When a knowledge modal opens (full finish or cut) and **no** other eligible seats remain, the modal MUST show the standings table as **final** (no provisional «пока» wording) and MUST phrase delivered totals as **очков знаний**. Cut seats MUST appear with their **delivered** total only (burned carried excluded), ordered by the same standings rules.

#### Scenario [SC-FINISH-41]: Cut seat sees final table by delivered

- **GIVEN** maxSeats 2, seat A just fully finished, and seat B is cut with delivered 1 after carried burn
- **WHEN** B’s client shows the cut knowledge modal
- **THEN** the modal includes the standings table without provisional wording
- **AND** B’s row shows delivered 1
- **AND** places follow public delivered race-to-score order

## MODIFIED Requirements

### Requirement: Completing all four pieces assigns finish place

When a seated player’s last unfinished piece becomes finished (all pieces for that seat finished — count equals `touristsPerPlayer`, not always four), the server SHALL mark that seat finished (`finishPlace = 1`) and ineligible for turns while other eligible seats remain. The client of that seat MUST show the delivered-knowledge modal, and when `maxSeats ≥ 2` MUST include standings per the standings modal requirements. Closing the modal MUST leave the player in the room as a finished seat. The room MUST NOT disconnect or dispose solely because one or all seats became finished. When that last-piece finish happens via a catapult fling onto a center cell under paced trap rules, the same finished marking and knowledge modal MUST apply; after the trap pipeline is idle, turn eligibility MUST follow `game/move` (finished seat MUST NOT keep the current turn while another eligible seat remains). If this full finish leaves exactly one eligible seat and `maxSeats ≥ 2`, the penultimate-cut requirement MUST run.

#### Scenario [SC-FINISH-03]: First full finisher gets place one

- **GIVEN** a tourist room with `maxSeats ≥ 2` in phase `playing` where no seat is finished yet, and a seated player has exactly one unfinished piece adjacent to a free center cell with positive delivered knowledge already accrued
- **WHEN** that player’s move finishes the last piece
- **THEN** that seat is marked finished (internal finished gate `finishPlace = 1`, not a standings rank)
- **AND** that player’s client shows the delivered-knowledge modal with the standings table
- **AND** the seat remains in the room after the modal is closed

#### Scenario [SC-FINISH-04]: Later full finisher gets the next place

- **GIVEN** a tourist room with `maxSeats ≥ 2` where one seat is already fully finished and another seated player finishes their last piece
- **WHEN** that last piece becomes finished
- **THEN** that second seat is marked finished
- **AND** that player’s client shows the delivered-knowledge modal with the standings table reflecting current delivered order

#### Scenario [SC-FINISH-05]: Room stays open when all seats are finished

- **GIVEN** every seated player in the room has finished (or been cut)
- **WHEN** no further consented leave or grace timeout has removed seats
- **THEN** the room remains available
- **AND** seated clients are not forcibly disconnected solely because all seats are finished

#### Scenario [SC-FINISH-21]: Catapult fourth-piece finish assigns place and releases turn

- **GIVEN** a tourist room in phase `playing` with at least two eligible seated players
- **AND** seated player A has exactly one unfinished free piece whose paced catapult fling lands on a free center cell
- **WHEN** that catapult relocate finishes A’s last piece and the presentation pipeline then becomes idle
- **THEN** A’s client shows the delivered-knowledge modal with the standings table
- **AND** after the trap pipeline is idle the synchronized current turn is not A while another eligible seat remains

### Requirement: Full finish modal shows delivered knowledge

When a seated player’s last unfinished piece becomes finished (all of that seat’s pieces finished), the server MUST mark the seat finished (ineligible for turns) by setting `finishPlace = 1` (finished-seat skip gate; not a ranking place) and provide `outcome: 'finish'` for modal copy (private `knowledge` and/or equivalent). The client of that seat MUST show the **knowledge modal** with full-finish wording including delivered `{n}`; when `maxSeats ≥ 2`, also the standings table and provisional or final place copy per the standings requirements (when `maxSeats === 1`, omit the standings table and place line). Closing the modal MUST leave the player in the room as a finished seat. The room MUST NOT disconnect solely because seats finished. Presence MUST NOT show a numeric `finishPlace` badge (`game/presence`).

#### Scenario [SC-FINISH-31]: Full finish shows knowledge total modal

- **GIVEN** a seated player in a `maxSeats ≥ 2` room has exactly one unfinished piece left, delivered knowledge already 4, and that last piece carries 2 knowledge and finishes onto center
- **WHEN** that last piece becomes finished
- **THEN** the seat’s delivered knowledge is 6
- **AND** that player’s client shows a modal with full-finish wording, 6 knowledge points, and the standings table
- **AND** the seat remains in the room after the modal is closed

### Requirement: One knowledge-modal chrome; distinct finish vs cut copy

Full finish and penultimate cut MUST share **one** client modal chrome bound to delivered knowledge and `outcome` (`finish` \| `cut`). When `maxSeats ≥ 2`, the modal MUST embed the standings table; when `maxSeats === 1`, the standings table and place line MUST NOT appear. Distinct visual layouts for finish vs cut are NOT required, but i18n copy MUST differ: full finish communicates that all of the player’s tourists reached finish and delivered `{n}` **очков знаний**; cut MUST use product Russian sense «Соперники финишировали. Ваши туристы, **которые** успели, доставили {n} очков знаний» (MUST NOT use «что успели»; MUST NOT use bare «знаний» without «очков»). Place messaging MUST come from **public delivered standings**, not from schema `finishPlace`. The client MUST open that modal when the **local** seat’s synchronized `finishPlace` transitions 0→1. The client MUST NOT render numeric `finishPlace` badges on presence. When the party ends this way, clients MUST NOT show an all-jail skip toast for that outcome (`game/move`).

#### Scenario [SC-FINISH-34]: Cut and full finish use delivered-only modal with distinct copy

- **GIVEN** a seat in a `maxSeats ≥ 2` room reaches full finish or is cut by the penultimate rule
- **WHEN** that seat’s client shows the outcome modal
- **THEN** the modal body includes that seat’s delivered total, `outcome` copy, and the standings table
- **AND** full-finish wording is used when `outcome` is `finish`
- **AND** cut wording uses «которые успели» when `outcome` is `cut`
- **AND** no numeric `finishPlace` badge appears on that seat’s presence marker
- **AND** no all-jail skip toast is shown solely because seats finished

#### Scenario [SC-FINISH-42]: Delivered copy phrases очков знаний

- **GIVEN** the client catalog strings for full-finish, cut, provisional standings place, and final standings place
- **WHEN** those strings are inspected for delivered `{n}` wording
- **THEN** each uses «очков знаний» (or equivalent «очко/очка» grammar if later localized) with `{n}`
- **AND** none use bare «доставлено/доставили {n} знаний» without «очков»

### Requirement: Penultimate full finish ends the last player

When `maxSeats ≥ 2` and a seated player becomes fully finished while exactly **one** other seated player remains eligible (non-finished), the server MUST immediately end that last eligible seat’s run: set that last seat `finishPlace = 1` (cut), discard (burn) all knowledge still carried on that last seat’s unfinished pieces to 0 without adding it to delivered knowledge, set those pieces `finished = true` so they cannot move, and provide `outcome: 'cut'`. Every affected client for the cut seat MUST see the knowledge-modal chrome with **cut** wording reporting that seat’s **delivered** knowledge only (burned points excluded) **and** the final standings table. Solo leftover permanent time-expired MUST NOT apply. When `maxSeats === 1`, this penultimate cut MUST NOT run — the sole seat plays until its own full finish.

#### Scenario [SC-FINISH-32]: Penultimate finisher cuts the last seat

- **GIVEN** a tourist room with maxSeats 2, seat A has just finished all pieces, and seat B still has unfinished pieces carrying knowledge 5 with delivered knowledge 1
- **WHEN** A’s full finish is applied
- **THEN** B is marked finished/cut and cannot move
- **AND** B’s delivered knowledge remains 1
- **AND** the 5 carried knowledge is not added to B’s delivered total
- **AND** B’s client shows a modal with cut wording reporting 1 knowledge point and the standings table

#### Scenario [SC-FINISH-33]: Single-player is not cut by penultimate rule

- **GIVEN** a tourist room with maxSeats 1 and one seated player who finishes all pieces
- **WHEN** that full finish is applied
- **THEN** that player sees the knowledge total modal for their delivered knowledge
- **AND** the modal does not include the standings table or place line
- **AND** no other seat is cut
- **AND** the penultimate-cut path does not run
