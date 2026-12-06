# Markdown Style Guide

Rules based on `proxy-https` project conventions.

## Structure

- `README.md` — project overview, quick start, links to docs
- `docs/*.md` — detailed documentation per topic

## Порядок создания файлов

Действовать надо так:

1. Сначала создаешь файлы.
2. Потом в них составляешь структуру файлов (абзацы, главы, разделы).
3. Потом заполняешь данными.

Не смешивай этапы: сначала структура, потом содержимое.

## Formatting

- Line limit: 140 characters per line, counted in characters and not in bytes
- Cyrillic letters take 2 bytes per char, so byte-based tools report twice the real length
- One sentence - one line: never wrap a sentence across lines and never join two sentences on one line
- A sentence longer than 140 chars must be edited instead of wrapped
- Fix such a sentence by rephrasing, by shortening, or by splitting it into two complete sentences
- Every list item also stays on one line, with no hanging continuation lines, except a concept item (see Lists and concepts)
- Tables are the only exception to the 140 chars limit, and they are excluded via `.markdownlint.json`
- Code blocks are not an exception: their lines are limited to 140 chars too
- Code blocks must have a language: ` ```bash `, ` ```toml `, ` ```text `
- Use `####` headings for sub-items, not bold text
- Tables: pipe-aligned, compact style
- **No « » guillemets — never, only plain double quotes `""`**

### Line length

Wrong - a sentence is wrapped across two lines:

```text
This sentence is broken in the middle, which is forbidden because every
sentence must occupy exactly one line.
```

Wrong - two sentences joined on one line:

```text
First sentence. Second sentence on the same line.
```

Wrong - a single sentence wrapped inside a list item:

```text
- **Blakley** - геометрия: точка и гиперплоскости, восстановление через
  решение СЛАУ
```

Right - one sentence per line, every line under 140 chars:

```text
First sentence.
Second sentence on its own line.
```

Right - a long sentence rephrased to fit:

```text
Any M of N shares restore the secret by Lagrange interpolation at point 0.
```

Right - a long sentence split into two complete sentences:

```text
DKG is a protocol of distributed key generation.
N participants create the key and none of them knows it.
```

When in doubt about the limit, run `markdownlint` on the file: MD013 reports every line over 140 chars.

## Lists and concepts

- One concept is exactly one top-level `-` item.
- Never spread one concept across several top-level `-` items.
- Put the concept name and a short definition on the `-` line.
- Put the decoding, details, and examples on indented lines under that same item.
- Each continuation line is one complete sentence and stays under 140 chars.
- Continuation lines must be indented, so they clearly belong to their parent item.
- Do not use a nested list to split one concept; write plain indented sentences.
- The rule "one sentence - one line" still holds for every continuation line.

Right - one concept, several lines, one sentence per line:

```text
- `mean`: средний результат одной сделки, проценты от капитала перед сделкой.
  `mean = 0.5` значит в среднем каждая сделка давала +0.5% капитала.
  Это среднее по всем закрытым сделкам.
```

Wrong - one concept spread across several top-level items:

```text
- `mean`: средний результат одной сделки, проценты от капитала перед сделкой.
- `mean = 0.5` значит в среднем каждая сделка давала +0.5% капитала.
- Это среднее по всем закрытым сделкам.
```

## Linting

Check all markdown files with `markdownlint` before commit:

```bash
markdownlint README.md docs/*.md
```

Config in `.markdownlint.json`, `line_length` must be set explicitly because markdownlint defaults to 80:

```json
{
  "MD013": {
    "line_length": 140,
    "tables": false
  }
}
```

## Descriptions (changelogs, fix notes, PR summaries)

Write for a reader who does not know the codebase, the protocol, and the terms.
A sentence is never broken across lines — this is the same rule as in Line length.

- Lead with what the thing does, then what was wrong with it.
- Name the failure mode in plain words: not implemented, a stub that answered OK and did nothing, rejected a valid format, crashed.
- State the user-visible impact: the crawler failed on every page, memory leaked, a loaded page was recorded as a failed one.
- Never restate the diff alone: no bare function names, no code paths.
- Technical identifiers (`Page.close`, `objectId`) go in backticks and only after the plain-language explanation, never instead of it.
- A "what was broken" item and its "what is fixed" item must be worded as a pair: same subject, same human name.
- If several audiences read the doc, split them: plain-language sections first, code paths and tests in a trailing "for developers" section.
- Every list item line stays under 140 chars; never wrap a sentence, use a new indented sentence or a new item.

Wrong - the diff restated, no explanation of what the command does:

```text
- `DOM.getOuterHTML` принимал только `nodeId`, а rod шлёт `objectId`.
```

Wrong - a sentence broken across two lines:

```text
- **Выполнить JS-функцию на объекте (`Runtime.callFunctionOn`).** Команда
  "выполни этот JS-код на вот этом объекте".
```

Right - purpose, failure mode, impact, one sentence per line:

```text
- **Выполнить JS-функцию на объекте (`Runtime.callFunctionOn`).**
- Команда "выполни этот JS-код на вот этом объекте".
- Краулер присылает объект двумя полями, а сервер читал их в неверном порядке и передавал `null`.
- Внутренние JS-помощники краулера падали с ошибкой "Cannot set properties of null".
```

## README.md template

````markdown
# project-name

One-line description.

## Features

- feature 1
- feature 2

## Quick Start

```bash
go build -o binary .
./binary command
```

## Configuration

```toml
[section]
key = "value"
```

## Usage

```bash
curl -x ...
```

## Documentation

- [How HTTPS proxy works](docs/file.md)

## License

License name
````

## Text files (*.txt)

### Structure

- Use headings: `#`, `##`, `###`
- Separate sections with `---`

### Formatting

- Double quotes only: "text"
- No complex symbols: use `->` not `->`
- No `>`, use `-` for lists
- No `**`, write plain text

### Example

```text
# Title

## Section

- item 1
- item 2

### Subsection

- "quoted text"
- arrow -> like this
```
