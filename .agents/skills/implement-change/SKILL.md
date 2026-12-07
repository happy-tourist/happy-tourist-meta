---
name: implement-change
description: >-
  Orchestrates full implementation of an active OpenSpec change: apply task
  blocks via subagents, then align-server → align-client (постановка via
  *-align-code), verify-server → verify-client (compliance via *-verify-code),
  optional verify-mock (only if a mock is attached and the change is
  mock-driven), check-changes, and commit. Use when the user asks to
  implement-change, fully implement an active change, or run apply → align →
  verify → [mock] → check → commit end-to-end without pausing for review.
---

# Implement Change — apply → align (server→client) → verify (server→client) → [mock] → check → commit

Оркестратор полного цикла по **активному** OpenSpec change. Parent **не** пишет runtime-код сам: делегирует шаги субагентам и гонит пайплайн до конца.

Standalone [`align-code`](../align-code/SKILL.md) — отдельный оркестратор (тоже server→client). Здесь оси **разведены** на фазы align/verify, а пакеты — на **отдельные** субагенты: сначала server, потом client.

## Когда применять

- Пользователь запускает `implement-change` / просит полностью реализовать активный change
- Нужен end-to-end: apply tasks → align → verify → (verify-mock **если** макет прикреплён и change про макет) → check-changes → commit без промежуточного review

Не подменять одиночный `openspec-apply-change`, если пользователь явно хочет только apply.

После прерывания продолжение — снова запустить этот скилл (`implement-change`): он читает `.implement-change-state.yaml` и резюмирует с сохранённой фазы (не начинать apply с нуля без нужды).

## Жёсткое правило прерывания

**Прервать можно ТОЛЬКО если есть задачи которые невозможно выполнить без решения человека.**

Не останавливаться ради:

- «лучше спросить» / «на всякий случай подтвердить»
- мелкой неоднозначности, если есть разумный default из spec/design/skills
- желания показать промежуточный отчёт и ждать OK
- удобства parent-агента
- пропуска verify-mock, когда нет прикреплённого макета **или** change не про реализацию макета → `SKIPPED` (см. gate фазы mock), пайплайн **продолжается**

Останавливаться только когда без выбора человека нельзя продолжить, например: нет/несколько active change без однозначного контекста; секрет/credential, которого нет в env; конфликт требований без default в артефактах; git/auth blocker у `commit`, который нельзя обойти без человека.

При таком стопе — записать state (ниже), кратко: что блокирует, какие варианты, что уже сделано; после решения человека — снова `implement-change` (resume по state). Не продолжать следующие фазы пайплайна.

## State-файл (для resume)

Путь: `openspec/changes/<name>/.implement-change-state.yaml` (от корня meta).

Писать/обновлять **в начале** (после выбора change), **после каждого** завершённого apply-блока и фазы align-server/align-client/verify-server/verify-client/mock/check-server/check-client/commit, и **при** `HUMAN_BLOCKER`.

```yaml
change: <name>
phase: apply | align-server | align-client | verify-server | verify-client | mock | check-server | check-client | commit | done
apply_block: "<N-or-null>"   # текущий/следующий блок при phase=apply; иначе null
blocker: null | "<short reason>"
updated: "<ISO-8601>"
```

- После успешного блока apply с ещё pending → `phase: apply`, `apply_block` = следующий pending.
- После всего apply → `phase: align-server`, `apply_block: null`.
- После align-server → `phase: align-client`.
- После align-client → `phase: verify-server`.
- После verify-server → `phase: verify-client`.
- После verify-client → если gate verify-mock (ниже) проходит → `phase: mock`, иначе сразу `phase: check-server` (в отчёте Verify-mock: SKIPPED).
- После mock → `phase: check-server`.
- После check-server → `phase: check-client`; после check-client → `phase: commit`; после commit → `phase: done`, `blocker: null`.
- При стопе → оставить текущую `phase` / `apply_block`, заполнить `blocker`.

**Legacy state:** `phase: align` → `align-server`; `phase: verify` → `verify-server`; `phase: check` → `check-server`.

Не коммитить обязательность этого файла в продуктовый смысл change — это оркестраторский маркер; если попадёт в commit meta вместе с tasks — допустимо.

## Делегируемые скиллы (обязательно прочитать перед фазой)

