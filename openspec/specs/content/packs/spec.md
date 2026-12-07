# content/packs Specification

## Purpose

UGC-наборы (**набор карточек** + задания): одна рабочая копия до первой публикации в каталог, после approve — freeze live для non-staff (только add-task-set), staff Edit под exclusive lock без очереди, soft-unpublish пака и набора заданий с republish, единый submit без personal drafts и dual answers|tasks. Коллекция, публичный каталог, cascade слотов, жёлтая подсветка, слоты на строке задания, очередь staff и «На модерации»; задел difficulty 1–3 под peek. Без привязки к tourist-room и без замены peek-stub.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-PACK-01 | covered |
| SC-PACK-02 | covered |
| SC-PACK-03 | covered |
| SC-PACK-04 | covered |
| SC-PACK-05 | covered |
| SC-PACK-06 | covered |
| SC-PACK-07 | covered |
| SC-PACK-78 | covered |
| SC-PACK-79 | covered |
| SC-PACK-80 | covered |
| SC-PACK-81 | covered |
| SC-PACK-82 | covered |
| SC-PACK-83 | covered |
| SC-PACK-84 | covered |
| SC-PACK-08 | covered |
| SC-PACK-09 | covered |
| SC-PACK-10 | covered (modified ACL) |
| SC-PACK-11 | covered (modified ACL) |
| SC-PACK-12 | covered (modified ACL) |
| SC-PACK-13 | covered |
| SC-PACK-14 | covered |
| SC-PACK-15 | removed (superseded by SC-PACK-100…) |
| SC-PACK-16 | removed (superseded by SC-PACK-100…) |
| SC-PACK-17 | removed (superseded by SC-PACK-100…) |
| SC-PACK-18 | covered |
| SC-PACK-19 | covered |
| SC-PACK-20 | covered |
| SC-PACK-21 | covered |
| SC-PACK-22 | covered |
| SC-PACK-23 | covered |
| SC-PACK-24 | covered |
| SC-PACK-25 | covered |
| SC-PACK-26 | covered |
| SC-PACK-27 | covered |
| SC-PACK-28 | covered |
| SC-PACK-29 | covered |
| SC-PACK-30 | covered |
| SC-PACK-31 | covered |
| SC-PACK-32 | covered (unchanged — difficulty stored) |
| SC-PACK-33 | covered (modified — packs feed peeks) |
| SC-PACK-34 | covered |
| SC-PACK-35 | covered |
| SC-PACK-36 | covered |
| SC-PACK-37 | covered |
| SC-PACK-39 | covered |
| SC-PACK-40 | covered |
| SC-PACK-41 | covered |
| SC-PACK-42 | removed (superseded by SC-PACK-100…) |
| SC-PACK-43 | removed (superseded by SC-PACK-100…) |
| SC-PACK-44 | covered |
| SC-PACK-45 | covered |
| SC-PACK-46 | covered |
| SC-PACK-47 | covered |
| SC-PACK-48 | covered |
| SC-PACK-49 | covered |
| SC-PACK-50 | covered |
| SC-PACK-51 | covered |
| SC-PACK-52 | covered |
| SC-PACK-53 | covered (client live Edit ACL) |
| SC-PACK-54 | covered (client collection trash confirm) |
| SC-PACK-55 | covered |
| SC-PACK-56 | covered |
| SC-PACK-57 | removed (superseded by SC-PACK-100…) |
| SC-PACK-58 | removed (superseded by SC-PACK-100…) |
| SC-PACK-59 | covered |
| SC-PACK-60 | covered |
| SC-PACK-61 | covered (client live Edit hidden) |
| SC-PACK-62 | covered (client pending non-author) |
| SC-PACK-63 | covered (client pending author amend) |
| SC-PACK-64 | covered (client inCollection) |
| SC-PACK-65 | covered (client trash + soft-unpublish row) |
| SC-PACK-66 | covered (client collection → add-task-set) |
| SC-PACK-70 | covered |
| SC-PACK-71 | covered |
| SC-PACK-72 | covered |
| SC-PACK-73 | covered |
| SC-PACK-74 | covered |
| SC-PACK-75 | covered |
| SC-PACK-76 | covered |
| SC-PACK-77 | covered |
| SC-PACK-100 | covered (server mocha + client) |
| SC-PACK-101 | covered (server mocha) |
| SC-PACK-102 | covered (server mocha) |
| SC-PACK-103 | covered (server mocha) |
| SC-PACK-104 | covered (server mocha) |
| SC-PACK-105 | covered (server mocha) |
| SC-PACK-106 | covered (client UX + store) |
| SC-PACK-107 | covered (client UX) |
| SC-PACK-108 | covered (server mocha) |
| SC-PACK-109 | covered (server mocha) |
| SC-PACK-110 | covered (server mocha) |
| SC-PACK-111 | covered (server mocha) |
| SC-PACK-112 | covered (server mocha) |
| SC-PACK-113 | covered (server mocha) |
| SC-PACK-114 | covered (server mocha) |
| SC-PACK-115 | covered (client vitest) |
| SC-PACK-116 | covered (client vitest) |
| SC-PACK-117 | covered (client vitest) |
| SC-PACK-118 | covered (client vitest) |
| SC-PACK-119 | covered (client vitest) |
| SC-PACK-120 | covered (server mocha) |
| SC-PACK-121 | covered (client vitest) |
| SC-PACK-122 | covered (server mocha) |
| SC-PACK-123 | covered (server mocha) |
| SC-PACK-124 | covered (server mocha) |
| SC-PACK-125 | covered (client vitest) |
| SC-PACK-126 | covered (client vitest) |
| SC-PACK-127 | covered (client vitest) |
| SC-PACK-128 | covered (client vitest) |
| SC-PACK-129 | covered (client vitest) |
| SC-PACK-130 | covered (client vitest — stats on task-set card) |
| SC-PACK-131 | covered (server mocha + client) |
| SC-PACK-132 | covered (ContentFollowUp4 — non-staff omit soft-unpublished task-set cards; staff keep СНЯТО) |
| SC-PACK-133 | covered (client vitest) |
| SC-PACK-134 | covered (server + client vitest) |
| SC-PACK-135 | covered (client vitest — no author/coauthor; `#{n}` ordinal) |
| SC-PACK-136 | covered (client vitest) |
| SC-PACK-137 | covered (server mocha) |
| SC-PACK-138 | covered (server mocha) |
| SC-PACK-139 | covered (client vitest) |
| SC-PACK-140 | covered (server mocha) |
| SC-PACK-141 | covered (server mocha) |
| SC-PACK-142 | removed (superseded by SC-PACK-170 / unified list) |
| SC-PACK-143 | removed (superseded by SC-PACK-170 / unified list) |
| SC-PACK-144 | removed (superseded by SC-PACK-170 / unified list) |
| SC-PACK-145 | removed (superseded by SC-PACK-170 / unified list) |
| SC-PACK-146 | removed (superseded by SC-PACK-170 / unified list) |
| SC-PACK-147 | removed (superseded by SC-PACK-170 / unified list) |
| SC-PACK-148 | covered (mocha) |
| SC-PACK-149 | covered (mocha) |
| SC-PACK-150 | covered (mocha) |
| SC-PACK-151 | covered (vitest) |
| SC-PACK-152 | covered (vitest) |
| SC-PACK-153 | covered (client vitest — `ContentUnifiedList` identity filters hidden) |
| SC-PACK-286 | covered (ContentUnifiedList — guest sees **no** filter chrome) |
| SC-PACK-287 | covered (ContentPackAcl — guest add-task-set CTA + login gate) |
| SC-PACK-288 | covered (ContentPackTasksCsvHide — guest view-only task-set; no auth gate) |
| SC-PACK-289 | covered (ContentUnifiedList — non-staff packs list hides soft-unpublished) |
| SC-PACK-290 | covered (ContentPackAcl — unverified add-task-set CTA + verify gate) |
| SC-PACK-291 | covered (ContentPackTasksCsvHide — unverified view-only task-set; no verify gate) |
| SC-PACK-292 | covered (ContentFollowUp4 — guest omits soft-unpublished task-set card on live) |
| SC-PACK-154 | covered (mocha/vitest) |
| SC-PACK-155 | covered (mocha/vitest) |
| SC-PACK-156 | covered (mocha) |
| SC-PACK-157 | covered (mocha) |
| SC-PACK-158 | covered (mocha) |
| SC-PACK-159 | covered (mocha) |
| SC-PACK-160 | covered (mocha) |
| SC-PACK-161 | covered (mocha) |
| SC-PACK-162 | covered (mocha) |
| SC-PACK-163 | covered (mocha) |
| SC-PACK-164 | covered (mocha) |
| SC-PACK-165 | covered (mocha) |
| SC-PACK-166 | covered (vitest) |
| SC-PACK-170 | covered (mocha) |
| SC-PACK-171 | covered (mocha/vitest) |
| SC-PACK-172 | covered (mocha/vitest) |
| SC-PACK-173 | covered (mocha/vitest) |
| SC-PACK-174 | covered (mocha/vitest) |
| SC-PACK-175 | covered (mocha/vitest) |
| SC-PACK-176 | covered (mocha/vitest) |
| SC-PACK-177 | covered (mocha/vitest) |
| SC-PACK-178 | covered (mocha/vitest) |
| SC-PACK-179 | covered (mocha/vitest) — strengthen: add-task-set GET |
| SC-PACK-180 | covered (vitest) |
| SC-PACK-181 | covered (vitest) |
| SC-PACK-182 | covered (vitest) |
| SC-PACK-183 | covered (vitest) |
| SC-PACK-184 | covered (vitest) |
| SC-PACK-185 | covered (vitest) |
| SC-PACK-186 | covered (vitest) |
| SC-PACK-187 | covered (mocha) |
| SC-PACK-188 | covered (mocha/vitest) |
| SC-PACK-189 | covered (mocha/vitest) |
| SC-PACK-190 | covered (vitest) |
| SC-PACK-191 | covered (vitest) |
| SC-PACK-192 | covered (vitest) |
| SC-PACK-193 | covered (vitest) — strengthen: offset zone |
| SC-PACK-194 | covered (vitest) |
| SC-PACK-195 | covered (vitest) |
| SC-PACK-196 | covered (mocha) |
| SC-PACK-197 | covered (mocha) |
| SC-PACK-200 | covered (server mocha — published sets in create) |
| SC-PACK-201 | covered (server mocha — soft-unpublished set excluded) |
| SC-PACK-210 | covered (`packContentCsv` + `ContentPackEditorCsv`) |
| SC-PACK-211 | covered (`packContentCsv` + `ContentPackEditorCsv`) |
| SC-PACK-212 | covered (`ContentPackEditorCsv`) |
| SC-PACK-213 | covered (`packContentCsv` + `PackTasksCsvControls`) |
| SC-PACK-214 | covered (`packContentCsv` + `PackTasksCsvControls`) |
| SC-PACK-215 | covered (`packContentCsv` + `PackTasksCsvControls`) |
| SC-PACK-216 | covered (`PackTasksCsvControls`) |
| SC-PACK-217 | covered (shared `PackTasksCsvControls` on both task pages) |
| SC-PACK-218 | covered (framed CSV panel + `PackTasksCsvControls` / `ContentPackEditorCsv`) |
| SC-PACK-219 | covered (`ContentPackEditorCsv`) |
| SC-PACK-220 | covered (`PackTasksCsvControls`) |
| SC-PACK-221 | covered (Import → file picker; framed controls) |
| SC-PACK-222 | covered (answer list portrait pack-card ≈156×206; content top / desc bottom) |
| SC-PACK-223 | covered (task list portrait; dots + word badge; filled mini-slots) |
| SC-PACK-224 | covered (outline+icon Edit/Delete; Edit = short «Редактировать») |
| SC-PACK-225 | covered (answer one size ≈156×206; supersedes 150/300) |
| SC-PACK-226 | covered (task portrait W&lt;H; supersedes 300×200) |
| SC-PACK-227 | covered (contrast tokens) |
| SC-PACK-228 | covered (client vitest — catalog pack card 180×260 + set preview) |
| SC-PACK-229 | covered (client vitest — redesigned task-set card; shared chrome tokens) |
| SC-PACK-230 | covered (server mocha staff draft) |
| SC-PACK-231 | covered (client vitest staff boot) |
| SC-PACK-232 | covered (client vitest never-published Submit) |
| SC-PACK-233 | covered (server mocha staff-save clear working) |
| SC-PACK-234 | covered (client vitest dirty Submit — persisted unsubmitted signal) |
| SC-PACK-256 | covered (`ContentPackAnswerCompose`) |
| SC-PACK-257 | covered (`ContentPackAnswerCompose`) |
| SC-PACK-258 | covered (`ContentPackTaskCompose`) |
| SC-PACK-259 | covered (`ContentPackTaskCompose`) |
| SC-PACK-260 | covered (client vitest — compose pool + width slack + Save chrome; no Cancel) |
| SC-PACK-261 | covered (`ContentPackTaskCompose` + `ContentFollowUp4`) |
| SC-PACK-262 | covered (`ContentPackTaskCompose`) |
| SC-PACK-263 | covered (client vitest — reuse without used-chrome; filled border on slots) |
| SC-PACK-264 | covered (server mocha + client vitest — pre-submit incomplete draft persist) |
| SC-PACK-265 | covered (server mocha + client vitest — leave/reload restores draft) |
| SC-PACK-266 | covered (server mocha + client vitest — delete draft from AddTaskSet top) |
| SC-PACK-267 | covered (server mocha — Cancel never-live → draft again) |
| SC-PACK-268 | covered (server mocha + client vitest — author-only drafts filter / neverLive draft) |
| SC-PACK-269 | covered (server mocha + client vitest — empty pack shell hidden) |
| SC-PACK-270 | covered (server mocha + client vitest — first meaningful edit activates draft) |
| SC-PACK-271 | covered (server mocha + client vitest — Submit readiness survives reload) |
| SC-PACK-272 | covered (server mocha + client vitest — author edit withdraws pending to draft) |
| SC-PACK-273 | covered (server mocha + client vitest — needs_revision dirty survives reload) |
| SC-PACK-274 | covered (server mocha + client vitest — delete never-published pack/task-set) |
| SC-PACK-275 | covered (server mocha + client vitest — published entity remains non-deletable) |
| SC-PACK-235 | covered (client vitest live view no CSV) |
| SC-PACK-236 | covered (client vitest staff Edit CSV) |
| SC-PACK-237 | covered (client vitest — compose slots match peek half-size + filled border) |
| SC-PACK-238 | covered (client vitest — list filled peek-like mini-cards; empty omitted) |
| SC-PACK-276 | covered (client vitest — difficulty dots left + word-only badge; compose ≈ badge height) |
| SC-PACK-277 | covered (client vitest — compose empty/filled + pool; list filled mini-cards) |
| SC-PACK-278 | covered (client vitest — task tile 24px question; centered raised slots) |
| SC-PACK-279 | covered (client vitest — compose width = 4 mini-cards + pad + ≈50px) |
| SC-PACK-280 | covered (client vitest — compose dots ≈ badge height; peek dots unchanged) |
| SC-PACK-281 | covered (client vitest — compose Save peekSubmit-like; Cancel omitted) |
| SC-PACK-282 | covered (client vitest — answer tile content top / desc bottom or centered) |
| SC-PACK-283 | covered (client vitest — answer content 24px; tile Edit = content.edit) |
| SC-PACK-285 | covered — `AppHeaderChrome.test.ts` (`app.scss` source-match underlay rgba/pad/radius on `.pack-card-grid` only, not `.peek-chrome`) |
| SC-PACK-239 | covered (client vitest — stats rows + colored dots + pale dividers) |
| SC-PACK-240 | covered (client vitest — short status badges) |
| SC-PACK-241 | covered (client vitest — outline icon actions; short Снять/Вернуть; slim) |
| SC-PACK-242 | covered (client vitest — light/dark readable) |
| SC-PACK-243 | covered (client vitest — `#{n}` title; total icon + «Заданий:») |
| SC-PACK-244 | covered (client vitest — column grid; vertical fill) |
| SC-PACK-245 | covered (client vitest — internal spacing; retuned by SC-PACK-247) |
| SC-PACK-246 | covered (client vitest — themed hover border; no scale) |
| SC-PACK-247 | covered (client vitest — status→title gap; tighter title/divider air) |
| SC-PACK-248 | covered (client vitest — custom SVG total + badge icons) |
| SC-PACK-249 | covered (client vitest — published-only set preview + overflow «ещё K») |
| SC-PACK-250 | covered (client vitest — outline+icon catalog actions; short Снять/Вернуть; whole-card open) |
| SC-PACK-251 | covered (client vitest — revise badge red outline; uppercase title) |
| SC-PACK-252 | covered (server mocha — listCatalog lightweight taskSetsPreview) |
| SC-PACK-253 | covered (server mocha — soft-unpub + author neverLive in API preview) |
| SC-PACK-254 | covered (client vitest — catalog omits soft-unpub/neverLive; set-row ink = title.fg) |
| SC-PACK-255 | covered (client vitest — shared pack-card resting chrome; catalog muted dashed) |

Related: create picker — `lobby/rooms`; peek Q&A — `game/board` (chip reuse SC-BOARD-49). Difficulty remains the peek step reward (`SC-PACK-32`). CSV / playing-card chrome — SC-PACK-210…227; catalog pack cards — SC-PACK-228 / 249…255; task-set summary chrome — SC-PACK-229/239…248; staff published path / dirty Submit / live-view CSV / peek slot chrome — SC-PACK-231…238; compose dialogs / chip reuse / draft lifecycle — SC-PACK-256…275; card-grid underlay over page bg — SC-PACK-285 (`ui/branding` SC-BRAND-21).

## Requirements

### Requirement: Verified registered user may create a pack

A non-anonymous user with a valid JWT and verified email MUST be able to create a content pack with a non-empty title and a description (description MAY be empty). On create the pack MUST enter the creator’s collection and MUST start as not publicly listed until answers are approved. After create the client MUST open the **cards pack** editing surface («Набор карточек»). Anonymous guests and unverified email/password users MUST NOT create packs; the client MUST prompt them to sign in or confirm email instead.

#### Scenario [SC-PACK-01]: Verified user creates a pack into own collection

- **GIVEN** an authenticated non-anonymous user with verified email
- **WHEN** the user creates a pack with a non-empty title
- **THEN** the pack is stored
- **AND** the pack appears in that user’s collection
- **AND** the pack is not listed in the public catalog

#### Scenario [SC-PACK-02]: Guest cannot create a pack

- **GIVEN** an authenticated anonymous user
- **WHEN** the user attempts to create a pack
- **THEN** the system rejects the create
- **AND** the client offers sign-in / email confirmation instead of a silent failure

#### Scenario [SC-PACK-03]: Unverified email cannot create a pack

- **GIVEN** an authenticated email/password user whose email is not verified
- **WHEN** the user attempts to create a pack
- **THEN** the system rejects the create
- **AND** the client offers email confirmation

### Requirement: Pack holds answer cards and task sets

A pack MUST contain answer cards and may contain one or more task sets. Each answer card MUST have textual content and MAY have a textual description. Each task MUST have a textual question, a difficulty of exactly `1`, `2`, or `3`, and one or more answer slots that reference answer cards from the same pack. Each task set MUST remain attributed to its contributing user for edit/ACL purposes (`authorUserId` and related rules). Task-set **labels shown in the UI** MUST NOT include the author’s display name or co-author labels; co-author labels MUST NOT be offered as a product feature. Creating or editing tasks MUST require that the pack already has at least one answer card in the editor’s draft. Any collection member who satisfies create/edit identity rules MUST be allowed to edit answer cards and tasks (no per-author ACL beyond collection + verify).

#### Scenario [SC-PACK-04]: Answer card has content and description

- **GIVEN** a verified user editing answers for a pack in their collection
- **WHEN** the user adds an answer card with non-empty content and an optional description
- **THEN** the card is stored on that pack

#### Scenario [SC-PACK-05]: Task has question, difficulty, and slots

- **GIVEN** a verified user editing a pack that already has answer cards
- **WHEN** the user adds a task with a question, difficulty in `1`|`2`|`3`, and at least one slot filled from those answer cards
- **THEN** the task is stored in a task set attributed to that user

#### Scenario [SC-PACK-06]: Invalid difficulty is rejected

- **GIVEN** a verified user editing tasks for a pack
- **WHEN** the user submits a task with difficulty outside `1`|`2`|`3`
- **THEN** the system rejects the write

#### Scenario [SC-PACK-34]: Tasks cannot be created without answer cards

- **GIVEN** a verified user with a pack that has zero answer cards in draft
- **WHEN** the user attempts to create a task or open task-set editing
- **THEN** the system rejects or prevents the action until at least one answer card exists

