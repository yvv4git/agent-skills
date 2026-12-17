# Go Style Guide (Study Examples)

Rules for organizing small Go example/study code (like `examples/` and `study/`).

General Go code requirements (formatting, naming, imports, context, errors,
tests, quality checks) live in [style_go.md](./style_go.md). Application
architecture lives in [style_go_app.md](./style_go_app.md). This document only
covers example-specific structure.

## Example layout

- One example = one package: `examples/<topic>/main.go`, `package main`.
- Run with `go run ./examples/<topic>`; test with `go test ./examples/<topic>`.
- `main()` is the entry point only. It declares no logic; it only declares
  modules and calls their demo functions.
- One example case = one function file in the same package (e.g. `option.go`,
  `result.go`, `if_let.go`).
- Keep packages flat unless a subtopic really needs a subdirectory.
- Do not put unrelated concepts into one package; split by concept. Within a
  concept, use separate `demo<Case>()` functions for cases.
- Examples live outside `internal/` and `cmd/`: they are standalone runnable
  programs, not application layers.

Example:

```go
package main

import "fmt"

func main() {
    fmt.Println("--- Result: parse ---")
    demoParse()

    fmt.Println("--- Result: propagate ---")
    demoPropagate()
}
```

## Example contract

- Each example file exposes one `demo<Case>()` function per case; it runs one
  case and prints observable output.
- Helper functions/types stay in the same file and are unexported by default.
- Do not keep one large `demo()` for multiple cases; split into focused demos by
  case/aspect.
- Demo functions may be standalone functions (allowed here even though app code
  forbids them); they must not carry hidden state or mutable globals.

## Motivating a construct (problem -> solution)

- For examples that teach a new construct/type (errors, `context`, slices, maps,
  goroutines, options, etc.), show the problem WITHOUT the construct first, then
  the solution WITH it.
- Required structure:
  1. A case "without X": what fails, or what is expensive/awkward without the
     construct.
  2. A case "with X": the same task solved with the construct, and why it is
     better.
- Never show the construct "in a vacuum": without the contrast, a reader cannot
  see why it exists.
- Prefer showing the contrast in runnable code and tests, not only in comments.
- For Go-specific behavior, explain the key semantics briefly:
  - slices vs arrays (aliasing, `append`, `len`/`cap`)
  - maps (nil zero value, `comma ok`)
  - interfaces (nil interface vs typed nil)
  - errors (`errors.Is`/`errors.As`, `%w`)
  - `context` cancellation and propagation
  - channels, goroutines, `sync.WaitGroup`/`errgroup`, race behavior

## Comments

- Examples are the ONLY place Go comments are allowed.
- Comment order (required): definition first (`X - this is ...`, what the
  construct/type is), then the problem (what pain/ambiguity it solves), then the
  solution/why it is done this way (what happens without it).
- Keep comments short, factual, and placed next to the relevant code.
- English only, no non-ASCII; no long dashes (em/en dash) - use plain hyphen `-`.
- A `// Command <name> ...` doc comment on `main` is allowed for demo commands.

## Tests

- Every `demo<Case>()` must have a test so it can be run from the IDE without
  running `main`.
- Use this pattern in each example package:

```go
package main

import (
    "testing"

    "github.com/stretchr/testify/require"
)

func TestDemoParseRuns(t *testing.T) {
    require.NotPanics(t, demoParse)
}
```

- Follow the general test rules from [style_go.md](./style_go.md): `testify`
  only, `require`/`assert` split, exact values, no time or measurement
  tolerance.

## Naming

- Package/file names: short, lowercase, case-oriented (`option.go`,
  `match_macros.go`).
- Function names: descriptive (`parsePort`, `findEven`), not one-letter helpers.
- Use Go naming conventions: `MixedCaps` for exported, `mixedCaps` for
  unexported; initialisms as in `ID`, `URL`.

## Quality checks

- Examples must compile without errors and without warnings.
- Verify with Go tooling:

```bash
gofmt -l ./examples
go vet ./examples/...
go test ./examples/...
go run ./examples/<topic>
```
