# Aprico

Aprico is a small compiled programming language written in Rust. The compiler turns `.apc` source files into C, and a C compiler turns that C into a native program:

```text
program.apc -> lexer -> parser -> type checker -> C code -> C compiler -> native program
```

The long-term idea is a language that lets you work close to the hardware, but makes you say so explicitly. v0.1 built the core compiler for integers, booleans, functions, and basic control flow; v0.2.0 added `--emit-c` for inspecting the generated C; v0.3.0 adds `aprico check`, compiler selection with `--cc`, top-level `const` declarations, hex and binary literals, numeric separators, block comments, and a hardened test and CI setup.

## Status

`v0.3.0`. Both target programs print the expected output:

```text
aprico run examples/fizzbuzz.apc
aprico run examples/fib.apc
```

## A small example

```aprico
fn fib(n: i32) -> i32 {
    if n <= 1 {
        return n;
    }
    return fib(n - 1) + fib(n - 2);
}

fn main() {
    print(fib(30));
}
```

This prints `832040`. The complete FizzBuzz target lives in [`examples/fizzbuzz.apc`](examples/fizzbuzz.apc).

## Requirements

- A Rust toolchain with Cargo (this repository uses the 2024 edition).
- A C compiler: `gcc` or `clang` for `aprico run` and `aprico build`. On Windows, an MSYS2 `gcc` works. `aprico check` does not need a C compiler.
- The driver uses `--cc <path>` if given, then `CC` if it is set, and otherwise searches for a compiler (`gcc`, `clang`, `cc` on Windows; `cc`, `gcc`, `clang` elsewhere).

The driver invokes the C compiler with `-std=c11 -O2 -fwrapv`.

## Running Aprico

From this repository:

```text
cargo run -- run examples/seven.apc
cargo run -- run examples/variables.apc
cargo run -- run examples/fizzbuzz.apc
cargo run -- run examples/fib.apc
```

The `--` separates Cargo's arguments from Aprico's. You can also install the binary with `cargo install --path .` and then run `aprico run examples/fizzbuzz.apc` directly.

To keep the generated C, add `--emit-c`. It is saved next to the source, replacing an earlier file of that name, and the saved path is printed before the program runs:

```text
$ aprico run --emit-c examples/seven.apc
saved examples/seven.c
7
```

This writes `examples/seven.c`. Without `--emit-c`, generated C stays in a temporary directory and is removed after the run. Because the saved file uses the `.c` extension, `--emit-c` refuses to overwrite a source file that already ends in `.c`.

`run` and `build` accept `--cc <path>` to choose the C compiler for that command, overriding the `CC` environment variable:

```text
aprico run --cc clang examples/seven.apc
aprico build --cc gcc examples/seven.apc -o seven
```

To build a native binary without running it:

```text
aprico build examples/seven.apc
aprico build examples/seven.apc -o seven
```

Without `-o`, the output is written in the current directory as `<source-name>` on Unix and `<source-name>.exe` on Windows.

To type-check a program without compiling or running it:

```text
aprico check examples/seven.apc
```

`aprico check` runs the lexer, parser, and type checker only. It prints nothing on success and exits with a diagnostic on failure, and it works even when no C compiler is available.

## The Aprico language

### Functions and `main`

- Every program needs `fn main()`. It takes no parameters and has no return type.
- Other functions declare parameter and return types explicitly: `fn add(a: i32, b: i32) -> i32`.
- A function without `-> type` returns nothing. `return;` and falling off the end are both allowed there.
- A function with a return type must return a value of that type on every path.
- Functions may be called before they are defined, may call themselves recursively, and their parameters are mutable local variables.

### Types and bindings

- The two types are `i32` and `bool`.
- `let` bindings cannot be reassigned. `var` bindings can.
- Local types can be inferred from the initializer or written explicitly: `let x: i32 = 1;`, `var ready = false;`.
- A name must be defined before it is used. A block has its own scope, and an inner block may shadow an outer binding. Redeclaring a name in the same scope is an error.

### Constants

Top-level `const` declarations define compile-time constants:

```aprico
const LIMIT: i32 = 100;
const READY = true;
```

- The type annotation is optional, as with `let`.
- A constant initializer may use literals, unary and binary operators, and constants declared earlier in the file. Function calls and later constants are not allowed.
- Constants are evaluated by the compiler and substituted where they are used. They have no runtime storage and cannot be assigned to.
- Constants and functions share a top-level namespace. Local bindings may shadow a constant.

### Expressions and statements

- Literals: decimal, hexadecimal (`0xff`), and binary (`0b1010`) integers that fit in `i32`, with `_` allowed between digits (`1_000_000`, `0xff_ff`), `true`, and `false`.
- Operators: unary `-` and `!`; `*`, `/`, `%`; `+`, `-`; `==`, `!=`, `<`, `<=`, `>`, `>=`. Arithmetic and ordering require `i32`; `==` and `!=` compare two values of the same type, including two booleans.
- Parentheses group expressions. There are no `&&` or `||` operators yet; use separate conditions or nested `if` statements.
- Statements: `let`, `var`, assignment, `if` / `else if` / `else`, `while`, `return`, `print`, and function call statements. Simple statements end with `;`.
- Conditions must be `bool`. Function calls may be used as statements; other expressions cannot stand alone as statements.
- Line comments start with `//` and run to the end of the line. Block comments start with `/*` and end at the first `*/`; they do not nest and may span lines.