### Requirement: Answer-slot editing and separate submit rules

When composing a task, the editor MUST support adding an empty slot, removing a slot (minimum one slot remains), filling the next empty slot by selecting an answer card tile, and clearing a filled slot by selecting that slot. Changing an answer card’s **content** that is referenced by task slots MUST clear those slot references. Changing only an answer card’s **description** MUST NOT clear slots. Deleting an answer card that is referenced MUST clear those slots; deleting an unreferenced card MUST NOT alter task structure. Persisting a draft that only applies such cascade clears MUST succeed and MUST NOT be rejected as a tasks edit under the dirty-answers lock. Deleting an answer card MUST NOT by itself block answers submit. Tasks submit MUST be rejected while any submitted task has an empty slot or while fewer than two tasks exist. Answers submit MUST be rejected while fewer than two answer cards exist.

#### Scenario [SC-PACK-07]: Changing a referenced answer card clears dependent slots

- **GIVEN** a task whose slots reference answer card A
- **WHEN** the editor changes the content of answer card A
- **THEN** those slots become empty
- **AND** the draft save succeeds
- **AND** answers become dirty and answers submit remains available when card minima are met
- **AND** tasks submit remains blocked until the slots are filled again
- **AND** answers submit is not blocked solely because those slots are empty

#### Scenario [SC-PACK-78]: Cascade draft save is not rejected as tasks-edit under dirty answers

- **GIVEN** a pack with no open answers request and tasks that reference answer card A
- **WHEN** the editor changes A’s content or deletes A so that slots clear as a cascade
- **THEN** the draft persist succeeds
- **AND** the system does not return the dirty-answers tasks-lock error for that cascade-only change
- **AND** answers submit is enabled when at least two answer cards remain

#### Scenario [SC-PACK-79]: Description-only change does not clear slots

- **GIVEN** a task whose slots reference answer card A
- **WHEN** the editor changes only A’s description
- **THEN** those slots stay filled
- **AND** answers become dirty so answers submit is available when minima are met

#### Scenario [SC-PACK-80]: Deleting an unused answer card leaves tasks unchanged

- **GIVEN** answer card A is not referenced by any task slot
- **WHEN** the editor deletes A
- **THEN** task sets and slots are unchanged
- **AND** answers become dirty when the deletion differs from the last answers submit

#### Scenario [SC-PACK-08]: Answers submit requires card minima only

- **GIVEN** a pack with fewer than two answer cards
- **WHEN** the user attempts to submit answers for moderation
- **THEN** the system rejects the answers submit

#### Scenario [SC-PACK-09]: Tasks submit requires task minima and filled slots

- **GIVEN** a pack with fewer than two tasks, or any task with an empty slot
- **WHEN** the user attempts to submit tasks for moderation
- **THEN** the system rejects the tasks submit

#### Scenario [SC-PACK-35]: Separate submits succeed at their minima

- **GIVEN** a pack with at least two answer cards and an actor allowed to submit
- **WHEN** the user submits answers for moderation
- **THEN** an answers pending request and thread exist for that change author
- **AND GIVEN** answers are no longer dirty and the pack has at least two tasks with filled slots and valid difficulty
- **WHEN** the user submits tasks for moderation
- **THEN** a distinct tasks pending request and thread exist

#### Scenario [SC-PACK-36]: Dirty answers without pending block task create and edit

- **GIVEN** a verified editor whose answers draft is dirty relative to the last answers submit and the pack has **no** answers-pending request
- **WHEN** the editor attempts to create or edit tasks
- **THEN** the system rejects or prevents the action
- **AND** after a successful answers submit the editor MAY create and edit tasks again while answers stay pending

### Requirement: Collection gates editing; anyone with session may collect approved packs

Only the **creator** MAY edit a **never-published** pack’s working copy (cards and task sets) and submit first publish, subject to verified non-anonymous identity. After the pack has been approved into the public catalog at least once, non-staff users (including the creator) MUST NOT enter full Edit of existing cards or task sets; while the pack is **in catalog**, verified collectors MAY only use the **add task set** flow. Soft-unpublished packs MUST NOT be enterable by non-staff. **Staff** (moderator/admin) MUST be able to Edit any pack (in-catalog or soft-unpublished) without collection membership, subject to the exclusive staff lock. Any authenticated user (including anonymous and unverified) MUST be able to view an approved **in-catalog** non-blocked pack in the public catalog and add it to their collection. The live pack response MUST report `inCollection`. Removing a pack from the user’s own collection MUST use a clear trash affordance and confirmation (including for soft-unpublished gray rows). Unauthenticated callers MUST be rejected for collection mutations.

#### Scenario [SC-PACK-10]: User without collection cannot edit

- **GIVEN** a verified non-staff user who does not have published pack P in their collection
- **WHEN** the user attempts to edit existing content or submit an add-task-set for P
- **THEN** the system rejects the attempt

#### Scenario [SC-PACK-11]: Guest may add an approved pack to collection

- **GIVEN** an authenticated anonymous user and an approved non-blocked **in-catalog** pack in the public catalog
- **WHEN** the user adds the pack to their collection
- **THEN** the pack is in that user’s collection
- **AND** the guest still cannot create or edit packs

#### Scenario [SC-PACK-12]: Unauthenticated collection add is rejected

- **GIVEN** no auth session
- **WHEN** a collection-add request is made
- **THEN** the system rejects the request

#### Scenario [SC-PACK-53]: Live Edit when pack is in collection and idle

- **GIVEN** published pack P and non-staff user U with P in collection and no open request that grants U an amend flow
- **WHEN** the live pack page for P renders
- **THEN** full Edit of existing content is unavailable to U
- **AND** staff MAY see Edit subject to the exclusive lock
- **AND** U MAY still use add-task-set if verified and in collection

#### Scenario [SC-PACK-54]: Remove from collection asks for confirmation

- **GIVEN** an authenticated user with pack P in their collection
- **WHEN** the user chooses remove-from-collection
- **THEN** the client asks for confirmation before calling the remove API
- **AND** cancelling the dialog leaves P in the collection

#### Scenario [SC-PACK-61]: Live Edit hidden when not in collection

- **GIVEN** an authenticated verified non-staff user viewing live pack P that is **not** in their collection
- **WHEN** the live pack page renders
- **THEN** the page MUST NOT show a primary Edit control for existing content

#### Scenario [SC-PACK-62]: Live Edit hidden for non-author while pending

- **GIVEN** published pack P in user B’s collection and an open add-task-set or first-publish request authored by A (A ≠ B)
- **WHEN** B opens the live pack page for P
- **THEN** full Edit of existing content remains unavailable to B

#### Scenario [SC-PACK-63]: Pending author still sees Live Edit

- **GIVEN** author A has an open needs-revision or pending request on pack P and P is in A’s collection
- **WHEN** A opens the live pack page or «На модерации» for P
- **THEN** A MAY continue amending and resubmitting that request’s payload
- **AND** if P is already published, A still MUST NOT fully edit existing live cards/sets outside add-task-set / amend-request flows

#### Scenario [SC-PACK-64]: Collect button reflects membership

- **GIVEN** an authenticated user who already has pack P in their collection
- **WHEN** the live pack page for P loads
- **THEN** the collect control shows an in-collection state and MUST NOT present a fresh “add” as if P were absent
- **AND** the live pack payload includes `inCollection: true` for that caller

#### Scenario [SC-PACK-65]: Collection trash icon and row click isolation

- **GIVEN** an authenticated user on the collection list with pack P that is in catalog (or never-published for creator)
- **WHEN** the list renders
- **THEN** remove-from-collection uses a trash/delete icon (not a minus-only glyph)
- **AND WHEN** the user activates remove
- **THEN** confirmation is required before the API call
- **AND WHEN** the user clicks the row (not the action icons)
- **THEN** they navigate to the live view if P is in catalog with live content (else creator editor when never-published and caller is creator)
- **AND** activating action icons MUST NOT navigate via the row link instead of the intended action
- **AND** soft-unpublished rows follow SC-PACK-121 (no navigate) instead of this navigate rule

#### Scenario [SC-PACK-66]: Collection Edit reaches editor when pack has live

- **GIVEN** a verified user with published pack P in their collection
- **WHEN** the user activates the collection contribution path for P (navigate to live, then add-task-set from the tasks section; not full Edit of live cards)
- **THEN** the client opens the add-task-set flow
- **AND** MUST NOT open a full cards/tasks editor of existing live content for non-staff
- **AND** the collection row itself MUST NOT be the primary add-task-set control

### Requirement: Public catalog shows live content after answers approval

The public catalog and the public pack page MUST list and show only packs that have an approved live answers revision (and live tasks as required for answers approve), and are not blocked. Draft and pending content MUST NOT appear as the public live view. While newer answers or tasks changes are pending, the world MUST continue to see the last approved live snapshot.

#### Scenario [SC-PACK-13]: Pending changes do not replace live public view

- **GIVEN** pack P has an approved live snapshot and a pending answers or tasks request
- **WHEN** any user opens the public catalog or public pack page for P
- **THEN** they see the approved live content
- **AND** they do not see the pending draft as live

#### Scenario [SC-PACK-14]: Never-approved pack is absent from catalog

- **GIVEN** a pack that has never had answers approved
- **WHEN** a user browses the public catalog
- **THEN** that pack is not listed

#### Scenario [SC-PACK-37]: Catalog listing follows answers approval

- **GIVEN** staff has approved tasks into live and then approved answers for pack P
- **WHEN** a user browses the public catalog
- **THEN** pack P is listed (unless blocked)

### Requirement: Staff moderation via answers hub

Moderator and admin MUST see a single queue of packs that have an **open** answers and/or tasks-only moderation request with status **pending** or **rejected** (needs revision). Tasks-only open requests (no open answers request) MUST appear. When both answers and tasks are open for the same pack, the queue MUST list the pack once via the answers request (nested tasks as today). Queue rows MUST show whether the open request is «на модерации» (pending) or «нужна доработка» (rejected). Opening a queue item MUST show the same hub layout: an answers/cards preview of the **full pack context** first, then a **list** of task sets with status marks — NOT a fully expanded dump of all questions. For answers-open, answers come from the answers request revision; for tasks-only, answers MUST come from the current live answers (read-only context). Staff MUST open a nested tasks page to review questions/slots and to approve/reject/cancel **tasks**. Approve/reject/cancel **answers** and the answers thread MUST be available on the hub only when an answers request is open (pending or rejected); for tasks-only they MUST NOT be shown or MUST be disabled. When answers are also open/pending, staff MUST approve **tasks** before approving **answers**. Approving answers MUST require live tasks already present and MUST publish the pack to the public catalog (unless blocked). For tasks-only, approving tasks MUST update live tasks without requiring an answers approve. Staff MAY reject with comment (request stays in the queue as needs-revision), cancel (leaves queue), approve from pending **or** rejected, or message on the relevant request thread. Threads remain visible only to that request’s change author and staff. After approval of a type, a later cycle of the same type MUST open a new thread. Non-staff MUST NOT perform staff actions.

#### Scenario [SC-PACK-18]: Staff approves answers into catalog after live tasks

- **GIVEN** pack P has answers pending, live tasks already approved, and a staff actor
- **WHEN** the actor approves the answers request
- **THEN** the submitted answers become the live answers revision
- **AND** the pack appears in the public catalog (unless blocked)
- **AND** answers are no longer pending

#### Scenario [SC-PACK-19]: Staff rejects with comment — stays in moderation

- **GIVEN** a pending answers or tasks request and staff actor
- **WHEN** the actor rejects with a non-empty comment
- **THEN** the change author can read the comment in that request’s thread
- **AND** both staff and author see status «нужна доработка» / needs-revision for that type
- **AND** the pack remains listed in the staff moderation queue
- **AND** the author may amend and resubmit on the same thread when locks allow

#### Scenario [SC-PACK-20]: Staff cancels open request

- **GIVEN** a pending or rejected answers or tasks request and staff actor
- **WHEN** the actor cancels that request
- **THEN** that request is no longer open for moderation
- **AND** the pack leaves the staff queue for that request
- **AND** locks for that type are released accordingly

#### Scenario [SC-PACK-21]: Non-staff cannot approve or cancel

- **GIVEN** an authenticated user with role `user`
- **WHEN** the user attempts to approve, reject, cancel, or block a pack
- **THEN** the system rejects the request

#### Scenario [SC-PACK-22]: New improvement opens a new thread per type

- **GIVEN** an approved answers (or tasks) cycle and an eligible editor who submits a new change of the same type
- **WHEN** moderation starts for that new change
- **THEN** a new moderation thread is created for that type (not a continuation of the old approved thread)

#### Scenario [SC-PACK-30]: Staff queue lists open answers and tasks-only packs

- **GIVEN** pack A has answers pending and pack B has only tasks pending
- **WHEN** staff opens the moderation queue
- **THEN** pack A is listed
- **AND** pack B is listed for its tasks-only pending
- **AND** a role `user` session MUST NOT access that staff queue

#### Scenario [SC-PACK-73]: Rejected request stays in staff queue

- **GIVEN** pack P had a pending tasks (or answers) request that staff rejected with a comment
- **WHEN** staff opens the moderation queue
- **THEN** pack P is still listed
- **AND** the row indicates needs-revision / «нужна доработка»

#### Scenario [SC-PACK-74]: Staff may approve a rejected request without resubmit

- **GIVEN** an answers or tasks request in rejected (needs-revision) status and staff actor
- **WHEN** the actor approves that request without a new author submit
- **THEN** the request’s submitted revision becomes live for that type (as on pending approve)
- **AND** the request leaves the staff queue
- **AND** post-reject draft edits that were not resubmitted MUST NOT become live

#### Scenario [SC-PACK-39]: Staff must approve tasks before answers

- **GIVEN** answers pending and tasks still pending (not live) for pack P
- **WHEN** staff attempts to approve answers
- **THEN** the system rejects answers approve until tasks are live
- **AND** staff can approve the nested tasks request from the tasks page first

#### Scenario [SC-PACK-40]: Tasks-only pending is visible with full pack hub

- **GIVEN** pack P has tasks pending and no answers pending
- **WHEN** staff opens the moderation queue and opens pack P
- **THEN** pack P appears in the queue
- **AND** the hub shows answers/cards context for the whole pack then the task-set list
- **AND** answers approve/reject controls are not available
- **AND** staff MAY approve or reject the tasks request from the nested tasks page

#### Scenario [SC-PACK-70]: Tasks-only hub uses live answers as context

- **GIVEN** pack P has approved live answers and a tasks-only pending request
- **WHEN** staff opens the tasks-only hub for P
- **THEN** the answers preview reflects the live answers content (full pack context)
- **AND** task sets reflect the pending tasks revision

#### Scenario [SC-PACK-71]: Tasks-only approve does not require answers approve

- **GIVEN** pack P is tasks-only pending and already catalog-live from a prior answers approve
- **WHEN** staff approves the tasks request
- **THEN** live tasks update accordingly
- **AND** no answers approve step is required to complete that cycle

#### Scenario [SC-PACK-72]: Client staff UI gates answers actions when tasks-only

- **GIVEN** staff opens a tasks-only hub item
- **WHEN** the hub renders
- **THEN** answers appear above the task-set list
- **AND** answers approve/reject buttons are hidden or disabled
- **AND** nested tasks moderation remains available

#### Scenario [SC-PACK-44]: Staff hub lists task sets; tasks page for detail

- **GIVEN** staff opens an answers-pending pack hub
- **WHEN** the hub renders
- **THEN** task sets that still need staff tasks work appear as a navigable list with status marks
- **AND** questions are not fully expanded on the hub
- **AND** the hub MUST NOT show a redundant separate control whose only job is to open the same tasks page as a list row
- **WHEN** staff opens a listed task set / tasks entry while tasks are still pending
- **THEN** the nested tasks page shows questions and tasks moderation actions

#### Scenario [SC-PACK-51]: After approving tasks staff returns to answers hub

- **GIVEN** staff is on the nested tasks page with tasks pending and approves tasks
- **WHEN** the approve succeeds
- **THEN** the client navigates to the answers hub for that pack
- **AND** the client MUST NOT leave staff on an empty tasks page that errors with a not-public / not-published pack message

#### Scenario [SC-PACK-52]: Moderated task sets leave the staff list

- **GIVEN** staff hub for an answers-pending pack whose tasks are already approved (live tasks, no tasks pending)
- **WHEN** the hub renders the nested task-set list
- **THEN** fully moderated task sets are omitted from that actionable list (or the list is empty with a clear live-tasks hint)
- **AND** staff continue answers moderation on the hub

### Requirement: Author and staff may exchange messages on an open thread

While a moderation request is not cancelled and not finally closed by approval without further work, the change author and staff MUST be able to append messages to that thread. Other users MUST NOT read or write that thread. The **cards** editing page MUST show the answers-type thread (status + messages + reply when pending or rejected). The **tasks** editing page MUST show the tasks-type thread the same way. Reject comments MUST be visible to the change author on the corresponding page without requiring a separate obscure route.

#### Scenario [SC-PACK-23]: Change author posts a reply in the thread

- **GIVEN** an open moderation thread for author A
- **WHEN** A posts a non-empty message
- **THEN** the message appears in the thread for A and for staff

#### Scenario [SC-PACK-24]: Unrelated user cannot read the thread

- **GIVEN** an open moderation thread for author A
- **WHEN** another non-staff user requests the thread
- **THEN** the system rejects or returns no thread content

#### Scenario [SC-PACK-45]: Author sees needs-revision status and comment on editor page

- **GIVEN** staff rejected an answers (or tasks) request with a non-empty comment
- **WHEN** change author A opens the corresponding cards (or tasks) editing page
- **THEN** the page shows «нужна доработка» / needs-revision status for that type
- **AND** the reject comment is readable in that type’s thread on the page
- **AND** the pack remains reachable from the author’s «На модерации» list

### Requirement: Staff may block a pack for everyone (server retains; UI deferred)

Moderator and admin MUST remain authorized on the server to block/unblock a pack. A blocked pack MUST remain visible in catalog and collections with a clear blocked state and MUST NOT be editable or submittable. Unblock MUST be restricted to moderator|admin. In this revision the **client MUST NOT** expose block/unblock buttons or entry points (staff discoverability deferred). Staff/public hard delete of a **published** pack remains out of scope.

#### Scenario [SC-PACK-25]: Blocked pack shows as blocked everywhere

- **GIVEN** an approved pack that staff blocks via an authorized server call
- **WHEN** any user views the catalog, collection, or pack page
- **THEN** the pack is shown as blocked
- **AND** edit and submit are rejected

#### Scenario [SC-PACK-26]: Only staff may unblock

- **GIVEN** a blocked pack and a role `user` actor
- **WHEN** the actor attempts to unblock
- **THEN** the system rejects the attempt

#### Scenario [SC-PACK-59]: Client hides block and unblock controls

- **GIVEN** a staff session on content staff pages
- **WHEN** the staff UI renders
- **THEN** block and unblock affordances are not shown

### Requirement: Email notifications for moderation events

When the change author is a non-anonymous user with an email, the system MUST send Russian email notifications (same mail channel as support) for: staff approve, staff reject, new staff message on the thread, and staff block of the pack (per relevant request/pack). Anonymous authors MUST NOT receive email. Links in mail MUST open the client SPA hash route for the pack / moderation view.

#### Scenario [SC-PACK-27]: Approve notifies the change author by email

- **GIVEN** a pending answers or tasks change by a registered author with email
- **WHEN** staff approves that change
- **THEN** the author receives an email about the approval
- **AND** the email links to the client SPA pack / moderation view

#### Scenario [SC-PACK-28]: Anonymous change author gets no email

- **GIVEN** moderation would notify but the identity is anonymous
- **WHEN** a notifiable moderation event occurs
- **THEN** no email is sent for that author

### Requirement: Client surfaces — split editor, collection-first, autosave

The client MUST expose a **unified packs list** as the primary lobby entry into the packs section (with create, filters, favorites star, status badges for pending/needs_revision/draft/unpublished only — **not** an in_catalog badge, and row→live/editor without stealing action clicks). There MUST NOT be a collection list as the primary entry; collect/remove-from-collection affordances MUST NOT be offered. A separate non-staff «На модерации» page MUST NOT be required — open author items MUST be reachable via the **on moderation** list filter. Staff MUST retain the staff moderation queue. Live pack view MUST be available for in-catalog packs without collection membership; **Edit** follows author / task-set-author / staff rules in this change. Never-published and pack-level author draft/pending/needs_revision MUST open Edit from the list; open **add-task-set** only MUST open live first then the never-live set row → Edit. Cards editor, tasks / add-task-set, three-phase status vocabulary, cascade yellow, slot chips, quiet autosave, and delete-card confirm copy MUST remain as in the base capability except where membership/collection is removed.

