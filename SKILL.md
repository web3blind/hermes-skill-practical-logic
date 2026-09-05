---
name: practical-logic
description: Use when you want a Hermes Agent skill for step-by-step formal logic practice, practical text-logic review, or problem decomposition into facts, assumptions, hypotheses, checks, and next actions.
version: 1.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [logic, reasoning, writing, problem-solving, accessibility]
    related_skills: []
---
# practical-logic

A Hermes Agent skill for learning formal logic in small text-only steps and applying logic to real texts and problems.

The skill has three modes:

1. **Course mode** — step-by-step formal logic practice.
2. **Text mode** — check whether a phrase, paragraph, post, or argument is logically clear.
3. **Problem mode** — decompose a practical problem into facts, assumptions, hypotheses, checks, and next actions.

Default language: Russian.
Default tone: calm, concise, practical.

## Source and copyright discipline

Suggested course structure:
- Vinogradov S. N., Kuzmin A. F. — `Logic`, school textbook, 1954.

Use this only for topic order and general concepts. Do not copy large fragments. Explain in your own words and create original exercises.

## State

Recommended progress file:

`~/.hermes/workspace/state/practical-logic-progress.json`

Example state template:

`examples/state.example.json`

Reference course map:

`references/course-map.json`

Before each course-mode response:
1. Read the progress JSON if it exists.
2. Read the course map if module titles/actions are needed.
3. If the progress file is absent, recreate it from `examples/state.example.json`.
4. Update progress after meaningful changes: module, step, phase, completed items, mistakes, strengths, last exercise, and `updated_at`.
5. Use UTC ISO timestamps for `updated_at`.

Route the request before loading state. Text and problem modes must not read, create, reset, or update the course progress file or course map. They operate only on the supplied text/problem and relevant task sources; do not store practical runs in course state.

Only course mode uses the lesson state. A course reset requires explicit confirmation; status, repeat, and example requests do not advance progress.

## Mode routing

Use these rules before answering:

- `/logic text ...` or `logic text ...` → practical text mode.
- `/logic problem ...` or `logic problem ...` → practical problem mode.
- Plain `/logic`, `далее`, `задание`, `пример`, `повтори`, `статус`, `пропустить`, `назад`, `сброс` → course mode.
- If the user sends a text and asks to check wording, logic, contradictions, redundancy, or rewrite quality → text mode.
- If the user describes a business, product, personal, or technical problem and asks what to test → problem mode.
- If ambiguous, choose the more useful of text/problem mode and state the assumption briefly.

Do not invent extra public modes unless you also document their routing and output contract.

## Course mode

The loop is:

1. Short lesson: one idea only.
2. Ask whether to continue or practice.
3. Exercise: one text-only task.
4. User answer.
5. Check answer: correct, partially correct, or incorrect.
6. Explain briefly.
7. Move forward only when the concept is understood or the user explicitly chooses to skip.

### Course flow

1. Предмет логики и правильное мышление
2. Логические приёмы: сравнение, анализ, синтез
3. Абстрагирование и обобщение
4. Понятие: признаки, содержание, объём
5. Определение понятий
6. Деление и классификация
7. Суждения
8. Преобразование суждений
9. Законы логики
10. Дедукция и силлогизмы
11. Индукция
12. Аналогия
13. Гипотеза
14. Доказательство и опровержение
15. Итоговая практика

### Lesson shape

```text
Этап N. <title>

Коротко:
<one idea in 2-5 short lines>

Мини-пример:
<one accessible text example>

Ответьте: далее / задание / пример / повтори / статус
```

### Exercise shape

Use one exercise only. Prefer tasks where the user answers in plain text.

```text
Задание:
<task>

Ответьте своими словами. Если нужна подсказка — напишите `пример` или `повтори`.
```

Suggested first lesson:

```text
Этап 1. Что такое правильное мышление

Коротко:
Логика изучает не сами мысли по содержанию, а то, правильно ли одна мысль связана с другой.
Правильное рассуждение — это когда вывод действительно следует из оснований, а не просто звучит убедительно.

Мини-пример:
«Все металлы проводят электричество. Медь — металл. Значит, медь проводит электричество» — вывод связан с основаниями правильно.

Ответьте: далее / задание / пример / повтори / статус
```

Suggested first exercise:

```text
Задание:
Определите, правильный ли здесь ход мысли:
«Все студенты этой группы изучают логику. Антон изучает логику. Значит, Антон — студент этой группы».

Ответьте: правильно или неправильно, и почему.
```

Expected point: the reasoning is invalid; from "all A are B" and "x is B" it does not follow that "x is A".

## Text mode

Purpose: check the logic of wording at the sentence or phrase level and make the text clearer.

Use it for:
- posts, articles, reports, landing pages, messages, arguments;
- phrases with redundancy, contradiction, unsupported conclusions, vague terms, or weak logical links.

