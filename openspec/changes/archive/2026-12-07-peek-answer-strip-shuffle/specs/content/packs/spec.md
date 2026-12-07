## Traceability

| Scenario ID | Coverage target |
|-------------|-----------------|
| SC-PACK-237 | modified — compose keeps author fixed dashed slots; not game empty strip (client / docs) |
| SC-PACK-238 | modified — filled tile chrome vs strip filled entries; no SC-BOARD-51 cite (client / docs) |

Related: game strip empty-start / filled entries — `game/board` SC-BOARD-89…91; retired peek empty frames — removed SC-BOARD-51.

## MODIFIED Requirements

### Requirement: Task answer slots match peek slot chrome

On **task compose dialog** surfaces (slot row while creating/editing a question), answer slots MUST keep **fixed author slots**: empty = dashed unlabeled; filled = answer mini-card with thin primary border; portrait aspect ratio ≈ pack task-set cards at the **half-size** tile band (see SC-PACK-260/277). Compose MUST **not** adopt the game shared-peek **assembly strip** empty-start / growing-strip UX (`game/board` SC-BOARD-89): authoring still discloses slot count via fixed empty dashed frames. Filled compose/list slot chrome MUST remain visually comparable to **filled strip entries** in the game peek (thin solid primary border, half-size portrait band — SC-BOARD-89), not to retired empty-frame contract SC-BOARD-51. Dense Quasar chips that read as a different scale from peek MUST NOT be the primary slot presentation on compose. On **task list / card tiles**, **filled** slots MUST use portrait answer mini-card chrome comparable to peek/compose filled slots (including thin primary border and optional answer description secondary); empty slots MUST be omitted from the list tile (not compact labeled empty chrome).

#### Scenario [SC-PACK-237]: Compose slots match peek scale

- **GIVEN** a verified editor is composing a task and filling answer slots in the task compose dialog
- **WHEN** the slot row is rendered
- **THEN** each empty slot uses dashed unlabeled authoring chrome and pack task-set portrait proportion at the half-size band
- **AND** those empty frames remain fixed author slots (not an empty-start game assembly strip)
- **AND** each filled slot shows the answer as a mini-card comparable to a filled game strip entry including the thin primary border

#### Scenario [SC-PACK-238]: Task tile slots match peek scale

- **GIVEN** a task list or card tile showing a task with one or more filled slots (and optionally empty draft slots)
- **WHEN** the slots are rendered after this redesign
- **THEN** each filled slot uses portrait answer mini-card chrome comparable to compose / game strip filled entries
- **AND** empty slots are not shown on the tile
- **AND** the compose dialog slot row remains the surface that keeps fixed empty dashed authoring chrome (SC-PACK-237)