#### Scenario [SC-PACK-81]: Yellow highlight on task and task set after cascade

- **GIVEN** cascade from an answers content change or delete emptied slots on task T in set S
- **WHEN** the editor views the task-set list and the tasks list for S
- **THEN** set S and task T are highlighted (yellow/warning) while those cascade gaps remain
- **AND** individual slot chips are not required to use that yellow highlight

#### Scenario [SC-PACK-82]: Delete-card confirm mentions published vs draft

- **GIVEN** pack P has a live/catalog revision
- **WHEN** the editor confirms deleting an answer card
- **THEN** the confirm copy states the card will be removed from the published pack
- **AND GIVEN** pack P has no live revision
- **WHEN** the editor confirms deleting an answer card
- **THEN** the confirm copy states the card will be removed from the draft

#### Scenario [SC-PACK-83]: Page subtitle statuses match list mark vocabulary

- **GIVEN** answers or tasks are in a three-phase state (awaiting submit, pending, or needs revision)
- **WHEN** the corresponding editor page renders
- **THEN** the status under the page title uses the same phase labels as the list/row marks

#### Scenario [SC-PACK-84]: Task list rows show answer slots

- **GIVEN** a task-set page with one or more tasks that have slots
- **WHEN** the tasks list renders
- **THEN** each task row shows its answer slots (filled content and/or empty)

#### Scenario [SC-PACK-75]: Author opens own packs from «На модерации»

- **GIVEN** user A is change author of an open pending or needs_revision request on pack P
- **WHEN** A applies the on-moderation filter on the unified packs list (replacing the separate «На модерации» page for non-staff)
- **THEN** pack P is listed
- **AND** packs where A is not the change author of an open request are not listed solely for that reason
- **AND** choosing P navigates to the cards editor (or add-task-set surface when the open request is task-set-only)

#### Scenario [SC-PACK-76]: Author list drops pack after approve or cancel

- **GIVEN** pack P appears under A’s on-moderation filter for an open request
- **WHEN** staff approves or cancels that open request (and no other open request remains for A on P)
- **THEN** P no longer appears under A’s on-moderation filter

#### Scenario [SC-PACK-77]: Cards answers status uses three-phase labels including dirty

- **GIVEN** answers are dirty relative to the last answers submit and there is no open answers request
- **WHEN** the cards page renders
- **THEN** answers status shows «ожидает отправки на модерацию»
- **AND GIVEN** answers become pending after submit
- **WHEN** the cards page renders
- **THEN** answers status shows «на модерации»

#### Scenario [SC-PACK-29]: Catalog lists approved packs

- **GIVEN** at least one pack with approved answers (catalog-eligible) exists
- **WHEN** an authenticated user opens the unified packs list (catalog browsing surface)
- **THEN** those packs are listed for browsing

#### Scenario [SC-PACK-31]: Ineligible create shows auth or verify prompt

- **GIVEN** a guest or unverified user on a create-pack entry point
- **WHEN** the user attempts to create
- **THEN** the client shows a prompt to sign in or confirm email
- **AND** no pack is created

#### Scenario [SC-PACK-41]: Lobby opens collection first

- **GIVEN** an authenticated user on the lobby
- **WHEN** the user opens the packs section navigation entry
- **THEN** the unified packs list is shown first (collection-first entry is removed)
- **AND** no collection page is required as the primary entry

#### Scenario [SC-PACK-46]: Submit disabled when nothing to send

- **GIVEN** an editor whose answers draft is not dirty relative to the last answers submit and already meets card minima
- **WHEN** the cards page renders
- **THEN** answers submit is disabled
- **AND GIVEN** tasks are not dirty relative to the last tasks submit and meet task minima
- **WHEN** the tasks page renders
- **THEN** tasks submit is disabled

#### Scenario [SC-PACK-47]: Question requires a selected answer slot

- **GIVEN** a user composing a new question with empty slots
- **WHEN** the user attempts to add/save the question
- **THEN** the client prevents the action until at least one slot references an answer card

#### Scenario [SC-PACK-48]: Task-set list shows three-phase moderation marks

- **GIVEN** the editor’s cards page task-set list for pack P
- **WHEN** a task set is dirty since the last successful tasks submit and tasks are not pending/rejected
- **THEN** that set shows «ожидает отправки на модерацию»
- **WHEN** tasks are pending for P
- **THEN** task sets in that open request show «на модерации» (not only a cleared dirty mark)
- **WHEN** tasks are rejected (needs-revision) for P
- **THEN** those sets show «нужна доработка»

#### Scenario [SC-PACK-60]: Needs-moderation marks clear after tasks approval without further edits

- **GIVEN** author A submitted tasks, staff approved tasks, and A did not edit tasks after that submit
- **WHEN** A opens the cards page task-set list (including after reload)
- **THEN** those task sets MUST NOT show «ожидает отправки» / dirty mark
- **AND** the tasks status MAY show approved

#### Scenario [SC-PACK-49]: Answers and tasks pages use the same three-phase vocabulary

- **GIVEN** answers (or tasks) are dirty without an open request, pending, or rejected for the editor’s pack
- **WHEN** the editor opens the cards (or tasks) page
- **THEN** the page shows the corresponding label: «ожидает отправки на модерацию» / «на модерации» / «нужна доработка» (or approved when applicable after a closed cycle)

#### Scenario [SC-PACK-50]: Quiet autosave without top saving caption

- **GIVEN** the editor changes a card field that triggers autosave
- **WHEN** the draft saves
- **THEN** the UI does not insert a top-of-page saving caption that shifts layout
- **AND** button loading MAY indicate in-flight save/submit

### Requirement: Difficulty is stored for future peek rewards

Task difficulty values `1`, `2`, and `3` MUST be persisted with each task as the peek step reward when that task is bound and answered correctly in a tourist room (`game/board`). This capability’s CMS rules for storing difficulty MUST remain. Tourist-room peek MUST use published pack task content (question, ordered slots, answer cards) instead of the legacy stub Correct/Wrong controls.

#### Scenario [SC-PACK-32]: Difficulty is stored on the task

- **GIVEN** a verified editor saves a task with difficulty `2`
- **WHEN** the task is later retrieved
- **THEN** the stored difficulty is `2`

#### Scenario [SC-PACK-33]: Peek uses pack task content

- **GIVEN** this capability is deployed and an in-catalog pack has a published task set selected at room create
- **WHEN** a player opens a peek in that tourist room
- **THEN** the peek uses that pack’s task question and answer slots per `game/board`
- **AND** the legacy stub-only Correct/Wrong modal without content MUST NOT be the sole peek UI

### Requirement: Only published task sets are playable at create

Create-game MUST offer only **published** (not soft-unpublished) task sets of an in-catalog pack. Soft-unpublished task sets MUST NOT appear in the create picker and MUST NOT be accepted in create options. The room MUST snapshot the selected sets’ tasks and the pack’s answer cards at create so later CMS edits do not change an in-progress match.

#### Scenario [SC-PACK-200]: Published set is selectable at create

- **GIVEN** in-catalog pack P with published task set S
- **WHEN** a user opens create-game and selects P
- **THEN** S appears in the task-set picker

#### Scenario [SC-PACK-201]: Soft-unpublished set is not selectable

- **GIVEN** in-catalog pack P with soft-unpublished task set S2 and published set S1
- **WHEN** a user opens create-game and selects P
- **THEN** S1 appears
- **AND** S2 does not appear
- **AND** create options referencing S2 are rejected by the server

### Requirement: Author may delete unpublished pack or task set

While a pack is **unpublished** (no approved live answers / not in the public catalog), the pack’s **creator** (`createdBy`) MUST be able to: (1) hard-delete the entire pack («набор карточек»), which MUST remove drafts, revisions, collection memberships, and moderation requests/messages (**cascade** pending staff items); (2) delete one task set («набор заданий») from the author’s draft and from any unpublished live-tasks snapshot, even if staff already approved those tasks. Other users MUST NOT perform these deletes. Deleting a published pack (live answers in catalog) remains out of scope for authors and staff in this revision. Destructive deletes MUST ask for confirmation in the client.

#### Scenario [SC-PACK-55]: Creator deletes unpublished pack with cascade

- **GIVEN** pack P has no live answers revision, was created by user A, and has an answers-pending and/or tasks-pending request
- **WHEN** A confirms delete of the pack
- **THEN** P is removed from storage and from all collections
- **AND** those pending requests no longer appear in the staff queue

#### Scenario [SC-PACK-56]: Creator deletes a task set including approved liveTasks while unpublished

- **GIVEN** pack P is unpublished, created by A, has live tasks already approved, and draft task set S
- **WHEN** A confirms delete of task set S
- **THEN** S is absent from A’s draft
- **AND** S is absent from the pack’s live-tasks content
- **AND** a non-creator MUST NOT be able to delete S

### Requirement: Single working copy until first catalog publish

Until a pack has an approved live (catalog) answers revision, the pack MUST have exactly one mutable working copy owned by the **creator**. Other non-staff users MUST NOT obtain a separate personal draft or edit that pack’s cards or task sets. The system MUST NOT maintain concurrent per-user drafts for the same pack.

#### Scenario [SC-PACK-100]: Creator edits working copy before publish

- **GIVEN** verified user A created unpublished pack P
- **WHEN** A edits cards and task sets on P
- **THEN** changes apply to P’s single working copy
- **AND** no other non-staff user can edit P’s content

#### Scenario [SC-PACK-101]: Non-creator cannot open a personal draft

- **GIVEN** unpublished pack P created by A
- **WHEN** verified non-staff user B attempts to edit cards or tasks of P
- **THEN** the system rejects the attempt

### Requirement: First submit includes cards and at least one task set

The creator MUST submit the working copy for moderation as **one** pack submission that includes answer cards and at least one task set meeting existing minima (≥2 cards; each submitted task set ≥2 tasks). Staff MUST NOT approve a first publish when the submission has zero task sets. Hard **reject** MUST NOT be offered; staff MAY mark **needs revision** («Доработать»), after which the creator MAY amend the same working copy and resubmit. The creator MUST be able to **cancel** their own open first-publish request.

#### Scenario [SC-PACK-102]: Submit without task set is rejected

- **GIVEN** unpublished pack P with cards but no task set
- **WHEN** creator submits P for moderation
- **THEN** the system rejects the submit

#### Scenario [SC-PACK-103]: Staff single approve publishes pack

- **GIVEN** open first-publish request for P with valid cards and ≥1 task set
- **WHEN** staff chooses a single Approve action for that request
- **THEN** P enters the public catalog with that content live
- **AND** no separate answers-only vs tasks-only approve is required for first publish

#### Scenario [SC-PACK-104]: Needs revision keeps working copy editable by creator

- **GIVEN** open first-publish request for P
- **WHEN** staff marks needs revision
- **THEN** P is not in the catalog
- **AND** creator A MAY edit the same working copy and resubmit
- **AND** the request is not a terminal hard-reject

#### Scenario [SC-PACK-105]: Creator cancels own request

- **GIVEN** open first-publish or add-task-set request authored by A
- **WHEN** A cancels that request
- **THEN** the request is closed without publishing
- **AND** A MAY later submit again from the retained working copy or add-task-set payload

### Requirement: After catalog publish non-staff cannot edit live content

Once pack P has live catalog content, non-staff users (including the creator) MUST NOT edit existing answer cards or existing task sets. Non-staff MUST NOT see cards or task lists in an **editing** surface for P; they MAY only add a **new** task set. The public live view MAY still show cards and tasks read-only.

#### Scenario [SC-PACK-106]: Creator has no Edit of cards after publish

- **GIVEN** published pack P created by A
- **WHEN** A views collection or live affordances for P
- **THEN** Edit of cards / existing task sets is unavailable to A
- **AND** A MAY still open a flow to add a new task set if A has P in collection and is verified

#### Scenario [SC-PACK-107]: Post-publish editor surfaces are add-only for non-staff

- **GIVEN** published pack P and verified non-staff user U with P in collection
- **WHEN** U opens the post-publish contribution UI for P
- **THEN** U does not see editable lists of existing cards or existing task sets
- **AND** U can start adding a new task set only

### Requirement: Anyone verified with pack in collection may submit a new task set

After publish, a verified non-anonymous user MUST be able to create and submit a **new** task set for an in-catalog non-blocked pack **without** collection membership. New tasks MUST reference only existing live answer cards. After that set becomes live, its author MAY re-edit it through moderation (see ADDED); other non-staff MUST NOT edit it except pack `createdBy` under pack edit rules. Staff approval of an add-task-set request MUST publish **only** that task set into live. Needs revision and author Cancel apply as for first publish. Guests and unverified users MUST NOT add-task-set.

#### Scenario [SC-PACK-108]: Verified collector submits new task set

- **GIVEN** published in-catalog pack P and verified user U (collection membership not required)
- **WHEN** U submits a new task set using only live card ids
- **THEN** an open moderation request for that task set exists
- **AND** live content is unchanged until staff Approve

#### Scenario [SC-PACK-109]: New task set cannot introduce new cards

- **GIVEN** published pack P
- **WHEN** a non-staff user attempts to add cards as part of a new task set submit
- **THEN** the system rejects the attempt

#### Scenario [SC-PACK-110]: Staff approve adds only the new task set

- **GIVEN** open add-task-set request for set S on published pack P and staff who has taken the request
- **WHEN** staff Approves that request
- **THEN** live P includes S
- **AND** existing live cards and other task sets remain as they were

### Requirement: Staff may edit any pack live without moderation under exclusive lock

Moderator and admin MUST be able to open Edit on any pack (published or not) **without** collection membership, subject to the exclusive edit lock and **only when** no open author-driven moderation request blocks staff content edit. Staff content changes MUST apply **directly to live or to the single working copy** without entering the moderation queue. The client MUST NOT show staff a «submit for moderation» control for their own staff edits. While any eligible editor A holds an edit lock on pack P, another actor’s Edit attempt MUST fail. The lock MUST release when the holder leaves the entire edit session or after the shared TTL — NOT when navigating between cards and task-set editors of the same pack. Staff moderation queue actions (approve / needs_revision / cancel) require take (see ADDED). Staff MUST NOT see the author my-moderation nav control.

#### Scenario [SC-PACK-111]: Staff edits published pack without queue

- **GIVEN** published pack P with no open author content request and free edit lock, and staff S
- **WHEN** S edits a card or task set on P and saves
- **THEN** the change is visible in the catalog live content
- **AND** no new moderation request is created for that save

#### Scenario [SC-PACK-112]: Staff Edit without collection membership

- **GIVEN** published pack P and staff S
- **WHEN** S opens Edit on P (lock free, no blocking author request)
- **THEN** Edit is allowed without collection membership

#### Scenario [SC-PACK-113]: Second staff Edit is rejected while locked

- **GIVEN** staff A holds the edit lock on pack P
- **WHEN** staff B attempts Edit on P
- **THEN** the system rejects B’s Edit with an error
- **AND** A retains the lock until release

#### Scenario [SC-PACK-114]: Creator delete unpublished remains

- **GIVEN** unpublished pack P created by A with no catalog live
- **WHEN** A hard-deletes P
- **THEN** P and its working copy and open requests are removed
- **AND** published packs remain non-deletable by the creator

#### Scenario [SC-PACK-115]: Staff saves task edits after opening from cards editor

- **GIVEN** published pack P and staff S holding an edit lock after opening Edit on cards
- **WHEN** S navigates to a task-set editor for P and saves a question change
- **THEN** the save succeeds via staff direct-save
- **AND** the client MUST NOT call the creator working-copy save path
- **AND** S MUST NOT see a hard error that a published pack cannot be edited via working copy

#### Scenario [SC-PACK-116]: Staff does not see author my-moderation nav

- **GIVEN** an authenticated moderator or admin
- **WHEN** the user views the packs list chrome
- **THEN** the «На модерации» (author my-moderation) control is not shown
- **AND** staff MUST open the staff moderation queue from the shared header, not from an embedded list control

### Requirement: Add-task-set affordance beside tasks section on live

For a verified non-staff user eligible to add a task set viewing a published **in-catalog** pack’s live page, the primary control to start adding a new task set MUST appear **beside the «Задания» / task-sets section heading**, not as a header-only action and not as a row action in the collection list. The collection list MUST NOT show a dedicated add-task-set icon/button per row (trash and staff Edit remain as applicable). Staff add new task sets through the full Edit surface (button beside the task-sets heading in the editor), not via the non-staff add-task-set live control. An **anonymous guest** or **unverified** (email not confirmed) user on an in-catalog non-blocked live pack MUST still **see** the same «Добавить набор заданий» control beside the tasks section; activating it MUST open the existing login (anonymous) or verify-email (unverified) gate (same product sense as create-pack on the catalog list), MUST NOT navigate into the add-task-set editor, and MUST NOT create a task set.

#### Scenario [SC-PACK-117]: Live add-task-set control sits by tasks section

- **GIVEN** published pack P in verified non-staff user U’s collection
- **WHEN** U opens the live pack page for P
- **THEN** U sees «Добавить набор заданий» next to the tasks section heading
- **AND** U does not rely on a collection-list row add-task-set button

#### Scenario [SC-PACK-118]: Collection list has no add-task-set row button

- **GIVEN** an authenticated verified non-staff user on the collection list with published pack P
- **WHEN** the list renders
- **THEN** the row for P MUST NOT show an add-task-set action icon
- **AND** trash / remove-from-collection may still appear
- **AND** staff MAY still see Edit on rows where applicable

#### Scenario [SC-PACK-287]: Guest sees add-task-set and gets login gate

- **GIVEN** an anonymous guest on the live page of in-catalog non-blocked pack P
- **WHEN** the tasks section renders
- **THEN** «Добавить набор заданий» is visible beside the section heading
- **AND WHEN** the guest activates that control
- **THEN** a login/authorization required dialog is shown (same product sense as create-pack gate)
- **AND** the client MUST NOT open the add-task-set editor for that activation

#### Scenario [SC-PACK-290]: Unverified sees add-task-set and gets verify gate

- **GIVEN** an authenticated unverified user (email not confirmed) on the live page of in-catalog non-blocked pack P
- **WHEN** the tasks section renders
- **THEN** «Добавить набор заданий» is visible beside the section heading
- **AND WHEN** the user activates that control
- **THEN** a verify-email required dialog is shown (same product sense as create-pack gate)
- **AND** the client MUST NOT open the add-task-set editor for that activation

### Requirement: Content editor hints must not shift layout height

On content pack editor surfaces (cards editor, task-set editor, add-task-set page), validation and save guidance that depends on form state (for example empty slots, submit minima, autosave/moderation hints) MUST NOT appear or disappear in a way that changes the page’s vertical layout height. Such guidance MUST use tooltips on disabled controls and/or always-reserved / always-visible static hint space.

#### Scenario [SC-PACK-119]: Slot hint does not jump page height

- **GIVEN** a user editing a task form with a non-empty question and no filled slot
- **WHEN** the client shows guidance that a slot answer is required
- **THEN** showing or hiding that guidance MUST NOT change the surrounding layout height
- **AND** a tooltip on the disabled save control is an acceptable form of the guidance

### Requirement: Staff soft-unpublish and republish

Moderator and admin MUST be able to **unpublish** a pack that currently appears in the public catalog and to **republish** it with a single action that restores catalog visibility **without** creating a new moderation request. Unpublish MUST be a soft-hide: live content remains stored; the pack MUST leave the **public** catalog. Staff MUST still see the pack in the **shared catalog list** with a clear «снято с публикации» state. Non-staff users MUST NOT open the live pack view or deep-link after unpublish. In a non-staff user’s collection, the row MUST appear disabled/gray with the label «Снято с публикации», MUST NOT navigate on row click, and MUST still allow remove-from-collection (trash + confirm). After the first catalog approve, the **creator** is treated like any other non-staff user for that pack (add-task-set only while in catalog; no working-copy Edit after soft-unpublish). Staff MUST be able to Edit a soft-unpublished pack under the exclusive lock (same staff-save path as published). Unpublish/republish MUST NOT be conflated with **block**. Staff unpublish/republish controls MUST appear in the **catalog**, the **collection** list, and **inside the pack** live view. Staff MUST confirm before unpublishing a pack. Republish of a pack MUST NOT require confirmation. Staff moderation queue MUST NOT expose pack unpublish/republish controls.

#### Scenario [SC-PACK-120]: Staff unpublish hides pack from public catalog

- **GIVEN** in-catalog pack P and staff S
- **WHEN** S chooses «Снять с публикации» for P (after confirmation)
- **THEN** non-staff callers MUST NOT see P in the public catalog
- **AND** staff callers MUST still see P in the shared catalog list with an unpublished/снято state
- **AND** P’s live content remains stored for staff access