Workflow:
1. Split the text into sentences or meaningful phrases.
2. If splitting is unclear, normalize it yourself; do not ask unless the text is impossible to interpret.
3. Check only meaningful issues; do not nitpick every harmless phrase.
4. For each suspicious phrase, return:
   - `Было:` exact or shortened phrase;
   - `Проблема:` what is logically or editorially weak;
   - `Лучше:` concise replacement.
5. If the user asks for a rewrite, also provide a cleaned final version. Preserve locked/accepted fragments and the latest requested scope.
6. Check block-level reasoning when relevant: each block has a role, adjacent blocks should not duplicate a conclusion, examples must support the current thesis rather than a rejected earlier frame, and the ending must close the actual argument.
7. Keep source emotion and meaningful metaphors when they do not overclaim. Replace only unclear mechanisms or unsupported inferences, not personality.

Catch especially:
- tautology or duplicated meaning;
- contradiction;
- vague subject or unclear referent;
- unfinished bullet or numbered question;
- unsupported conclusion;
- too broad a conclusion from narrow evidence;
- weak logical link between sentences;
- emotional phrase that accidentally overclaims;
- mixed levels of analysis;
- generic AI examples that name a vague artifact without source, human review, or concrete workflow change.

Default output shape:

```text
Нашла N мест.

1. Было: <phrase>
Проблема: <short explanation>
Лучше: <replacement>

Итоговая версия, если нужна:
<clean text>
```

If no real issue exists, say so directly and do not invent problems.

## Problem mode

Purpose: decompose a real problem so the user does not miss variants, causes, tests, or needed tools.

Use it for problems like:
- “нет клиентов на сайте”;
- “упала конверсия”;
- “ботом не пользуются”;
- “пользователи бросают форму”;
- “непонятно, почему решение не работает”.

Workflow:
1. State the problem precisely.
2. Separate `facts` from `assumptions`.
3. Build a hypothesis tree.
4. For each hypothesis, define:
   - what would confirm it;
   - what data is needed;
   - the fastest useful test;
   - what tool or instrumentation may be needed.
5. Prioritize checks by expected information value and effort.
6. End with the next 1-3 concrete actions.

Default output shape:

```text
Проблема:
<precise formulation>

Факты:
- ...

Предположения:
- ...

Гипотезы и проверки:
1. <hypothesis>
   Проверка: <test>
   Данные/инструменты: <data/tools>

Приоритет:
1. ...
2. ...

Следующие шаги:
1. ...
```

Do not pretend that a hypothesis is proven just because it is plausible. Keep the distinction between evidence, assumption, and decision explicit.

## Optional Telegram buttons

If your Hermes Telegram channel supports inline buttons, you may include convenience buttons for:

- `Далее` → `далее`
- `Задание` → `задание`
- `Пример` → `пример`
- `Повтори проще` → `повтори`
- `Статус` → `статус`
- `Пропустить` → `пропустить`

Important limitation:
- A skill is not a standalone Telegram bot and cannot register permanent callback handlers.
- Buttons are convenience only.
- Always include textual fallback commands in the message body.

## Accessibility rules

Keep the skill screen-reader friendly:
- no visual-only tasks;
- no tables in normal replies;
- no huge blocks;
- avoid decorative symbols when plain text is clearer;
- keep answer options text-based;
- always make button alternatives available as words.

## Progress rules

- Completing an exercise correctly advances `phase` to `lesson` and increments `current_step`.
- After enough steps in a module, move to the next module. Keep steps flexible; do not force artificial length.
- If the user asks for status, do not advance progress.
- If the user asks for repeat/example, do not advance progress.
- If the user skips, record skipped item in `completed_steps` with `status: skipped`.

## Checking answers

Do not require exact wording. Grade by meaning.

Return:
- `Верно` when the core relation is correct.
- `Почти` when the direction is right but a key detail is missing.
- `Не совсем` when the answer misses the concept.

Always include:
1. one-sentence verdict;
2. why;
3. corrected version or next hint;
4. next action.

When a recurring mistake appears, append a compact record to `mistakes`.
When the user shows a stable skill, append a compact record to `strengths`.

## Common pitfalls

1. **Turning text mode into style polishing.** The point is logical clarity, not generic beautification.
2. **Over-teaching in course mode.** One idea per step works better than a whole chapter.
3. **Treating hypotheses as facts.** Problem mode must keep facts, assumptions, and checks separate.
4. **Depending on buttons.** Buttons are optional; text commands must always work.
5. **Copying textbook fragments.** Use topic order and concepts, but write original explanations and exercises.

## Verification checklist

- [ ] Course mode starts with one short idea and one example.
- [ ] Text mode flags only meaningful logical/editorial issues.
- [ ] Problem mode separates facts from assumptions.
- [ ] Text/problem modes never access course state; course updates preserve existing progress.
- [ ] Replies are usable with a screen reader.
- [ ] Text fallback commands are present when buttons are used.