### Printing

`print` takes one integer expression, one boolean expression, or one text literal:

- Integers print in decimal.
- Booleans print as `true` or `false`.
- Text literals print verbatim. Escapes are `\\`, `\"`, `\n`, `\r`, and `\t`.
- Every `print` adds a newline.
- Text is allowed only inside `print(...)`; there are no string variables yet.

### Evaluation order and generated C

- Function arguments are evaluated left to right and stored in temporaries before the call, so the result does not depend on the C compiler's argument evaluation order.
- Calls nested in other expressions are also spilled to temporaries so their side effects happen left to right.
- Top-level constants are evaluated at compile time and substituted as literals in the generated C; they produce no runtime declarations.
- Generated C declares all functions first. User functions are emitted as `ap_<name>` (for example `ap_fib`), and `main` stays the C entry point.

## Examples

Each `.apc` file in [`examples/`](examples/) has a matching `.out` file with its expected output.

| Example | What it shows |
| --- | --- |
| [`seven.apc`](examples/seven.apc) | Arithmetic precedence and the whole pipeline |
| [`variables.apc`](examples/variables.apc) | `let`, `var`, inference, assignment, booleans, comparisons, `%`, `!`, `while` |
| [`blocks.apc`](examples/blocks.apc) | Nested blocks, scope, and shadowing |
| [`fizzbuzz.apc`](examples/fizzbuzz.apc) | The target FizzBuzz program: functions, `if` / `else if` / `else`, `while` |
| [`fib.apc`](examples/fib.apc) | Recursion, calls before definitions, calls in expressions |
| [`primes.apc`](examples/primes.apc) | A Boolean predicate and early returns inside a loop |
| [`factorial.apc`](examples/factorial.apc) | A running product and a countdown |
| [`gcd.apc`](examples/gcd.apc) | Updating two variables with a temporary remainder |
| [`order.apc`](examples/order.apc) | Left-to-right argument and expression evaluation |

## Errors

Bad input is reported with the file, line, column, and offending source line, and the process exits with a non-zero status. For example, a missing semicolon produces:

```text
error: expected `;`, found `}`
 --> bad.apc:3:1
  |
3 | }
  | ^
```

Type errors name both what was expected and what was found, such as assigning to an immutable `let` binding or passing a `bool` where an `i32` argument was expected. Only the first error is reported per run.

## Known limits

- Not implemented yet: pointers, arrays, string variables, structs, `for` loops, `unsafe`, inline assembly, and self-hosting.
- Integer overflow: the generated C is compiled with `-fwrapv` so GCC and Clang wrap `i32` arithmetic instead of treating signed overflow as undefined. The generated C should not be compiled without that flag or an equivalent one.
- Division and remainder by zero are not checked. `i32::MIN / -1` is not special-cased either. Division or remainder by zero inside a `const` initializer is reported as a compile error.
- `const` declarations are top-level only, and their initializers cannot call functions or read global state.
- Block comments do not nest.
- Text literals exist only as arguments to `print`.
- Programs are limited to moderate nesting depth; deeply nested input is rejected with a diagnostic instead of overflowing the compiler stack.

## What comes next

Ideas for future releases are collected in [`IDEAS.md`](IDEAS.md): pointers, arrays, string variables, structs, `for` loops, `unsafe`, and more.

## Development

```text
cargo test
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
```

The integration tests in [`tests/cli.rs`](tests/cli.rs) compile and run every example, compare its output with the matching `.out` file, exercise extra language features, check that `check`, `build`, `run --emit-c`, and `--cc` work, and verify that invalid programs produce useful diagnostics. [`tests/compiler.rs`](tests/compiler.rs) covers lexer, parser, checker, and codegen behavior, compares generated C and diagnostic text against fixtures in [`tests/golden/`](tests/golden/), compiles generated C with `-Wall -Wextra -Werror`, and checks that deterministic random and truncated inputs never panic.

The GitHub Actions workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs formatting, Clippy, and `cargo test --locked` on Linux, macOS, and Windows for every push and pull request. The release workflow in [`.github/workflows/release.yml`](.github/workflows/release.yml) builds binaries for `v*` tags and attaches them to the GitHub Release. Release notes live in [`CHANGELOG.md`](CHANGELOG.md).

Source layout:

- `src/lexer.rs`: turns text into tokens with line and column spans
- `src/ast.rs`: syntax tree types
- `src/parser.rs`: recursive descent with Pratt expression parsing
- `src/checker.rs`: name resolution, type checking, constant evaluation, mutability, and return-path checks
- `src/codegen.rs`: C output
- `src/diagnostics.rs`: diagnostic formatting
- `src/main.rs`: the `aprico` command-line driver
- `examples/`: sample programs and expected outputs
- `tests/`: end-to-end, compiler, golden, and warning-clean tests

## License

Aprico is licensed under either of

- MIT (see [`LICENSE-MIT`](LICENSE-MIT))
- Apache License, Version 2.0 (see [`LICENSE-APACHE`](LICENSE-APACHE))

at your option. The package metadata records this as `MIT OR Apache-2.0`.

Copyright (c) 2026 Aro Fialofana Rasamoela. The year is the year of first publication and does not need to be updated every year.

Programs you write in Aprico are your own work and are yours to license however you choose; the compiler's license does not apply to them. There is no `runtime/` directory yet.