#### Scenario [SC-PACK-121]: Non-staff collection row is gray and non-navigating

- **GIVEN** soft-unpublished pack P in non-staff user U’s collection
- **WHEN** U views the collection list
- **THEN** the row for P is visually disabled/gray
- **AND** shows the label «Снято с публикации» (or equivalent i18n)
- **AND** activating the row MUST NOT open live or editor
- **AND** U MAY still remove P from collection via trash + confirmation

#### Scenario [SC-PACK-122]: Non-staff cannot open soft-unpublished live

- **GIVEN** soft-unpublished pack P and non-staff user U
- **WHEN** U requests the live pack view or deep-link for P
- **THEN** the system rejects or shows a non-enterable «снято» state
- **AND** U MUST NOT receive editable or full live content

#### Scenario [SC-PACK-123]: Staff republish restores catalog without moderation

- **GIVEN** soft-unpublished pack P with stored live content and staff S
- **WHEN** S chooses «Опубликовать снова»
- **THEN** P appears in the public catalog with the same live content
- **AND** no new moderation request is created for that republish
- **AND** no confirmation dialog is required for republish

#### Scenario [SC-PACK-124]: Staff may Edit soft-unpublished pack

- **GIVEN** soft-unpublished pack P and staff S
- **WHEN** S opens Edit on P and saves
- **THEN** the save succeeds via staff direct-save under the exclusive lock
- **AND** non-staff still cannot enter or edit P

#### Scenario [SC-PACK-125]: Creator after first publish has no special unpublish rights

- **GIVEN** pack P created by A that was approved into the catalog and then soft-unpublished by staff
- **WHEN** A views collection or attempts Edit / live open for P
- **THEN** A is treated as any non-staff user (gray non-navigating collection row; no enter; no working-copy Edit)
- **AND** A MUST NOT unpublish or republish P

#### Scenario [SC-PACK-129]: Staff unpublish/republish in collection with confirm

- **GIVEN** staff S viewing the collection list with in-catalog pack P
- **WHEN** the collection list renders
- **THEN** S MUST see «Снять с публикации» (or republish when soft-unpublished) on that row
- **AND WHEN** S chooses unpublish
- **THEN** the client MUST ask for confirmation before calling the unpublish API
- **AND** cancelling the dialog MUST leave P in catalog
- **AND** staff moderation queue MUST NOT show pack unpublish/republish controls

### Requirement: Cascade yellow visible on task set in cards editor

After an answers cascade clears one or more slots, the client MUST highlight both the affected **task** (on the task-set editor page) and the containing **task set** (on the cards editor list) with the same yellow/warning outline while cascade gaps remain. Applying the highlight class without visible styles is insufficient.

#### Scenario [SC-PACK-126]: Task-set row outline visible after answer delete cascade

- **GIVEN** cards editor for pack P with task set S containing task T that referenced deleted/changed answer card A
- **AND** cascade emptied at least one slot on T
- **WHEN** the cards editor task-set list renders
- **THEN** the row for S MUST show a visible yellow/warning outline (same visual language as task cascade highlight)
- **AND** opening S MUST still show T highlighted while the gap remains

### Requirement: Answer slots visible on every question list row

Wherever the client lists tasks/questions for review or editing (staff moderation hub preview, add-task-set page question list, task-set editor list, live pack drill-in task list), each task row MUST show its **filled** answer slots. A filled slot MUST display the referenced answer card’s textual content (same resolution as when viewing a live pack / task-set page), and MUST show the answer card’s description as secondary text when present (same product sense as peek/compose filled slots; omit secondary when description is empty). Empty slots MUST NOT be rendered on the list tile. When a task has **no** filled slots, the list tile MUST omit the slots row entirely and MUST NOT show muted empty-slot placeholder copy (e.g. `content.slotEmpty`) in the tile body. A generic filled placeholder (e.g. «заполнен») MUST NOT be shown when the card content is available. For staff preview of an add-task-set (`task_set`) request, answer cards used for slot resolution MUST come from the pack’s **live** answers (revision for add-task-set does not store cards). Staff MUST be able to see slot bindings without opening a separate nested tasks-only page. A separate top-level «Ответы» list on the staff hub for `task_set` is not required when slots already show card text.

#### Scenario [SC-PACK-127]: Staff hub and add-task-set lists show slots

- **GIVEN** a moderation preview or add-task-set page with tasks that have slots
- **WHEN** the questions list renders
- **THEN** each task row shows its filled answer slots
- **AND** empty slots are not shown on the list tile
- **AND** when a filled slot’s answer card has a non-empty description, that description appears as secondary text on the mini-card
- **AND** the same rule applies on staff request hub and on the author add-task-set list

#### Scenario [SC-PACK-134]: Staff task_set preview shows answer text in slots

- **GIVEN** an open add-task-set (`task_set`) moderation request whose tasks reference live answer cards by id
- **AND** those live cards have non-empty content
- **WHEN** staff opens the staff request hub preview
- **THEN** each filled slot shows that card’s content text
- **AND** MUST NOT show only a generic «filled» / «заполнен» placeholder for those slots

### Requirement: Add-task-set author sees moderation status and thread

When the change author opens the add-task-set page for an open `task_set` request (including navigation from «На модерации»), the page MUST show the open request status (pending vs needs_revision) and the same moderation thread UX as the cards editor: existing messages readable, and reply allowed while the request is open (pending or needs_revision). Staff needs_revision comments MUST be visible without a separate obscure route.

#### Scenario [SC-PACK-128]: Author amend add-task-set sees needs_revision thread

- **GIVEN** author A has an open add-task-set request on pack P with status needs_revision and at least one staff message
- **WHEN** A opens the add-task-set page for P (including from «На модерации»)
- **THEN** the page shows a needs_revision (or equivalent) status
- **AND** shows the moderation thread including the staff comment(s)
- **AND** A MAY reply and amend/resubmit while the request remains open

### Requirement: Live pack shows task-set summary and drill-in

On the live pack view, the client MUST show answer cards and a **list of task-set cards** (not an inline expansion of all questions). Each published task-set card MUST show at least the task count and a difficulty breakdown (counts for difficulties 1, 2, and 3) as distinct summary rows. Activating a published task-set card MUST navigate to a page that lists that set’s questions with answer slots. Soft-unpublished task-set cards follow the soft-unpublish task-set rules (muted chrome, non-enterable for non-staff).

#### Scenario [SC-PACK-130]: Live pack drills into task set questions

- **GIVEN** in-catalog pack P with at least one published task set S that has tasks of mixed difficulties
- **WHEN** a viewer opens the live pack page for P
- **THEN** the page lists S as a summary card with task count and difficulty 1/2/3 counts
- **AND** MUST NOT expand S’s questions inline on that page
- **AND WHEN** the viewer activates the card for S
- **THEN** the client opens a questions view for S showing each task’s answer slots

### Requirement: Staff soft-unpublish and republish task set

Moderator and admin MUST be able to soft-unpublish an entire **task set** on a live pack and to republish it without a new moderation request. Soft-unpublish of a task set MUST NOT remove individual questions as a separate product action. Soft-unpublish MUST keep the set stored. Soft-unpublished task sets MUST be shown **only to staff** on the live pack task-set list (and editor/staff surfaces as already specified): non-staff viewers (including anonymous and the pack creator after first publish) MUST NOT see a card for a soft-unpublished set — same product sense as soft-unpublished packs/maps on catalog lists. Staff MUST see the set card as muted with a short unpublished status badge (product sense «СНЯТО»), MUST NOT treat it as enterable for non-staff deep links, MUST still be able to Edit the soft-unpublished set (staff-save / lock session), and MUST have republish on the **task-set card** (editor and live list) and **inside** the task-set page. Staff MUST confirm before unpublishing a set; republish MUST NOT require confirmation. The system MUST reject unpublishing a task set when it is the **only** published task set on the pack. Soft-unpublish of individual tasks/questions MUST NOT be offered. Staff moderation queue MUST NOT expose task-set unpublish controls. Hard-delete of published or soft-unpublished task sets is out of scope for this requirement. On **task-set summary cards**, soft-unpublish and republish action labels MUST use short product copy («Снять» / «Вернуть» or equivalent i18n). Pack/catalog soft-unpublish copy and confirmation dialog wording MAY remain longer («Снять с публикации» / set confirm titles) and MUST NOT be required to match the card short labels. Display ordinals for visible sets MAY renumber among sets shown to that viewer (staff sees soft-unpublished in sequence; non-staff only published).

#### Scenario [SC-PACK-131]: Staff cannot unpublish the only published task set

- **GIVEN** live pack P with exactly one published task set S and an authenticated staff user
- **WHEN** the staff user attempts to soft-unpublish S
- **THEN** the system rejects the attempt (or the client disables the control)
- **AND** S remains published

#### Scenario [SC-PACK-132]: Soft-unpublished task set is gray and non-enterable

- **GIVEN** live pack P with published task set S1 and soft-unpublished task set S2
- **WHEN** a non-staff viewer (including anonymous) opens live P
- **THEN** S2 MUST NOT appear as a task-set card for that viewer (staff-only visibility — same product sense as soft-unpublished packs/maps lists)
- **AND** S1 remains visible and enterable per published rules
- **AND WHEN** staff opens live P
- **THEN** S2’s card is muted with a short unpublished badge (e.g. «СНЯТО»)
- **AND** activating S2 for non-staff MUST NOT open the questions view (deep link / staff surfaces unchanged for staff Edit)
- **AND** staff MAY still Edit S2 and choose republish on the card or inside the task-set page without confirmation
- **AND WHEN** staff chooses unpublish on a published set that is not the last published set
- **THEN** the client asks for confirmation before the API call

#### Scenario [SC-PACK-292]: Guest does not see soft-unpublished task-set card

- **GIVEN** an anonymous guest on live pack P with soft-unpublished task set S2 and published set S1
- **WHEN** the tasks section renders
- **THEN** S2 MUST NOT appear in the task-set grid
- **AND** S1 remains listed

### Requirement: Add-task-set answer tiles match task editor chips

On the add-task-set page, the answer-card picker used to fill slots MUST use the same rounded chip visual language as the staff/creator task-set editor (not rectangular button tiles).

#### Scenario [SC-PACK-133]: Add-task-set answer tiles are rounded chips

- **GIVEN** author A on the add-task-set page with live answer cards available
- **WHEN** the answer tiles picker renders
- **THEN** each tile is a rounded chip consistent with the task-set editor answer picker
- **AND** MUST NOT use rectangular primary outline buttons for those tiles

### Requirement: Task-set rows show author display name

Wherever the client lists or titles a task set (live pack summary, cards editor list, staff moderation hub, task-set / questions page header when a set label is shown, and any other task-set title surface in content), each set MUST be labeled **without** the contributing author’s display name and **without** co-author labels. Preferred form: «Набор заданий #{n}» (or equivalent i18n with a hash before the ordinal). Multiple sets MUST remain separate cards/rows (no collapsing). Internal attribution (`authorUserId`) and edit ACL MUST remain unchanged.

#### Scenario [SC-PACK-135]: Live and editor show author on every task-set row

- **GIVEN** pack P with two task sets by the same author whose displayName is «Мария»
- **WHEN** a viewer opens the live pack page, the cards editor task-set list, the staff hub set headings, or a task-set questions page header
- **THEN** each set label is of the form «Набор заданий #{n}» (or equivalent with `#`) **without** «от Мария» / author / coauthor text
- **AND** the two sets are not merged into one

### Requirement: Back from questions list is not the pack title

On the task-set questions page (including live drill-in read-only), the control that navigates back to the pack live page or cards editor MUST use a stable back label (e.g. «Вернуться» or the existing «К карточкам»). It MUST NOT use the pack title (or task-set title) as that control’s visible label.

#### Scenario [SC-PACK-136]: Live drill-in back is not pack title

- **GIVEN** a viewer on the live pack questions view for a task set of pack P titled «Большой пак»
- **WHEN** the page header back control renders
- **THEN** the control label is a generic back affordance («Вернуться» / «К карточкам» or equivalent)
- **AND** MUST NOT equal P’s title «Большой пак»

### Requirement: Soft-unpublish pack cancels open moderation requests

When staff soft-unpublishes a pack that is currently in the public catalog, the system MUST set every **open** moderation request for that pack (`pending` or `needs_revision`, any request type including `pack`, `task_set`, and legacy `answers`/`tasks`) to **cancelled**. After that cascade, those requests MUST NOT appear in the author’s «На модерации» list or in the staff moderation queue. Soft-unpublish of an already soft-unpublished pack MUST NOT re-cancel or re-notify. **Republish** MUST NOT restore cancelled requests; authors MUST submit again if they still want review. Soft-unpublish of an individual **task set** MUST NOT by itself cancel pack-level open requests. The staff confirm dialog for pack unpublish MUST warn that open moderation requests will be cancelled. The system MUST NOT append a moderation thread message solely for this cascade cancel.

#### Scenario [SC-PACK-137]: Unpublish cancels open add-task-set request

- **GIVEN** in-catalog pack P with an open `task_set` moderation request authored by A
- **WHEN** staff soft-unpublishes P
- **THEN** that request status is `cancelled`
- **AND** the request MUST NOT appear on A’s «На модерации» list
- **AND** the request MUST NOT appear in the staff moderation queue

#### Scenario [SC-PACK-138]: Republish does not restore cancelled request

- **GIVEN** pack P was soft-unpublished while A had an open request that was cascade-cancelled
- **WHEN** staff republishes P
- **THEN** A’s cancelled request remains cancelled
- **AND** A MUST NOT see that request on «На модерации» solely because of republish

#### Scenario [SC-PACK-139]: Confirm warns about cancelling open requests

- **GIVEN** staff S about to soft-unpublish in-catalog pack P
- **WHEN** the client shows the unpublish confirmation
- **THEN** the confirm copy MUST state that open moderation requests for P will be cancelled
- **AND** cancelling the dialog MUST leave P in catalog and leave open requests unchanged

### Requirement: Email on pack unpublish cascade cancel

When staff soft-unpublish of a pack cascade-cancels one or more open moderation requests, the system MUST send Russian email (same mail channel as other content moderation mail) to each distinct **change author** of those cancelled requests who is a non-anonymous user with an email. Each such author MUST receive **exactly one** email for that unpublish event, even if several of their requests on that pack were cancelled. The email MUST state that the pack was soft-unpublished and that their pending moderation submission(s) were cancelled. The email MUST **NOT** include any URL or deep-link. Anonymous authors MUST NOT receive email. Manual author/staff Cancel of a request (outside this cascade) MUST NOT gain a new email requirement from this change. Soft-unpublish when the pack was already soft-unpublished MUST NOT send cascade-cancel email again.

#### Scenario [SC-PACK-140]: Cascade cancel notifies each author once without links

- **GIVEN** in-catalog pack P with open moderation request(s) by registered author A with email
- **WHEN** staff soft-unpublishes P (cascade-cancelling A’s open request(s) on P)
- **THEN** A receives exactly one Russian email about the unpublish and cancelled submission(s)
- **AND** that email contains no URL / deep-link
- **AND** anonymous change authors receive no email

#### Scenario [SC-PACK-141]: Multiple requests for one author → one email

- **GIVEN** in-catalog pack P with two open moderation requests both authored by A
- **WHEN** staff soft-unpublishes P
- **THEN** both requests are cancelled
- **AND** A receives exactly one cascade-cancel email for that event

### Requirement: Unified packs list with status badges

The client MUST expose a single **packs list** (reachable from the lobby as the packs section entry, and later from the shared header) showing: (1) all **approved in-catalog** non-blocked packs to any authenticated user (including anonymous); (2) for the current user, that user’s **own never-published** packs (creator drafts, including those with an open first-publish request); (3) for staff, soft-unpublished packs with a clear unpublished state. Status badges on rows MUST cover **pending**, **needs_revision**, **draft**, and soft-**unpublished** (staff) when applicable. Rows that are simply published / in catalog MUST **NOT** show an «В каталоге» / in_catalog status badge. Non-authors MUST NOT see another user’s never-published packs. There MUST be a **Create pack** affordance for eligible verified users. The system MUST NOT require collection membership to view or open an in-catalog pack.

#### Scenario [SC-PACK-148]: In-catalog packs visible to all sessions

- **GIVEN** an approved in-catalog pack P and any authenticated user U (including anonymous)
- **WHEN** U opens the packs list
- **THEN** P appears on the list
- **AND** P MUST NOT show an «В каталоге» / in_catalog status badge

#### Scenario [SC-PACK-149]: Author sees own draft and pending on the same list

- **GIVEN** creator A has never-published pack P with an open pending moderation request
- **WHEN** A opens the packs list
- **THEN** P appears for A with a pending status
- **AND** another non-staff user B does not see P on the list

#### Scenario [SC-PACK-150]: Draft without submit shows draft status

- **GIVEN** creator A has never-published pack P with no open moderation request
- **WHEN** A opens the packs list
- **THEN** P appears for A with a draft status

### Requirement: Packs list filters

The packs list MUST support filters: **all** (default); **on moderation** (caller’s own open pending or needs_revision requests — packs and add-task-set as applicable); **drafts** (caller’s never-published packs without an open request, or equivalently never-published not yet submitted); **mine** (packs where the caller is `createdBy` OR has contributed at least one task set on that pack); **favorites** (packs the caller has starred). Guests and anonymous users MUST only see the public catalog subset. For anonymous guests, the client MUST **hide the entire filter chrome** — including the **all** control — and MUST NOT leave identity filters visible as disabled controls. Staff soft-unpublished visibility rules MUST still apply when staff use filters.

#### Scenario [SC-PACK-151]: Filter on moderation shows only own open items

- **GIVEN** author A has pack P pending and user B has pack Q pending
- **WHEN** A applies the on-moderation filter
- **THEN** A sees P and MUST NOT see Q solely via that filter

#### Scenario [SC-PACK-152]: Filter mine includes task-set contributor

- **GIVEN** verified user U contributed an approved or pending task set on published pack P and U is not `createdBy` of P
- **WHEN** U applies the mine filter
- **THEN** P appears for U

#### Scenario [SC-PACK-153]: Guest cannot use favorites filter meaningfully

- **GIVEN** an anonymous guest on the packs list
- **WHEN** the guest views the list
- **THEN** only in-catalog packs are shown
- **AND** starring / favorites filter MUST NOT grant a personal favorites set
- **AND** the favorites filter control MUST NOT be visible

#### Scenario [SC-PACK-286]: Guest sees no filter chrome

- **GIVEN** an anonymous guest on the packs list
- **WHEN** the list page renders
- **THEN** no filter controls are shown (including **all** / «Все»)
- **AND** the filter row chrome itself is absent (not an empty button row)
- **AND** on-moderation, drafts, mine, and favorites filter controls are not shown
- **AND** only in-catalog packs are listed (effective filter remains **all**)

### Requirement: Unified packs list hides soft-unpublished for non-staff

On the unified packs catalog list, soft-unpublished packs (`hasLive` and not in catalog) MUST be shown **only to staff**. Non-staff users (including anonymous and the pack creator after first publish) MUST NOT see those packs as list cards. The server list already omits them for non-staff; the client MUST still omit any such row defensively if present in the payload. Staff MUST retain soft-unpublished chrome (short «СНЯТО» / muted) and unpublish/republish actions as already specified. Collection soft-unpublished rows and live deep-link reject rules are unchanged.

#### Scenario [SC-PACK-289]: Non-staff packs list omits soft-unpublished cards

- **GIVEN** soft-unpublished pack P (`hasLive` and not in catalog) and a non-staff authenticated user U (including anonymous)
- **WHEN** U opens the unified packs catalog list
- **THEN** P MUST NOT appear as a list card for U
- **AND** staff MUST still see P with soft-unpublished chrome when applicable

### Requirement: Guest may view published task set read-only

An anonymous guest or unverified user MUST be able to open a **published in-catalog** task set on an in-catalog non-blocked pack for **view-only** inspection (questions and slots visible; no compose, CSV write, delete, or submit). The client MUST NOT block that live drill-in (`query.view=live` / equivalent) with the login or verify-email gate — live boot MUST skip that gate and load view-only mode. Auth gates remain for create / add-task-set / edit / mutate. Soft-unpublished task sets MUST NOT appear in the live list for non-staff (see staff soft-unpublish task set requirement) and MUST remain non-enterable if reached by deep link.

#### Scenario [SC-PACK-288]: Guest opens published task set view-only

- **GIVEN** an anonymous guest on live pack P with published in-catalog task set S
- **WHEN** the guest activates S from the task-set list
- **THEN** the client opens the task-set surface in view-only mode
- **AND** a login/authorization dialog MUST NOT block that open
- **AND** compose / add-question / destructive controls MUST NOT be available

