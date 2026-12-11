# Go Style Guide

Canonical rules for this project's Go code.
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
- **Exception: `examples/`.** Demo commands under `examples/` MAY carry
  comments: a `// Command <name> ...` doc comment on `main` and short inline
  notes. Examples exist to be read and copied, so the annotation is the point.
  Every other package still follows the rule above; the exception is scoped to
  the `examples/` directory only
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

## Project architecture

Code strives toward **hexagonal architecture** (ports & adapters) and **DDD**:
business rules live in the core behind ports, infrastructure is plugged in from
the outside, and domain language names the concepts. Existing code that does
not conform is a reason to move toward this shape as it is touched, never an
excuse to keep the violation. `cmd/` is a thin CLI entry, and every command's
dependency graph is owned by exactly one Application in
`internal/application`.

### Hexagonal layout

```text
cmd/                    CLI entry: flags, Application lifecycle
internal/application    composition root: one Application per command, DI
internal/domain         consts, errors - zero deps
internal/ports          interfaces (contracts), per component
internal/core           business logic - depends on ports only
internal/adaptors       concrete ports implementations; receives ready clients via ctor
internal/config         TOML + env via generic Load[T]
internal/infra          ONLY external-client constructors: logger, DB, broker, API
pkg/                    public shareable code
```

- Dependencies: `cmd --> application --> adaptors/core/infra/config`,
  `adaptors --> ports`, `core --> ports`, `domain` standalone
- `application` is the ONLY composition root: it creates infra clients,
  adaptors, services/usecases and injects them through constructors
- `cmd` never imports `adaptors`, `core` or `infra`; it only parses flags,
  constructs an Application and calls `Run`
- `core` never imports `application`/`adaptors`/`infra`
- `core` touches infrastructure only through `ports`: no direct
  OS/network/DB calls in `core` (e.g. `os.Remove` in a `core` entity →
  add a method to a `ports` interface and implement it in an adaptor)
- **Repository/protocol specifics NEVER reach business logic and are never
  promoted to `domain` to "share" them**: table and column names, SQL
  identifiers, storage keys, bucket/catalog/queue names owned by an adaptor
  stay inside that adaptor. Moving `pre_crawling` from the repo into a
  `domain` const (or into a `core` log line, `zap.String("table", ...)`) is
  still a defect: `domain` and `core` then know the storage schema, and the
  business logic is coupled to one concrete implementation. Such a value has
  exactly ONE owner - the adaptor that speaks that protocol (see Values) - and
  when the business logic needs to report the fact, it speaks in concepts
  (mode, origin, source), never in storage names
- Every `ports` interface injected into a core entity has a companion
  `Noop<Interface>` stub in the same `ports` file: methods return zero
  values, no logic/data (e.g. `NoopBroker`); used in tests and when a
  feature is disabled by config instead of the real entity
- Principles: low coupling (depend on ports), high cohesion,
  consistency (one style per file/package)
- Core entities with many dependencies: decompose into up to 2 sub-entities,
  each with a unique responsibility zone; goal: constructor of ≤ 4 args -
  log (if present), sub-entity, sub-entity, `...Option`; more entities
  reintroduce the telescoping constructor and God class anti-patterns.
  **This does NOT apply to `internal/application`**: one Application owns the
  whole dependency graph of one command and is never split into sub-apps,
  builders or companion structs
- Static files: `assets/`, read via `os.ReadFile` (not `go:embed`),
  mounted `:ro`, absolute path in config
- Config: `.env` via godotenv, TOML via cleanenv;
  env overrides TOML via `env:"..."` tags
- `config.toml` gitignored; `config.example.toml` committed

### infra and adaptors (STRICT)

- **`internal/infra` contains ONLY functions that create external clients**:
  logger, DB, API, broker, S3, HTTP. Nothing else - no business logic, no
  adaptor code, no helpers for a protocol, no tests.
- One minimal function per dependency: a piece of config in, a concrete client
  out, e.g.
  `func SetupLLMClient(cfg config.LLM, log *zap.Logger) (*openai.LLM, error)`.
