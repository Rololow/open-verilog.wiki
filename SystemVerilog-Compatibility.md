# SystemVerilog in `.ov` files, and lint

An `.ov` file is a SystemVerilog file with extra constructs. Most plain SystemVerilog is accepted as it is, so a
project can move to `.ov` one file at a time. This page lists what the Rust compiler accepts, what it does not yet, and
the state of `lint`, the check of plain `.sv` files.

## What is accepted

Checked with `ovc` on each construct, in a `.ov` file:

| Construct | Status |
| --- | --- |
| `module` with `#(parameter ...)` ports, `always @(posedge clk)`, `begin ... end` | accepted |
| `generate` / `for (genvar i ...)` / `begin : name` | accepted |
| `initial` blocks with `$display`, `$clog2`, other `$` system functions | accepted |
| `typedef logic [7:0] byte_t;` used as a port type | accepted |
| Packed and unpacked arrays (`logic [7:0] a [4]`), `always_ff`, `always_comb`, `case` | accepted |

A plain `.sv` file goes through the same parser, so the generated SystemVerilog of any `.ov` file is also valid input.

## What is not accepted yet

| Construct | Error today |
| --- | --- |
| `function automatic ... endfunction` in a module | `'function' is not supported yet` |
| `` `define `` / `` `ifdef `` / `` `include `` (the preprocessor) | `unexpected character '`'` |

For a function, write the logic with the `.ov` form `fn name(...) -> type { return ...; }`. For a macro, use a
`config` or a `val` instead (see [Language tour](Language-Tour)). The preprocessor is part of the lint work below.

## Lint

`lint` checks plain `.sv` and `.v` files without rewriting them: a clock-domain crossing, a reset used in two styles, a
latch, a driver written in two places, an unconnected port. It is the Python command `python -m ovc lint`. The Rust
compiler does not have it yet.

The porting work, in order:

1. the preprocessor (`` `define `` with arguments, `` `ifdef ``, `` `include ``, `+incdir+`, `-D`);
2. the report: file and line of each finding, `// ovc: ignore <category>` on a line, `--only`, `--ignore`, `--werror`;
3. the clock-domain, handshake and reset checks, which the Rust compiler already has for `.ov` files;
4. the width, latch, driver and connection checks, which exist only in the Python compiler.

Until step 4 is done, the Rust lint, once it exists, will not report width or latch problems: use the Python lint for
those.