#### Scenario [SC-PACK-291]: Unverified opens published task set view-only

- **GIVEN** an authenticated unverified user on live pack P with published in-catalog task set S
- **WHEN** the user activates S from the task-set list
- **THEN** the client opens the task-set surface in view-only mode
- **AND** a verify-email dialog MUST NOT block that open
- **AND** compose / add-question / destructive controls MUST NOT be available

### Requirement: Pack favorites (star)

A registered non-anonymous user MUST be able to star and unstar an **in-catalog** pack from the packs list and from the pack detail surface. Starred state MUST persist per user. The packs list and pack detail MUST show a star affordance reflecting favorite state. Anonymous guests MUST NOT star packs. Soft-unpublished packs MUST NOT be newly starred by non-staff; existing stars MAY remain invisible to non-staff while unpublished. Favorites MUST NOT replace catalog visibility — they are a personal filter only.

#### Scenario [SC-PACK-154]: Registered user stars and unstars

- **GIVEN** a registered user U and in-catalog pack P
- **WHEN** U stars P
- **THEN** P appears under U’s favorites filter
- **WHEN** U unstars P
- **THEN** P no longer appears under U’s favorites filter

#### Scenario [SC-PACK-155]: Guest cannot star

- **GIVEN** an anonymous guest and in-catalog pack P
- **WHEN** the guest attempts to star P
- **THEN** the system rejects the action

### Requirement: Author may re-edit published pack content through moderation

After pack P has live catalog content, the pack **creator** (`createdBy`) MUST be able to open Edit on cards / existing task sets under the exclusive edit lock, mutate a working copy, and **submit** changes into a new or resumed moderation request. Author saves MUST NOT apply directly to live without staff approve. While an open author-driven moderation request exists for that pack content cycle, staff MUST NOT acquire the content edit lock or save live content edits for P. Other non-staff users (except task-set authors per their set rule below) MUST NOT edit existing live cards or existing live task sets.

#### Scenario [SC-PACK-156]: Creator submits post-publish edits to moderation

- **GIVEN** in-catalog pack P created by A and no open author content request blocking staff
- **WHEN** A acquires the edit lock, amends cards, and submits
- **THEN** an open moderation request exists with A as change author
- **AND** live catalog content remains the last approved snapshot until staff approve

#### Scenario [SC-PACK-157]: Staff cannot content-edit while author request open

- **GIVEN** pack P has an open author pending or needs_revision request for pack content
- **WHEN** staff S attempts to acquire content Edit lock or staff-save on P
- **THEN** the system rejects the action

### Requirement: Task-set author may re-edit own set through moderation

A verified user who is the **author** of an existing task set on pack P MUST be able to Edit that task set (not other users’ sets and not answer cards unless they are also pack `createdBy`) under the exclusive pack edit lock and submit changes through moderation. Approval MUST update only that set’s live content. Other non-staff users MUST NOT edit that set.

#### Scenario [SC-PACK-158]: Task-set author resubmits own set

- **GIVEN** published pack P with live task set S authored by U (U ≠ pack createdBy)
- **WHEN** U edits S under lock and submits
- **THEN** an open task-set moderation request exists for S
- **AND** live S remains unchanged until staff approve

#### Scenario [SC-PACK-159]: Task-set author cannot edit other sets or cards

- **GIVEN** published pack P with task set S1 by U and S2 by V, and answer cards owned by pack createdBy
- **WHEN** U attempts to edit S2 or answer cards
- **THEN** the system rejects the action

### Requirement: Exclusive edit lock includes author editors

The exclusive edit lock on a pack MUST be acquirable by an eligible editor: pack `createdBy` (when Edit is allowed), a task-set author editing their set, or staff (when staff Edit is allowed). While user A holds a non-expired lock, user B MUST NOT acquire it. The lock MUST use the same TTL policy as the existing staff edit lock (approximately five minutes after last activity / disconnect). Leaving the edit session or explicit unlock MUST release the lock. Staff MUST NOT acquire the lock while an open author moderation request blocks staff content edit (see above).

#### Scenario [SC-PACK-160]: Second editor rejected while author holds lock

- **GIVEN** creator A holds a non-expired edit lock on pack P
- **WHEN** staff S or another eligible editor attempts to acquire the lock
- **THEN** the system rejects with an edit-locked outcome

### Requirement: Staff must take a moderation request before moderating

Moderator and admin MUST **take** an open moderation request (pending or needs_revision) before they MAY approve, needs-revision/reject with comment, cancel, or otherwise perform moderation actions on that request. Take MUST be available on the staff queue row and on the request detail surface. While staff A holds a non-expired take on request R, other staff MUST NOT take R and MUST NOT perform moderation actions on R. Take TTL MUST match the edit-lock TTL policy. Release MUST occur on explicit release, leaving the moderation surface, successful terminal action (approve / cancel), or TTL expiry. Author amend and resubmit on the same open request MUST remain allowed while staff holds take. Content Edit by staff remains separately governed by the edit lock and author-open-request block.

#### Scenario [SC-PACK-161]: Cannot approve without take

- **GIVEN** open pack request R and staff S who has not taken R
- **WHEN** S attempts to approve R
- **THEN** the system rejects the action

#### Scenario [SC-PACK-162]: Second staff cannot take while held

- **GIVEN** staff A holds a non-expired take on request R
- **WHEN** staff B attempts to take R
- **THEN** the system rejects the action
- **AND** B MUST NOT approve, needs-revision, or cancel R

#### Scenario [SC-PACK-163]: Author may resubmit while staff holds take

- **GIVEN** staff A holds take on open request R authored by U
- **WHEN** U amends and resubmits on R
- **THEN** the resubmit succeeds subject to existing validation
- **AND** A’s take remains until release, terminal action, or TTL

### Requirement: Verified user may add task set without collection

After publish, any verified non-anonymous user MUST be able to create and submit a **new** task set for an in-catalog non-blocked pack without collection membership. Guests and unverified users MUST NOT successfully create or submit an add-task-set (server MUST reject anonymous / unverified as today). The client MUST show the add-task-set affordance to anonymous and unverified users so activation opens the login/verify gate (see add-task-set affordance requirement) — not as a path into the editor. Unverified users MUST be prompted to confirm email instead of starting add-task-set. Add-task-set moderation and approve rules otherwise remain as in the base capability (new set only; submit through queue).

#### Scenario [SC-PACK-164]: Verified non-collector submits add-task-set

- **GIVEN** in-catalog pack P and verified user U with no collection membership concept required
- **WHEN** U creates and submits a new task set for P
- **THEN** an open task-set moderation request exists
- **AND** the system does not require collection membership

#### Scenario [SC-PACK-165]: Guest cannot add-task-set

- **GIVEN** an anonymous guest and in-catalog pack P
- **WHEN** the guest attempts to start or submit add-task-set beyond the login gate
- **THEN** the system rejects creating/submitting the task set
- **AND** the client login gate remains the primary UX instead of a silent failure

### Requirement: Non-staff have no author my-moderation navigation

Non-staff users MUST NOT be shown a separate «На модерации» navigation entry for packs. Their open items MUST be reachable via the packs list filter **on moderation**. Staff MUST retain the shared staff moderation queue. The author my-moderation HTTP list MAY remain for staff tooling or be unused by non-staff UI.

#### Scenario [SC-PACK-166]: Non-staff packs chrome hides my-moderation nav

- **GIVEN** a non-staff authenticated user on the packs section
- **WHEN** the user views packs navigation chrome
- **THEN** the author «На модерации» control is not shown
- **AND** the on-moderation list filter is available

### Requirement: Task-set rows show moderation status for set author and staff

On the live pack surface task-set list, each **visible** task set MUST show a moderation status distinguishing at least: live/published without open author work; open **pending**; open **needs_revision**; and author **draft** (working edits not in an open request, including after Cancel). An open request MUST mark **only** the task set(s) that belong to that request (matched via the request revision payload / set identity among that author’s sets). The system MUST NOT apply one author’s open status to every live task set sharing that author’s user id. The **author of that task set** and **staff** (moderator|admin) MUST see these marks on **already-live** sets under open re-edit. The pack creator MUST NOT see another user’s task-set moderation marks solely by being pack `createdBy`. Other non-staff users MUST NOT see foreign set moderation marks. Never-live add-task-set visibility is specified separately (set author only).

#### Scenario [SC-PACK-171]: Set author sees pending on live set row

- **GIVEN** published pack P with task set S authored by U and an open pending request for S
- **WHEN** U opens the live pack task-set list
- **THEN** S shows a pending status indication

#### Scenario [SC-PACK-172]: Set author sees needs_revision on live set row

- **GIVEN** published pack P with task set S authored by U and an open needs_revision request for S
- **WHEN** U opens the live pack task-set list
- **THEN** S shows a needs_revision status indication

#### Scenario [SC-PACK-173]: Pack creator does not see foreign set moderation marks

- **GIVEN** pack P created by A, task set S authored by U (U ≠ A), and S has an open pending request
- **WHEN** non-staff A views the live pack task-set list
- **THEN** A MUST NOT see a pending/needs_revision moderation mark on S solely as pack creator

#### Scenario [SC-PACK-174]: Staff sees set moderation marks

- **GIVEN** pack P with already-live task set S under open pending moderation and staff S1
- **WHEN** S1 views the live pack task-set list
- **THEN** S shows a pending status indication

#### Scenario [SC-PACK-187]: Open status does not fan out to sibling live sets

- **GIVEN** published pack P with live task sets S0 and S1 both authored by U
- **AND** an open needs_revision (or pending) request that covers only S1 (e.g. re-edit or add of S1)
- **WHEN** U opens the live pack task-set list
- **THEN** S1 shows the open status
- **AND** S0 MUST NOT show pending or needs_revision solely because U authored both

### Requirement: Cancel returns author work to draft on the unified list

When staff or the change author **cancels** an open moderation request (pack, task_set, or equivalent pack content cycle), the system MUST keep the working copy edits and MUST NOT treat Cancel as hard-delete. For the change author, the affected entity MUST appear as **draft** on the unified packs list (including the drafts filter) so they can open Edit and submit again. Other users MUST continue to see the last approved **live** catalog snapshot when one exists. If the author **hard-deletes** the unpublished entity, it MUST be removed (not shown as draft). Soft-unpublish cascade cancel of open requests MUST keep working edits and follow the same author-draft visibility rules for those authors.

For a **never-live add-task-set** cycle, Cancel MUST keep the request revision payload. Opening the add-task-set Edit surface after Cancel MUST load that retained snapshot (task sets with questions and slots), not an empty task-set list. The author MUST be able to amend and submit again from that restored draft.

#### Scenario [SC-PACK-175]: Staff cancel yields author draft on list

- **GIVEN** author A has an open pending pack or task_set request on entity E and staff who has taken the request
- **WHEN** staff cancels that request
- **THEN** A sees E as draft on the unified packs list
- **AND** the working edits remain available for Edit

#### Scenario [SC-PACK-176]: Author cancel yields author draft on list

- **GIVEN** author A has an open pending request on entity E
- **WHEN** A cancels that request
- **THEN** A sees E as draft on the unified packs list

#### Scenario [SC-PACK-177]: Author delete removes entity

- **GIVEN** never-published pack P created by A with no catalog live
- **WHEN** A hard-deletes P
- **THEN** P is removed and MUST NOT appear as a draft for A

#### Scenario [SC-PACK-178]: Others keep live snapshot after cancel of post-publish edits

- **GIVEN** in-catalog pack P with live content, author A’s open pending content request cancelled, and non-author user B
- **WHEN** B opens the packs list
- **THEN** B sees P with the live in-catalog snapshot
- **AND** A sees P as draft for their retained working edits

#### Scenario [SC-PACK-179]: Cancelled task_set request is draft for set author

- **GIVEN** set author U had an open task_set request on pack P that was cancelled (staff or U)
- **WHEN** U opens the packs list and/or the live pack task-set list
- **THEN** U can reach the retained working edits as draft (list and/or set-row draft mark)

#### Scenario [SC-PACK-196]: Cancelled never-live add-task-set Edit restores submitted snapshot

- **GIVEN** verified user U submitted a never-live add-task-set on in-catalog pack P with at least two tasks and filled slots
- **AND** that request was cancelled (by U or by staff after take)
- **WHEN** U opens the add-task-set Edit surface for P (GET draft)
- **THEN** the draft includes the same task questions and slot answer references that were submitted
- **AND** the draft MUST NOT be an empty task-set list solely because the request is cancelled

#### Scenario [SC-PACK-197]: After cancel add-task-set author can amend and resubmit retained draft

- **GIVEN** set author U has a cancelled never-live add-task-set draft restored on Edit for pack P
- **WHEN** U amends a question and submits again
- **THEN** a new or resumed open pending task_set request exists carrying the amended content

### Requirement: Breadcrumbs replace pack back affordances

Content pack surfaces MUST show breadcrumbs **below** the shared elevated header chrome in the page/layout zone that receives header offset (not inside the elevated header bar, and not covered by the fixed header), e.g. Lobby / Packs / pack title / cards or task set. The live pack detail MUST NOT require a separate «К наборам» control when breadcrumbs provide that path. The live tasks drill-in MUST NOT require a separate «Вернуться» control when breadcrumbs provide return to the pack. Pack moderation thread, staff moderation queue/detail, and author my-moderation MUST NOT show a separate «К наборам» when breadcrumbs cover Lobby / Packs / Модерация. Staff moderation routes MUST show breadcrumbs (Lobby / Модерация [/ …]).

#### Scenario [SC-PACK-180]: Breadcrumbs on pack live and tasks

- **GIVEN** an authenticated user on a live pack or its tasks drill-in
- **WHEN** the page renders
- **THEN** breadcrumbs include a path back toward Lobby and Packs

#### Scenario [SC-PACK-181]: Pack detail has no «К наборам» when crumbs present

- **GIVEN** an authenticated user on live pack detail with breadcrumbs
- **WHEN** the page renders
- **THEN** a separate «К наборам» control is not shown

#### Scenario [SC-PACK-182]: Tasks drill-in has no «Вернуться» when crumbs present

- **GIVEN** an authenticated user on live tasks drill-in with breadcrumbs
- **WHEN** the page renders
- **THEN** a separate «Вернуться» control is not shown

#### Scenario [SC-PACK-193]: Pack breadcrumbs sit below elevated header

- **GIVEN** an authenticated user on a pack live or tasks route with breadcrumbs
- **WHEN** the page renders
- **THEN** breadcrumbs are outside the elevated shared header bar
- **AND** breadcrumbs sit in the page/layout zone offset for the header (not covered by the fixed header)

#### Scenario [SC-PACK-194]: Pack moderation has no «К наборам» when crumbs present

- **GIVEN** an authenticated user on a pack moderation thread with breadcrumbs
- **WHEN** the page renders
- **THEN** a separate «К наборам» control is not shown

#### Scenario [SC-PACK-195]: Staff moderation chrome has no «К наборам»

- **GIVEN** an authenticated moderator or admin on the staff moderation queue or staff request detail with breadcrumbs
- **WHEN** the page renders
- **THEN** a separate «К наборам» control is not shown on that chrome

### Requirement: Staff moderation entry is not on packs list chrome

Moderator and admin MUST open the staff moderation queue from the **shared application header** (see `ui/branding`), not from an embedded «Модерация» control on the packs list chrome. Packs list chrome MUST NOT show a staff moderation nav entry.

#### Scenario [SC-PACK-183]: Staff reaches queue from header

- **GIVEN** an authenticated moderator or admin on any non-Game authenticated screen with the shared header
- **WHEN** the user activates the header «Модерация» (or equivalent) control
- **THEN** the staff moderation queue is shown

#### Scenario [SC-PACK-184]: Packs list has no staff moderation link

- **GIVEN** an authenticated moderator or admin on the packs list
- **WHEN** the user views packs list chrome
- **THEN** an embedded staff «Модерация» control is not shown on that list chrome

### Requirement: No in_catalog status badge on packs list

Published in-catalog packs MUST appear on the packs list without an «В каталоге» / in_catalog status badge. Other status badges (pending, needs_revision, draft, unpublished) MUST remain when applicable.

#### Scenario [SC-PACK-185]: Published pack has no in_catalog badge

- **GIVEN** an approved in-catalog pack P with no open author-facing draft/pending/needs_revision mark for the caller
- **WHEN** the caller opens the packs list
- **THEN** P has no «В каталоге» / in_catalog status badge

### Requirement: Never-published pack opens Edit directly

Choosing a never-published pack from the packs list MUST open the pack editor (Edit) directly, not a separate browse-only surface first.

#### Scenario [SC-PACK-186]: Never-published pack row opens Edit

- **GIVEN** creator A has never-published pack P
- **WHEN** A chooses P from the packs list
- **THEN** the pack editor (Edit) opens

### Requirement: Never-live add-task-set appears for set author on live task-set list

While set author U has a **never-live** task set in an add-task-set cycle (open **pending** or **needs_revision**, or author **draft** after Cancel with retained working), the live pack task-set list for U MUST include that set as a row with the same status vocabulary as the unified packs list (pending / needs_revision / draft). Non-authors (including pack `createdBy` and staff viewing live) MUST NOT see that never-live row; staff review that work via the staff moderation queue. Activating the never-live row MUST open **Edit** (add-task-set amend surface).

#### Scenario [SC-PACK-188]: Set author sees never-live set with needs_revision

- **GIVEN** published pack P with live set S0 and set author U’s never-live add-task-set S1 under open needs_revision
- **WHEN** U opens the live pack task-set list
- **THEN** S1 appears as a row with needs_revision status
- **AND** S0 remains available without falsely inheriting needs_revision solely from S1’s request (see SC-PACK-187)

#### Scenario [SC-PACK-189]: Others do not see never-live set on live list

- **GIVEN** the same pack P and never-live S1 for U, and non-author viewer V (pack creator or another user or staff on live)
- **WHEN** V opens the live pack task-set list
- **THEN** S1 MUST NOT appear as a never-live row for V

#### Scenario [SC-PACK-190]: Never-live set row opens Edit

- **GIVEN** set author U sees never-live set S1 on the live pack task-set list
- **WHEN** U activates that row
- **THEN** Edit (add-task-set amend) opens

### Requirement: Packs list open routing for author work vs add-task-set

Choosing a pack from the packs list MUST open **Edit** when the caller’s author-facing state for that pack is never-published or pack-level **draft / pending / needs_revision**. When the caller’s only open work on an in-catalog pack is an **add-task-set** request (or never-live set draft), choosing the pack MUST open the **live** pack surface (answers and task-set list) first — not the add-task-set editor directly. Clean in-catalog packs without author-facing draft/pending/needs_revision MUST open live browse.

#### Scenario [SC-PACK-191]: Packs list with open add-task-set opens live first

- **GIVEN** in-catalog pack P and set author U with an open add-task-set request on P (and no pack-level never-published draft for U as pack editor)
- **WHEN** U chooses P from the packs list
- **THEN** the live pack surface opens (answers / task-set list)
- **AND** the add-task-set Edit surface does not open solely from that pack-row choice

#### Scenario [SC-PACK-192]: Pack-level pending opens Edit from list

- **GIVEN** creator A has pack P with author-facing pending or needs_revision for pack-level content (or never-published draft)
- **WHEN** A chooses P from the packs list
- **THEN** the pack editor (Edit) opens

### Requirement: CSV answer import and export on cards editor

On the **cards pack** editing surface (answer cards), a verified editor who MAY edit cards MUST be able to **export** the current draft answer cards as a CSV download and **import** a CSV that **appends** new answer cards to the end of the draft (existing cards MUST NOT be replaced or re-ordered by import). Each non-empty CSV line MUST represent one answer card. The field separator MUST be the semicolon character `;` with **no** quoting/escaping dialect: every `;` splits fields. The first field MUST be the card content; any following fields MUST be description paragraphs joined into the card description with newline separators. Empty description fields MUST yield an empty description. Import MUST respect the same read-only / blocked-pack rules as manual card edits: when cards are not editable, import MUST be unavailable. Export MUST be unavailable when there are zero draft answer cards. On import failure the client MUST show an error **inside the CSV controls frame** and MUST NOT append partial cards from that file.

#### Scenario [SC-PACK-210]: Export answers downloads semicolon CSV

- **GIVEN** a verified editor on the cards editor with one or more draft answer cards
- **WHEN** the user exports answers
- **THEN** the client downloads a CSV where each card is one line `content;paragraph1;paragraph2;…` using `;` as separator
- **AND** the download name is derived from the pack title

#### Scenario [SC-PACK-211]: Import answers appends cards

- **GIVEN** a verified editor on the cards editor with editable cards and N existing draft answer cards
- **WHEN** the user imports a valid answers CSV with M non-empty lines
- **THEN** the draft has N+M answer cards
- **AND** the M imported cards are appended after the previous ones
- **AND** duplicate content relative to existing cards is allowed