- **External clients are instantiated ONLY in `internal/infra`.** Calling
  `openai.New`, `pgxpool.New`, `redis.NewClient`, `kafka.NewWriter` or any
  other client constructor in `cmd/`, `internal/application`,
  `internal/core` or `internal/adaptors` is a defect.
- **`internal/adaptors` contains ONLY concrete implementations of
  `internal/ports` interfaces** plus their private implementation details.
- **An adaptor NEVER creates an external dependency.** It receives already
  instantiated clients and other dependencies through its constructor.
- **An adaptor NEVER accepts a dependency through an interface.** The
  constructor parameter is the concrete client type: `*openai.LLM`,
  `*pgxpool.Pool`, `*redis.Client`, never a locally declared interface such as
  `contentGenerator`. Interfaces belong to `internal/ports` and describe what
  the adaptor exposes, not what it consumes.
- **Adapters always explicitly accept the concrete client**: the caller sees
  exactly which client is injected, and the adaptor cannot swap it for an
  internal fake.
- **`internal/application` is the only wiring point**: it calls the
  `internal/infra` constructors and passes the resulting concrete clients
  into the adaptor constructors. `cmd/` only constructs the Application.

### SQL queries (repository adaptors)

- **A query whose SHAPE varies between calls is built with
  `sq "github.com/Masterminds/squirrel"`, never by string concatenation.**
  "Shape varies" = optional filters, a dynamic WHERE/ORDER/LIMIT, a variable
  column list or a variable set of keys. Concatenating input into SQL is an
  injection; hiding it behind `fmt.Sprintf` is the same defect one level
  deeper. A FIXED parameterised query (`$1..$n` placeholders) stays a plain
  string `const` - squirrel is for variability, not for every statement
  ```go
  // WRONG - the WHERE grows by concatenation; a quote in ticker is injection,
  // and the caller must remember the leading/trailing spaces
  const query = `SELECT id FROM candles WHERE symbol_timeframe_id = $1`
  if ticker != "" {
      query += " AND ticker = '" + ticker + "'"
  }

  // WRONG - same injection, just hidden behind fmt
  query := fmt.Sprintf(baseQuery, extraCondition)

  // OK - the shape is fixed: placeholders carry the values
  const query = `SELECT id FROM candles WHERE symbol_timeframe_id = $1 AND time > $2`

  // OK - the shape varies: squirrel composes the parts and returns the args
  qb := sq.Select("id", "ticker").From("candles").
      Where(sq.Eq{"symbol_timeframe_id": stfID})

  if ticker != "" {
      qb = qb.Where(sq.Eq{"ticker": ticker})
  }
  if limit > 0 {
      qb = qb.Limit(uint64(limit))
  }

  query, args, err := qb.PlaceholderFormat(sq.Dollar).ToSql()
  ```
- Values travel as squirrel args (`sq.Eq{...}`), never interpolated into the
  query text; the final statement is executed as `pool.Query(ctx, query, args...)`
- The builder lives in the repository adaptor that owns the tables; the query
  text and the column names never leak upward (see Repository/protocol
  specifics above)

### Migrations (STRICT)

- **A migration changes STRUCTURE ONLY**: create/alter/drop tables and columns,
  add/remove indexes, constraints, policies, hypertables and triggers. Nothing
  else.
- **STRICT: a migration NEVER touches data.** No `INSERT`, `UPDATE`, `DELETE`,
  `TRUNCATE`, no `INSERT ... SELECT` backfill, no seed rows, no value
  normalisation, no copy between tables, no DML of any kind - not even behind a
  guard, a `WHERE`, or a `IF NOT EXISTS` style check.
- **Data movement, backfills, seeds and one-off fixes are ALWAYS done manually**,
  as a separate script, **before the service starts**. Such scripts live OUTSIDE
  `migrations/` (for example `scripts/`), are run by hand, and are never executed
  by goose/the migrator.
