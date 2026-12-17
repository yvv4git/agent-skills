# Go Style Guide

Canonical rules for this project's Go code.
Application architecture: [style_go_app.md](./style_go_app.md).
Study examples: [style_go_examples.md](./style_go_examples.md).
Full examples/intuition: `style_go.detail.md` (load on demand).

## Go code

### Package naming

- Name = last directory segment;
  exception: `cmd/` may use `commands`
- Lowercase only (no capitals/underscores);
  not plural (`net/url`, not `net/urls`)
- Short and succinct; avoid `util`, `common`, `base`, `shared`, `lib`

### Imports

- 3 groups by blank line: stdlib → third-party → internal
- Alias only when package name != last import-path element,
  or to resolve conflict
- Follow gofmt + goimports
- **Config package**: `internal/config` can ONLY be imported from
  `internal/application` (and `internal/config/[app]` wrappers).
  `cmd/` may pass a config path but never parses config itself.
  Internal packages (`internal/usecases`, `internal/adaptors`,
  `internal/core`, etc.) must receive config values as plain types
  (structs, primitives) via constructors. This enforces separation of
  concerns - config parsing stays at the application edge.

### Dependencies

- **STRICT: do not replace a proven, popular third-party package with a
  hand-rolled implementation.** If the repository already uses a maintained
  library for the job, or a widely adopted package with a large star count is
  the obvious choice, use it as is. A custom retry loop, backoff, parser or
  other DIY reimplementation next to an existing dependency is a defect and is
  rejected in review.
- A hand-rolled replacement is allowed only when the dependency cannot express
  the requirement; the reason is stated in the change description.
- The same applies to new logic: prefer a maintained, popular library over a
  DIY implementation when the library already solves the problem - do not
  reinvent the wheel.

### Formatting & control flow

- Empty line before `return`/`continue` after `if`/`for`/`switch` blocks
- Soft line limit: 99 chars (wrap before it). Exempt: signatures and calls
  with ≤ 4 args (see Functions) and `zap` field lists
- Struct literals: one line when it fits the soft limit,
  otherwise one field per line. Never both squashed and wrapped
- Blank line between logical phases/steps of a function - a blank line is
  the only "section separator", no `// Phase 1` banners
- Reduce nesting: handle errors/edge cases first, early-return/`continue`
- Loop forms (Go 1.22+ ranges, Go 1.24+ `b.Loop()`):
  - Fixed counts: `for range N`, not `for i := 0; i < N; i++`
    (use `for i := range N` only when the index is actually used)
  - Benchmark iterations: `for b.Loop()`, never `for i := 0; i < b.N; i++`
  - No count-parameterized helper closures
    (`flush := func(n int) { for i := 0; i < n; i++ {...} }`);
    inline the modern loops instead
- No `else` when both branches assign
  the same variable: `x := 10; if b { x = 100 }`
- No bare scoping braces (`{ ... }` at statement level) without a strong
  reason (e.g. shadowing an unavoidable name for a few lines);
  define and use the variable in the function scope instead

### Context

- **STRICT: never write `context.Background()` / `context.TODO()` in
  production code.** A context is born ONCE at an entry point (`main()`/`RunE`
  → `signal.NotifyContext`) and travels as the FIRST parameter down through
  every layer to the leaf that needs it; a callee never invents its own root
  context. Tests are the only place `context.Background()` may appear
- **STRICT: a context is NEVER a struct field and NEVER a constructor
  argument.** The Application and every other entity receive `ctx` only as
  the FIRST parameter of `Run`, `Debug`, `Analyse` or another entry method;
  the constructor has no `ctx`. Storing it on a struct couples every method
  to a lifecycle the caller cannot see and hides the cancellation source.
- Cleanup that must survive cancellation (route teardown, device close after
  SIGINT) derives from the entry context at the CALL SITE with
  `context.WithoutCancel(ctx)` - it keeps the values, drops the deadline -
  never from a fresh `Background()` buried inside a callee
- A `ctx` parameter is only added where the body actually uses it: an unused
  `ctx` is the same defect as any other dead argument (see Functions)

### Values

- **No magic numbers/strings in production code — tests are the only place a
  bare literal is allowed.** Every value has exactly ONE owner:
  - **our own tuning** (interval, batch size, worker count, timeout, buffer
    threshold, concurrency) → a `config` field, wired through an option. The
    config package only READS the value; it never fills defaults. When the file
    omits an optional value, the consuming core/entity constructor supplies
    the named default in its options struct (see Constructors & options). The
    forbidden shapes are a `DefaultX` constant or an `applyDefaults` helper in
    `internal/config`, and a post-options `if options.X == 0` fallback that
    hides whether the caller passed the value. If a value has no sensible
    default, the constructor requires it
  - **a third-party protocol limit** (SQS `MaxNumberOfMessages`, the 10 entries
    of `DeleteMessageBatch`, a page size of some API) → a named `const` in the
    ADAPTOR that speaks that protocol (`internal/adaptors/broker`). NEVER in
    `cmd/`, NEVER in `core/`, and NEVER in a config: a limit we did not choose
    is not a setting, and a config key for it is an operator footgun - whoever
    edits the file can break the protocol
  ```go
  // WRONG - a protocol limit in the entry point, and the same fact in a config
  const maxBatchSize = 10
  if queue.batchSize > maxBatchSize { ... }

  // OK - the limit lives with the client that enforces it
  // internal/adaptors/broker/precrawler.go
  const maxDeleteBatchSize = 10
  ```
