# Hermes Skill: Practical Logic

A public Hermes Agent skill for:

- step-by-step formal logic practice;
- checking the logic of posts, arguments, reports, and messages;
- decomposing real problems into facts, assumptions, hypotheses, checks, and next actions.

The skill is text-first and screen-reader friendly: no visual tasks, no tables required, short exercises, and plain text fallback commands.

## Install

Copy `SKILL.md` into your Hermes skills directory, for example:

```bash
mkdir -p ~/.hermes/skills/practical-logic
cp SKILL.md ~/.hermes/skills/practical-logic/SKILL.md
```

Optional supporting files:

```bash
mkdir -p ~/.hermes/skills/practical-logic/references ~/.hermes/skills/practical-logic/examples
cp references/course-map.json ~/.hermes/skills/practical-logic/references/course-map.json
cp examples/state.example.json ~/.hermes/skills/practical-logic/examples/state.example.json
```

Then start a new Hermes session so the skill loader can discover it.

## Example prompts

```text
/logic
```

```text
/logic text Проверь логику этого абзаца: ...
```

```text
/logic problem На сайте есть трафик, но почти нет заявок. Разложи проблему.
```

## Modes

### Course mode

Small logic lessons:

1. short explanation;
2. example;
3. one exercise;
4. answer check;
5. next step.

### Text mode

Checks whether the reasoning inside a text is clear:

- weak links;
- unsupported conclusions;
- duplicated meaning;
- vague subjects;
- examples that do not prove the thesis;
- generic AI/process claims without a concrete workflow.

### Problem mode

Separates:

- facts;
- assumptions;
- hypotheses;
- checks;
- needed data/tools;
- next actions.

## State

The repository includes `examples/state.example.json` as a blank template.

The skill recommends storing progress at:

```text
~/.hermes/workspace/state/practical-logic-progress.json
```

You can change this path in your local copy if you prefer another location.

## Safety and privacy

This public version contains no personal names, local machine paths, tokens, API keys, or project-specific data.

It does not require network access or secret credentials.

## License

MIT