- A migration that writes rows is a defect and is rejected in review: it is
  unpredictable on large tables, can lock or time out, is not portable across
  environments and mixes schema with data.
  ```sql
  -- WRONG - the migration writes data
  -- +goose Up
  INSERT INTO calc_progress (symbol_timeframe_id, alias, first_ts, last_ts)
  SELECT symbol_timeframe_id, 'iatr', MIN(time), MAX(time) FROM indicator_atr
  GROUP BY symbol_timeframe_id;

  -- OK - the migration only creates the structure
  -- +goose Up
  CREATE TABLE calc_progress (
      symbol_timeframe_id UUID NOT NULL,
      alias TEXT NOT NULL,
      first_ts TIMESTAMPTZ,
      last_ts TIMESTAMPTZ,
      PRIMARY KEY (symbol_timeframe_id, alias)
  );
  ```

### Application layer (`internal/application`)

- **One command = one Application entity** named `<Command>Application`:
  `GenApplication`, `SetupApplication`. The Application is the composition
  root of that command and owns its whole dependency graph.
- **STRICT: never decompose one Application into several entities.** No
  `app` + `common.go`, no `ApplicationBuilder`, no sibling wiring structs,
  no helper sub-applications. The Application is a single struct; its
  bootstrap, wiring, orchestration and helpers are methods on that struct.
  Adding a second struct for the same command is a defect.
- **The only extra types per Application are its input `<Command>Options`
  and the internal `dependencies` / `services` holders.** They carry data
  and ready dependencies, never behaviour variants.
- The Application is composition and orchestration, NOT a usecase: business
  rules and decisions stay in `internal/core`. The Application only selects
  dependencies from config, injects them, calls the usecase and renders the
  result.
- Applications are independent: one Application never imports or calls
  another. Shared logic goes to `internal/core` or `pkg`, never to a shared
  Application helper.
- **The package is organised in three fixed layers, in this order:**
  1. `dependencies.go`: a `dependencies` struct with every external client
     and adaptor - logger, DB, broker, S3, metrics, repositories. ONE method
     `newDependencies()` creates them in order and returns `*dependencies`.
  2. `services.go`: a `services` struct with the usecases and core entities -
     browser managers, stealth, geo, crawler, profiler. ONE method
     `newServices(deps)` injects the ready deps and returns `*services`.
  3. `Run` / `Debug` / `Analyse`: only orchestration. They collect the
     services as one task slice, start them through a single `errgroup` loop
     and contain no wiring.
- **STRICT: all infrastructure is created in `newDependencies` only.** No
  other method may create a logger, pool, broker, S3 client or metrics
  manager, and Postgres gets no early `setupPool` of its own. If the method
  cannot be kept small, split it into private setup steps on `dependencies`
  that `newDependencies` calls in order - never into separate bootstrap
  methods on the Application.
- `dependencies` and `services` are internal data holders, not
  sub-applications: they may only carry ready clients/usecases and a
  `Close` method. They never parse config, never select a mode and never
  start tasks.
- **Constructor**: `New<Command>Application(path string,
  opts <Command>Options) (*<Command>Application, error)` (without the error
  only when initialization cannot fail). It receives parsed arguments and
  NEVER `context.Context` or `*cobra.Command`. The constructor only loads
  config and builds the struct; it creates no infra and no context.
- **Bootstrap order is strict and lives in the entry method**: `Run(ctx)`,
  `Debug(ctx, ...)` or `Analyse(ctx, ...)` receives the signal-aware context
  as its FIRST argument, then calls `newDependencies(ctx)`, then
  `newServices(deps)`, stores both on the Application and logs startup.
  Nothing else is initialised on the side.
- **`Run(ctx context.Context) error`** is the only entry method for a service
  command. It resolves the mode, chooses the variant locally and starts the
  task slice; it contains no wiring.
- **No mode-selected field**: a method value or function chosen by a mode is
  selected locally in `Run` or bound in a dedicated entity. Never assign it
  to an `Application` field such as `a.start = a.startByMode(mode)`.
- **`Shutdown()`** (or `Close()`) releases resources in reverse creation
  order: `services.Close()`, then `deps.Close()` (clients, logger sync). The
  signal context is cancelled by the entry point with `stop()`, never
  by the Application. It must be safe after `Run` and after a failed
  bootstrap. `cmd` always keeps exactly one `defer app.Shutdown()`.
