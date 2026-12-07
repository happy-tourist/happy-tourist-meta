# Knowledge HUD + grille remainingTurns + standings

Read this when changing avatar knowledge counters, +N fall, strip/board yellow carried badges, red TR grille countdown, Notify peek toasts, turn ring, delivered-knowledge finish|cut modal, or standings header/modal.

## Contract

| Piece | Behavior |
|-------|----------|
| Avatar delivered (every seat) | While `playing`, **every** occupied presence marker shows that seat’s **public** `deliveredKnowledge` + Material `lightbulb` (not `mdi-*`) — own bottom HUD to the **right** of the avatar; opponents/spectators top-row markers use the same chrome family beside the avatar (SC-PRESENCE-50/70/71). Aria `game.knowledgeCounterAria`. Steps/peeks MUST NOT appear. |
| Own HUD source | Own counter reads schema-backed `game.knowledgeDelivered` (mirrored from `Seat.deliveredKnowledge`; optional private write-through). Opponents/spectators read `seat.deliveredKnowledge` from mirrored seats — **never** another seat’s private `knowledge` payload (D7). |
| +N fall | Reuse `.budget-fall` (~2s / `BUDGET_FALL_MS`) when **own** delivered increases after `knowledgeSynced` (piece-finish transfer). Correct solve updates carried badges only — no avatar fall (SC-PRESENCE-51). |
| Yellow TR (own strip) | Own strip slots: badge **top-right** from public carried (prefer schema-mirrored `seat.pieces[].knowledge`, then optional `game.knowledgePieces[pieceId]` write-through) + Material `lightbulb`; hide when 0 (SC-PRESENCE-52). |
| Yellow TL (board, all clients) | Unfinished board pieces with public carried > 0: yellow badge **top-left** + lightbulb on **every** client (SC-BOARD-95 / SC-PRESENCE-52). When 0, hide. May coexist with red TR grille. |
| Red TR | **All** clients: badge from public `piece.remainingTurns` while trapped (3…1); board badge is a tourist-board sibling **above** grille overlay (`z-index`); strip TR too; 0 clears (D5 / SC-BOARD-85). MUST NOT be replaced by knowledge badge. |
| Standings entry | App header centered **status+list** group (`game-status-group`): icon-only Material `list` immediately **right of** match status when `maxSeats ≥ 2` **and** phase is `playing` (hide solo / waiting / countdown; aria `game.standingsOpenAria`) — **not** among trailing theme/leave (SC-PRESENCE-75). Opens modal with shared `GameKnowledgeStandingsTable` ordered by `game.knowledgeStandings` (D2/D5 / SC-PRESENCE-72/73). Spectators may open the same table (SC-PRESENCE-74). No toast on silent standings changes. |
| Standings table | Shared component `src/components/GameKnowledgeStandingsTable.vue`: **place** (1-based), **identity** = presence avatar + `game.presenceAi` when `isBot` (no displayName), **delivered** + lightbulb. Embed the same component in the knowledge finish\|cut modal only when `maxSeats ≥ 2` (solo modal omits table — D5/D6 / SC-FINISH-33/40/41). |
| Finish modal | Local seat `finishPlace` 0→1 → i18n by `game.knowledgeOutcome`: `knowledgeDeliveredModal` (finish) vs `knowledgeDeliveredModalCut` (cut; «которые успели», not «что успели») with `{ n: knowledgeDelivered }`. Delivered copy uses «очков знаний» (not bare «знаний» — SC-FINISH-42). When multi, embed standings + provisional/final place copy from live public standings (`game.knowledgeStandingsProvisional` / final without «пока»; same «очков знаний») — **not** schema `finishPlace` as rank (SC-FINISH-31/32/34/40/41/42). |
| Peek toast | `peekClose` → Quasar Notify top-center «Правильно!» / «Ошибка!» / «Не успел!» (SC-PRESENCE-36 / SC-BOARD-88); header flash alone is not enough. |
| All-jail skip toast | `allJailSkip` → Notify top-center `game.allJailSkipToast` when server skips (trapped **and** `!hasLegalReturn` **and** eligible ≥2); never open start-reset modal (SC-PRESENCE-57 / D10). |
| Turn ring | Current seat when `turnUntil`/`turnBudgetSeconds` active (60s multi) — dual with reconnect grace when offline (SC-PRESENCE-54/10). |
| Retired | Steps/peeks counters, ∞ leftover HUD, numeric `finishPlace` presence badges, timer-only solo end, end-turn affordance, push affordance, peek-open affordance, all-jail teleport modal, private-only scores as sole visibility channel, `mdi-lightbulb-on` (use Material `lightbulb`). |

## Presence clock

| Slot | Affordance |
|------|------------|
| **12** | Say (unchanged) |
| **3** | Focus (former end-turn slot — SC-PRESENCE-53/55); **no** end-turn control |
| Under peeks / budgets | **Removed** — do not put focus back under counters |

## Do / Don't

- Do: gate +N fall on `knowledgeSynced`; map public `knowledge` / `deliveredKnowledge` / `deliveredAt` / `remainingTurns` from schema; open one knowledge modal on finishPlace edge; bind modal copy to live `knowledgeOutcome` + standings when multi; treat schema as authoritative for scores.
- Don't: show numeric `finishPlace` rank badges on presence; revive private-only score UX for opponents; hide board TL yellow carried; put knowledge in the grille TR slot; treat `finishPlace` as standings place.
