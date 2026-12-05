<img width="1600" height="500" alt="image" src="https://github.com/user-attachments/assets/bd0132fb-337b-4eef-b9ed-34187e3c50e5" />



# OCL — Orbit Core Language

OCL Compiler Prototype 0.17 adds opt-in namespaces, qualified references, and compile-time visibility.

## Prerequisites

- Python 3.11 or newer (the compiler has no third-party Python dependencies).
- LLVM/Clang 18 or newer for `build` and the native acceptance test, or Apple
  Clang 15 or newer on macOS — Apple Clang uses Apple's own version numbering, so
  it is held to a separate floor. Put `clang` on `PATH`, install it at
  `C:\Program Files\LLVM\bin\clang.exe`, or set `OCL_CLANG` to its full path. If
  `OCL_CLANG` is set but does not name a file, `build` fails rather than falling
  back to another compiler. Run `python tools/check_clang_version.py` to confirm
  the toolchain oclc will use.
- A platform linker supported by Clang. The LLVM Windows installer includes
  `lld-link`, which is sufficient for Prototype 0.17.

The prototype is tested in CI on Windows, Linux, and macOS with Python 3.11 and
3.12. Windows x86-64 is the primary development host. Cross-compilation and
ARM64 validation are roadmap work, not 0.17 claims.

## Use

```powershell
.\oclc.cmd check examples\hello.ocl
.\oclc.cmd emit-ir examples\hello.ocl
.\oclc.cmd emit-ir examples\hello.ocl -o hello.ll
.\oclc.cmd build examples\hello.ocl -o hello.exe
.\hello.exe
$LASTEXITCODE # 42

.\oclc.cmd build examples\hello.ocl                      # default -O0, writes hello.exe
.\oclc.cmd build --release examples\hello.ocl -o fast.exe # -O2
.\fast.exe
$LASTEXITCODE # 42

.\oclc.cmd build examples\add.ocl -o add.exe
.\add.exe
$LASTEXITCODE # 42

.\oclc.cmd build examples\local.ocl -o local.exe
.\local.exe
$LASTEXITCODE # 42

.\oclc.cmd build examples\decisions.ocl -o decisions.exe
.\decisions.exe
$LASTEXITCODE # 42

.\oclc.cmd build examples\repeat.ocl -o repeat.exe
.\repeat.exe
$LASTEXITCODE # 42

.\oclc.cmd build examples\loop_control.ocl -o loop_control.exe
.\loop_control.exe
.\oclc.cmd build examples\arrays.ocl -o arrays.exe
.\arrays.exe
.\oclc.cmd build examples\structures.ocl -o structures.exe
.\structures.exe
.\oclc.cmd build examples\enums.ocl -o enums.exe
.\enums.exe
.\oclc.cmd build examples\constants.ocl -o constants.exe
.\constants.exe
.\oclc.cmd build examples\integers.ocl -o integers.exe
.\integers.exe
.\oclc.cmd build examples\bitwise.ocl -o bitwise.exe
.\bitwise.exe
.\oclc.cmd build examples\literals.ocl -o literals.exe
.\literals.exe
$LASTEXITCODE # 42
```

On non-Windows hosts, run `python3 oclc.py ...`. `build` uses temporary LLVM IR
and does not alter a source-adjacent `.ll` file. Use `emit-ir` when you want to
inspect or retain the generated IR.

Source files are read as UTF-8 and a leading byte-order mark is accepted.

Exit codes: `0` success; `1` a diagnostic, an unreadable or wrongly named source
file, or a failed native build or link; `2` Clang not found, or a usage error the
argument parser rejects — an unknown command or option, a missing argument, or
`--release` outside `build`; `70` an internal compiler error (a bug — please
report it). Clang's own exit status is deliberately not forwarded, so it cannot
collide with a reserved compiler code. A script that needs to tell a missing
toolchain from a mistyped command must read the message, not just the code.

## Tests

Split a program across files with `import arithmetic;`, resolving `arithmetic.ocl`
beside the entry file. Try `oclc build --release examples/modules/main.ocl`.
See [modules](docs/MODULES.md) for name resolution, limits and source diagnostics.

For opt-in namespaces, place `module namespaces;` in each participating file,
export declarations with `pub`, and refer to imports as `module::name`.
Try `oclc build --release examples/namespaces/main.ocl` and see
[namespaces and visibility](docs/NAMESPACES.md).

For editor/tooling integration use `oclc check file.ocl --diagnostic-format=json`.
The option also works with `build` and `emit-ir`; successful output is unchanged.
See [diagnostic output](docs/DIAGNOSTICS.md) for the schema and coordinate rules.

Native builds default to explicit Clang `-O0`. Use `oclc build --release program.ocl`
to select `-O2`, optionally with `-o` for the output path. `--release` is valid only
for `build`; `check` and `emit-ir` reject it before reading source or creating output.
`emit-ir` still emits frontend LLVM IR. Both native modes preserve the same language
semantics; optimization levels are provisional toolchain policy. Debug symbols,
source-level debugging, LTO, and native-CPU tuning are not included.

CI runs all sixteen acceptance programs in both modes, alongside tests for wrapping
arithmetic, deterministic traps, lazy branches, and aggregate/loop behavior.

```powershell
python -m unittest discover -s tests -v
```

The Clang-dependent tests — the native build/execute acceptance test, the two
build-behaviour tests, and the toolchain check — skip when Clang is unavailable;
all frontend and IR tests still run. A supported clean development environment
includes Clang, where all tests must pass. Set `OCL_REQUIRE_CLANG=1` to turn
every one of those skips into a failure — CI does this, so no Clang-dependent
coverage can silently disappear from a green run.

CI additionally runs `python tools/check_clang_version.py`, which resolves Clang
the same way `oclc build` does and rejects a toolchain below the documented
minimum.

## Scope and limitations

Prototype 0.17 adds opt-in namespaces and visibility while preserving legacy imports. See [namespace rules](docs/NAMESPACES.md), [module rules](docs/MODULES.md), [the language specification](docs/OCL_LANGUAGE_SPEC.md), and [architecture overview](docs/ARCHITECTURE.md).

There is intentionally no runtime or aggregate constant, constant function call, enum payload, wildcard or guarded match arm, type inference, uninitialized variable, aggregate parameters or returns, nested aggregates, aggregate copying or equality, slices, methods, rotate operations, stable structure or enum representation, `else if`, `for`, labeled loop control, floating point, global storage, `.oxr`/`.ofx` generation, custom linker, stabilized OCL ABI, ownership model, package manager, or standard library yet. Native builds use the host format until the canonical Orbit executable specification is supplied.

Windows executables are linked without the MSVC C runtime and enter directly at
`main`, which avoids an unnecessary Visual Studio dependency. This holds for
0.17's functions, locals, constants, guarded arithmetic and shifts, loop control, bounded local arrays, local structures, and enums, and the
conditions that would invalidate it —
frames larger than a page, static initializers, any C runtime or system-library
call, or a need for `argc`/`argv` — are listed in
[the architecture overview](docs/ARCHITECTURE.md). A proper runtime entry point
and C ABI linking strategy must be designed before any of those appear.
The Windows-only linker flags assume Clang's PE/COFF-compatible linker interface;
they do not select or stabilize a target triple. Clang selects the native host
target. Windows x86-64 is verified; Windows ARM64 is not yet a 0.17 claim.
