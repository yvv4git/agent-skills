# Rust Style Guide (Study Examples)

Rules for organizing small Rust example/study code (like `study/stage-*`).

General Rust code requirements (naming, comments, quality checks, project architecture) live in
[style_rust.md](./style_rust.md). This document only covers example-specific structure.

## Two organization patterns

Both patterns are valid; choose by the nature of the example, not by preference.

| Pattern | When to use | Layout | Entry points |
| --- | --- | --- | --- |
| **A. Demo-and-test** (single binary) | Example runs to completion quickly: language constructs, algorithms, one-shot I/O (`std::fs`, a single TCP round-trip) | `src/main.rs` + flat `src/<case>.rs` modules | one `src/main.rs` that only declares modules and calls demos |
| **B. Multi-binary apps** (separate entry points) | Programs must stay running and be interacted with for a while: network server/client, listener, watcher, CLI tool with arguments | `src/lib.rs` + flat `src/<case>.rs` modules + `src/bin/<app>.rs` | one `fn main()` per app/role, declared as `[[bin]]` in `Cargo.toml` |

Rule of thumb: if you need to launch a process, leave it running, and work with it from the
terminal or from another process, use Pattern B; otherwise use Pattern A.

In both patterns every example case lives in its own module, exposes one
`pub fn demo_<topic>()`, and has a test so it can be run from the IDE. The sections
[Example module contract](#example-module-contract), [Motivating a construct](#motivating-a-construct-problem---solution),
[Comments](#comments), [Tests](#tests-required), [Naming](#naming) and
[Numbering repeated constructs](#numbering-repeated-constructs) apply to both.

## Pattern A: Demo-and-test (single binary)

- `src/main.rs` is the entry point only.
- `main.rs` must not contain example logic. It only declares modules and calls their demos.
- One example case = one module file (e.g. `option.rs`, `result.rs`, `if_let.rs`).
- When several cases demonstrate the same type/construct, number their files
  (`<entity>_01_<topic>.rs`, `<entity>_02_<topic>.rs`); see
  [Numbering repeated constructs](#numbering-repeated-constructs).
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

Verify with `cargo test -p <crate>` and `cargo run -p <crate>`.

Reference: `study/stage-09-lifetimes/`, `study/stage-10-tests-docs-quality/`,
`study/stage-11-smart-pointers-concurrency/`, `study/stage-13-filesystem/`.

## Pattern B: Multi-binary apps (separate entry points)

Use when a demo cannot be reduced to one quick function call: a server that keeps listening,
a client driven separately, a watcher, or an app configured with command-line arguments.
If the example has both a client and a server, give each role its own binary so they can be
started in different terminals or processes.

- `src/lib.rs` declares the shared example modules (same file naming, numbering and
  `demo_<topic>()` contract as Pattern A). It may also hold small shared helpers such as
  `addr_from_args(default_port)` built on `std::env::args().nth(1)`.
- Shared modules expose `pub fn run_<role>(addr: &str)` (e.g. `run_server`, `run_client`)
  for the binaries and one `pub fn demo_<topic>()` that runs a self-contained round-trip
  on `127.0.0.1:0` for tests. Both reuse the same private `serve_one`/`handle_*` helper,
  so the binary and the test exercise identical code.
- `src/bin/<name>.rs` is a thin entry point: `fn main()` only reads arguments and calls
  `run_<role>` or `demo_<topic>()`. No example logic in `main`.
- Do not keep `src/main.rs` when the crate has multiple binaries: it makes `cargo run`
  ambiguous. Configure explicit `[lib]` and one `[[bin]]` per app in `Cargo.toml`:

```toml
[lib]
name = "stage_14"
path = "src/lib.rs"

[[bin]]
name = "tcp_01_echo_server"
path = "src/bin/tcp_01_echo_server.rs"

[[bin]]
name = "tcp_01_echo_client"
path = "src/bin/tcp_01_echo_client.rs"
```

- A hyphenated package name gives an underscore lib name (`stage-14` -> `stage_14`), so
  binaries import through `use stage_14::...`.
- Avoid fixed `sleep` between client and server: bind port `0`, read `local_addr()`, or use
  a protocol handshake (`"ready\n"`). Set `set_read_timeout` so a broken exchange fails
  instead of hanging a test.
- Document every binary in `README.md`: its role, default port, how to override the address
  (`cargo run --bin <name> -- 127.0.0.1:9000`), and a two-terminal run order (server first).
- Verify with `cargo test -p <crate> --lib`, `cargo build -p <crate> --bins`, and by actually
  running the client/server pair in separate processes.

Example entry point:

```rust
use stage_14::{addr_from_args, tcp_01_echo};

fn main() -> std::io::Result<()> {
    let addr = addr_from_args(8080);
    tcp_01_echo::run_server(&addr)
}
```

Reference: `study/stage-14-network/`.

## Example module contract

- Each example file exposes one public entry function per case: `pub fn demo_<topic>()`.
- For async examples, use `pub async fn demo_<topic>()` and test it with `#[tokio::test]`.
- Do not keep one large `demo()` for multiple cases; split into focused demos by case/aspect.
- Each `demo_<topic>()` runs one case and prints observable output.
- Helper functions/types/enums stay in the same file and are private by default.
- Do not put unrelated concepts into one file; split by concept. Within a concept, use separate
  `demo_<topic>()` functions for cases.

## Motivating a construct (problem -> solution)

- For examples that teach a new construct/type (`Rc`, `Arc`, `Box`, `Option`, `Result`, closures,
  etc.), show the problem WITHOUT the construct first, then the solution WITH it.
- Required structure:
  1. A test/example "without X": what fails, or what is expensive/awkward without the construct.
  2. A test/example "with X": the same task solved with the construct, and why it is better.
- Never show the construct "in a vacuum": without the contrast, a reader cannot see why it exists.
- Prefer showing the contrast in compilable code/tests, not only in comments.
- Example (`Rc`): first `move`/`clone` shows the data cannot be shared; then `Rc::clone` shows
  shared ownership of the same data (`Rc::ptr_eq`, `Rc::strong_count`).
- Reference: `study/stage-11-smart-pointers-concurrency/src/rc_01_shared_ownership.rs`.

## Comments

- Comments explain the concept being demonstrated, not obvious syntax.
- Comment order in demos/examples (required): **definition first** (`X - это ...`, what the
  construct/type is), **then the problem** (what pain/ambiguity it solves), then the
  solution/why it is done this way (what happens without it).
- Prefer showing the problem and the solution in the same example (e.g. manual `match` vs
  `unwrap_or`, move problem vs borrow/clone) when it stays small.
- For Rust-specific behavior, explain the key semantics briefly:
  - ownership move / copy / `clone()`
  - borrowing (`&T`, `&mut T`)
  - `Option<T>` (`Some`/`None`) and when absence is expected
  - `Result<T, E>` (`Ok`/`Err`), `?`, `map_err`
  - enum variants (unit vs data/payload variants)
  - pattern matching (`match`, `if let`, `while let`, `let ... else`, `matches!`)
- Explain every non-obvious attribute, derive, or macro right where it is used: **what it is**
  and **why this example needs it**. Never leave bare `#[derive(...)]`, `#[allow(...)]`, etc.
  Example: `// #[derive(Debug)] автоматически реализует трейт Debug, чтобы печатать значение через {:?}`.
- Keep comments short, factual, and placed next to the relevant code.

## Tests (required)

- Every `demo_<topic>()` must have a test so it can be run from the IDE without running `main`
  or starting the apps.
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

- In Pattern B, put tests in the library modules (`src/<case>.rs`), not in `src/bin/*.rs`.
- Do not compile example modules directly with `rustc file.rs` when they are part of a crate;
  run via Cargo.

## Naming

- Module/file names: short, lowercase, case-oriented (`option.rs`, `match_macros.rs`).
- Binary names: lowercase, snake_case, matching the case or role
  (`socket_addr`, `tcp_01_echo_server`, `tcp_01_echo_client`).
- Function names: descriptive (`parse_port`, `find_even`, `run_server`, `run_client`), not
  one-letter helpers.
- Use Rust naming conventions: `snake_case` for functions/modules, `CamelCase` for types/enum variants.

## Numbering repeated constructs

- If multiple example files use the same type, trait, construct, or entity, name them
  `<entity>_<NN>_<topic>.rs` with zero-padded numbers starting at `01`: `01`, `02`, `03`, ...
- After the number always goes `_<topic>` — the specific case shown in that file. Do not stop at
  the number (`rc_01.rs` should be `rc_01_reference_count.rs`).
- Number in teaching order (basic -> advanced) and keep the same `<entity>` prefix so related
  files sort together in directory listings. In Pattern B, keep the same prefix on the paired
  binaries (`tcp_01_echo_server` / `tcp_01_echo_client`).
- If an entity has only one file, no number is needed (`thread_channel.rs`, `rc_vs_arc.rs`).
- Reference: `study/stage-11-smart-pointers-concurrency/src/` —
  `box_01_dyn_return.rs`, `box_02_recursive_list.rs`, `box_03_trait_object.rs`;
  `rc_01_shared_ownership.rs`, `rc_02_reference_count.rs`;
  `arc_01_clone.rs`, `arc_02_read_across_threads.rs`, `arc_03_atomic_counter.rs`,
  `arc_04_mutex_counter.rs`.

## Quality checks

- Examples must compile without errors.
- Avoid warnings in study examples; fix the cause (or use a narrow `#[allow(...)]` only when the
  example intentionally demonstrates that shape).
- Verify with Cargo:

Pattern A:

```bash
cargo test -p <crate>
cargo test -p <crate> module::tests::demo_<topic>_runs -- --nocapture
cargo run -p <crate>
```

Pattern B:

```bash
cargo test -p <crate> --lib
cargo build -p <crate> --bins
cargo run -p <crate> --bin <app>
```

## IDE / workspace note

- For Rust Analyzer / IDE test buttons to discover multiple study crates, keep them in a Cargo
  workspace (root `Cargo.toml` with workspace members) or open the crate root directly.