#### Scenario [SC-PACK-212]: Answer import unavailable when cards are read-only

- **GIVEN** a cards editor surface where answer cards are not editable (blocked pack or non-editable editor role)
- **WHEN** the user views import/export controls for answers
- **THEN** answer import is disabled or omitted
- **AND** the draft answer cards are unchanged

#### Scenario [SC-PACK-219]: Answer export unavailable when there are no cards

- **GIVEN** a verified editor on the cards editor with zero draft answer cards
- **WHEN** the user views export controls for answers
- **THEN** answer export is disabled or omitted

### Requirement: CSV task import and export on task editing surfaces

On the **add-task-set** surface and on the **task-set editor** surface for an existing set, a verified editor who MAY edit that set’s tasks MUST be able to **export** the **current** task set as CSV and **import** a CSV that **appends** tasks to that set. Each non-empty CSV line MUST represent one task: `question;difficulty;slotText1;slotText2;…` with `;` as separator and no escaping. The `difficulty` field MUST be `1`, `2`, or `3` when present and valid; when empty or not a valid difficulty the imported task MUST use difficulty `1`. Each slot text after difficulty MUST resolve to an answer card in the **current answer context** by exact match on that card’s content text (first match when duplicates exist). The answer context for add-task-set MUST be the pack’s live answer cards; for the creator task-set editor MUST be the pack draft answer cards. Export MUST cover only the task set being edited; the download name MUST use the pack title and a numeric set index. Export MUST be unavailable when the current set has zero tasks. On import failure the client MUST show an error **inside the CSV controls frame** and MUST NOT append tasks from that file.

#### Scenario [SC-PACK-213]: Export tasks downloads current set CSV

- **GIVEN** a verified editor on add-task-set or task-set editor with one or more tasks in the current set
- **WHEN** the user exports tasks
- **THEN** the client downloads a CSV where each task is one line `question;difficulty;slotContent1;slotContent2;…`
- **AND** filled slots are serialized as the referenced answer card’s content text
- **AND** the download name includes the pack title and a set number

#### Scenario [SC-PACK-214]: Import tasks appends when all slot answers exist

- **GIVEN** a verified editor on add-task-set or task-set editor
- **AND** the answer context has cards whose content texts include every slot text in the CSV
- **WHEN** the user imports a valid tasks CSV with M non-empty lines
- **THEN** M tasks are appended to the current set

#### Scenario [SC-PACK-215]: Import tasks rejects whole file when slot answers are missing

- **GIVEN** a verified editor on a task editing surface with a non-empty answer context
- **WHEN** the user imports a tasks CSV that references a slot text absent from the answer context
- **THEN** the client refuses the entire import
- **AND** lists the missing answer texts
- **AND** the working task set is unchanged

#### Scenario [SC-PACK-216]: Task import unavailable without answer context

- **GIVEN** a task editing surface whose answer context has zero answer cards
- **WHEN** the user views task CSV import
- **THEN** task import is disabled or omitted

#### Scenario [SC-PACK-217]: Task CSV controls on both task surfaces

- **GIVEN** a verified editor who may edit tasks via add-task-set and via an existing task-set editor
- **WHEN** the user opens either surface
- **THEN** both surfaces expose the same task CSV import and export affordances (subject to read-only and answer-gate rules)

#### Scenario [SC-PACK-220]: Task export unavailable when the current set is empty

- **GIVEN** a verified editor on add-task-set or task-set editor with zero tasks in the current set
- **WHEN** the user views export controls for tasks
- **THEN** task export is disabled or omitted

### Requirement: CSV controls use a framed panel with format hint and inline errors

On surfaces that expose CSV import/export, Export and Import MUST appear together inside a shared visual frame. Below those controls the client MUST show a short CSV format recommendation for that surface (answers: `content;paragraph1;paragraph2;…`; tasks: `question;difficulty;slot1;slot2;…`). The client MUST NOT attach a tooltip to Import as the primary format/help path. Activating Import (when enabled) MUST open the system file picker **immediately** without an intermediate in-app modal. When import fails, the client MUST present the error **inside that frame**, MUST leave the draft unchanged for that attempt, and MUST keep the frame visible so the user can retry. Empty question or empty slot columns MAY still be loaded; existing submit minima and empty-slot rules continue to block moderation submit until the editor fixes them manually. Export MUST download immediately when enabled.

#### Scenario [SC-PACK-218]: Failed task import keeps framed feedback and draft unchanged

- **GIVEN** a task CSV import that cannot be applied because required answer texts are missing
- **WHEN** the user selects that file after activating Import
- **THEN** the client shows that import is not possible and lists the missing answers inside the CSV controls frame
- **AND** the working task set is unchanged
- **AND** no import modal is required for that feedback

#### Scenario [SC-PACK-221]: Import opens the system file picker directly

- **GIVEN** a verified editor for whom CSV import is available
- **WHEN** the user activates Import
- **THEN** the system file picker opens without an intermediate format modal
- **AND** the CSV format recommendation remains visible in the framed controls

### Requirement: Playing-card presentation for answer cards and tasks

Wherever the client shows a **list** of pack **answer cards** or **tasks** (cards editor grid, task list grid, live pack/tasks view, staff moderation views), each item MUST be rendered as a rounded tile in a wrapping row. An **answer** card list tile MUST use **portrait** proportions and resting surface chrome in the same product family as pack task-set summary cards (shared pack-card surface tokens), with a **single** resting size comparable to task-set cards (**approximately 156×206**) whether or not a description is present — MUST NOT use the former dual **150×200** / **300×200** sizes or a **horizontal** content|description splitter. When description is present, answer **content** MUST sit toward the **top** of the body and **description** toward the **bottom**; when description is empty, content MUST be **centered** in the body. Answer **content** type MUST be approximately the **same font-size as the task list question / game peek question** (24 CSS px); description MUST use muted smaller type. A **task** tile MUST use **portrait** proportions (width strictly less than height), resting surface chrome in the same pack-card family, and MUST NOT use the former fixed **300×200** wide playing-card with a vertical question|slots splitter. Task difficulty MUST appear as **three difficulty dots at the top-left** plus a **word-only** difficulty badge **horizontally centered** in the tile header (same product sense as the game peek / task compose header — not a digit-only outline badge). The question MUST appear below the header at approximately the **same font-size as the game peek question** (24 CSS px). **Filled** answer slots on task tiles MUST appear as portrait mini-cards comparable to peek/compose filled slots (answer **content** primary and optional answer **description** secondary when present); empty slots MUST NOT be rendered on the list tile. Filled slots MUST be **horizontally centered** in the tile and MUST NOT sit flush against the actions divider — there MUST be visible air between the slots row and the actions section (or the tile bottom when not editable). When more filled slots than fit in one row, the slot row MUST scroll **horizontally**. Tile background and foreground MUST remain readable in both light and dark themes. On surfaces where a **task** or **answer** item is editable, Edit and Delete MUST appear as **full-width stacked outline buttons with icons** at the bottom of the tile (same product chrome as pack task-set summary card actions — not flat text-only and not corner icon-only). The Edit control label MUST be the short shared edit copy (**«Редактировать»** / `content.edit`) on both task and answer list tiles — MUST NOT use longer «Изменить вопрос» / «Изменить карточку» strings on those tile buttons. Delete MAY use a negative/red tint. Changing content MUST be available through Edit, not by treating a body click as edit (selectable answer tiles MAY still use body click for slot pick). Overflow body text MUST scroll inside its region rather than unbounded grow of the row.

**Compose shell:** create/edit of answer cards and tasks MUST happen in a dialog (see SC-PACK-256…260), not as an always-visible inline form above the list. When compose is allowed, the surface MUST expose an **add control** above the corresponding list (not the full form). When compose is not allowed (read-only / live view-only / cards locked for `task_set_author`), the add control MUST be hidden and Edit on tiles MUST NOT open a compose dialog.

**Task compose answer pool carve-out:** inside the task compose dialog, the selectable answer pool MUST be mini-cards comparable to the game-board peek answer pool and MUST NOT be a catalog list-tile grid. Answer-card **list** grids use the portrait pack-card family (this requirement), not the former 150/300 playing-card chrome.

#### Scenario [SC-PACK-222]: Answer cards render as vertically split playing-card tiles

- **GIVEN** a surface that lists answer cards including one with description and one without
- **WHEN** the user views the list
- **THEN** each card is a rounded portrait tile in a wrapping row with pack-card family surface chrome
- **AND** both cards share the same resting size comparable to pack task-set cards (approximately 156 CSS px wide and at least ~206 CSS px tall) — not 150×200 / 300×200
- **AND** the card with description shows content toward the top of the body and description toward the bottom (no horizontal vertical-splitter halves)
- **AND** the card without description shows content centered in the body
- **AND** answer content type is approximately 24 CSS pixels (task question / peek question parity)
- **AND** long content or description text scrolls inside its region
- **AND** create/edit fields for those cards are not an always-visible inline form above the list (dialog compose per SC-PACK-256/257)

#### Scenario [SC-PACK-223]: Tasks render as vertically split tiles with horizontal slot chips

- **GIVEN** a surface that lists tasks with difficulty and filled slots
- **WHEN** the user views the list
- **THEN** each task is a rounded portrait tile (width less than height) with pack-card family surface chrome (not a 300×200 vertical question|slots splitter)
- **AND** difficulty dots sit at the top-left and a word-only difficulty badge is horizontally centered in the header
- **AND** the question appears below the header at approximately 24 CSS pixels (peek question parity)
- **AND** filled slots appear as portrait answer mini-cards in a horizontally centered row (scroll when needed)
- **AND** there is visible air between the slots row and the actions divider (or tile bottom when not editable)
- **AND** empty slots are not shown on the tile
- **AND** when a task has no filled slots, the tile omits the slots row (no muted empty-slot placeholder copy in the tile body)

#### Scenario [SC-PACK-224]: Editable tiles expose bottom full-width text Edit and Delete

- **GIVEN** an editable cards or tasks editor and a read-only live or staff view of the same kind of items
- **WHEN** the user compares those surfaces
- **THEN** editable **task** and **answer** tiles show Edit and Delete as stacked full-width outline buttons with icons at the bottom (task-set action chrome parity; Delete MAY be negative/red)
- **AND** the Edit button label on those tiles is the short shared edit copy («Редактировать» / `content.edit`), not «Изменить вопрос» / «Изменить карточку»
- **AND** live and staff views use the same list-tile chrome without Edit/Delete when not editable
- **AND** answer **list** tiles use the portrait pack-card family chrome (SC-PACK-222/225/282/283)
- **AND** task **list** tiles use the portrait pack-card family chrome (SC-PACK-223/278)
- **AND** the task compose dialog answer pool uses mini-cards (not catalog list tiles) per SC-PACK-260

#### Scenario [SC-PACK-225]: Answer tiles use fixed 150×200 or 300×200 sizes

- **GIVEN** a surface listing an answer card without description and an answer card with description
- **WHEN** the user views those tiles
- **THEN** both tiles are approximately 156 CSS pixels wide with min-height approximately 206 CSS pixels (portrait pack-card family — supersedes the former 150×200 / 300×200 dual sizes)
- **AND** neither tile uses a horizontal vertical-splitter layout between content and description

#### Scenario [SC-PACK-226]: Task tiles are 300×200

- **GIVEN** a surface listing tasks
- **WHEN** the user views a task tile
- **THEN** the tile width is strictly less than its height (portrait pack-card family — supersedes the former fixed 300×200 requirement)
- **AND** the tile MUST NOT be fixed at 300 CSS pixels wide and 200 CSS pixels tall

#### Scenario [SC-PACK-227]: Answer and task tiles stay readable in dark theme

- **GIVEN** the application is in dark theme
- **WHEN** the user views answer and task list tiles including editable Edit controls
- **THEN** tile text and edit controls remain visible against the tile background
- **AND** the tile MUST NOT present light text on an unresolved white card background

### Requirement: Pack catalog and task-set lists use fixed card tiles

The unified packs **catalog** list MUST render each pack as a rounded card in a wrapping row with resting size about **180×260** CSS pixels (width MUST stay near 180; height MAY grow slightly when four set rows, overflow caption, and stacked actions are present). Each catalog card MUST show moderation/status chrome at the **top** when a status badge applies. On the catalog, a favorites star MUST appear at the **top-left**; the top-right MUST NOT host Edit. Catalog action controls MUST appear at the **bottom** as stacked full-width **outline** buttons with a leading icon and text label (slim height in the product sense ~28–32 CSS px, same pattern as task-set cards). The catalog card body MUST show a truncated pack title rendered in **uppercase**, a truncated pack **description**, and a **preview list of published task sets** for that pack (not difficulty-breakdown rows from the task-set card chrome). Activating the catalog card body (outside action controls and the favorites star) MUST open the pack as today (live or Edit per existing list routing rules). Individual set-preview rows MUST NOT be separate navigation targets.

The **task-set** lists on the live pack and cards-editor surfaces MUST render each task set as a rounded card in a wrapping row. Task-set cards MUST use the denser summary chrome (status badge when applicable, title without author, task-count and difficulty 1/2/3 rows, bottom actions) defined in the task-set card chrome requirement. Width MUST stay near ~150–160 CSS pixels; height MAY be taller than 200 CSS pixels so the summary rows remain readable. Existing open/navigation and soft-unpublish rules MUST remain. Catalog pack cards and task-set cards MUST share the same resting surface chrome product sense (background, border, hover border/shadow, action outline, soft-unpublish muted) via shared CSS tokens (see shared pack-card chrome requirement).

#### Scenario [SC-PACK-228]: Catalog packs render as 180×260 cards with description and set preview