- **No leak on partial init**: if a later bootstrap step fails, release the
  resources already created before returning the error.
- **Config conversion stays in the Application**: `config.ToDomain()` is
  called next to the usecase that consumes it, never inside `infra` or an
  adaptor.
- **Naming and files**: one package per command, never a package or a layer
  per command. The Application struct, its Options, the constructor, `Run`,
  `Shutdown` and the private builders all live in that package, split by
  responsibility (`application.go`, `dependencies.go`, `services.go`,
  `crawler.go`, `browser.go`, ...). Every file contains methods of the same
  Application; a new file is never a new entity.
- If an Application grows, extract another method on the same Application;
  never a new entity. A new command gets a new Application, never a
  sub-application of an existing one.

### Entry point (`cmd/`)

- **`main.go` is a dumb assembler**: root command + `Setup*` factories +
  signal-aware context + `ExecuteContext`; the only place with `os.Exit`. No
  config, no logger, no Application bootstrap, no adaptor/usecase wiring, no
  business logic
  ```go
  ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)

  rootCommand.PersistentFlags().StringP("config", "c", "config.toml", "Path to config file")
  rootCommand.AddCommand(commands.SetupCommandRun())

  err := rootCommand.ExecuteContext(ctx)
  stop()

  if err != nil {
      os.Exit(1)
  }
  ```
- **`Setup*Command()` builds only the cobra shell**: `Use`, `Short`, `Example`,
  `RunE`, flags. Zero logic - it must be readable in one screen
  ```go
  func SetupCommandRun() *cobra.Command {
      return &cobra.Command{Use: "run", Short: "Run collector", RunE: runCollector}
  }
  ```
- **EVERY command fills the cobra `Example` field - STRICT, no exceptions.**
  `Example` is the help for a human: without it `--help` shows flag NAMES only,
  and the reader has to guess the order of the subcommands, the position of the
  positional arguments and the value of each flag. EVERY command of the
  `commands` package gets its own block - the root one, the parent one and every
  leaf one - because `--help` of a leaf must be readable without `--help` of
  its parent. A command that is hard to document is a command with too much
  going on
  ```go
  func SetupCommandCheckSMTP() *cobra.Command {
      return &cobra.Command{
          Use:   "smtp",
          Short: "Send a test message to the SMTP recipients",
          Example: `  # Send a test message to the SMTP recipients
  notificator check smtp

  # Send a test message to the SMTP recipients with an explicit config
  notificator check smtp --config configs/notificator.toml
  notificator check smtp -c configs/notificator.toml

  # Send a test message to the SMTP recipients inside the compose network
  docker compose run --rm notificator check smtp`,
          RunE: CheckSMTP,
      }
  }
  ```
  - the block is EXHAUSTIVE, not pretty: it lists EVERY combination a reader
    may type, and a missing combination is a missing invocation:
    - the shortest invocation, defaults only (`app check smtp`);
    - every own flag in the long (`--config x`) and short (`-c x`) form;
    - the positional arguments in the order the `Use` line declares them;
    - the non-obvious environment invocations (`docker compose run --rm app ...`,
      `make ...`) - only the ones that really exist in the repo
  - a command with no own flags still gets the block: the combinations differ
    by the subcommand path, the config flag and the environment invocation
  - formatting: a raw string literal, every line indented with two spaces,
    every group opened by a `#` comment that says what the group does, groups
    separated by a blank line. Cobra prints the block as is under `Examples:`
  - `Short` answers "what does it do", `Example` answers "how do I type it" -
    never a shortened invocation list in `Short` and never a duplicated
    description in `Example`
- **The command file is a thin entry point**: it contains ONLY
  `Setup*Command()`, one typed `<command>Flags` struct with a `parse` method,
  and one `run<Command>` handler. Everything else - config loading, logger,
  clients, adaptors, usecases, orchestration - lives in
  `internal/application/<command>.go`. There is no `common.go`, no `app`
  struct and no wiring in `cmd/`.