- Timeouts/intervals/limits: STRICTLY from config
  (e.g. `ctx`/section + `_timeout`, `_interval` fields, `time.Duration`);
  NEVER bare literals in calls, like `context.WithTimeout(ctx, 10*time.Second)`
  — wire a config field through an option. If the config omits the value, the
  consumer constructor's options default is the only fallback; never add a
  second one at the call site or in `internal/config`
- Comparison guards (`interval > 0`, `i < N`) are exempt;
  any other numeric literal ≥ 2 needs a named const or config
- No raw URL scheme literals: prefix checks/prepend always via `const`,
  e.g. `schemeHTTP = "http://"`, `schemeHTTPS = "https://"`,
  plus `defaultScheme` for the fallback prepend
- Enums start at `iota + 1` (zero = wrong default); exception: zero is
  a desired default (`LogToStdout = iota`, `UnknownRegion = iota`),
  kept in `internal/domain/constants.go`
- Time: `time.Time` for instants, `time.Duration` for periods;
  never bare `int`/`float64` for time - name the unit (`IntervalMillis`)
- `t.AddDate(0,0,1)` = next calendar day; `t.Add(24*time.Hour)` = exactly 24h
- **Minimize `map` usage.** NEVER pass structured data between layers as
  `map[string]X`: a map hides the contract, needs type assertions, breaks
  `json`/logging and cannot be extended without touching every consumer.
  Pass a STRUCT (or a named slice of structs) through the layers and keep the
  data a layer needs inside it:
  ```go
  // WRONG - figi and ticker travel as two parallel values / a map
  func (s *Subscriber) subscribe(ctx context.Context, figis []string, tickers map[string]string, client ports.Client) error {

  // OK - one struct carries everything the layer needs
  func (s *Subscriber) subscribe(ctx context.Context, symbols domain.SymbolRefs, client ports.Client) error {
  ```
  A collection belongs to the domain as a named type with behavior
  (`domain.SymbolRefs.TickerByFIGI`, `.FIGIs()`), not as a bare map. Maps are
  allowed ONLY for genuinely dynamic string-keyed data: config maps
  (`domain.TimeframeSettingsMap`), alias/lookup tables built once for a third
  party API (`expressions.WithAliases`), caches and counters.
- `nil` is a valid slice: return `nil` not `[]int{}`;
  test with `len(s) == 0`, never `s == nil`; `var nums []int` is append-ready
- Raw string literals to avoid escaping: `` `unknown error:"test"` ``
- Pointers to values: built-in `new(expr)` (Go 1.26+) over custom
  helpers like `ToPtr`; no custom `ToPtr`/copy helpers for this
- **Variable names**: No single-letter names in functions/methods (e.g. `m := make(...)`, `k := ...`).
  Use descriptive names: `settings := make(...)`, `stochK := make(...)`.
  Exceptions: loop indices `i`, `j`, `k` in tight loops; `err` for errors.
- Annotate non-obvious bool/enum args:
  `printInfo("foo", true /* isLocal */)` or named types
- **STRICT: config validation.** No custom or ad-hoc config checks in
  `cmd/`, `internal/application`, `internal/core`, adaptors, or other infra
  layers. Config is either fully validated by a dedicated `Validate()` method
  at the config package level, or not validated at all

### Constructors & options

- `New` + struct name; `NewXFromConfig(cfg)` from config;
  `NewWithLogLevel(level)` for factories
- **STRICT: an entity is created only by its constructor.** The struct literal
  is written only inside `New`/`NewX` (or the private `newX`); everywhere else
  call the constructor. A raw `&Application{...}` in the composition root, a
  command or another builder is a defect: it bypasses defaults, options and
  validation.
- Options pattern when constructor has 3+ args or will grow:
  required → ctor args, optional → `...Option`;
  options in same package; adaptors re-export:
  `type Option = core.Option`, `var WithAddress = core.WithAddress`
- Optional operational settings are OWNED by the constructor that consumes
  them. Initialize the options struct with named defaults, then apply
  `...Option`; an option overrides only the field it names. The config package
  and the composition root must not know those defaults. A post-options
  `if options.X == 0` fallback is rejected because it cannot distinguish
  "not set" from a deliberate value and hides the owner (see Values)
- Required dependencies and required settings stay constructor args. An
  optional setting with no sensible default must be passed explicitly, not
  guessed
- Group config fields set by options into a dedicated struct
  (`XOptions`); options mutate `entity.options.X`, never a bare
  field on the entity; overrides via options only, not struct args

### Errors

- Matchable? No+static → `errors.New`; No+dynamic → `fmt.Errorf`;
  Yes+static → exported sentinel `var` (in `internal/domain/errors.go`);
  Yes+dynamic → custom type with `Error() string`
- Naming: exported sentinels `ErrX`; unexported `errX`
  (overrides `_` rule); custom types `XError`
- Wrap with `fmt.Errorf("verb noun: %w", err)`; lowercase, no period;
  `%w` wraps, `%v` obfuscates; avoid "failed to" (`"new store: %w"`);
  no added context → return the error as-is
- Handle once: either wrap+return, log+degrade, or match+branch
  (`errors.Is`/`AsType`) - never log then return
