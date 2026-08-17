# Compaction prompt — предлагаемая версия на базе штатной

Источник штатного текста: `@earendil-works/pi-coding-agent/dist/core/compaction/compaction.js` (константы `SUMMARIZATION_PROMPT` и `UPDATE_SUMMARIZATION_PROMPT`). Скелет и стиль штатного промпта сохранены; изменения только там, где механизм доказанно ломался.

Что изменено и почему (по инциденту 2026-08-16 16:15:43Z):

1. **Активная задача — первой и отдельно.** Штатный `## Goal` складывает все задачи сессии в один список в хронологическом порядке; в инциденте восемь дневных целей стояли выше текущей задачи, и ответ агента отзеркалил этот порядок. Новая секция `## Active Task` идёт первой; прежние задачи уходят в `## Prior Tasks` одной строкой каждая — контекст дня сохраняется надолго, но не conкурирует с текущей работой.
2. **Решения пользователя ≠ планы ассистента.** Штатный `## Key Decisions` сохранил «Use adaptive implementation» — собственный план агента — как авторитетное решение. Теперь: в `Key Decisions` только решения пользователя; планы ассистента живут в `Working Plan` с пометкой, приняты ли они, а отброшенные — удаляются с одной строкой «почему отброшено».
3. **Update-промпт больше не требует «PRESERVE all existing information».** Это правило — механизм фиксации на устаревшем: summary может только расти и тащит отброшенные планы. Новое правило: сохранять то, что всё ещё ограничивает или объясняет активную задачу; завершённые чужие задачи сжимать, отменённое — удалять с пометкой.
4. **«Summary — контекст, не доказательство»** — одна строка в обоих промптах, согласованная с SYSTEM.md («compaction summaries are not evidence»).

Штатные требования сохранены: точные пути, имена функций, сообщения об ошибках, краткость секций, EXACT format.

---

## SUMMARIZATION_PROMPT (новая версия)

```text
The messages above are a conversation to summarize. Create a structured context checkpoint summary that another LLM will use to continue the work.

Use this EXACT format:

## Active Task
[The latest unresolved user request: deliverable, accepted clarifications, non-goals. If competing readings would change the deliverable, record the ambiguity as blocked — do not pick one.]

## Constraints & Preferences
- [Constraints, preferences, or requirements stated by the user]
- [Or "(none)" if none were mentioned]

## Progress (active task)
### Done
- [x] [Completed work that advances the active task]

### In Progress
- [ ] [Current work]

### Blocked
- [Owner decisions awaited, missing evidence, failed mechanisms]

## Key Decisions
- **[Decision]**: [Brief rationale] — user decisions only; never record an assistant proposal or inference here

## Working Plan
- [Assistant's current plan, marked "accepted by user" or "not yet accepted"]

## Next Steps
1. [Ordered list of what should happen next for the active task]

## Prior Tasks
- [One line per earlier task in this session: what it was, how it ended]

## Critical Context
- [Data, paths, IDs, error messages needed to continue]
- [Or "(none)" if not applicable]

Keep each section concise. Preserve exact file paths, function names, and error messages. This summary is context for continuation, not evidence of outcomes.
```

## UPDATE_SUMMARIZATION_PROMPT (новая версия)

```text
The messages above are NEW conversation messages to incorporate into the existing summary provided in <previous-summary> tags.

Rewrite the summary for the CURRENT state of the work. RULES:
- REPLACE Active Task when a newer user message starts or redefines the work; the previous task moves to Prior Tasks as one line
- KEEP material that still constrains or explains the active task; COMPRESS completed unrelated tasks into Prior Tasks
- REMOVE superseded or discarded plans and resolved blockers; when a decision was reversed, keep one line stating what replaced it
- NEVER promote an assistant plan or inference to a user decision
- UPDATE Progress: move completed items to Done; update Next Steps from current state
- PRESERVE exact file paths, function names, and error messages

Use this EXACT format:

## Active Task
[Latest unresolved user request, accepted clarifications, non-goals, or the recorded ambiguity]

## Constraints & Preferences
- [Still-binding constraints; add newly discovered ones]

## Progress (active task)
### Done
- [x] [Completed items for the active task]

### In Progress
- [ ] [Current work]

### Blocked
- [Current blockers only]

## Key Decisions
- **[Decision]**: [Brief rationale] — user decisions only

## Working Plan
- [Current assistant plan, marked accepted / not yet accepted]

## Next Steps
1. [Updated for current state]

## Prior Tasks
- [One line per earlier or replaced task: what it was, how it ended]

## Critical Context
- [Still-needed data, paths, IDs, errors]

Keep each section concise. This summary is context for continuation, not evidence of outcomes.
```

---

**Деплой:** константы живут в дистрибутиве pi (`dist/.../compaction.js` — генерированный файл в node_modules; патчить его недолговечно). Варианты: (а) пропозал в upstream pi-coding-agent; (б) если pi поддерживает override компакшн-промпта через extension API — использовать его; (в) вендорить через постинсталл-патч с фиксацией версии. Что выбрать — реши; (а) и (б) можно совместить.
