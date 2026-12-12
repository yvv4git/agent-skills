# Rust Style Guide (Examples)

Rules for organizing small Rust example/study code (like `study/stage-*`).

## Scope

- This document defines how to structure Rust examples.
- Goal: each example is easy to read, run from IDE, and test independently.

## Crate layout

- `src/main.rs` is the entry point only.
- `main.rs` must not contain example logic. It only declares modules and calls their demos.
- One example case = one module file (e.g. `option.rs`, `result.rs`, `if_let.rs`).
- Keep modules flat unless a subtopic really needs a directory (`mod.rs`).

Example:

```rust
mod option;
mod result;

fn main() {
    println!("--- Result: parse ---");
    result::demo_parse();

    println!("--- Result: propagate ---");
    result::demo_propagate();

    println!("--- Option: find ---");
    option::demo_find();
}
```

## Example module contract

- Each example file exposes one public entry function per case: `pub fn demo_<topic>()`.
- Do not keep one large `demo()` for multiple cases; split into focused demos by case/aspect.
- Each `demo_<topic>()` runs one case and prints observable output.
- Helper functions/types/enums stay in the same file and are private by default.
- Do not put unrelated concepts into one file; split by concept. Within a concept, use separate `demo_<topic>()` functions for cases.

## Comments

- Comments explain the concept being demonstrated, not obvious syntax.
- Comment order in demos/examples (required): **сначала определение** (`X - это ...`, что это за конструкция/тип), **потом проблема** (какую боль/неопределённость решает), затем решение/зачем так сделано (что будет без этого).
- Prefer showing the problem and the solution in the same example (e.g. manual `match` vs `unwrap_or`, move problem vs borrow/clone) when it stays small.
- For Rust-specific behavior, explain the key semantics briefly:
  - ownership move / copy / `clone()`
  - borrowing (`&T`, `&mut T`)
  - `Option<T>` (`Some`/`None`) and when absence is expected
  - `Result<T, E>` (`Ok`/`Err`), `?`, `map_err`
  - enum variants (unit vs data/payload variants)
  - pattern matching (`match`, `if let`, `while let`, `let ... else`, `matches!`)
- Do not use guillemets (`« »`) in code comments; use plain ASCII double quotes (`"`) instead.
- Keep comments short, factual, and placed next to the relevant code.

## Tests (required)

- Every `demo_<topic>()` must have a test so it can be run from IDE without running `main`.
- Use this pattern in each example module:

```rust
#[cfg(test)]
mod tests {
    use super::demo_heap_value;

    #[test]
    fn demo_heap_value_runs() {
        demo_heap_value();
    }
}
```

- Do not compile example modules directly with `rustc file.rs` when they are part of a crate; run via Cargo.

## Naming

- Module/file names: short, lowercase, case-oriented (`option.rs`, `match_macros.rs`).
- Function names: descriptive (`parse_port`, `find_even`), not one-letter helpers.
- Use Rust naming conventions: `snake_case` for functions/modules, `CamelCase` for types/enum variants.

## Quality checks

- Examples must compile without errors.
- Avoid warnings in study examples; fix the cause (or use a narrow `#[allow(...)]` only when the example intentionally demonstrates that shape).
- Verify with Cargo:

```bash
cargo test -p <crate>
cargo test -p <crate> module::tests::demo_<topic>_runs -- --nocapture
cargo run -p <crate>
```

## IDE / workspace note

- For Rust Analyzer / IDE test buttons to discover multiple study crates, keep them in a Cargo workspace (root `Cargo.toml` with workspace members) or open the crate root directly.

## Project architecture

For service code (not `study/` examples), keep the layers directly under `src/`.
Do not copy the Go layout: `internal/` and `pkg/` are Go conventions, not Rust ones.
In Rust, visibility is set by `pub` and `pub(crate)`, not by directory names.

```text
src/lib.rs              crate root: declares the public module tree
src/main.rs             binary entry: calls `cmd::run()`
src/cmd                 entry: flags, dependency assembly, application lifecycle
src/application         use-case orchestration; depends on ports, core, domain
src/domain              entities, value objects, errors - zero deps
src/ports               traits (contracts), per component
src/core                business logic - depends on ports and domain only
src/adaptors            concrete trait implementations (bank, memory, svg, http)
src/config              configuration loading from env
src/infra               infrastructure init (logging, external clients)
src/bin                 auxiliary binaries (generators, tools)
```

- Dependencies: `cmd --> adaptors/config/infra/application`, `application --> core/ports/domain`, `adaptors --> ports/domain`.
- The HTTP adaptor additionally calls `application` to run use-cases; keep that edge one-way.
- `cmd` is the composition root: it builds concrete adaptors, injects them into `Application` and starts the runtime.
- Shared dependencies are built once in `cmd` and wrapped in `Arc`; pass `Arc::clone` to threads/tasks, not the data itself.
- Use `Arc<dyn Port>` when one dependency must be shared across threads/tasks; use `Arc<Mutex<_>>` / `Arc<RwLock<_>>` only when shared state must change.
- `application` orchestrates use-cases and receives dependencies through a constructor as trait objects.
- `cmd` is the only place that knows concrete adaptors; `application`, `core` and `domain` see only `ports`.
- `core` touches infrastructure only through `ports`.
- `lib.rs` declares every layer with `pub mod <layer>;`; `main.rs` only calls into the library.
- Keep `lib.rs` because `tests/` and `src/bin/*` are separate crates and import the code through the crate name.
- Use `pub(crate)` for items shared across layers; use `pub` only for what `src/bin/*` and `tests/*` must reach.
- Keep the module tree inside each layer flat unless a subtopic really needs a directory (`mod.rs`).
- If shareable code with no project deps appears, put it in a normal module such as `util`, not in a Go-style `pkg/`.

## Мультиязычность (i18n)

- Строки не хардкодятся в коде и разметке: они лежат в `assets/locales/<lang>.toml` и встраиваются в бинарник.
- Язык — value object `Locale` в `domain`; «сырых» строк локали в коде не бывает.
- Перевод — порт `Translator` (`translate`, `dictionary`); реализация — `Catalog` в `adaptors/i18n`.
- `application` и `core` не знают про переводы: ошибки структурные, текст подставляет HTTP-адаптер.
- Ключи плоские с точками (`app.title`, `error.session_not_found`), аргументы подставляются как `{name}`.
- Порядок выбора локали: `?lang=` -> cookie -> `Accept-Language` -> язык по умолчанию; неизвестный код игнорируется.
- Словарь для фронтенда отдаёт отдельная ручка (`/api/i18n/{lang}`), чтобы не дублировать строки.
- Новый язык — это новый файл словаря плюс вариант `Locale`; обработчики и `application` не меняются.
- Для ICU-плюрализации адаптер `Catalog` заменяется на `fluent-templates`, а порт `Translator` сохраняется.

```text
src/domain/locale.rs         Locale: код языка и разбор Accept-Language
src/ports/translator.rs      трейт Translator
src/adaptors/i18n/           Catalog: загрузка словарей и интерполяция
assets/locales/<lang>.toml   строки интерфейса и ошибок
```