- **STRICT: command entry-point packages contain NO tests.** `cmd/**/commands`
  (for example `cmd/helpers/commands`, `cmd/crawler/commands`) is an entry
  point: it holds only the cobra shell, the typed `<command>Flags` struct and
  the thin `run<Command>` handler. A `_test.go` file in such a package is
  FORBIDDEN - never add `geoip_test.go`, `pre_crawling_test.go`,
  `usage_error_test.go` or any other test file under `cmd/`. A `run<Command>`
  handler, a `Setup*Command` factory and flag parsing are not a place for
  test-worthy logic: if something there needs a test, MOVE that logic into
  `internal/application` or `pkg` and test it there. This rule overrides the
  blanket "every function must be unit tested" requirement.
- **The `run<Command>` handler has exactly THREE steps** in this order:
  1. parse flags into the typed struct (`flags.parse(cmd)`);
  2. construct the Application from the parsed options (no `ctx` argument);
  3. `defer app.Shutdown()` and `return app.Run(cmd.Context())`.
  Phases are separated by a blank line, no `// Phase 1` banners
  ```go
  func runGen(cmd *cobra.Command, _ []string) error {
      var flags genFlags
      if err := flags.parse(cmd); err != nil {
          return err
      }

      configPath, err := cmd.Flags().GetString("config")
      if err != nil {
          return fmt.Errorf("get config flag: %w", err)
      }

      app, err := application.NewGenApplication(application.GenOptions{
          ConfigPath: configPath,
          Visual:     flags.visual,
          Provider:   flags.provider,
      })
      if err != nil {
          return err
      }
      defer app.Shutdown()

      return app.Run(cmd.Context())
  }
  ```
- **No bootstrap in `cmd/`**: the handler never loads config, creates a
  logger, opens a DB/broker, constructs an adaptor or a usecase, or reads
  business config. The only persistent flag read directly in the handler is
  `--config`, which is passed through Application Options. No helper
  re-reads it.
- **STRICT: command flags are parsed ONLY through a typed `xxxFlags` struct
  with a `parse` method.** A handler NEVER calls `cmd.Flags().GetString(...)`
  itself - no inline `_ := cmd.Flags()...` in the handler body. One struct per
  command, one `parse(cmd *cobra.Command) error` method, `var flags xxxFlags`
  declared with `var` (not `:= xxxFlags{}`)
  ```go
  type syncFlags struct {
      figi      string
      timeFrom  time.Time
      direction intervalIterator.IteratorDirection
      limit     bool
  }

  func (flags *syncFlags) parse(cmd *cobra.Command) error {
      directionRaw, _ := cmd.Flags().GetString("direction")

      direction, err := intervalIterator.ParseIteratorDirection(directionRaw)
      if err != nil {
          return fmt.Errorf("parse direction %q: %w", directionRaw, err)
      }

      timeFrom, err := utils.ParseTime(timeFromRaw, time.Now())
      if err != nil {
          return fmt.Errorf("parse time %q: %w", timeFromRaw, err)
      }

      flags.figi, _ = cmd.Flags().GetString("figi")
      flags.limit, _ = cmd.Flags().GetBool("limit")
      flags.direction = direction
      flags.timeFrom = timeFrom

      return nil
  }
  ```
  - `parse` CONVERTS and VALIDATES: raw strings become `time.Time`,
    `domain.Timeframe`, `uuid.UUID`; malformed values fail here, before any
    infrastructure is touched
  - fields are typed, not raw strings: `timeframe domain.Timeframe`, not
    `timeframeRaw string`
  - the handler then only passes flags into `<Command>Options`
  - a command with NO own flags (only the persistent `--config`) skips the
    struct - there is nothing to parse
  - a `xxxFlags.parse` method is NOT tested from inside `cmd/`; keep it a thin
    convert/validate step and cover the real logic in the Application or `pkg`
    (see the no-tests-in-command-entry-points rule)
- **One-shot and long-running commands use the SAME pattern**: parse flags,
  construct the Application, `defer app.Shutdown()`, and call the entry method
  with `cmd.Context()` (`Run(ctx)`, `Debug(ctx, ...)`, `Analyse(ctx, ...)`).
  A one-shot command does not reimplement the bootstrap and does not add a
  `newX(app)` helper; the entry method is the single bootstrap, while the
  constructor only loads config and builds the struct.
