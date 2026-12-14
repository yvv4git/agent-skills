# Rust Style Guide (Study Examples)

Rules for organizing small Rust example/study code (like `study/stage-*`).

General Rust code requirements (naming, comments, quality checks, project architecture) live in
[style_rust.md](./style_rust.md). This document only covers example-specific structure.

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

Reference: `study/stage-09-lifetimes/` and `study/stage-10-tests-docs-quality/`.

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
- Reference: `study/stage-11-smart-pointers-concurrency/src/rc_02_shared_ownership.rs`.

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
- Keep comments short, factual, and placed next to the relevant code.

## Tests (required)

- Every `demo_<topic>()` must have a test so it can be run from the IDE without running `main`.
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

- Do not compile example modules directly with `rustc file.rs` when they are part of a crate;
  run via Cargo.

## Naming

- Module/file names: short, lowercase, case-oriented (`option.rs`, `match_macros.rs`).
- Function names: descriptive (`parse_port`, `find_even`), not one-letter helpers.
- Use Rust naming conventions: `snake_case` for functions/modules, `CamelCase` for types/enum variants.

## Quality checks

- Examples must compile without errors.
- Avoid warnings in study examples; fix the cause (or use a narrow `#[allow(...)]` only when the
  example intentionally demonstrates that shape).
- Verify with Cargo:

```bash
cargo test -p <crate>
cargo test -p <crate> module::tests::demo_<topic>_runs -- --nocapture
cargo run -p <crate>
```

## IDE / workspace note

- For Rust Analyzer / IDE test buttons to discover multiple study crates, keep them in a Cargo
  workspace (root `Cargo.toml` with workspace members) or open the crate root directly.