- Prefer `errors.AsType[*T](err)` over `errors.As` since Go 1.26: no `var`
  declaration, value and `ok` arrive in one statement, and the error stays
  scoped to the branch that uses it

  ```go
  // WRONG - tooLarge is declared outside the branch and only checked
  var tooLarge *http.MaxBytesError
  if errors.As(err, &tooLarge) {

  // OK - existence check, ok lives in the if
  if _, ok := errors.AsType[*http.MaxBytesError](err); ok {

  // OK - value needed, bound in the if
  if urlErr, ok := errors.AsType[*url.Error](err); ok {
  ```

  `errors.As` stays only when `T` is an interface, does not implement
  `error`, or the file must still compile on a pre-1.26 toolchain
- **NEVER discard an error.** `_, _ = repo.SaveX(...)` and bare `_ = x()`
  are forbidden: a swallowed error means silent data loss. Every call that
  returns an error MUST be checked and either returned (wrapped) or logged
  with `zap.Error` together with the identifiers needed to debug it
  (ticker/figi/timeframe/id/time). Silent degradation is a last resort and
  MUST be visible in the log at `Error`/`Warn` level

  ```go
  // WRONG - candle is lost, nobody knows about it
  _, _ = s.repo.SaveCandles(ctx, params)

  // RIGHT - context travels with the error
  if _, err := s.repo.SaveCandles(ctx, params); err != nil {
      s.log.Error("Save candle",
          zap.String("ticker", ref.Ticker),
          zap.String("tf", tf.String()),
          zap.Error(err))
  }
  ```

  The only allowed discards are exit-time/secondary cleanup errors
  (`log.Sync()`, `tx.Rollback()` on an already-failing path, stdout render
  of a table) - and even those prefer `log.Error` when a logger is reachable.
  Grep `_, _ =` and `_ = ` before committing; each hit needs a justification

### Functions

- **Max 30 lines** (hard limit); extract new logic into separate functions.
  The count INCLUDES the signature, the closing brace and the blank lines
  between phases, so a 33-line `NewApplication` constructor is a violation
  even though it "feels" like 20 lines of code. 20-30 lines is the working
  range, not 30+
- **STRICT: no anonymous functions.** No func literals, no closures, no
  func-typed struct fields, no `func` values stored in a table or passed as an
  argument. Behaviour is an ENTITY: a struct with its own methods, or a method
  value. This is not a style preference - a closure hides its dependencies,
  cannot be named in a log line, cannot be swapped in a test and turns a
  variant into a "mode" argument
  ```go
  // WRONG - a func field: the variant is now a magic argument travelling
  // through the call chain, and the table of them is unreadable
  type queueSettings struct {
      name    string
      decoder func(*zap.Logger) MessagesDecoder
  }

  // OK - the difference lives in fields of the per-queue collector
  type queueSettings struct {
      name      string
      workers   int32
      batchSize int32
      decoder   MessagesDecoder
  }

  // OK - a named method value where a function type is genuinely required
  tasks := RunTasks{a.newPreCrawler(repo, collectors).Run, a.runMetrics}
  ```
  The ONE accepted exception is the closure handed to `errgroup.Group.Go` /
  `sync.WaitGroup.Go` (see Concurrency): those take a `func`, and the derived
  `ctx` has nowhere else to live
- **STRICT: single-line signature.** A function/method/constructor with **≤ 4
  arguments MUST stay on one line** - never split it into one argument per
  line, never reformat it "for readability". This rule WINS over the 99-char
  soft limit: a 120-char one-line signature is correct, a wrapped 4-arg
  signature is a violation. Wrapping is allowed ONLY for **5+ arguments**
  (one argument or a pair per line)
  ```go
  // OK - 4 args, one line, even if long
  func (a *app) runCollectors(poller *collector.Poller, subscriber *collector.Subscriber, news *news.NewsCollector) error {

  // WRONG - 4 args squashed one per line
  func (a *app) runCollectors(
      poller *collector.Poller,
      subscriber *collector.Subscriber,
      news *news.NewsCollector,
  ) error {
  ```
  Same for calls: a call with ≤ 4 args (excluding `...Option`) stays on one
  line; only option lists get one per line
- **No unused arguments.** A named argument that the body never reads is a
  defect, not a hint. Either (a) rewrite the code so the argument is actually
  used, or (b) when the signature is imposed by an interface/framework,
  replace the name with `_`. Never keep a dead argument name.
  ```go
  // OK - cobra fixes the RunE signature, positional args are not needed
  func SyncCandles(cmd *cobra.Command, _ []string) error {

  // WRONG - dead argument
  func SyncCandles(cmd *cobra.Command, args []string) error {
  ```
  The same applies to interface implementations
  (`func (t *Tinkoff) ListStocks(_ context.Context) ([]StockData, error)`),
  to mock methods and helpers in tests, and to duplicated parameters that the
  logic does not need (drop them instead of passing the same value twice)
- **No sentinel parameters.** A mode/branch is NEVER encoded as a magic value
  threaded down the call chain (`""`, `false`, `0`, `nil`): the callee has to
  guess what "not set" means, and every caller must remember the magic value.
  Bind the difference as a named dependency - a struct field, a method value,
  a sibling type with its own methods - instead of passing a mode flag:
  ```go
  // WRONG - "" means "regular", the sentinel travels through four calls
  func (p *PreCrawler) collectQueue(ctx context.Context, queue string, forceOrigin crawling.Origin) error {

  // OK - the difference lives in fields of the per-queue collector
  func (c *collector) run(ctx context.Context) error
  ```
  Combined with the no-duplication rule below: the shared body is written once
  and the variant is selected by binding its own field/method, never by a
  magic argument and never by copying the body