- **Every `fmt.Errorf` in a command wraps with `%w`** - a static message with no
  cause is `errors.New`; dropping the cause (`fmt.Errorf("load backup")`)
  is a bug, not a style
- **If the command handler outgrows 30 lines**, move conversion/validation
  into `<command>Flags.parse` or into Application Options; never create a
  `common.go`, an `app` struct or a wiring helper in `cmd/`.

### CLI errors vs internal errors (STRICT)

- **A CLI-usage error and an internal application error are reported
  DIFFERENTLY. This distinction is mandatory.**
  - a CLI-usage error (unknown flag, malformed flag value, failed
    `<command>Flags.parse` validation) shows the error AND the command help -
    `Usage`, `Examples`, `Flags` - so the human sees how to invoke the app;
  - an internal application error (config/DB/network failure, `context
    canceled`, an adaptor or usecase error) shows ONLY the error line. It MUST
    NOT print `Usage`/`Examples`/`Flags`. Dumping the invocation help on a
    runtime failure is noise and hides the real cause.
- **NEVER leave cobra's default.** By default a non-nil `Execute()` error makes
  cobra print `Usage` for EVERY failure, internal ones included. A plain
  `SilenceUsage: true` is also wrong - it silences the help for genuine CLI
  misuse. Classify the error instead:
  - root command sets `SilenceUsage: true` + `SilenceErrors: true`;
  - every CLI-validation error is wrapped in a dedicated `UsageError` (custom
    type with `Error()`/`Unwrap()`, e.g. `NewUsageError(err)`), returned from the
    `<command>Flags.parse` handling;
  - `rootCommand.SetFlagErrorFunc` wraps flag-parse errors in the same
    `UsageError`, so `--bad-flag` is treated as CLI misuse, not as internal;
  - `main()` prints `Error: <err>`; then, ONLY when the error is a
    `UsageError`, prints the target command's usage (`rootCommand.Find(args)` +
    `cmd.Usage()`), never for any other error.
  ```go
  rootCommand := &cobra.Command{
      Use:           "app",
      SilenceUsage:  true,
      SilenceErrors: true,
  }
  rootCommand.SetFlagErrorFunc(func(_ *cobra.Command, err error) error {
      return commands.NewUsageError(err)
  })

  if err := rootCommand.ExecuteContext(ctx); err != nil {
      fmt.Fprintf(os.Stderr, "Error: %s\n", err)

      if commands.IsUsageError(err) {
          if cmd, _, findErr := rootCommand.Find(os.Args[1:]); findErr == nil && cmd != nil {
              _ = cmd.Usage()
          }
      }

      os.Exit(1)
  }
  ```
  Wrapping the `SetFlagErrorFunc` callback is the ONE accepted anonymous-func
  exception in `cmd/` - the hook takes a `func`, and it is the only place that
  can turn a flag-parse error into a `UsageError`.
- The same split applies off `cmd/`: a library/usecase/adaptor returns the raw
  error; the decision "is this a usage error or an internal one" lives ONLY at
  the entry point, never inside business logic.

### Domain-level configuration types

- **Config-like constants/parameters (timeframes, windows, depths, limits, etc.)** MUST be defined in `internal/domain/` as typed structs, NOT as maps or raw primitives.
- Example: `TimeframeSettings { Timeframe, Window, Depth }` and `TimeframeSettingsMap map[Timeframe]TimeframeSettings` in `domain/timeframe.go`.
- **Conversion happens at the edge**: the Application (`internal/application`) loads TOML via `internal/config`, then calls `config.ToDomain()` to produce domain types. `cmd/` never imports `internal/config`.
- Internal packages (`usecases`, `adaptors`, `core`) receive **only domain types** via constructors — never `internal/config` types.
- Benefits: single source of truth, type safety, testability, no config-package leakage.

### Configuration file layout

