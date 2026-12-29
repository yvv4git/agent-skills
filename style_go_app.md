# Go Application Style Guide

Rules for organizing a Go application/service project.
General Go code requirements: [style_go.md](./style_go.md).
Study examples: [style_go_examples.md](./style_go_examples.md).
For Docker, configs, secrets, and compose wiring, follow [architecture_project.md](./architecture_project.md).

## Repository layout

- `cmd/` contains one package per binary: the cobra shell, flags and a thin handler.
- `internal/` contains application code: `application`, `domain`, `ports`, `core`, `adaptors`, `config`, `infra`.
- `pkg/` contains shareable code with no project dependencies.
- `configs/` contains one TOML file per app; `config.example.toml` is committed, the runtime file is gitignored.
- `assets/` contains static files mounted into the container.
- `docker/` contains per-service Dockerfiles and service-local runtime configs.
- `Makefile` (or `taskfile.yaml`) holds the common targets.
- `.env.example` is committed; `.env` is gitignored.
- `LICENSE` and `NOTICE` live at the repository root.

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
- **Docs of the touched app describe the new behaviour** (config keys, defaults,
  protocol limits, commands): update its README/config docs in the same change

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
  `Execute`; the only place with `os.Exit`. No config, no logger, no
  Application bootstrap, no adaptor/usecase wiring, no business logic
  ```go
  rootCommand.PersistentFlags().StringP("config", "c", "config.toml", "Path to config file")
  rootCommand.AddCommand(commands.SetupCommandRun())

  if err := rootCommand.Execute(); err != nil {
      os.Exit(1)
  }
  ```
- **STRICT: a signal-aware context is created at the command entry point from
  the PARENT context, never from `context.Background()`.** In a cobra command
  handler use `ctx, stop := signal.NotifyContext(cmd.Context(), os.Interrupt,
  syscall.SIGTERM)` and `defer stop()`. Every command derives from
  `cmd.Context()` (only the root command falls back to
  `context.Background()`), so Ctrl+C stops ANY command - including one-shot
  commands - and the cancellation of the calling context is never dropped. A
  new `context.Background()` / `context.TODO()` inside a command handler or an
  Application is a defect
  ```go
  // WRONG - loses the parent context and its cancellation
  ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)

  // OK - derives from the command's parent context
  ctx, stop := signal.NotifyContext(cmd.Context(), os.Interrupt, syscall.SIGTERM)
  defer stop()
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
  3. create the signal-aware context from `cmd.Context()`, `defer stop()`,
     `defer app.Shutdown()` and `return app.Run(ctx)`.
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

      ctx, stop := signal.NotifyContext(cmd.Context(), os.Interrupt, syscall.SIGTERM)
      defer stop()

      return app.Run(ctx)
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
  construct the Application, `defer app.Shutdown()`, create the signal-aware
  context from `cmd.Context()` and call the entry method with it (`Run(ctx)`,
  `Debug(ctx, ...)`, `Analyse(ctx, ...)`).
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
- **How NOT to print an error** - each shape below is a defect:
  ```go
  // WRONG - cobra default: the Usage block is dumped for a runtime failure
  return fmt.Errorf("connect redis: %w", err)

  // WRONG - ad-hoc toggling in the handler: the CLI/app decision is hidden in
  // control flow, a later error silently inherits it, and genuine CLI misuse
  // loses its help
  cmd.SilenceUsage = true
  return fmt.Errorf("connect redis: %w", err)

  // WRONG - printing the help by hand on a runtime failure
  cmd.Usage()
  return fmt.Errorf("connect redis: %w", err)
  ```
  NEVER set `cmd.SilenceUsage` inside a `run<Command>` handler or a
  `<command>Flags.parse`: the usage/no-usage decision is made ONCE in `main()`
  by classifying the error, never toggled per return.
- **How to print an error** - classify at the entry point, print in `main()`:
  ```go
  // CLI misuse: wrap it so main() adds the Usage block
  if err := flags.parse(cmd); err != nil {
      return commands.NewUsageError(err)
  }

  // Internal failure: return it as is; main() prints only the error line
  return fmt.Errorf("connect redis: %w", err)
  ```
  The error line goes to stderr, the usage block goes to the command's own
  output, and both are emitted exactly once.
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