- **STRICT: never store a mode-selected behaviour in the orchestrator field.**
  Assigning a method value or function chosen by a mode to a struct field
  (`a.start = a.startByMode(mode)`) hides the choice in state, duplicates the
  mode and forces the reader to chase every assignment. Select the method
  locally in the method that runs it, or bind the variant in a dedicated
  entity with its own methods - never as a field of the struct that
  orchestrates the run.
- **No unused receiver.** Drop the receiver name instead of writing `_`:
  ```go
  // OK
  func (*BB) calculateSMA(values []float64) float64 {

  // WRONG - receiver `bb` is dead
  func (bb *BB) calculateSMA(values []float64) float64 {
  ```
- **No package-level private standalone functions.** A function is either
  a struct method or exported (`NewX`, `ParseX`); this holds for tiny
  one-liners too (closers, predicates, formatters) - a helper is a method,
  and when the receiver adds nothing the name is dropped
  (`func (*VPN) closeDevice(device ports.Device) error`). The only exceptions
  are exported constructors and the `cmd/` command handlers covered below
- Private logic belonging to a struct → method; universal helpers →
  exported in shared `pkg`; cross-package private logic → exported function
- No duplicated non-trivial logic across methods/packages: extract into a
  struct method or a shared `pkg` helper (e.g. regexp compilation via
  `pkg/pageflags`); repeat only trivial glue (assign a field)
- Ordering: call order, grouped by receiver; exported first after
  `struct`/`const`/`var`; `NewX`/`newX` after the type;
  plain utilities at file end
- The ONLY free functions allowed in `cmd/` are the command handlers
  (`run<Command>`) and the `<command>Flags` constructors; every other helper
  is a method or an exported `pkg` helper. No `newApp`/`loadConfig`/
  `parseTime`-style private helpers in command packages: bootstrap and wiring
  belong to the Application in `internal/application`, and every helper there
  is a method on that Application.

### Types & receivers

- Compile-time check in adaptors:
  `var _ ports.F = (*T)(nil)` (empty struct value for struct types)
- Pass interfaces as values; pointer-to-interface almost never needed
- Pointer type satisfies an interface with value-receiver methods;
  value type does NOT satisfy one with pointer-receiver methods

### Structs, maps, mutexes

- Unexported fields; tags: `toml:"name" env:"NAME"`
  (+ `json:"name"` if marshaled - serialized form is a contract)
- Mutex: `mu sync.Mutex` field, never `new`, never embedded
- Copy slices/maps when storing an arg
  in a field or returning internal state
- `defer` for locks/closes (survives returns);
  avoid only when runtime is proven nanoseconds
- Use `var user User`, not `user := User{}`; `&T{...}` not `new(T)`;
  struct literals always name fields (vet), omit zero-value fields
  unless the name adds context - exceptions: test tables ≤ 3 fields
- Maps: `make(map[K]V)` for empty/programmatic (+ size hint when known),
  literals for fixed elements; `make` is writable,
  `var m map[K]V` panics on writes

### Concurrency

- Channels: size 0 or 1; anything else needs justification
- Type assertions: always comma-ok (`t, ok := i.(string)`)
- `go.uber.org/atomic`, not raw `sync/atomic`
- No fire-and-forget goroutines: every goroutine has a stop
  signal/condition and blocks until exit; multiple → `sync.WaitGroup`;
  no goroutines in `init()`; check leaks with `go.uber.org/goleak`
- **`wg.Go(func())`, never `wg.Add(1)` + `go func() { defer wg.Done(); ... }()`**
  (Go 1.25+). `WaitGroup.Add`, `Done` and the bare `go` statement with a
  `defer wg.Done()` belong to the pre-1.25 style and are rejected in review
  ```go
  // WRONG - pre-1.25 boilerplate
  wg.Add(1)
  go func() {
      defer wg.Done()
      runCollector(ctx)
  }()

  // OK - WaitGroup.Go counts, runs and releases by itself
  wg.Go(func() { runCollector(ctx) })
  ```
- **Entry point that launches several long-running tasks: one slice of tasks +
  one `errgroup` loop.** A `Run`/`Start` entry point collects its tasks as
  `[]func(ctx context.Context) error` (named methods and method values only)
  and starts them through a single loop, so adding a task is one line and the
  entry point never becomes a chain of per-task closures. Keep the loop inside
  the entry-point method - do not extract it into a package-level helper:
  ```go
  // WRONG - a closure per task, the entry point grows with every task
  group.Go(func() error { return p.collect(ctx) })
  group.Go(func() error { return p.collectNRD(ctx) })
  group.Go(func() error { return restorer.Run(ctx) })

  // OK - tasks are named methods, the loop is written once
  tasks := []func(ctx context.Context) error{p.collect, p.collectNRD, restorer.Run, currentWorkload.Run}

  group, ctx := errgroup.WithContext(ctx)

  for _, task := range tasks {
      group.Go(func() error {
          return task(ctx)
      })
  }

  return group.Wait()
  ```
  That `group.Go` closure is the one accepted exception to "no anonymous
  functions": `Group.Go` takes `func() error`, so the derived `ctx` has to be
  captured somewhere. Everything else stays a named method or method value -
  `go c.processBatch(ctx, msgs)`, never `go func() { ... }()`