| Фаза | Skill |
|------|--------|
| 1. Apply | [`.agents/skills/openspec-apply-change/SKILL.md`](../openspec-apply-change/SKILL.md) |
| 2. Align server | [`server-align-code`](../server/server-align-code/SKILL.md) (только постановка; **не** полный `align-code`) |
| 3. Align client | [`client-align-code`](../client/client-align-code/SKILL.md) (только постановка) |
| 4. Verify server | [`server-verify-code`](../server/server-verify-code/SKILL.md) (compliance / tooling) |
| 5. Verify client | [`client-verify-code`](../client/client-verify-code/SKILL.md) (compliance / tooling) |
| 6. Mock | [`.agents/skills/verify-mock/SKILL.md`](../verify-mock/SKILL.md) — **только** если gate (ниже) |
| 7. Check server | [`check-changes`](../check-changes/SKILL.md) со scope **только server** |
| 8. Check client | [`check-changes`](../check-changes/SKILL.md) со scope **только client** |
| 9. Commit | [`.agents/skills/commit/SKILL.md`](../commit/SKILL.md) |

Правила apply/align/verify/mock/check/commit живут в дочерних скиллах. Здесь — оркестрация, субагенты и override паузы. Порядок пакетов **фиксирован**: server → client.

## Вход / выбор change

Как в `openspec-apply-change`:

1. Имя от пользователя, иначе из контекста диалога.
2. Иначе `openspec list --json` — автовыбор, если ровно **один** active change.
3. Иначе при 0 или >1 без однозначности — **прервать** (нужно решение человека).

Объявить: `Using change: <name>`.

Пути runtime — через [`docs/projects-map.md`](../../../docs/projects-map.md) (+ local YAML).

## Workflow

```
Implement-Change Progress:
- [ ] 1. Select active change + read openspec-apply-change
- [ ] 2. Status + apply instructions + contextFiles (parent)
- [ ] 3. Apply: каждый блок tasks.md → отдельный субагент
- [ ] 4. Align-server → субагент (только server-align-code) (+ «Добавь и поправь…»)
- [ ] 5. Align-client → субагент (только client-align-code) (+ «Добавь и поправь…»)
- [ ] 6. Verify-server → субагент (только server-verify-code) (+ «Добавь и поправь…»)
- [ ] 7. Verify-client → субагент (только client-verify-code) (+ «Добавь и поправь…»)
- [ ] 8. Verify-mock → только если gate OK; иначе SKIPPED → check-server
- [ ] 9. Check-server → субагент (check-changes, только server) (+ «Добавь и поправь…»)
- [ ] 10. Check-client → субагент (check-changes, только client) (+ «Добавь и поправь…»)
- [ ] 11. Commit → отдельный субагент
- [ ] 12. Short final report
```

### Gate: когда запускать verify-mock

Parent **перед** фазой mock решает **оба** условия (AND). Если любое ложно — **не** запускать субагента verify-mock; сразу `phase: check-server`; в итоге `Verify-mock: SKIPPED (<причина>)`.

| # | Условие | Как понять |
|---|---------|------------|
| G1 | **Макет прикреплён** | В диалоге/сессии есть изображение макета (вложение, `file_attachments`, путь в `assets/…`, явно переданный path) **или** рядом с change лежит файл макета, на который ссылаются артефакты. Одних слов «как на макете» в proposal **без** файла/вложения **недостаточно**. |
| G2 | **Change про реализацию макета** | В proposal/design/tasks есть Visual Spec / «макет» / prepare-mock extract / chrome по скрину как **цель реализации** (редизайн карточек по макету и т.п.). Чисто логический/server/API change без UI-макета → G2 = false. |

Примеры:

- redesign UI по скрину + скрин в чате → **запускать**
- redesign UI по скрину, но скрин только «упоминается», файла нет → **SKIPPED: no mock attached**
- server-only / auth без макета → **SKIPPED: change not mock-driven**
- Visual Spec в design есть, но исходного изображения нет → **SKIPPED: no mock attached** (verify-mock без картинки не гонять; Visual Spec покрывает align)

### 1–2. Подготовка (parent)

1. Прочитать `openspec-apply-change` целиком.
2. `openspec status --change "<name>" --json`
3. `openspec instructions apply --change "<name>" --json`
4. Прочитать все `contextFiles`.
5. Если `state: "blocked"` (нет артефактов) — **прервать** (нужен человек / continue-change).
6. Если `state: "all_done"` и незавершённых задач нет — пропустить фазу 3, сразу 4→…→11.
7. Показать кратко: schema, progress N/M, список блоков tasks.

**Override паузы apply:** пункты «Pause if unclear / ask / wait» из apply-скилла **не** действуют в этом оркестраторе, кроме правила прерывания выше. Субагенты apply должны доводить блок до конца или вернуть явный human-blocker.