- **Every config field appears in `config.example.toml` and the config test
  fixture 1-in-1, with the exact `toml` key of its struct tag, in the same
  order** - the example is the literal mirror of the brick it fills. A field
  missing from the example/fixture is a defect: the value is invisible in the
  documented shape of the app. Write the field even when it is empty, unused
  by this app or overridden by env - `catalog_profiler = ""` documents that the
  app has no profiler; silence documents nothing. A runtime `config.toml` MAY
  omit an optional value; the consuming constructor then applies its own
  default (see Config wiring and defaults). A required value is never omitted.
  ```toml
  # WRONG - the key matches no tag, so it is silently ignored, and two real
  # fields are missing
  [storage.s3]
  bucket = "example-s3-bucket"
  catalog = "catalog_example"          # dead key

  # OK - all 8 fields of config.S3, in struct order
  [storage.s3]
  connectURL = "https://storage.yandexcloud.net"
  region = "ru-central1"
  accessKeyId = "secret"
  secretAccessKey = "secret"
  bucket = "example-s3-bucket"
  catalog_cleaner = "catalog_cleaner_example"
  catalog_classificator = "catalog_classificator_example"
  catalog_profiler = "catalog_profiler_example"
  ```
  `env:"..."` does not excuse a missing key in the example - the example is the
  documented shape of the app, the environment is a deployment override. A key
  in the file that no struct tag matches is dead weight and must be removed,
  not "fixed by renaming the field".
- **The file is read top-down like the program runs, so its order is part of
  the contract**: the order of sections in `config.toml` MUST be the same as
  the field order in the `internal/config` structs. Reordering a struct without
  reordering the file (and the config test fixture) is a bug
- **Three groups, in this order**:
  1. infrastructure - what the process needs to exist at all (`log`,
     `database`, brokers/clients), scalars first
  2. services in data-flow order - what produces data comes before what
     consumes it (collector → calculator → output)
  3. nested sections inside a service, also in data-flow order
     (poller → subscriber → notifier → sync → list of items)
- **A component's settings live under the service that uses them, never at the
  top level**: a news client owned by the collector is `[collector.news]`, not
  `[news]`
- **Parent values before children**: scalars of a table go in the parent table
  (`[calculator] windows_size`) above its subtables, arrays of tables
  (`[[calculator.strategist.strategies]]`) go last
- **One section per concept, one file per section**; a section exists only
  when the code reads it
- **No empty or speculative sections**: no brokers in the code, no brokers in
  the file; add the section together with the code that consumes it
- **Validation follows the same order** as the layout: `Config.Validate` checks
  infrastructure, then the services in pipeline order
- Values are never duplicated between levels - a nested section holds only
  what its own component needs, everything shared stays in the parent

### Config packages (composable config) - STRICT, NO EXCEPTIONS

**STRICT: every application config is COMPOSED from shared bricks, never
duplicated.** A shared struct (`Log`, `Database`, `Cache`, `Broker`, `S3`,
`Metrics`, ...) has exactly one definition in `internal/config/*.go`.
An application package `internal/config/[app]/` only composes those bricks with
its own sections.
A repeated config struct inside two app packages is a defect, even when the
fields are identical today.

**Canonical layout - follow it literally:**

```text
internal/config/
  loader.go              # func Load[T any](path string, cfg *T) error
  log.go                 # shared brick: type Log + Validate
  postgres.go            # shared brick
  [app]/
    config.go            # type Config struct { Log config.Log; DB Databases; ... }
    loader.go            # func Load(path string, cfg *Config) error
    [section].go         # one file per app-specific section + Validate
    config_test.go       # loads a temp TOML and asserts the whole Config
```

Reference implementation: `internal/config`.

One file per application, config code split into shared bricks and per-app
packages:

- **`configs/[app].toml` - one file per app**, file name == the binary in
  `cmd/[app]/`; `--config` defaults to that path. No `dev`/`prod`/`local`
  suffixes unless the project really runs several environments (then
  `configs/[app].[env].toml`). Never one shared `config.toml` for all apps:
  every app then carries the sections of apps it does not run
- **`internal/config/*.go` - shared bricks only** (`Log`, `Database`,
  `Timeframes`, ...) plus ONE generic loader:
  ```go
  func Load[T any](path string, cfg *T) error
  ```
  No reading, merging or env-overriding logic anywhere else - no per-app
  `cleanenv` calls
