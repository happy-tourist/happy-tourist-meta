# Delta: game/presence

Публичные очки на аватарах и поле; таблица мест по кнопке в шапке. Turn rings / say / focus / grille chrome без изменений смысла — см. main `game/presence`, grille badge — `game/board`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-PRESENCE-02 | modified — bottom HUD delivered counter = public schema total (layout unchanged) |
| SC-PRESENCE-50 | modified — delivered on all avatars |
| SC-PRESENCE-51 | modified — +N local; others see counter update |
| SC-PRESENCE-52 | modified — strip TR + board TL public |
| SC-PRESENCE-70 | covered (client vitest — opponent avatar shows delivered) |
| SC-PRESENCE-71 | covered (client vitest — board TL carried for all pieces) |
| SC-PRESENCE-72 | covered (client vitest — header standings control multi) |
| SC-PRESENCE-73 | covered (client vitest — solo hides standings control) |
| SC-PRESENCE-74 | covered (client vitest — spectator sees standings table) |
| SC-PRESENCE-75 | covered (client vitest — AppHeaderChrome status+list group) |

## ADDED Requirements

### Requirement: Delivered knowledge on every presence avatar

While phase is `playing`, every occupied presence marker on the Game screen (own bottom HUD avatar and opponent/spectator top-row markers) MUST show that seat’s **public delivered** knowledge total with a visible Material `lightbulb` icon (same font constraint as today — no blank `mdi-*`). For non-own markers the counter MUST sit in the same chrome family as the own HUD counter (**beside** the avatar marker; own stays to the **right** of the bottom avatar). Spectators MUST see delivered on all occupied markers. Steps and peeks counters MUST NOT appear.

#### Scenario [SC-PRESENCE-70]: Opponent avatar shows delivered total

- **GIVEN** two seated players in phase `playing` with different public delivered totals
- **WHEN** either seated client or a spectator views Game presence
- **THEN** each occupied marker shows that seat’s delivered total with a visible lightbulb beside the avatar
- **AND** neither steps nor peeks counters appear

### Requirement: Public carried knowledge on board pieces

While an unfinished piece carries public knowledge greater than 0, every client that displays the board MUST show that amount in a **yellow-background** badge at the **top-left** of that board piece chrome, with a visible Material `lightbulb` icon. When carried is 0, the board badge MUST NOT appear. The personal strip MUST continue to show own carried at **top-right** yellow as today. Grille `remainingTurns` badge MUST remain at **top-right** and MUST NOT be replaced by the knowledge badge (`game/board`).

#### Scenario [SC-PRESENCE-71]: All clients see board top-left carried badge

- **GIVEN** seat A’s unfinished piece has public carried 2 and is on the board
- **WHEN** seat B or a spectator views the board
- **THEN** that piece shows a yellow top-left badge with value 2 and a visible lightbulb
- **AND** A’s personal strip slot still shows the yellow top-right carried badge

### Requirement: Standings table from the Game header

While the user is on the Game screen in a tourist room with `maxSeats ≥ 2` and phase is `playing` (or seats remain after finish/cut), the application header MUST offer an **icon-only** control using a Material **list** icon that opens a modal table of standings. That list control MUST sit in a **centered header group immediately to the right of** the match-status label (vertically centered with the status), **not** among the trailing account/theme/leave chrome. The table MUST list every seated player with **place** (1-based), **identity** chrome matching presence (`touristId` avatar + AI caption when `isBot`; no separate displayName), and **delivered** knowledge (number + lightbulb), ordered per `game/move` standings rules. Closing the table MUST leave the user on Game. When `maxSeats === 1`, that header control and standings table MUST NOT appear (and the knowledge-delivered modal MUST NOT embed the standings table either — `game/finish`). No toast is required when standings change while the table is closed.

#### Scenario [SC-PRESENCE-72]: Header list opens standings for multi-seat

- **GIVEN** a tourist room with maxSeats 3 in phase `playing` and at least two seated players with different delivered totals
- **WHEN** any connected client activates the header list control
- **THEN** a modal table shows places and delivered scores for every seated player in standings order

#### Scenario [SC-PRESENCE-73]: Solo room hides standings control

- **GIVEN** a tourist room with maxSeats 1 and one seated player on Game
- **WHEN** that client views the application header
- **THEN** the standings list control is not shown