- Same for the rest of the toolchain: the code targets the newest language
  version in `go.mod` - `for range N`, `b.Loop()`, `min`/`max` builtins,
  `slices`/`maps` helpers, `errors.Join`, `sync.WaitGroup.Go`. Never hand-roll
  what the standard library now provides, and never pin an older idiom only
  because it is already used elsewhere in the repo

### Wait loops

- Pattern "run once, wait `interval`, run again" → `time.After` in `select`;
  never swap it for `time.Ticker`
- `time.After`: simple logic - after the action finishes, wait N and run again
- `time.Ticker`: fixed periodic firing; if the action is still running at the
  next tick, it fires again immediately (catch-up, buffered tick) - that is
  different, more complex logic; use it only when that is the actual intent
- Keep the loop minimal: `select` with `ctx.Done()` + timer case, no extra
  branching around the wait
- Comment the timer case when its semantics are non-obvious

```go
for {
    runOnce(ctx)

    select {
    case <-ctx.Done():
        return nil
    // Run again only after a full interval.
    case <-time.After(interval):
    }
}
```

### Globals, embedding, builtins

- No mutable globals; swappable deps
  (e.g. `now func() time.Time`) become struct fields
- No embedding in public structs - delegate via fields (prefer field over
  embedding unless all exported methods belong); mutexes never embedded
- Don't shadow predeclared identifiers (`error`, `string`, `len`, ...)
- `init()`: deterministic, no env/IO/side-effect ordering; config in
  `main()`/`loadConfig()`; prefer named func for testability
- Exit only in `main()`: business logic in `run() error`,
  `main()` calls `os.Exit`/`log.Fatal` - nothing else

### Declarations

- Group related `const`/`var`/`type`; don't group unrelated; locally
  group adjacent vars in functions
- Top-level `var` without redundant type (`var _s = F()`);
  `:=` for locals with explicit value; `var filtered []int`
  over `filtered := []int{}`
- Unexported package-level vars/consts: prefix `_` (errors use `err`)
- Narrowest scope: `if err := f(); err != nil`; keep consts inside
  the function unless shared or a contract
- Format strings as `const` so vet can analyze; name custom
  Printf-style funcs ending in `f` (`Wrapf`)

### Mocks

- STRICT: a mock is only ever produced by `mockgen`. Writing a mock by hand is
  a defect: the file drifts from the interface and the suite keeps passing
  against a contract the code no longer has. `mockgen` is part of the toolchain
  (`task install-lint` style bootstrap), and a repository that has no generated
  mocks yet gets them from the generator, not from a copy paste
- STRICT: the generation command lives in the build file - `taskfile.yaml`
  (preferred, this repo) or a `Makefile` - as a named target per consuming
  package, never in a shell script, a wiki page or a developer's shell history:

  ```yaml
  mocks-crawler:
    desc: "Generate mocks for internal/core/crawler"
    cmds:
      - mockgen --build_flags=--mod=mod -self_package github.com/example/project/internal/core/crawler -package crawler -destination internal/core/crawler/browser_mock.go github.com/example/project/internal/ports/crawler Browser,BrowserManager
  ```

  the flags are not optional:
  - `--build_flags=--mod=mod` so a dirty module cache does not break the run;
  - `-self_package <import path>` so the generated file does not import itself;
  - `-package <consumer package>` and `-destination <path inside it>`, so the
    mock lands next to the code that uses it and needs no import cycle;
  - a comma separated interface list at the end, so one target regenerates the
    whole set instead of growing one command per interface
- STRICT: no `//go:generate` next to the interface and no `go generate` as the
  entry point. The target in the build file is the single source of truth, so
  "which mocks exist" is answerable by reading one file, and CI can verify it by
  running the target and failing on a diff
- After changing a `ports` interface, re-run the target of every consuming
  package and commit the regenerated files together with the interface change;
  a review that sees an interface edit without the mock diff is an incomplete
  change
- Generated files are never edited by hand - fix the interface or the target and
  regenerate. A `//nolint` or a commented out method in a `_mock.go` is a sign
  the interface is wrong, not the generator
- Protocol test helpers (e.g. SOCKS5 test server), fakes that return static
  fixtures and benchmarks that need a cheap collaborator stay in `_test.go` and
  are not mocks: they are helpers, and the rule above does not apply to them

### Logging & comments

- `go.uber.org/zap` (JSON) to stderr; level from config;
  fields via `zap.String`/`zap.Error`
- Every logged value carries its unit, so a reader never has to guess what a
  bare number means:
  - `time.Duration` via `zap.String("<name>", d.String())` so the unit is
    IN the value: `"warmup": "1m0s"`, `"sample_interval": "5s"`,
    `"cpu": "1h31m25.5s"`. NEVER `zap.Duration` - it encodes as a float in
    seconds (`"warmup": 60`), which reads as a plain number and is
    indistinguishable from a ratio
  - sizes/ratios in the name, not in the value: `heap_mib`,
    `cpu_usage_threshold`, `goroutine_growth_min`
  - counts stay plain numbers (`procs`, `goroutines`) - a count needs no
    suffix
  - one dimensionless ratio per record: a value in `0..1` is a share, and the
    name ends with `_ratio` (`cpu_usage`), while a multiplier keeps `_factor`
    (`heap_growth_factor`)
  - a share of a resource never exceeds 1: clamp it (`min(share, 1)`) instead
    of logging 1.1, which reads as a bug
