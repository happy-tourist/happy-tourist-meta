# Delta: game/board

Carried knowledge badge на фигуре снова публичный (угол TL); grille counter остаётся TR; preload статических game images. Seed/open-on-land без изменений — см. main `game/board`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-BOARD-85 | modified — grille TR; knowledge TL may coexist |
| SC-BOARD-95 | covered (client vitest — public carried top-left on board piece) |
| SC-BOARD-96 | covered (client vitest — preloadGameImages + GamePage mount) |

## ADDED Requirements

### Requirement: Public carried-knowledge badge top-left on board pieces

While an unfinished piece on the board has public carried knowledge greater than 0, every client that displays the board MUST render a yellow-background carried-knowledge badge at the **top-left** of that piece chrome with a visible Material `lightbulb` (same font family as presence). When carried is 0, that badge MUST NOT appear. This badge is **public** (all clients). It MUST NOT replace or occupy the grille remaining-turns badge slot.

#### Scenario [SC-BOARD-95]: Board shows public carried at top-left

- **GIVEN** an unfinished piece with public carried 3 is visible on the board for two clients
- **WHEN** either client paints the board
- **THEN** both see a yellow top-left badge with value 3 and a visible lightbulb on that piece

### Requirement: Preload static Game board images

When the Game screen mounts for a tourist room, the client MUST decode the **static** play artwork used on that screen before the first grille or catapult reveal animation paints: tourist skins 1…4, tile skins (start / task / flipped task / finish), grille, catapult intact, catapult broken, and board affordance icons actually used in play (return, flag, focus, rescue, say). Brand logos, lobby/content SVGs, pack background JPGs, and unused board icon files MUST NOT be required by this preload. Dynamic pack answer media are out of scope (none on the peek strip today).

#### Scenario [SC-BOARD-96]: Static Game images are decoded on Game mount

- **GIVEN** a client navigates to the Game screen for a tourist room
- **WHEN** Game mount completes its static image preload path
- **THEN** tourist, tile, grille, catapult (intact + broken), and in-play board affordance image URLs have been decoded (or equivalently warmed so first paint does not wait on first-use fetch/decode)
- **AND** a later first catapult overlay reveal does not depend on a cold decode of the catapult artwork

## MODIFIED Requirements

### Requirement: Grille remaining-turns badge

While a piece is trapped by a grille, every client that shows that piece (board and personal strip chrome) MUST display the remaining auto-free turns as a badge at the **top-right** of the piece chrome on a **red** background. The value MUST match synchronized public `Piece.remainingTurns` from `game/move` (starts at **3**). The badge MUST paint **above** the grille overlay / strip chrome grille (`z-index` higher than the grille artwork) so the digit remains readable. When the grille clears, the badge MUST disappear with the grille. This badge is **public** (all clients). Public carried-knowledge chrome (`game/presence` / this capability) lives at **top-left** on the board and MUST NOT replace the grille counter.

#### Scenario [SC-BOARD-85]: Trapped piece shows red top-right counter

- **GIVEN** a piece is trapped with remainingTurns 2 and also carries public knowledge 1
- **WHEN** any client views that piece on the board
- **THEN** a red top-right badge shows 2 above the grille artwork
- **AND** a yellow top-left knowledge badge shows 1
- **AND** both badges remain readable