#### Scenario [SC-PRESENCE-74]: Spectator can open the same standings table

- **GIVEN** a spectator in a maxSeats ≥ 2 playing room with seated players
- **WHEN** the spectator activates the header list control
- **THEN** the spectator sees the same standings table ordered by public delivered

#### Scenario [SC-PRESENCE-75]: List control sits immediately right of match-status

- **GIVEN** a tourist room with maxSeats ≥ 2 in phase `playing` on the Game screen
- **WHEN** the application header is shown
- **THEN** the standings list control is adjacent to the right of the match-status label in the centered status group
- **AND** the list control is not ordered among the trailing theme/leave controls as its only placement

## MODIFIED Requirements

### Requirement: Relative layout for seated players

For a seated viewer, presence markers of **other** occupied seats MUST appear in a row **above** the board, ordered left-to-right by earlier join time among those opponents. The viewer’s **own** presence marker MUST appear in the sticky bottom HUD panel under the board, together with that viewer’s **delivered-knowledge** counter (public schema total; same number other clients see on this seat) and the personal tourist strip when it exists (`game/pieces`). Opponent markers MUST NOT appear in the bottom HUD. Own marker MUST NOT appear above the board. Left/right columns beside the board MUST NOT be used for presence.

#### Scenario [SC-PRESENCE-02]: Seated viewer is always at home position

- **GIVEN** the user is seated and three other seated players exist, ordered by earlier join time among those others
- **WHEN** the Game presence layout is shown
- **THEN** the user’s marker is in the bottom HUD panel
- **AND** the three opponents appear above the board left-to-right in join order among those others
- **AND** no opponent marker is laid out in the bottom HUD
- **AND** no presence marker is laid out in a left or right column beside the board

### Requirement: Own delivered knowledge beside the avatar

While the user is a seated player on the Game screen in phase `playing`, the system SHALL show that user’s **delivered knowledge** total in a counter **to the right of** that user’s own presence avatar in the bottom HUD, with a **visible** knowledge icon using Quasar Material Icons name `lightbulb` (from already-loaded `material-icons` extras — MUST NOT use `mdi-*` names unless that font set is enabled). The same public delivered total MUST also appear on that seat’s marker for other clients per the every-avatar requirement. Steps and peeks counters MUST NOT appear.

#### Scenario [SC-PRESENCE-50]: Seated user sees own knowledge total

- **GIVEN** two seated players in phase `playing` with different delivered knowledge totals
- **WHEN** each views Game presence
- **THEN** each sees their own knowledge total to the right of their own avatar
- **AND** neither sees steps or peeks counters

#### Scenario [SC-PRESENCE-51]: Knowledge grant animation lasts about two seconds

- **GIVEN** the user’s delivered knowledge increases because a tourist finished and transferred points
- **WHEN** the local +N fall animation plays into the avatar knowledge counter
- **THEN** the animation completes in about two seconds
- **AND** other clients see the updated delivered counter on that seat’s marker without requiring the private +N fall

### Requirement: Carried knowledge on the strip only

While an unfinished own piece carries knowledge greater than 0, the personal **bottom strip** slot for that piece MUST show that carried amount in a **yellow-background** badge at the **top-right** of the strip tourist chrome, accompanied by a **visible** Material `lightbulb` icon. The **board** piece chrome MUST **also** show that carried amount in a yellow badge at the **top-left** for every client (public carried — see ADDED board/presence requirements; OpenSpec MODIFIED keeps this legacy header name — body requires board TL). When knowledge is 0, strip and board knowledge badges MUST NOT appear. When the piece finishes and knowledge transfers to delivered, those badges MUST clear with the finish presentation. Opponents’ carried amounts MUST be visible from **public** piece knowledge (not from another seat’s private payload).

#### Scenario [SC-PRESENCE-52]: Strip shows yellow knowledge badge top-right

- **GIVEN** an own unfinished piece has knowledge 2
- **WHEN** the owner views the board and strip
- **THEN** the strip slot shows a yellow-background badge at top-right with value 2 and a visible Material lightbulb icon
- **AND** the board piece for that tourist shows a yellow top-left carried badge with value 2
- **AND** the badge does not reserve empty space for a missing icon font