- A field name means the same thing in every message of the module: reuse
  `heap` and `procs` for the process stats rather than inventing a synonym
  per message
- Log the trigger evidence next to the trigger: when a rule fires, the log
  carries the number that crossed the threshold and how many checks in a row
  it held, so the decision can be checked without reading the code
- Messages ALWAYS start with uppercase (no exceptions)
- Named logger per entity: every usecase/core receives its own
  `log.Named("Poller")`, `log.Named("Subscriber")` wired in
  `internal/application`, so each
  record carries the emitting entity; never pass the bare root logger into a
  usecase/core constructor. The name matches the entity's type name
  (`Poller`, `Subscriber`, `NewsCollector`)
- Minimal comments: none - see the STRICT no-comments rule in `### Comments`
- Log messages carry the "why" instead: a record that names the trigger, the
  identifiers and the threshold replaces every comment a reviewer would write

### Metrics

- **Metric name, label set and subsystem are a CONTRACT.** A refactor -
  especially a performance one - adds no metric, renames nothing and changes no
  label. Dashboards and alerts are built on them
- A counter/histogram keeps its meaning: `AddTargetsProcessed(n)` still counts
  targets, `RecordTimeToSaveResult(d)` still times the save. When a refactor
  moves WHERE a metric is recorded (per batch, per flush, per worker), the
  number stays the same quantity, or the change is a breaking change and needs
  a decision, not a drive-by edit
- Never add a label to an existing metric "just for debugging" - cardinality
  explodes and the old series are orphaned. A per-worker/per-queue dimension
  belongs to the LOG (`zap.Int("worker", index)`), not to the metric
- A metric with no `Noop<Interface>` stub in `ports` does not exist yet

### Comments

- **STRICT, NO EXCEPTIONS: do NOT write comments in code.** No `//`, no `/* */`,
  no doc comments on types/functions/structs/fields, no inline explanations, no
  "why" notes, no "todo", no section banners, no godoc. The code is the
  specification. If a piece of logic needs a sentence to be understood, extract
  it into a well named function instead of annotating it. Nothing in this document
  is an invitation to comment: an example below that carries a comment shows the
  surrounding code, not a licence to annotate it
- **Exception: study examples.** Demo code under `examples/` MAY carry
  comments: a `// Command <name> ...` doc comment on `main` and short inline
  notes. Examples exist to be read and copied, so the annotation is the point.
  Every other package still follows the rule above; see
  [style_go_examples.md](./style_go_examples.md)
- **STRICT: comments only in English** - no Russian, no non-ASCII anywhere
  in Go code (comments, log messages, zap fields). Russian is rejected; it breaks
  the team's shared style
- **No long dashes in comments.** Never use the em dash (U+2014) or en dash
  (U+2013) in a comment; write the plain hyphen `-` instead
- **Existing comments are removed, not extended.** Touching a file means deleting
  the comments you see around your change. A diff that ADDS a comment is a defect
  and is rejected in review
- A comment that explains "why" is still a comment: forbidden. A comment that
  names a layer, a phase or a magic number is still a comment: forbidden. Only
  generated files, third-party code and license headers are exempt
- The ONLY place comments are allowed is the conversation with the user - explain
  the reasoning there, never in the file

### Performance (hot paths only)

- `strconv` over `fmt` for primitives;
  fixed strings → `[]byte` once; capacity hints when size known

## Tests

- **Every helper, method and pure function MUST be covered by unit tests** -
  no new function ships without a test. Cover branches, not lines: empty
  input, malformed input, boundary values, error path
  - exception: command entry-point packages (`cmd/**/commands`) - a `_test.go`
    file there is FORBIDDEN (see Entry point (`cmd/`)); logic that needs
    coverage lives in `internal/application` or `pkg`
  ```go
  func TestParseTime(t *testing.T) {
      tests := []struct{ name, give string; want time.Time; wantErr bool }{
          {name: "empty means now", give: "", want: now},
          {name: "cli layout", give: "2026-09-26 10:30:00", want: ...},
          {name: "wrong layout", give: "26.09.2026", wantErr: true},
      }
      // t.Run per case
  }
  ```
- What to test, by kind:
  - pure helpers/parsers (`pkg/utils`, converters, validators) → table-driven
    unit test in the same package
  - methods with dependencies → unit test with mocks/stubs (`Noop<Interface>`)
  - Application constructors and orchestration (`New<X>Application`, `Run`)
    → test the pure part (Application Options mapping, usecase selection) and
    keep the infra part behind a constructor dependency or an interface
  - command entry points (`cmd/**/commands`) and Application constructors that
    touch real infra → not unit tested by design, and a `_test.go` file in a
    command package is FORBIDDEN; ALL logic worth testing must live in an entity
    method, an Application method or `pkg/utils`, never in the cobra handler
- Coverage is checked per package, never with the full suite:
  `go test -cover ./internal/usecases/collector/... ./pkg/utils/`
- Table-driven with subtests when logic repeats:
  `tests`/`tt`; `give`/`want`; `t.Run` per case
- Omit field names only for ≤ 3-field cases / short bodies; don't mix
  mocks + `shouldCallX` flags in one table (one `shouldErr` ok)