- **`internal/config/[app]/` - the `Config` of one app**, composed of the
  bricks plus its own sections, one file per section, plus a thin typed
  wrapper so callers never write the generic:
  ```go
  func Load(path string, cfg *Config) error { return config.Load(path, cfg) }
  ```
- **A section belongs to the package of the app that reads it**: the syncer is
  used by the collector only, so it is `internal/config/collector/syncer.go`,
  not a common brick
- **A brick is promoted to `internal/config/` only when 2+ apps read it**;
  duplicating a brick per app is worse than one shared definition, but a
  single-consumer struct is not a brick
- **The Application for `[app]` imports only `internal/config/[app]/`** -
  an app never reads the config of another app; if it needs those values, it
  owns them in its own file. `cmd/` never imports config packages.
- **Alias the config package when its name collides** with a usecase of the
  same name (`calculatorConfig "…/internal/config/calculator"` next to
  `calculator "…/internal/usecases/calculator"`)
- **`Validate()` is not called by `Load`**: loading stays a pure read. The
  Application constructor calls `Config.Validate()` exactly once right after
  loading (see the STRICT single-place rule below). Validation methods use
  value receivers, otherwise ozzo's `Validatable` detection never fires on a
  struct field
- **Config validation only through `github.com/go-ozzo/ozzo-validation/v4`**:
  a `Validate` method is built with `validation.ValidateStruct` and built-in
  rules (`Required`, `Min`, `Max`, `Length`, `Match`, ...); a hand-written
  `if` ladder returning `errors.New` for config validation is forbidden
- **STRICT, NO EXCEPTIONS: config validation happens in EXACTLY ONE place -
  the application's `Config.Validate()`.** It is the single entry point for
  every rule of the whole config and is called exactly once, in the Application
  constructor right after `Load` (or at the very top of the single entry
  method), and NOWHERE else.
  - Never call `Validate()` (or any section validator) from a usecase, an
    adaptor, a core entity, a `bootstrap`/`newDependencies`/`newServices` step,
    a mode resolver, a command handler or any other method. Every layer below
    the Application receives values that are already validated.
  - A section/brick validator (`confRotator.validate`, `confNRD.validate`, ...)
    is PRIVATE and is invoked only by `Config.Validate`. It is never exported,
    so no other package can call it, and it never appears in
    `internal/application`.
  - `Config.Validate()` composes all section validators plus the cross-field
    rules that span sections (e.g. `rotator.retention >= duplicate_ttl`), in the
    same order as the configuration file layout (see Validation order above).
  - If a value must be checked before use, that check is a validation rule and
    belongs in `Config.Validate()`, not in a scattered runtime guard at the
    call site. A `Validate()` call next to the code that consumes a field is a
    defect and is rejected in review.
  - A test covers `Config.Validate()` with a table: one valid config and one
    failing case per rule. Section validators may have their own table tests,
    but in production they are reachable only through `Config.Validate()`.
- **`env-default:"…"`, not `default:"…"`** - that is the tag cleanenv honours;
  `default:` is silently ignored
- Each app package carries a `config_test.go` that loads a temp TOML and
  asserts the whole struct; `internal/config` tests the generic loader
  (env override, defaults, missing file) and the shared bricks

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

## Infrastructure

- Files: `Dockerfile` (multi-stage builder→alpine), `docker-compose.yaml`,
  `Makefile`, `.env`, `config.toml`(ignored) + `config.example.toml`
- Deployment: verify locally → commit → `git pull` on server →
  `docker compose build --no-cache && docker compose up -d --force-recreate`
  → check logs
- Compose: pre-built image only; `${VAR:-default}`; config/assets `:ro`;
  `restart: unless-stopped`; cap logs (`max-size`/`max-file`)
- Makefile: `include .env` + `export`; `APP_NAME ?=` used by all
  docker commands

## License

- Every project: `LICENSE` (Apache 2.0) +
  `NOTICE` (name + `Copyright 2026 Author <email>`)
- README ends with a `## License` section (Apache License 2.0)

## References

Full code examples, rationale and templates: `style_go.detail.md`
