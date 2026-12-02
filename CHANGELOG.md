# CHANGELOG — lugha-wasmtime

Follows [Keep a Changelog](https://keepachangelog.com) format.
Updated at the end of every session when something is completed and merged.

---

## [Unreleased]

(nothing yet)

---

## [0.2.1] — 2026-12-02

Works on 32-bit targets. Needs lughac 0.18.27. wasmtime still v49.0.3.

### Fixed
- On 32-bit targets (32-bit ARM, 32-bit Android) calls into wasmtime panicked with "view length too large": C's `size_t` and pointers were declared as 64-bit numbers. They are now C's own types, at C's width on each target. Tested on a 32-bit Android phone: compiling, calling, host functions, fuel and the memory cap.

---

## [0.2.0] — 2026-11-29

Ported to lughac 0.18.25 (Lugha v18). No new externs; wasmtime still v49.0.3.

### Changed
- **Breaking:** `Linker.define` takes a `HostFn`, `fun(Caller, Val[]): Result<Val[], string> + Sendable`: a host closure may capture numbers, strings, arrays, channels, actors and capabilities such as `Console`, never a `Ref`. Send what a guest reports on a channel instead. A `Caller` or `Memory` can no longer leave its host call: the compiler refuses it.
- **Breaking:** a program using the package grants it C access: `wasmtime = { …, allow = ["ffi"] }` in its `lugha.toml`.
- `StoreError`, `CompileError`, `LinkError`, `CallError`, `MemoryError`, `Val` and `ValType` derive `Eq`.
- Guest memory is read and written through lughac's bounds-checked views instead of `c_read`/`c_write`, after the same check against the memory's current size. The host-function callback is a `direct` callback taking views of wasmtime's argument and result arrays.
- `examples/log.la` takes the `Console` and prints errors with `.debug()`.

### Removed
- The test that kept a `Caller`'s memory past the call (now a compile error, E0475). 63 tests.

---

## [0.1.1] — 2026-10-24

### Added
- `wat_to_wasm(text): Result<u8[], CompileError>` (PRP-002, asked for by Rapidkoi): WebAssembly text to bytes without compiling and without an engine, for writing `.wasm` files. `Err(Text)` when the text doesn't parse; text that parses but doesn't validate still gives its bytes. `Module.from_text` is built on it, unchanged in behaviour. 5 tests (64 in all).

---

## [0.1.0] — 2026-10-17

First release: the core runtime (PRP-001), against wasmtime's C API v49.0.3 and lughac m109.

### Added
- `Engine` (fuel always on), `Store` (`set_fuel`, `fuel`, `limit` with `Limits`; no fuel until set), `Module` (`new` from bytes, `from_text`), `Linker` (`define` host functions as Lugha closures, `instantiate`), `Caller.memory`, `Instance` (`call` with i32/i64 `Val`s, `memory`), `Memory` (`size`, `read`, `write`, each bounds-checked against the size read on that call), and `close()` on each, shared by copies (a second close does nothing; use after close is `Err(Closed)`).
- Typed errors: `StoreError`, `CompileError`, `LinkError`, `CallError`, `MemoryError`. Out of fuel is its own variant; a host function's `Err` traps the guest with its message.
- `wasmtime.raw`: 41 externs, 27 types (11 handles, 14 structs, 2 unions) and 7 constants (`public const`) from the v49.0.3 headers.
- `examples/log.la`: a guest logging through a host `log(ptr, len)` under fuel and a memory cap.
- 59 tests with inline WebAssembly text.
- `docs/specs/lughac-c-pointers.md`: what the bindings needed from lughac at the C boundary (milestones 102–107, 109).