### 3. Apply — блоки tasks в субагентах

**Блок** = секция `## N. …` в `tasks.md` (и все её `- [ ]` / `- [x]` пункты). Порядок — как в файле.

Для каждого блока, где есть незавершённые `- [ ]`:

1. Запустить **отдельный** субагент (`generalPurpose`, дождаться завершения).
2. В prompt субагента обязательно:
   - прочитать и следовать `openspec-apply-change`;
   - change name, schema, пути `contextFiles`, projects-map;
   - **только этот блок** (номер + заголовок + полный список пунктов блока);
   - реализовать все pending пункты; отмечать `- [x]` сразу после каждого;
   - держать изменения минимальными и в scope блока;
   - **не** спрашивать пользователя; при невозможности без человека — вернуть `HUMAN_BLOCKER: …` и остановиться;
   - в ответе parent: что сделано, какие checkbox обновлены, `HUMAN_BLOCKER` или `OK`.
3. Блоки запускать **последовательно** (следующий после завершения предыдущего) — типичные зависимости server→client→meta.
4. Если субагент вернул `HUMAN_BLOCKER` — **прервать** весь пайплайн (не align/verify/mock/check/commit).
5. После всех блоков — `openspec instructions apply --change "<name>" --json` (или status): если остались pending без blocker — один retry-проход по оставшимся; иначе продолжить.

Parent **не** реализует задачи сам, кроме микро-фикса checkbox/пути, если субагент явно попросил и это не код продукта.

### 4–5. Align (отдельный субагент на пакет; server → client)

Порядок **фиксирован**: сначала **align-server**, затем **align-client**. **Не** сливать client и server в один субагент. **Не** запускать параллельно.

Для каждой фазы:

1. Выполнить **только** соответствующий скилл:
   - align-server → [`server-align-code`](../server/server-align-code/SKILL.md)
   - align-client → [`client-align-code`](../client/client-align-code/SKILL.md)
   (постановка / реактивные петли / async-гонки / overlays) — **не** вызывать полный [`align-code`](../align-code/SKILL.md) и **не** гонять `*-verify-code` здесь; **не** трогать другой пакет.
2. Затем **в том же субагенте** выполнить промпт дословно:

   > Добавь и поправь что считаешь нужным

   То есть по отчёту align — внести правки в runtime/docs/skills, которые субагент считает нужными; не ждать подтверждения.
3. Вернуть parent краткий итог: findings + что поправлено, или `HUMAN_BLOCKER`. Обновить state → следующая фаза.
4. Client-фазе передать краткий итог server-align.

### 6–7. Verify (отдельный субагент на пакет; server → client)

Только **после** обеих align-фаз. Порядок **фиксирован**: сначала **verify-server**, затем **verify-client**. **Не** сливать client и server в один субагент. **Не** запускать параллельно.

Для каждой фазы:

1. Выполнить **только** соответствующий скилл:
   - verify-server → [`server-verify-code`](../server/server-verify-code/SKILL.md)
   - verify-client → [`client-verify-code`](../client/client-verify-code/SKILL.md)
   (compliance / lint / typecheck / tests / conventions) — **не** вызывать полный `align-code` и **не** повторять `*-align-code` здесь; **не** трогать другой пакет.
2. Затем **в том же субагенте** выполнить промпт дословно:

   > Добавь и поправь что считаешь нужным

3. Вернуть parent краткий итог: violations/warnings + что поправлено, или `HUMAN_BLOCKER`. Обновить state → следующая фаза.
4. Client-фазе передать краткий итог server-verify.

### 8. Verify-mock (отдельный субагент) — условно

**Сначала gate G1∧G2** (см. выше). Если не проходит — не вызывать субагента; прогресс одной строкой `Verify-mock: SKIPPED (…)`; далее check-server.

Если gate OK — один субагент:

1. Прочитать и выполнить [`verify-mock`](../verify-mock/SKILL.md) для этого change.
2. **Обязательно дать макет субагенту**, не надеясь что он сам найдёт вложение из прошлого чата:
   - в prompt: абсолютные пути ко всем кадрам (light/dark), change name, surfaces из Scope/Visual Spec;
   - при вызове Task: **`file_attachments`** = те же пути к изображениям (чтобы vision реально прочитал макет);
   - если макет только в Cursor assets / `openspec/changes/<name>/` / dialog — скопировать/указать **существующий** файл path, не «описание скрина словами».