- **GIVEN** an authenticated user on the packs catalog with at least one pack row that has a description and one or more task sets
- **WHEN** the user views the list
- **THEN** each pack is shown as a rounded card about 180 CSS pixels wide and about 260 CSS pixels tall (height MAY grow slightly with content)
- **AND** a favorites star control is at the top-left
- **AND** status chrome when applicable appears at the top (revise badge top-right on the mock)
- **AND** the body shows a truncated uppercase pack title and truncated description
- **AND** the body shows a preview of that pack’s **published** task sets (label «Набор заданий #{n}» or equivalent, task count, leading document-style icon)
- **AND** Edit / soft-unpublish / republish when available are bottom full-width outline+icon controls (not top-right; not text-only)

#### Scenario [SC-PACK-229]: Task-set lists render as summary cards with bottom actions

- **GIVEN** a live pack or cards editor surface with one or more task sets
- **WHEN** the user views the task-set list
- **THEN** each task set is shown as a rounded summary card (width ~150–160px; height MAY exceed 200px)
- **AND** status chrome when applicable appears at the top
- **AND** Edit / soft-unpublish / republish when available appear as bottom full-width controls
- **AND** the body shows a truncated task-set label without author/coauthor
- **AND** the body shows task count and difficulty 1/2/3 breakdown rows

### Requirement: Catalog pack cards preview existing task sets

On the unified packs catalog card, the client MUST list **published** task sets for the pack as preview rows (`inCatalog` true and not a never-live ghost). Soft-unpublished sets and never-live add-task-set ghosts MUST NOT appear on the catalog card (even when present in the list API payload). Each visible row MUST show a leading document-style icon (the same product icon family used for the task-set card total row), the label «Набор заданий #{n}» (or equivalent i18n with a hash before the ordinal, no author) where `{n}` is the **1-based index among published-only** rows shown for that card, and the task count for that set aligned to the right. Label, count, and set-row icon ink MUST use the same foreground token as the pack title. The card MUST show at most **four** published set rows; when more **published** sets exist, it MUST show an overflow caption of the product sense «ещё {k}» (or equivalent i18n) where `{k}` is the number of published sets not shown. Preview rows MUST NOT be individually clickable for navigation. Pale horizontal dividers MUST NOT appear between set-preview rows; a pale divider MUST appear above the action controls when actions are present. Hover on a clickable catalog card MUST change border and optional soft shadow only (no scale), consistent with task-set card hover product sense. Live pack / editor soft-unpublish chrome and numbering are out of scope for this requirement.

#### Scenario [SC-PACK-249]: Catalog card shows up to four published sets and overflow

- **GIVEN** an in-catalog pack with six published task sets of known task counts
- **WHEN** a user views that pack’s catalog card
- **THEN** the card shows at most four set-preview rows with ordinal labels and counts among published sets
- **AND** shows an overflow caption indicating two more published sets (product sense «ещё 2»)
- **AND** each visible row has a leading document-style icon
- **AND** activating a set-preview row alone does not navigate away from the pack open affordance of the card

#### Scenario [SC-PACK-250]: Catalog card outline actions and whole-card open

- **GIVEN** a catalog pack card where Edit and staff soft-unpublish apply
- **WHEN** the user views the card
- **THEN** Edit and «Снять» appear as stacked full-width outline buttons with leading icons (same short card product sense as task-set cards; NOT the long «Снять с публикации» used on confirms / pack page header)
- **AND WHEN** the user activates the card body outside actions and the star
- **THEN** the client opens the pack per existing list routing (live or Edit)

#### Scenario [SC-PACK-251]: Catalog revise badge and uppercase title match mock product sense

- **GIVEN** a catalog pack whose list status is needs revision («ДОРАБОТАТЬ»)
- **WHEN** the user views the card in light or dark theme
- **THEN** the status badge uses a red outline with red label text (not a loud solid Quasar warning fill)
- **AND** the badge label is the short uppercase product sense «ДОРАБОТАТЬ» (not the long list status «Нужна доработка»)
- **AND** the pack title is shown in uppercase

#### Scenario [SC-PACK-254]: Catalog card omits soft-unpub and never-live; set rows use title ink

- **GIVEN** a pack whose list `taskSetsPreview` includes one published set, one soft-unpublished set, and an author never-live ghost
- **WHEN** a user views that pack’s catalog card
- **THEN** the card shows only the published set as a set-preview row
- **AND** MUST NOT show the soft-unpublished set or the never-live ghost
- **AND** the visible set row’s label/count/icon use the same foreground product sense as the pack title (not muted grey / muted opacity)
- **AND** the displayed ordinal for that published set is 1 among published-only rows (not the API ordinal that counted soft-unpub/ghost)

### Requirement: Shared pack-card resting chrome tokens

The client MUST define shared CSS custom properties for pack-related list/card resting chrome (background, foreground, muted ink, border, hover border, resting/hover shadow, splitter, action button height) under a single global home next to the pack card wrapping grid, with light and dark theme values. Catalog pack cards and task-set cards MUST consume those shared tokens for resting surface, hover, and outline action border so the two card families match product sense. Soft-unpublished muted chrome on both families MUST use opacity about **0.72** and a **dashed** border. Layout-specific tokens (catalog set-preview lead column, revise badge red, task-set difficulty dots, badge icon masks) MAY remain local to each tile. Map list cards are out of scope for this requirement.

#### Scenario [SC-PACK-255]: Catalog and task-set cards share resting chrome; catalog muted is dashed

- **GIVEN** the packs catalog and a live pack task-set list rendered in the same theme
- **WHEN** the user compares a resting catalog pack card to a resting task-set card
- **THEN** both use the shared pack-card surface tokens for background, border, and outline action border product sense
- **AND WHEN** a soft-unpublished catalog pack card is shown with muted chrome
- **THEN** that card uses opacity about 0.72 and a dashed border (same product sense as muted task-set cards)

### Requirement: Packs list returns lightweight task-set preview

The unified packs list HTTP response (`GET /api/content/packs`) MUST include, for each listed pack, a lightweight **`taskSetsPreview`** array sufficient to render the catalog card without loading the full pack revision (no answer cards, no per-task slots). The server MUST return the **complete** preview for that pack (all sets in order); the client MAY filter to published sets and show at most four rows plus an overflow caption. Each preview entry MUST include a stable set `id`, a 1-based `ordinal` equal to the entry’s index in `taskSetsPreview` order (same product sense as live «Набор заданий #{n}»), a `taskCount`, and `inCatalog` (soft-unpublished when false). For the calling user who is the author of a never-live add-task-set ghost (same retention rules as live: pending, needs_revision, or cancelled cycle), that ghost MUST be included in the preview with `neverLive: true` and an up-to-date task count; other callers MUST NOT receive foreign never-live ghosts. Soft-unpublished sets MUST be included in the preview for callers who already receive the pack row. Preview sets MUST come from the same revision already used for that list row’s title/description. The preview MUST NOT require N+1 full live-pack fetches on the client.

#### Scenario [SC-PACK-252]: List catalog includes lightweight set previews

- **GIVEN** an authenticated user and an in-catalog pack with two published task sets
- **WHEN** the client requests the unified packs list
- **THEN** that pack’s payload includes `taskSetsPreview` with two entries
- **AND** each entry has `id`, 1-based `ordinal`, `taskCount`, and `inCatalog`
- **AND** the payload does not require full answer-card or slot graphs for those sets

#### Scenario [SC-PACK-253]: Preview includes soft-unpublished and author never-live

- **GIVEN** pack P with one published set, one soft-unpublished set, and a never-live add-task-set ghost owned by user A (same visibility as live, including retained cancelled cycles)
- **WHEN** user A requests the unified packs list
- **THEN** P’s `taskSetsPreview` includes the published set, the soft-unpublished set, and A’s never-live ghost with `neverLive: true` and current task count
- **AND** ordinals are 1-based in preview order (soft-unpub and ghost stay in sequence; not renumbered to published-only)
- **AND WHEN** another non-staff user who can see P requests the list
- **THEN** P’s preview includes the published and soft-unpublished sets
- **AND** MUST NOT include A’s never-live ghost

### Requirement: Task-set cards use denser summary chrome

On live pack and cards-editor task-set lists, each task-set card MUST present, top to bottom: optional short status badge; title «Набор заданий #{n}» (no author); a total-tasks row with a leading document-style icon and a «Заданий:» (or equivalent) label plus count; three difficulty rows (1 / 2 / 3) each with a three-dot indicator (filled count equals difficulty; filled dots use distinct colors for difficulties 1 / 2 / 3 in the product sense green / amber / red; unfilled dots are outline rings) and the count of tasks at that difficulty with capitalized difficulty labels ending in a colon; then bottom action controls. **Pale (low-contrast) horizontal dividers** MUST appear after the total row, **between each consecutive difficulty row**, and **above the action controls** when actions are present. **Internal vertical spacing** MUST leave clear air between the status badge band and the title, between the title and the stats block, and between each stats label-row and its neighbouring pale dividers (product sense matches the agreed Visual Spec retune: roomier status→title, tighter title→stats and divider air than the first spacing polish). Stats rows MUST use a three-column rhythm: a leading column whose width matches the three-dot group (total-row icon centered in that column), difficulty/total labels sharing one left edge, and counts right-aligned. Card content (badge band → title → stats → actions) MUST distribute to fill the card height; when no status badge applies, empty space MUST remain only in the reserved top status band. Difficulty rows MUST remain scannable in both light and dark themes. Action controls that apply to the card (Edit, soft-unpublish, republish, and similar) MUST be full-width **outline** buttons with a leading icon and text label (not icon-only corner affordances) and MUST use a **slim** control height in the product sense of roughly one stats-row (~28–32 CSS px), not the default tall Quasar button. Soft-unpublish on the card MUST read «Снять» (or equivalent short i18n); republish on the card MUST read «Вернуть» (or equivalent short i18n). Hover / focus affordance on a clickable card MUST change **border and optional soft shadow only**: in light theme the border MUST become a dark / near-black stroke; in dark theme the border MUST become a **light-grey** stroke (not a brand primary/secondary tint). Hover MUST NOT scale or enlarge the card. Difficulty dots, document icon, badge icons, and action icons MUST keep their semantic colors on hover. The total-row leading icon and status-badge leading icons MUST use the shipped custom SVG assets under `src/assets/content/` (not Material glyph placeholders) and MUST inherit badge/stats ink via `currentColor` (or equivalent mask) so soft muted / pending tones stay theme-driven. Cascade-gap highlight on editor cards MUST remain when applicable.

#### Scenario [SC-PACK-239]: Task-set card shows counts and difficulty dots

- **GIVEN** a live or editor task-set list for set S with tasks of difficulties 1, 2, and 3
- **WHEN** the user views S’s card
- **THEN** the card shows a total tasks count row
- **AND** shows separate rows for difficulties 1, 2, and 3 with counts
- **AND** each difficulty row uses a three-dot indicator with filled count equal to that difficulty
- **AND** filled dots for difficulties 1, 2, and 3 use distinct colors (green / amber / red product sense)
- **AND** unfilled dots are outline rings rather than solid muted fills
- **AND** a pale horizontal divider separates the total row from the first difficulty row
- **AND** a pale horizontal divider separates each consecutive pair of difficulty rows
- **AND** a pale horizontal divider separates the last difficulty row from the action controls when actions are present

#### Scenario [SC-PACK-240]: Task-set card uses short status badges

- **GIVEN** task sets in pending, needs_revision, and soft-unpublished states on live or editor lists
- **WHEN** those cards render status chrome
- **THEN** badges use short labels in the product sense of «НА ПРОВЕРКЕ», «ДОРАБОТАТЬ», and «СНЯТО» (or equivalent i18n)
- **AND** MUST NOT rely on long page-subtitle phrases as the only badge text on the card

#### Scenario [SC-PACK-241]: Task-set card actions are outline with icons

- **GIVEN** a task-set card that exposes Edit and/or soft-unpublish
- **WHEN** the user views the card actions
- **THEN** each action is a full-width outline control with a leading icon and text
- **AND** MUST NOT be an icon-only control in a card corner
- **AND** each action uses a slim height in the product sense of roughly one stats-row (~28–32 CSS px), not the default tall button
- **AND** soft-unpublish on the card uses short «Снять» (or equivalent) rather than pack/catalog «Снять с публикации»
- **AND WHEN** republish is shown on the card
- **THEN** it uses short «Вернуть» (or equivalent)

#### Scenario [SC-PACK-242]: Task-set cards stay readable in dark theme

- **GIVEN** the application is in dark theme
- **WHEN** the user views task-set summary cards including status and actions
- **THEN** title, stats, badge, and actions remain visible against the card background
- **AND** the card MUST NOT present light text on an unresolved white card background

#### Scenario [SC-PACK-243]: Task-set card title hash and total-row chrome

- **GIVEN** a live or editor task-set list with set ordinal n
- **WHEN** the user views that set’s summary card
- **THEN** the title includes a hash before the ordinal (product sense «Набор заданий #{n}»)
- **AND** the total-tasks row shows a leading document-style icon and a «Заданий:» label (or equivalent) with the total count

#### Scenario [SC-PACK-244]: Task-set card column grid and vertical fill

- **GIVEN** a live or editor task-set summary card with total and difficulty rows
- **WHEN** the user views the card
- **THEN** the leading icon of the total row is centered within the horizontal span occupied by the three-dot indicators on difficulty rows
- **AND** the labels «Заданий:», «Лёгкие:», «Средние:», and «Сложные:» (or equivalent) share a common left edge
- **AND** the numeric counts are right-aligned with each other
- **AND** badge, title, stats, and actions are distributed to fill the card height
- **AND WHEN** the card has no status badge
- **THEN** empty space remains only in the reserved top status band (other blocks keep the fill rhythm)

#### Scenario [SC-PACK-245]: Task-set card internal spacing around title and dividers

- **GIVEN** a live or editor task-set summary card with title, total row, difficulty rows, and pale dividers
- **WHEN** the user views the card
- **THEN** there is clear vertical space between the title and the stats block (not a flush caption stack)
- **AND** there is clear vertical space between each stats label-row and its neighbouring pale dividers
- **AND** the spacing rhythm remains readable in both light and dark themes

#### Scenario [SC-PACK-246]: Task-set card hover uses themed border without scale

- **GIVEN** a clickable task-set summary card in light theme
- **WHEN** the user hovers (or equivalently focuses for keyboard affordance) the card
- **THEN** the card border becomes a dark / near-black stroke relative to the resting soft border
- **AND** the card MUST NOT enlarge via scale transform
- **AND** difficulty dots and leading icons MUST keep their colors
- **AND GIVEN** the same card in dark theme
- **WHEN** the user hovers the card
- **THEN** the card border becomes a light-grey stroke (product sense soft silver / off-white grey)
- **AND** the border MUST NOT rely on brand primary/secondary tint as the only hover cue
- **AND** the card MUST NOT enlarge via scale transform
- **AND** difficulty dots and leading icons MUST keep their colors

#### Scenario [SC-PACK-247]: Task-set card spacing retune after status / title / dividers

- **GIVEN** a live or editor task-set summary card with a status badge, title, stats rows, and pale dividers
- **WHEN** the user views the card
- **THEN** there is clear vertical space between the status badge band and the title (not flush under the badge)
- **AND** the gap between title and stats is about half of the first spacing-polish title→stats token (~7 CSS px product sense)
- **AND** the air around pale dividers is about half of the first spacing-polish divider air (~4–6 CSS px total product sense)
- **AND** the list / grid gutter between neighbouring cards MUST NOT change as part of this retune

#### Scenario [SC-PACK-248]: Task-set card uses custom SVG status and total icons

- **GIVEN** a live or editor task-set summary card showing a total-tasks row
- **WHEN** the user views the card
- **THEN** the total-row leading icon is the custom asset `task-set-card-tasks.svg` (not Material `description`)
- **AND GIVEN** cards with status badges for needs_revision, pending, soft-unpublished, and draft
- **WHEN** those badges render
- **THEN** each badge leading icon uses the matching custom SVG (`task-set-badge-revise` / `pending` / `unpublished` / `draft`) rather than Material glyph placeholders
- **AND** icon ink follows the badge / stats text color from the Visual Spec soft-muted / pending tokens (not a fixed unrelated fill and not Quasar solid grey/warning badge fills)
- **AND** the total-row icon is about 14 CSS px and badge icons about 12 CSS px (product sense matching Visual Spec)

### Requirement: Staff do not see false draft after direct staff save

When a moderator or admin saves pack content through the staff direct-save path (no moderation queue), task-set and pack moderation marks shown to that staff viewer MUST NOT report author-facing **draft** solely because a retained working copy still differs from live. Open author **pending** or **needs_revision** marks MUST still appear when an author request is open. After staff direct-save, staff MUST see sets as live/published for status purposes unless a real open author request applies.

#### Scenario [SC-PACK-230]: Staff save does not leave draft badge for staff

- **GIVEN** a published in-catalog pack with no open author moderation request
- **AND** a staff editor who holds the edit lock and saves changes via staff direct-save
- **WHEN** that staff viewer then sees the pack or its task-set status marks
- **THEN** the client does not show a draft / needs-moderation status for those sets solely due to working≠live
- **AND** the saved content remains live for non-staff viewers per existing staff-save rules

### Requirement: Staff edit published packs without moderation queue

When a moderator or admin opens Edit on a pack that already has live content (`hasLive`), the client MUST enter the staff direct-edit path (staff-save) even if that staff user is the pack `createdBy` or a task-set author. The staff Edit surface MUST NOT show «На модерацию» / Submit. Successful staff-save MUST update live content without creating a moderation request. For a **never-published** pack (`!hasLive`), staff who is the creator MUST retain the creator Submit-to-moderation path (draft badge and queue submit remain as today).

#### Scenario [SC-PACK-231]: Staff creator on published pack has no Submit

- **GIVEN** a published in-catalog pack created by user S who is staff (moderator|admin)
- **WHEN** S opens Edit on that pack
- **THEN** the editor is in staff direct-edit mode
- **AND** the «На модерацию» control is not shown
- **AND** saves use staff-save into live without opening a moderation request

#### Scenario [SC-PACK-232]: Staff creator on never-published pack keeps Submit

- **GIVEN** a never-published pack created by staff user S
- **WHEN** S opens the pack editor
- **THEN** the «На модерацию» control remains available subject to existing minima and lock rules
- **AND** successful submit creates or updates an author moderation request as for non-staff creators

### Requirement: Staff-save clears retained working copy

When staff saves a pack to live via staff-save and there is **no** open author moderation request (`pending` or `needs_revision`) on that pack, the system MUST clear the pack’s retained working revision pointer so list/editor status for authors and staff MUST NOT show author-facing **draft** solely from a leftover working≠live copy. Open author pending/needs_revision MUST still block staff-save as today. After such a clear, staff and the pack creator MUST see published/live status for that pack (unless another open request applies). Extends SC-PACK-230 beyond twin-only clear.

#### Scenario [SC-PACK-233]: Staff-save removes hanging draft after diverging working

- **GIVEN** a published pack with no open author request
- **AND** a retained working revision that differs from live (e.g. after cancel-to-draft)
- **WHEN** staff holds the edit lock and saves via staff-save
- **THEN** live reflects the staff save
- **AND** the retained working pointer is cleared (or otherwise no longer yields draft)
- **AND** subsequent list/status for staff and creator does not show draft solely from that prior working copy

### Requirement: Author Submit disabled until content is dirty

On pack creator / task-set-author editing surfaces that expose «На модерацию» (cards editor, task-set editor, add-task-set), Submit MUST represent **persisted unsubmitted author changes**, not merely a difference created during the current browser session. A successful author save that changes editable content MUST persist an unsubmitted-change signal; reopening or reloading the editor MUST preserve that signal. Submit MUST be enabled when that signal is present and minima plus existing lock rules allow, and MUST be disabled when no unsubmitted author changes exist. Successful Submit MUST clear the signal for the submitted revision.

If the author changes content while its request is `pending`, the system MUST withdraw that request from the staff-open queue and expose the work as author `draft` with unsubmitted changes; the author MUST explicitly Submit again. If staff has marked the request `needs_revision`, that author-facing status and thread MUST remain available while the author edits, but the persisted unsubmitted-change signal MUST become true so Submit remains enabled after reload. A dirty `needs_revision` request MUST NOT remain staff-actionable or be approvable until the author successfully resubmits it; resubmit MUST set it to clean `pending`. This supersedes the generic rule that an unchanged needs-revision request may be approved without resubmit: only `hasUnsubmittedChanges=false` remains eligible for that behavior. Staff direct-edit surfaces without Submit are unaffected.

The server MUST persist the unsubmitted-change signal independently for each current author edit target, including pack working copies, re-edits of an author’s published task set, and add-task-set cycles. Editor and add-task-set responses MUST return `hasUnsubmittedChanges` for that target; list responses that expose author status MUST derive status/filter behavior from the same server state. The first semantic task-set save MUST establish or reuse an author `draft` cycle. Save MUST set the signal only after a semantic content mutation is persisted, not for an identical retry. Submit MUST clear it atomically with the request transition and MUST reuse the target’s retained cycle rather than create a parallel one. Migration MUST preserve retained pre-submit task-set drafts (including legacy cancelled rows that retain never-live payload) as dirty, while existing staff-actionable `pending` / `needs_revision` requests MUST start clean because pre-deploy dirty state cannot be reconstructed reliably.

#### Scenario [SC-PACK-234]: Submit disabled on open without edits

- **GIVEN** a verified author opens pack Edit (or add-task-set / task-set editor) with content that already meets submit minima
- **AND** the persisted content has no unsubmitted author changes
- **WHEN** the client renders «На модерацию»
- **THEN** the control is disabled
- **AND GIVEN** the author changes and saves at least one editable field in the working copy
- **WHEN** minima and lock rules still allow submit
- **THEN** «На модерацию» is enabled

#### Scenario [SC-PACK-271]: Draft Submit readiness survives reload

- **GIVEN** author U has a persisted draft with unsubmitted changes that meets submit minima
- **WHEN** U reloads or later reopens the editor
- **THEN** the content and its unsubmitted-change signal are restored
- **AND** «На модерацию» is enabled without requiring another edit in that browser session

#### Scenario [SC-PACK-272]: Editing pending work withdraws it to draft

- **GIVEN** author U has a `pending` pack or never-live task-set request
- **WHEN** U changes and saves editable content
- **THEN** the request is removed from the staff-open queue
- **AND** U sees the affected work as `draft`
- **AND** its unsubmitted-change signal is true
- **AND** U MUST Submit again before staff can moderate the changed content

#### Scenario [SC-PACK-273]: Needs-revision changes remain ready after reload

- **GIVEN** staff returned author U’s request with status `needs_revision`
- **WHEN** U changes and saves editable content and then reloads the editor
- **THEN** the author-facing status remains `needs_revision`
- **AND** the persisted unsubmitted-change signal remains true
- **AND** the request is absent from the staff-actionable queue and staff approve is rejected while that signal is true
- **AND** «На модерацию» is enabled when submit minima and lock rules allow
- **AND WHEN** U successfully submits again
- **THEN** the request becomes clean `pending` and returns to the staff-actionable queue

### Requirement: Hide task CSV on live task-set view

On the live pack **view** drill-in into a task set (read-only live view for non-staff), the client MUST NOT show the framed task CSV import/export controls. On task **editing** surfaces (add-task-set, creator/staff task-set editor, including staff Edit of a live set) the existing CSV affordances MUST remain subject to SC-PACK-213…220.

#### Scenario [SC-PACK-235]: Live view has no CSV frame

- **GIVEN** a non-staff user opens a published pack’s live task-set drill-in (view-only)
- **WHEN** the task-set page is shown
- **THEN** the task CSV controls frame is not present

#### Scenario [SC-PACK-236]: Staff Edit keeps CSV

- **GIVEN** staff opens staff Edit for a published pack’s task set
- **WHEN** the task-set editor is shown
- **THEN** the task CSV import/export controls remain available subject to existing read-only and answer-context rules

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

### Requirement: Empty pack shell stays hidden until meaningful author work

Creating a pack MAY persist a technical shell needed to open its editor, but that untouched shell MUST NOT appear in the unified packs list or drafts filter for its creator. The first saved author content mutation after opening the editor — including changing pack metadata, adding an answer card, or adding a task — MUST activate an author-only `draft`. An identical save/retry MUST NOT activate the shell. That draft MUST then appear to its creator in the unified list and drafts filter and MUST remain hidden from other non-staff users. Leaving the untouched editor MUST NOT create visible author work. Existing pre-marker never-published packs MUST be conservatively migrated as activated so rollout cannot hide possibly meaningful historical work; the hidden-shell guarantee applies to packs created with the new marker.

#### Scenario [SC-PACK-269]: Untouched new pack does not appear in author catalog

- **GIVEN** verified author U creates a pack shell and opens its editor
- **WHEN** U makes no editor change and leaves
- **THEN** the shell does not appear in U’s unified packs list or drafts filter
- **AND** it does not appear to other non-staff users

#### Scenario [SC-PACK-270]: First meaningful edit activates author draft

- **GIVEN** verified author U has opened an untouched new pack shell
- **WHEN** U saves a metadata change, adds an answer card, or adds a task
- **THEN** the work is quietly persisted with author-facing status `draft`
- **AND** it appears only to U in the unified packs list and drafts filter
- **AND** leaving and reopening restores that draft

### Requirement: Answer card compose uses a dialog

On the pack cards editing surface, creating or editing an answer card MUST happen in a dialog, not in an always-visible inline form above the answer-card list. When compose is allowed, the surface MUST expose an add control above the answer-card list that opens an empty create dialog; when compose is not allowed (`cardsReadOnly` / locked), the add control MUST be hidden. Activating Edit on an answer-card tile MUST open the same dialog prefilled for that card only when compose is allowed. The dialog MUST present the answer content and optional description fields only and MUST NOT show a playing-card preview of the answer. Cancel or successful save MUST close the dialog; persistence and cascade rules for answer cards remain unchanged.

#### Scenario [SC-PACK-256]: Add answer opens dialog above the list

- **GIVEN** a verified editor on the pack cards editing surface with compose allowed
- **WHEN** the editor activates the add-answer control above the answer-card list
- **THEN** a dialog opens for creating an answer card
- **AND** the page does not show a persistent inline answer create/edit form above the list

#### Scenario [SC-PACK-257]: Edit answer opens the same dialog without preview

- **GIVEN** a verified editor viewing editable answer-card tiles on the pack cards editing surface
- **WHEN** the editor activates Edit on an answer-card tile
- **THEN** the same answer dialog opens prefilled with that card’s content and description
- **AND** the dialog does not show a playing-card preview of the answer
- **AND** saving or cancelling closes the dialog without leaving an inline form on the page

### Requirement: Task compose uses a peek-like dialog

On task-set editing surfaces (creator/staff task-set editor and post-publish add-task-set), creating or editing a task MUST happen in a dialog, not in an always-visible inline compose form above the task list. When compose is allowed, the surface MUST expose an add-question control above the task list that opens an empty create dialog; when compose is not allowed (`viewOnly` / `readOnly`), the add control MUST be hidden. Activating Edit on a task tile MUST open the same dialog prefilled for that task only when compose is allowed. Inside the dialog the client MUST present an editable question, a difficulty control rendered as **three interactive difficulty dots** plus a **word-only** difficulty badge (SC-PACK-276 / SC-PACK-280) instead of a standalone numeric-only selector as the primary control, then a **centered** ordered slot row, then below it an answer pool of mini-cards comparable to the shared game peek answer pool (same half-size portrait band, grid up to 4×4 with vertical scroll when needed — not a catalog playing-card tile grid and not flat outline chips as the primary pool chrome). The dialog’s content width MUST be anchored to one row of **four** answer-pool mini-cards plus horizontal padding, with approximately **50 CSS px** extra slack allowed (SC-PACK-279). Empty slots MUST be dashed with no placeholder label text; filled slots MUST show the chosen answer as a mini-card with the thin primary border. Slot fill/clear/add/remove behavior and draft persistence rules remain as today. Successful save MUST close the dialog. The dialog MUST NOT show a Cancel button; dismissing without save MUST still be possible via backdrop click or Escape (SC-PACK-281). The primary Save / Add control MUST use full-width primary unelevated chrome comparable to the game peek submit button (SC-PACK-281). The compose question control font-size MUST NOT be required to match the game peek ×1.5 type (SC-BOARD-54). The **game peek** modal width and difficulty-dot size MUST remain unchanged by this requirement.

#### Scenario [SC-PACK-258]: Add question opens dialog above the task list

- **GIVEN** a verified editor on a task-set editing surface with compose allowed
- **WHEN** the editor activates the add-question control above the task list
- **THEN** a dialog opens for creating a task
- **AND** the page does not show a persistent inline task create/edit form above the list

#### Scenario [SC-PACK-259]: Edit task opens the same dialog

- **GIVEN** a verified editor viewing editable task tiles on a task-set editing surface
- **WHEN** the editor activates Edit on a task tile
- **THEN** the same task dialog opens prefilled with that task’s question, difficulty, and slots
- **AND** saving or dismissing (backdrop / Escape) closes the dialog without leaving an inline form on the page

#### Scenario [SC-PACK-260]: Task dialog matches peek slot and answer-pool layout

- **GIVEN** a verified editor has the task compose dialog open with available answer cards
- **WHEN** the dialog is shown
- **THEN** the question and difficulty header appear above a centered ordered slot row (dots at the left edge; word-only badge horizontally centered)
- **AND** empty slots use dashed chrome without placeholder slot-label text
- **AND** below the slots the answer choices appear as mini-cards comparable to the game peek answer pool (pack task-set portrait aspect ratio at the half-size band)
- **AND** the dialog content width is anchored to one row of four pool mini-cards plus horizontal padding with approximately 50 CSS px slack
- **AND** the dialog MUST NOT use a catalog playing-card tile grid as the answer picker
- **AND** the primary Save / Add control is a full-width primary unelevated button comparable to game peek submit
- **AND** no Cancel button is shown in the dialog actions

### Requirement: Add-task-set does not duplicate live answer cards above compose

On the post-publish add-task-set surface, the client MUST NOT show a separate read-only grid of live answer cards above the task list or above the add-question control. Live answer cards remain available only as the answer pool inside the task compose dialog (and as the answer context for task CSV). Existing add-only rules for non-staff (no editing of live cards or existing sets) remain unchanged.

#### Scenario [SC-PACK-261]: Add-task-set has no top live answer grid

- **GIVEN** a verified non-staff user opens add-task-set for a published pack that has live answer cards
- **WHEN** the page renders
- **THEN** there is no separate read-only live answer-card grid above the task list
- **AND** the user can still fill task slots from live cards inside the task compose dialog

### Requirement: Task CSV stays above the task list outside the dialog

On task-set editing surfaces that expose task CSV import/export, those controls MUST remain on the page above the task list (subject to existing live view-only hide rules) and MUST NOT move into the task compose dialog. The add-question control MAY appear above the CSV frame; both MUST stay outside the dialog and above the task list when compose and CSV are allowed.

#### Scenario [SC-PACK-262]: CSV remains above the task list

- **GIVEN** a verified editor on a task-set editing surface where task CSV is allowed
- **WHEN** the page renders with the task list
- **THEN** the framed task CSV controls appear above the task list
- **AND** opening the task compose dialog does not relocate those CSV controls into the dialog

### Requirement: Task compose allows the same answer card in multiple slots

On task compose surfaces (task compose dialog on task-set editor and add-task-set), filling answer slots MUST allow the same answer card to be selected into any number of slots, including every slot of the task. After a card is placed in one slot, its pool mini-card MUST remain selectable for other empty slots. The client MUST NOT disable that pool card solely because it is already used in a slot, and MUST NOT present a distinct «already used» highlight or consumed-vs-resting state that marks the card as spent (including MUST NOT apply the filled-slot primary border to the pool card). Clicking a filled slot MAY still clear that slot. Persistence and cascade rules for slot `answerCardId` references remain unchanged (multiple slots MAY reference the same card id).

#### Scenario [SC-PACK-263]: Same answer card fills multiple compose slots without used chrome

- **GIVEN** a verified editor has the task compose dialog open with at least one answer card and two or more empty slots
- **WHEN** the editor places that same answer card into more than one slot
- **THEN** each of those slots shows that card as a filled mini-card with the thin primary border
- **AND** the answer-pool card for that card remains available for further empty slots
- **AND** the pool card is not shown in a distinct already-used disabled or highlighted consumed state solely because it appears in a slot

### Requirement: Task compose difficulty uses interactive dots and word badge

In the task compose dialog, difficulty MUST be chosen with three dots matching the pack task-set difficulty indicator (resting: filled count = current difficulty; **all** dots use that level’s single color — green / amber / red for 1 / 2 / 3 — same as pack task-set summary cards). Hovering (or equivalent pointer preview) over the N-th dot MUST preview filled dots `1…N` **all** in that level’s color N; a **click/tap** on the N-th dot MUST set difficulty to N (works without hover on touch). The dialog MUST show a status badge with **only** the difficulty **word** for the current value (лёгкая / средняя / сложная) — **without** a `Сложность:` prefix and not a digit-only or `1 — …` select label. Layout MUST match game peek: **dots at the left edge**, **badge horizontally centered** (not one centered dots+badge cluster). In the **task compose dialog only**, each difficulty dot’s visual diameter MUST be approximately the **same height** as the word difficulty badge (larger hit target than the 6px pack/peek resting dots). The previous primary difficulty dropdown MAY be removed; difficulty MUST remain constrained to 1|2|3. Game peek read-only dots MUST keep their existing size.

#### Scenario [SC-PACK-276]: Compose difficulty dots preview on hover and commit on click

- **GIVEN** a verified editor has the task compose dialog open with difficulty currently 1
- **WHEN** the editor hovers the third difficulty dot
- **THEN** all three dots preview as filled in the hard (red) difficulty color
- **WHEN** the editor clicks the second difficulty dot
- **THEN** the task difficulty becomes 2
- **AND** the badge shows the medium difficulty word only (no `Сложность:` prefix)
- **AND** the badge is horizontally centered in the dialog (not clustered with the dots)
- **AND** the resting dots sit at the left edge of the dialog content
- **AND** the resting dots show two filled amber dots and one empty outline
- **AND** each compose difficulty dot’s visual height approximately matches the word badge height

### Requirement: Compose slots and pool share peek mini-card chrome

Task compose empty slots, filled slots, and the answer pool MUST share the same visual contract as the game peek modal for this change: empty = dashed blank; filled = answer mini-card with thin primary border; pool = mini-cards with pack task-set aspect ratio at the half-size band, at most four columns and four visible rows with vertical scroll when there are more answers. This contract applies to the **task compose dialog**; **task list tiles** show filled slots with the same filled mini-card product sense (SC-PACK-238) and omit empty slots.

#### Scenario [SC-PACK-277]: Compose empty slot has no label; pool scrolls past 4×4

- **GIVEN** a verified editor opens task compose with more than sixteen available answer cards and at least one empty slot
- **WHEN** the dialog is shown
- **THEN** each empty slot shows dashed chrome with no slot-label text
- **AND** the answer pool shows at most four columns and four visible rows without scrolling
- **AND** further answers are reachable by scrolling the pool downward

### Requirement: Task list tile layout matches peek header and filled slots

On every surface that lists tasks as tiles, each task tile MUST present, top to bottom: (1) a header with three difficulty dots at the left edge and a word-only difficulty badge centered horizontally; (2) the task question at approximately **24 CSS px** (game peek question parity); (3) a single horizontal row of **filled** answer mini-cards only, **horizontally centered**, with horizontal scroll when the row overflows and visible air above the actions divider so the row is not flush against the bottom chrome. The tile MUST be portrait (width &lt; height) and use pack-card family resting chrome comparable to pack task-set summary cards. Answer mini-cards on the tile MUST show answer content and, when present, answer description secondary — the same product sense as filled slots in the game peek and task compose dialogs. Edit/Delete stacking rules remain as in the playing-card presentation requirement (outline + icon for tasks).

#### Scenario [SC-PACK-278]: Task tile shows dots, centered badge, question, filled slots with horizontal scroll

- **GIVEN** a task list with a task of difficulty 2 that has three filled slots whose combined mini-card width exceeds the tile content width
- **WHEN** the user views that task tile
- **THEN** two difficulty dots are filled (level color for difficulty 2) at the left of the header
- **AND** the word-only medium difficulty badge is horizontally centered in the header
- **AND** the question text appears below the header at approximately 24 CSS pixels
- **AND** three filled answer mini-cards appear in a horizontally centered row
- **AND** there is visible air between the slots row and the actions divider (or tile bottom when not editable)
- **AND** the slot row scrolls horizontally to reveal overflow without wrapping into a second row as the primary overflow strategy
- **AND** a task with no filled slots omits the slots row (no empty-slot placeholder copy in the tile body)

### Requirement: Task compose dialog is no wider than four answer mini-cards

The task compose dialog’s content width MUST be anchored to one row of **four** answer-pool mini-cards at the shared half-size tile band plus the dialog’s own horizontal padding, and MAY be approximately **50 CSS px** wider than that strict sum (comfort slack). The four-column answer pool MUST remain the width anchor. The game peek modal width MUST NOT be changed by this requirement.

#### Scenario [SC-PACK-279]: Compose dialog width fits four pool mini-cards

- **GIVEN** a verified editor opens the task compose dialog
- **WHEN** the dialog is shown at a desktop viewport
- **THEN** the dialog content width equals approximately four half-size answer mini-cards in one row plus horizontal padding plus about 50 CSS px slack (not the former fixed 360/400)
- **AND** the answer pool still lays out in at most four columns

### Requirement: Compose difficulty dots match badge height for hit targets

In the task compose dialog only, each interactive difficulty dot MUST render at approximately the same visual height as the word difficulty badge so pointer/touch targets are comfortable. Color, fill-count, hover preview, and click-to-commit behavior remain as in the interactive dots requirement. Game peek read-only dots MUST keep their existing smaller size.

#### Scenario [SC-PACK-280]: Compose dots are approximately badge-tall

- **GIVEN** a verified editor has the task compose dialog open
- **WHEN** the difficulty header is shown
- **THEN** each interactive difficulty dot’s visual height is approximately equal to the word badge’s height
- **AND** the game peek modal (when opened separately) still uses its existing smaller read-only dot size

### Requirement: Task compose Save matches peek submit; Cancel omitted

In the task compose dialog, the primary Save / Add control MUST be a **full-width** primary **unelevated** button with slim pack-card action height chrome comparable to the game peek submit button. Labels MUST remain the content save/add copy (not the game peek «Ответить» string). The dialog MUST NOT show a Cancel button. Closing without save MUST still be possible via backdrop click or Escape. The game peek submit control itself MUST remain unchanged.

#### Scenario [SC-PACK-281]: Compose Save is peek-like; Cancel is absent

- **GIVEN** a verified editor has the task compose dialog open
- **WHEN** the dialog actions are shown
- **THEN** a full-width primary unelevated Save / Add button is present with slim action-height chrome comparable to game peek submit
- **AND** no Cancel button is present in the dialog actions
- **AND** dismissing the dialog via backdrop or Escape closes it without leaving an inline form on the page

### Requirement: Answer list tile layout matches pack-card portrait family

On every surface that lists answer cards as tiles, each answer tile MUST use portrait pack-card resting size comparable to pack task-set summary cards (approximately 156 CSS px wide, min-height approximately 206). When the card has a non-empty description, content MUST be pinned toward the top of the body and description toward the bottom. When description is empty, content MUST be centered in the body. Content type MUST match the task list question / game peek question scale (approximately 24 CSS px); description MUST be muted smaller type. Editable tiles MUST use outline+icon Edit/Delete as in the playing-card presentation requirement, with Edit labeled by the short shared edit copy. Peek/compose answer mini-cards are out of scope for this requirement.

#### Scenario [SC-PACK-282]: Answer tile content top / description bottom or centered alone

- **GIVEN** a list with one answer card that has a description and one answer card without description
- **WHEN** the user views those tiles
- **THEN** both tiles share the same portrait resting size (approximately 156×206 pack-card family)
- **AND** the card with description shows content near the top of the body and description near the bottom
- **AND** the card without description shows content centered in the body
- **AND** neither card uses a horizontal content|description splitter or the former 150/300 dual widths

### Requirement: Answer list content type and tile Edit copy parity

On answer **list** tiles, primary content type MUST be approximately **24 CSS px** — the same product scale as the task list question and game peek question. Description remains muted smaller type. On editable **task** and **answer** list tiles, the Edit button MUST keep its outline + icon chrome and MUST use the short shared edit label («Редактировать» / `content.edit`). Longer compose titles («Изменить вопрос» / «Изменить карточку») MAY remain on dialog headers only.

#### Scenario [SC-PACK-283]: Answer content is 24px; tile Edit says Редактировать

- **GIVEN** editable task and answer list tiles and an answer card with visible content text
- **WHEN** the user views those tiles
- **THEN** the answer content type is approximately 24 CSS pixels (parity with the task list question)
- **AND** both tiles’ Edit buttons show the short «Редактировать» label with an edit icon
- **AND** the Edit buttons MUST NOT show «Изменить вопрос» or «Изменить карточку» as their labels

### Requirement: Add-task-set persists an author draft on any change before moderation

On the post-publish add-task-set surface, any author edit that changes the in-progress task set (add/remove/edit a task or slot binding, including incomplete content) MUST quietly persist a **never-live** working draft for that author. Persist MUST succeed even when submit minima are not met (fewer than two tasks and/or empty slots). Submit for moderation MUST continue to enforce existing minima and filled-slot rules. Leaving the page without Submit MUST NOT discard that draft. Reloading add-task-set or returning later MUST restore the retained tasks and slots. The draft MUST appear to the set author as author-facing **draft** with the same never-live ghost visibility rules as after Cancel (live pack set list + unified packs drafts filter for that author only). Other users and staff on live MUST NOT see that never-live draft row. Staff moderation queue MUST NOT list a not-yet-submitted draft. At most one never-live add-task-set cycle per author per pack MUST be retained (same exclusivity as today).

#### Scenario [SC-PACK-264]: Incomplete add-task-set change persists as draft

- **GIVEN** a verified author on add-task-set for in-catalog pack P with no open pending/needs_revision task_set request of their own
- **WHEN** the author adds or changes at least one task (even with empty slots or fewer than two tasks)
- **THEN** the system persists that content as the author’s never-live draft
- **AND** author-facing status for that work is draft
- **AND** Submit remains disabled until existing minima and filled slots are met

#### Scenario [SC-PACK-265]: Leave without Submit restores the same draft

- **GIVEN** author U has a persisted never-live add-task-set draft on pack P that was never submitted (or was Cancelled back to draft)
- **WHEN** U leaves the add-task-set page and later opens add-task-set Edit for P again
- **THEN** the draft includes the same task questions and slot references that were last persisted
- **AND** the draft MUST NOT be an empty task-set list solely because no open pending request exists

#### Scenario [SC-PACK-268]: Author-only drafts filter and never-live draft row

- **GIVEN** author U has a never-live add-task-set draft on in-catalog pack P and viewer V ≠ U
- **WHEN** U opens the unified packs list with the drafts filter and the live pack task-set list
- **THEN** U can reach that draft (list draft mark and/or never-live set row with draft status)
- **AND WHEN** V opens the same list/live surfaces
- **THEN** V MUST NOT see U’s never-live draft row or treat P as draft solely because of U’s work

### Requirement: Author may delete never-published work from its edit surface

While an author-owned pack or task set has never been published, its edit surface MUST expose a delete control at the top regardless of whether its moderation status is `draft`, `pending`, or `needs_revision`. The pack editor (`GET /api/content/packs/:id/draft`) and add-task-set (`GET /api/content/packs/:id/add-task-set`) payloads MUST return authoritative `canHardDelete` for the current target, and the existing pack-delete / add-task-set-discard endpoints MUST enforce the same condition rather than trusting client status. Confirming delete MUST remove that never-published entity, its moderation request/messages and retained revision payload so it disappears from the author list/ghost rows and from the staff queue. For add-task-set, the target is the current author’s single retained never-live cycle; if its retained payload contains multiple never-live sets, delete removes that cycle’s never-live sets together. Deleting a never-live task-set cycle MUST NOT remove its published parent pack or any published sibling task sets. Once the target pack or task set has been published at least once, hard delete MUST NOT be available during later draft/pending/needs_revision edits; the last approved live version remains until a later approval replaces it.

#### Scenario [SC-PACK-266]: Top delete removes never-live draft

- **GIVEN** author U has a never-live add-task-set draft on pack P and is on the add-task-set page
- **WHEN** U activates the top delete-draft control and confirms
- **THEN** the never-live draft is removed
- **AND** U no longer sees that draft ghost/row
- **AND** opening add-task-set again starts from an empty set (no restored prior draft)

#### Scenario [SC-PACK-274]: Author deletes never-published work from moderation

- **GIVEN** author U has either a never-published pack or a never-live task-set cycle with status `pending` or `needs_revision`
- **AND** the editor payload reports `canHardDelete=true`
- **WHEN** U confirms delete from the top of its edit surface
- **THEN** the target entity/cycle, retained payload and moderation request are removed
- **AND** moderation messages belonging to that request are removed
- **AND** the request no longer appears in the staff queue
- **AND IF** the target is a task-set cycle on a published parent pack
- **THEN** that parent pack and its existing published sibling task sets are unchanged

#### Scenario [SC-PACK-275]: Previously published work cannot be hard-deleted

- **GIVEN** a pack or task set has been published at least once and now has author draft, pending, or needs-revision edits
- **WHEN** the author opens its edit surface
- **THEN** hard delete of that pack or task set is unavailable
- **AND** the server reports `canHardDelete=false` and rejects a direct hard-delete attempt
- **AND** other users continue to see the last approved live version until new changes are approved

### Requirement: Cancelling never-live moderation returns the work to draft

When staff or the set author cancels an open never-live add-task-set moderation request that has not been approved into live, the retained payload MUST remain available as author-facing **draft** (same restore/ghost rules as SC-PACK-196/197 and the pre-submit draft requirement). The author MUST be able to amend, re-submit, or delete that draft.

#### Scenario [SC-PACK-267]: Cancel never-live open request yields draft again

- **GIVEN** author U submitted a never-live add-task-set on pack P and the request is pending or needs_revision
- **WHEN** U or staff (after take) cancels that request
- **THEN** U sees the work as draft (never-live ghost / drafts filter)
- **AND** GET add-task-set restores the retained tasks and slots
- **AND** the staff open queue no longer lists that request

### Requirement: Pack card grids sit on a translucent underlay

Wherever the client shows a wrapping row of pack-related cards via the shared pack card grid chrome (catalog packs, answer cards, task-set summaries, tasks — and the same shared grid used on maps list and lobby room lists), that card block MUST sit on a translucent underlay between the page background and the cards. The underlay MUST soften the artwork enough that card labels, badges, and actions remain readable in both light and dark themes (product sense roughly three-quarters opaque: light `rgba(255, 255, 255, 0.78)`; dark `rgba(18, 18, 18, 0.78)`; modest pad ~`0.75rem` and radius ~`8px` on the grid wrapper). Implementation sense: paint underlay CSS on the **layout** class `.pack-card-grid` only (already separated from the shared token selector `.pack-card-grid, .peek-chrome`). The underlay MUST apply to that shared pack card wrapping grid only — MUST NOT paint the same underlay on peek answer-pool / peek-slot / `.peek-chrome` that shares pack-card resting tokens but is not a list card grid. The underlay MUST NOT replace shared pack-card resting surface tokens on the tiles themselves (`--pack-card-bg` and siblings stay on tiles). Empty states without a card grid MAY omit the underlay.

#### Scenario [SC-PACK-285]: Card grid underlay keeps tiles readable over the background

- **GIVEN** an authenticated user on a surface with at least one visible shared pack card grid and an active app page background
- **WHEN** the user views the grid in light theme
- **THEN** a translucent underlay appears behind the card block (between artwork and cards)
- **AND** tile text and controls remain readable against the underlay
- **AND WHEN** the user switches to dark theme
- **THEN** the underlay uses a dark-theme translucent surface and tiles remain readable
- **AND** individual card resting chrome continues to use the shared pack-card surface tokens