- `t.Parallel()` only with an iteration-scoped variable copy (`tt := tt`)

### Assertions

A test is arrange, act, assert, and nothing else. **Minimalist** so a red run
names the one thing that broke, **robust** so the answer is the same on every
machine and in every hour, **clean** so the next reader needs no commentary.

- **A test is a list of assertions, not a program.** No `if`/`else`, no
  `switch`, no loop, no nesting, no early `return` in the middle: every branch
  is a second thing to read and a second thing to be red about, and only the
  first false branch is ever reported. When a check needs a condition, the
  condition is a case in the table and gets its own `t.Run`
  ```go
  // WRONG - four branches to hold in the head, and a red run reports one
  if file.Dir != "/tmp/cleaner_profile_1" {
      t.Errorf("dir = %q", file.Dir)
  } else if len(file.Data) == 0 {
      t.Errorf("empty profile")
  } else if file.Name == "" {
      t.Errorf("no name")
  }

  // OK - three statements, and all three are reported if more than one is false
  require.Equal(t, "/tmp/cleaner_profile_1", file.Dir)
  require.NotEmpty(t, file.Data)
  require.NotEmpty(t, file.Name)
  ```
- **`testify` is the only assertion library** - `require` and `assert`, both
  from `github.com/stretchr/testify`, nothing hand-written. The stdlib
  `testing` carries no assertion, so reaching for `if got != want` means
  rebuilding what the library already does
- **BOTH `require.*` and `assert.*`, each for its own job.** They differ in
  one thing: `require` stops the test at the first failure, `assert` records
  it and goes on. So `require` guards what the lines below it depend on - a
  value that has to be non-nil, an error that has to be absent - and `assert`
  checks the independent properties of a value that is already in hand, so one
  red run shows every one of them
  ```go
  // OK - require for what the next line dereferences
  require.NoError(t, err)
  require.NotNil(t, got)

  // OK - assert for the independent facts about got, all in one red run
  assert.Equal(t, want.Name, got.Name)
  assert.Equal(t, want.Dir, got.Dir)
  assert.Equal(t, want.Data, got.Data)
  ```
  Choosing wrong is the defect and it fails in both directions: `assert` on a
  value that is nil walks the test into the panic and hides the real reason,
  while `require` on a row of independent checks throws the other failures away
  and makes the reader re-run the suite once per finding
- **STRICT: assert the exact value, never a pattern.** A regex names a whole
  set of answers instead of the one the code owes, so it both hides the defect
  it was written to catch and goes stale the moment the format moves. `regexp`
  is for input that is genuinely unbounded (free text, a third party payload)
  and has nothing to compare against
  ```go
  // WRONG - green for a three digit field and for a four digit one, so the
  // answer depends on the hour the suite ran in and a broken name still passes
  require.Regexp(t, `^\d{4}_\d{1,2}_\d{1,2}_\d{3,4}_cleaner_mem`, file.Name)

  // OK - the one string the code has to produce
  require.Equal(t, "2026_9_28_0902_cleaner_mem.profile", file.Name)
  ```
- **No hand-rolled assertions.** No `if got != want { t.Fatalf(...) }`, no
  local `assertEqual(t, got, want)`, no `checkX` that reimplements what the
  library does, no helper that hides which value failed. Every assertion is a
  `testify` call at the place of the failure, where the reader sees expected
  and actual without jumping. Same for fixtures: build the value with the
  stdlib (`fmt.Sprintf`, `strings.Builder`), never with a hand-written
  builder type
- **Compare the whole value, not a piece of it.** A test that pulls one field
  out of a struct and compares that field asks the reader to trust the rest;
  compare the struct (`require.Equal(t, want, detection.Stats)`).
  `require.Len`/`require.Contains` are for collections too large to spell out,
  and `require.ElementsMatch` over `require.Equal` only when the order is
  genuinely not part of the contract
- **No tolerance around a measurement of the host.** A test that compares a
  share of the processor, an elapsed interval or a size read off the machine
  answers differently on a busy CI runner than on a laptop, and no `delta`
  makes that honest: contention can only push such a number down, so the test
  turns red while the code is right. Mock the source or drop the measurement -
  a timing measurement belongs in a benchmark, not in a test that must be
  green
  ```go
  // WRONG - red or green on how loaded the runner is
  require.InDelta(t, 0.5, loaded, 0.1)

  // OK - the input is fixed, so the output is fixed
  require.Equal(t, 0.4, detector.cpuShare(previous, current, time.Second))
  ```
- **Pin everything the environment moves.** No `time.Now()` inside an
  expectation: `fmt.Sprintf("%d", time.Now().Year())` is not a fixture, it is
  the answer to the very question the test asks. The time comes from the
  injected `now func() time.Time` field (see Globals rule), which leaves the
  expected name a literal the reader can see
  ```go
  // WRONG - the name holds the minute the suite happened to start in
  require.Regexp(t, `_\d{3,4}_cleaner_mem\.profile$`, file.Name)

  // OK - the clock belongs to the test
  at := func() time.Time {
      return time.Date(2026, time.September, 28, 9, 2, 0, 0, time.UTC)
  }
  profiler := NewProfiler(log, detector, capture, dir, storage,
      WithAppName("cleaner"),
      WithClock(at),
  )
  require.Equal(t, "2026_9_28_0902_cleaner_mem.profile", file.Name)
  ```