3. Затем **в том же субагенте** выполнить промпт дословно:

   > Добавь и поправь что считаешь нужным

   То есть по отчёту Violations / Warnings / Recommendations — внести правки в client UI/i18n/styles (и skills notes при нужде), которые субагент считает нужными; не ждать подтверждения. Violations — в приоритете.
4. Вернуть parent краткий итог: сводка tier’ов + что поправлено, или `HUMAN_BLOCKER`. (Если субагент всё же не нашёл/не прочитал файл — `SKIPPED: no mock`; не стоп пайплайна.)

Parent **не** запускает verify-mock с пустым набором путей/attachments при прошедшем G1 — G1 подразумевает, что path уже известен и его надо пробросить.

### 9–10. Check-changes (отдельный субагент на пакет; server → client)

Порядок **фиксирован**: сначала **check-server**, затем **check-client**. **Не** сливать в один субагент. **Не** запускать параллельно.

Для каждой фазы:

1. Прочитать и выполнить [`check-changes`](../check-changes/SKILL.md) со scope:
   - check-server → **только server**
   - check-client → **только client**
2. Затем **в том же субагенте** выполнить промпт дословно:

   > Добавь и поправь что считаешь нужным

   То есть добавить/обновить skills, maps, docs, AGENTS по своим же рекомендациям; не ждать подтверждения.
3. Вернуть parent краткий итог или `HUMAN_BLOCKER`. Обновить state → следующая фаза.
4. Client-фазе передать краткий итог check-server.

Override «только анализ» у align / verify / verify-mock / check-changes: в рамках **этого** оркестратора субагент после отчёта **обязан** применить разумные правки по промпту выше (кроме случаев, когда фаза mock **не запускалась** по gate или субагент вернул `SKIPPED: no mock`). Не трогать секреты и не расширять scope за пределы findings.

### 11. Commit (отдельный субагент)

Один субагент: прочитать и выполнить [`commit`](../commit/SKILL.md) целиком (stage → commit → push по dirty-репо экосистемы).

Если commit/push требует решения человека (чужая ветка, секреты в diff, auth rejected) — `HUMAN_BLOCKER`, прервать.

### 12. Финальный отчёт (parent)

Кратко на русском:

```markdown
# Implement Change — итог

**Change:** <name>
**Apply:** N/M tasks · блоки: …
**Align-server:** OK | HUMAN_BLOCKER | skipped
**Align-client:** OK | HUMAN_BLOCKER | skipped
**Verify-server:** OK | HUMAN_BLOCKER | skipped
**Verify-client:** OK | HUMAN_BLOCKER | skipped
**Verify-mock:** OK | SKIPPED (no mock attached) | SKIPPED (change not mock-driven) | SKIPPED (no mock) | HUMAN_BLOCKER | skipped
**Check-server:** OK | HUMAN_BLOCKER | skipped
**Check-client:** OK | HUMAN_BLOCKER | skipped
**Commit:** OK | HUMAN_BLOCKER | skipped
**Stopped:** нет | <причина только human-blocker>
**Resume:** снова `implement-change` (если Stopped ≠ нет; читает state)
```

## Субагенты — общие правила

- Каждый шаг 3–11 — **новый** субагент; не смешивать фазы в одном. Шаг 8 (mock) пропускается целиком, если gate G1∧G2 ложен.
- **Не** сливать align и verify в один субагент.
- **Не** сливать server и client в один субагент на фазах align / verify / check; порядок **server → client**, без параллели.
- Передавать полный контекст: change name, абсолютные/map-пути meta/client/server, что уже сделано в предыдущих фазах (кратко); для mock — **абсолютные пути + `file_attachments`** на изображения (фаза mock), не только текстовое упоминание макета.
- `run_in_background: false` — ждать результат перед следующей фазой.
- Не резюмировать длинно вывод субагента пользователю между фазами — только прогресс одной строкой, затем следующая фаза.

## Не делать

- Не сливать align и verify в один субагент / один вызов полного `align-code` внутри этого оркестратора.
- Не сливать server и client align/verify/check в один субагент и не гонять их параллельно.
- Не пропускать align-server / align-client / verify-server / verify-client / check-server / check-client / commit «чтобы быстрее».
- Не запускать verify-mock «на всякий случай», если нет прикреплённого макета или change не про реализацию макета (gate G1∧G2).
- Не запускать commit, если apply остановился на `HUMAN_BLOCKER`.
- Не архивировать change и не создавать PR в этом скилле.
- Не ослаблять safety `commit` (force, amend, секреты).
