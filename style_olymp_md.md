# STYLE_GUIDE

General markdown formatting rules are defined in [style_md.md](style_md.md) and apply to every task file.
This file only adds rules that are specific to olympiad tasks.
Do not duplicate the general rules here: follow the linked guide instead.

## Task Deliverables

"Work on a task" means creating the full file set, not only the README.
A task is complete only when all of the following exist:

1. `README.md` - statement, explanation, examples, constraints, and links.
2. `approachs.md` - every approach with idea, algorithm, complexity, and comparison.
3. `solve[N]_[approach]/main.go` - one solution per approach.
4. `solve[N]_[approach]/main_test.go` - tests for every solution.

Delivery rules:

- Do not stop after `README.md`: create `approachs.md` and all solution directories in the same task.
- `approachs.md` must describe exactly the same approaches as the solution directories.
- The number `N` and the `[approach]` name must match between `approachs.md`, the directory name, and the solution.
- Each solution directory must contain exactly `main.go` and `main_test.go`.
- The task is not done until `markdownlint`, `gofmt`, `go test`, and `go vet` pass.

### Definition of Done

- `README.md` exists and passes `markdownlint`.
- `approachs.md` exists and passes `markdownlint`.
- Every `solve[N]_[approach]` directory has `main.go` and `main_test.go`.
- `gofmt -l` prints nothing for the task directory.
- `go test ./<task>/...` passes.
- `go vet ./<task>/...` passes.

## General Formatting

All general rules from [style_md.md](style_md.md) apply, including:

- Line limit: 140 characters per line, counted in characters and not in bytes.
- One sentence - one line: never wrap a sentence and never join two sentences on one line.
- Every list item stays on one line, with no hanging continuation lines.
- Tables are pipe-aligned and compact.
- Code blocks must have a language, for example `text` or `bash`.
- Use `####` headings for sub-items, not bold text.
- Use plain double quotes `"`; never use guillemets.

### One Sentence per Line

Never break a sentence across lines, both in markdown and in code comments.
One sentence occupies exactly one line, and two sentences never share a line.
If a sentence does not fit into 140 characters, rephrase it or split it into two complete sentences.
The same rule applies to list items and to comment blocks in `main.go`.

Wrong - a markdown sentence is wrapped across lines:

```text
Описание подхода продолжается на следующей строке, что запрещено,
потому что каждое предложение должно занимать ровно одну строку.
```

Wrong - a code comment is wrapped across lines:

```go
// Это предложение разорвано на две строки,
// что запрещено в комментариях.
```

Right - one sentence per line everywhere:

```text
Описание подхода занимает ровно одну строку.
Следующее предложение начинается на новой строке.
```

### Clarity of Approach Descriptions

Approach descriptions must be understandable to a middle school student with no prior knowledge of the topic.
Explain every term in plain Russian before using it, and never rely on the reader already knowing the definition.
Walk through the algorithm step by step and show what happens on a small concrete example.
Use diagrams, tables, and `text` blocks to show the state after each step.
Prefer short sentences and simple wording over formal definitions.
A description that only restates the code or gives a one-line summary is not acceptable.

Example of a clear step-by-step explanation with a diagram:

```text
Возьмём алфавит {a, b, c} с частотами 2 : 1 : 1, всего 4.
Отрезок [0, 1) делим на три части, ширина части равна её доле.
0                  0.5           0.75           1.0
+-------------------+-------------+-------------+
|         a         |      b      |      c      |
+-------------------+-------------+-------------+
Кодируем букву b - остаёмся внутри её части [0.5, 0.75).
Следующую букву делим уже внутри этого отрезка.
```

## Linting

Check all markdown files with `markdownlint` before commit:

```bash
markdownlint **/*.md
```

The config comes from [style_md.md](style_md.md) and sets `MD013` to `line_length: 140` with `tables: false`:

```json
{
  "MD013": {
    "line_length": 140,
    "tables": false
  }
}
```

A file with unfixed `markdownlint` warnings is not ready to commit.
If markdownlint is not installed:

```bash
npm install -g markdownlint-cli
```

## README.md - Task File Format

Every task must include a `README.md` with the following sections in order:

1. `# [number]. [Task Name]`
2. `## Info` - brief description in Russian: core idea, key solution approach, final complexity.
3. `## Level - [easy|medium|hard]`
4. `## Task` - original problem statement in English.
5. `## Объяснение` - detailed explanation in Russian.
6. `## Example 1`, `## Example 2`, ... - examples with `Input:` and `Output:` blocks.
7. `## Constraints` - input constraints.
8. `## См. также` - links to `approachs.md` and solution directories.

### README.md Rules

1. **Heading** - `# [number]. [Name]`; dot after the number, name in English.
2. **Info** - 2-3 sentences: task summary, key idea of the solution, final complexity.
3. **Level** - allowed values: `easy`, `medium`, `hard`.
4. **Task** - original problem statement in English without modifications.
5. **Объяснение** - detailed Russian explanation: what we do, why the approach works, list of approaches with complexity.
6. **Examples** - numbered from 1; use fenced `text` blocks with `Input:` and `Output:` lines and optional `Explanation:`.
7. **Constraints** - same as in the original source.
8. **См. также** - links to `approachs.md` and solution directories using relative paths.
9. **Quotes** - use straight quotes `"` instead of curly quotes `«` and `»`.
10. **Dashes** - use hyphen `-` instead of em dash `—`.
11. **Approach names** - English name with Russian clarification in parentheses; description in Russian.
12. **Line length** - follow the 140-character limit from [style_md.md](style_md.md#line-length).

### Approach Naming

Every approach in the list must be written as:

```text
English name (русская расшифровка). Описание на русском.
```

- The name is always in English, in snake_case or as a short English phrase.
- The parentheses hold the Russian clarification of the name.
- The description after the name is always in Russian.
- The name should match the `[approach]` part of the solution directory name.
- For example, `solve1_bruteforce` is described as `Bruteforce (полный перебор)`.

Example:

```text
- Bruteforce (перебор элементов прямоугольника). Для каждого запроса пройти по всем элементам прямоугольника и сложить их.
- 2D prefix sums (двумерные префиксные суммы). Построить таблицу префиксных сумм один раз, затем отвечать на запрос за O(1).
```

## approachs.md - Approach File Format

Every task with more than one solution must include an `approachs.md` with the following sections in order:

1. `# Подходы к задаче "[Task Name]"`
2. `## Суть задачи` - task statement and key idea in simple Russian.
3. `## Подходы` - one `###` subsection per approach, numbered from the simplest.
4. `## Сравнение подходов` - table with time, memory, collisions, and code complexity.
5. `## Что выбрать` - short list of recommendations.

### approachs.md Rules

1. **Approach heading** - `### [N]. [English name]`, numbered from 1.
2. **Sub-items** - use `#### Идея ...`, `#### Как работает ...`, `#### Сложность ...` for every approach.
3. **Unique sub-item names** - include the approach name in each `####` heading, for example `#### Идея хеша`.
4. **Complexity** - state time and space for every approach.
5. **Comparison table** - one row per approach, pipe-aligned, with short values.
6. **Recommendations** - one list item per case, each item on a single line.
7. **Links** - use relative paths to solution directories and to [style_md.md](style_md.md).
8. **Clarity** - follow [Clarity of Approach Descriptions](#clarity-of-approach-descriptions); it must suit a middle school student.

## Solutions - Naming and Format

### Directory Naming

Every approach lives in its own directory under the task directory.
The directory name follows this pattern:

```text
solve[N]_[approach]
```

Where:

- `[N]` - sequential approach number (1, 2, 3, ...), starting from the simplest.
- `[approach]` - short description of the approach in English, snake_case.

Examples:

- `solve1_bruteforce`
- `solve2_rolling_hash`
- `solve3_kmp`
- `solve4_z_function`

Each directory contains exactly two files:

- `main.go` - solution and `main` function.
- `main_test.go` - table-driven tests.

### Solution File Structure (main.go)

Each `main.go` must contain:

- `package main`
- The required imports.
- A comment block inside the function body, right after the opening brace.
- A `main` function that reads standard input and writes standard output.

The comment block must include:

- `TASK:` - task description in Russian: what to do and what the function returns.
- `METHOD:` - approach name in English with a Russian clarification, then the idea description and definitions of key terms in Russian.
- `TIME COMPLEXITY:` - time complexity with justification.
- `SPACE COMPLEXITY:` - space complexity with justification.

### TASK Block Rules

The `TASK` block must be understandable to a reader who sees the term for the first time.
It must do all of the following:

1. **State the goal** - what to check or compute and what the function returns.
2. **Explain unfamiliar terms** - define each non-obvious term in plain Russian, not just name it.
3. **Give a concrete example** - show a real input and the result step by step.
4. **Give several cases** - show at least two or three values of the key parameter, including `0` and the boundary value.
5. **Give a negative example** - show an input that does not satisfy the condition and state the returned value.
6. **Use real data** - never write only abstract symbols like `x` and `y` without a concrete instance.

Example for "cyclic shift":

```text
TASK: Проверить, является ли y циклическим сдвигом x вправо.
Циклический сдвиг вправо на k позиций - это перенос последних k символов в начало строки.
Примеры для x = "abcde":
k = 0: "abcde" - сдвига нет;
k = 1: "eabcd" - последняя буква "e" уходит в начало;
k = 2: "deabc" - последние "de" уходят в начало.
Если y = "abced", то это не циклический сдвиг, ответ -1.
```

### METHOD Block Rules

The `METHOD` block must let the reader understand the algorithm without opening the code.
It must do all of the following:

1. **Name the method** - English name with a Russian clarification in parentheses.
2. **Define key terms** - explain every non-obvious concept, for example prefix function, Z-function, rolling hash, or DP state.
3. **Explain how it works** - describe the main steps and why they give the correct answer.
4. **Connect terms to code** - use the same variable and array names as in the implementation.
5. **Keep it in Russian** - the name is in English, all explanations are in Russian.
6. **Do not only restate code** - a one-line description of the method is not enough.

Example for KMP:

```text
METHOD: KMP (алгоритм Кнута - Морриса - Пратта)
Префикс-функция строки y - это массив pi, где pi[i] равен длине
наибольшего собственного префикса y[0..i], который является суффиксом y[0..i].
KMP ищет y в z = x + x за один проход: при несовпадении он откатывается
по pi[matched-1] и продолжает с уже совпавшей части.
```

Function naming:

- The first version uses the base name from the problem (for example `minCyclicShift`).
- Subsequent versions append suffix `V2`, `V3`, etc. (for example `minCyclicShiftV2`).
- Each directory has its own `package main`, so only the function inside that directory must be unique.

### Solution File Rules

1. **Package** - always `package main`.
2. **Function name** - base name for the first version, `V2`, `V3`, etc. for the next ones.
3. **Comment block** - inside the function body, right after the opening brace.
4. **TASK block** - follows the [TASK Block Rules](#task-block-rules), with term definitions and concrete examples.
5. **METHOD block** - follows the [METHOD Block Rules](#method-block-rules), with term definitions and a clear explanation.
6. **Inline comments** - brief, explain non-trivial steps; do not restate what is obvious from code.
7. **Version order** - from simplest (bruteforce) to optimal; the first version is always naive.
8. **Approach name** - same as in `approachs.md`: English name with Russian clarification in parentheses.
9. **Input and output** - read from standard input and write to standard output using `bufio`.

### Test File Structure (main_test.go)

Each `main_test.go` must contain:

- `package main`
- `import "testing"`
- Table-driven test functions

Test function naming: `Test_` + solution name (for example `Test_minCyclicShift`, `Test_minCyclicShiftV2`).
A separate maximum-size test may use the `_maxSize` suffix, for example `Test_minCyclicShift_maxSize`.

### Test File Rules

1. **Test function name** - `Test_` + solution name, with `_maxSize` suffix for the maximum-size test.
2. **Table-driven** - all tests use a slice of structs with a `name` field.
3. **Required test cases**:
   - Examples from the task (Example 1, Example 2, ...).
   - Edge cases: empty input, single element, different lengths, maximum size.
   - Special cases: all identical values, periodic data, negative values (if allowed), duplicate elements.
4. **Comparison** - table-driven style: `if got := Function(tt.input); got != tt.want`.
5. **Maximum size** - a separate test builds input of the maximum allowed size and checks the answer.