- **A test that cannot fail is not a test.** After writing an assertion, prove
  it is load-bearing: change the expected value once and watch it go red. A
  `require` that never fired is a comment with parentheses

### Running tests (PROHIBITED)

- NEVER run the full suite: `go test ./...` is FORBIDDEN in any repo
  with integration tests - one untagged `_test.go` file silently hits
  live infra (Postgres/Telegram/LLM) and destroys production data
- Allowed instead:
  - unit only: `make test-unit`
  - selective packages: `go test ./internal/usecases/collector/...`
- Integration tests (`make test-integration`) run ONLY on an explicit
  request; never trigger them on your own

### Unit vs integration

- Unit tests never touch live infra; integration tests need real
  Postgres, a Telegram session, or LLM services
- Gate every integration test file with a build tag as its first line,
  blank line before `package`:
  `//go:build integration`
- Name integration files by what they cover (`news_test.go`,
  `send_test.go`, `client_integration_test.go`); MUST tag every one of
  them. Helpers used only by integration tests (`common_test.go`)
  carry the same tag - otherwise plain builds break or stay dead code
- The build tag is the ONLY gate: no `testing.Short()` skips, no
  `t.Skip` for "not now" - un-tagged runs exclude the file at compile
  time, tagged runs execute it
- Integration code reads infra coordinates from `config.toml`
  (DSN via `infrastructure.SetupPostgresFromConfig`, session path from
  config); never hardcode hosts/ports/credentials in test files
- Commands (mirrored in Makefile):
  - unit: `make test-unit`
  - integration: `make test-integration`
  (`go test -tags integration ./...`)
  Makefile targets: `test-unit` / `test-integration`

## Linting

Canonical linters via golangci-lint:
`errcheck`, `goimports`, `revive`, `go vet`, `staticcheck`

- The installed `golangci-lint` binary MUST be built with a Go toolchain not
  older than the `go` directive in `go.mod`; an older build refuses to start
  with `can't load config: the Go language version ... is lower than the
  targeted Go version`. Never lower the directive to appease the linter -
  upgrade the binary: `go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest`

## Verification (after every change)

Mandatory after ANY code change, before moving on to the next
task or committing: run the following and fix any failures:

- `gofmt -l .` prints nothing (the linter's `goimports` does not replace this
  gate: it only sees files the linter loads, `gofmt` sees the whole tree)
- `golangci-lint run ./...`
- unused args/receivers audit (see Functions rule): `golangci-lint run
  --no-config --default=none --enable=unparam ./...` plus a check of every
  touched file for dead parameter names
- mocks in sync with the ports they mock: run the `mocks-*` targets of the build
  file (see Mocks rule) and `git diff --exit-code` - a diff here means a mock
  was hand edited or an interface changed without regeneration
- unit tests: `task tests-unit` (report: junit-unit.xml)
- integration tests: `task tests-integration`
  (`-tags integration`, report: junit-integration.xml)

Unit and integration tests must pass; no linter issues reported.
Never finish a task or commit while golangci-lint or tests fail.

## Self-review checklist (before showing the diff)

The rules above are mechanical enough to be checked by reading the diff once,
top to bottom. A change is not ready until every line below is true - these are
the findings that actually reach review, in the order they get reported:

- [ ] no function/method over 30 lines, signature and blank lines included
- [ ] no anonymous function, closure or func-typed field outside
      `group.Go(func() error {...})`
- [ ] no `context.Background()`/`context.TODO()` in production code; `ctx` is
      never a struct field or a constructor argument, only the first parameter
      of an entry method; cleanup that outlives cancellation is
      `context.WithoutCancel(ctx)` at the call site; no unused `ctx` parameter
- [ ] no magic number in production code; every literal is either a config
      field or a named `const` in the adaptor that owns the protocol limit
- [ ] no constructor default for an operational value (`if options.X == 0`)
- [ ] `cmd/`: the command file is a cobra shell + flags + one `run<Command>`
      handler that constructs an Application (no `ctx` argument),
      `defer Shutdown()` and calls `Run(cmd.Context())`; no `common.go`, no
      `app` struct, no wiring, no private helpers
- [ ] `internal/application`: one Application per command (`GenApplication`,
      `SetupApplication`), never split into sub-apps/builders; every
      Application has `Run(ctx)`, `Debug(ctx, ...)`/`Analyse(ctx, ...)` and
      `Shutdown()`
- [ ] ≤4-arg signatures and calls on ONE line; 5+ args wrapped one per line
- [ ] no bare scoping braces, no `else` after a return, no discarded errors
      (`_, _ =`, `_ = f()` outside exit-time cleanup)
- [ ] no unused parameter or receiver names (`args` → `_`, `bb` → no name)
- [ ] every config field of the touched app is present in its TOML with the
      exact struct tag, in struct order, and in the config test fixture
- [ ] the docs of the touched app describe the new behaviour (keys, defaults,
      protocol limits)
- [ ] `gofmt -l .` empty; `golangci-lint`, `unparam`, `mocks-*` diff,
      `task tests-unit` all green

## License

- Every project: `LICENSE` (Apache 2.0) +
  `NOTICE` (name + `Copyright 2026 Author <email>`)
- README ends with a `## License` section (Apache License 2.0)

## References

Full code examples, rationale and templates: `style_go.detail.md`
