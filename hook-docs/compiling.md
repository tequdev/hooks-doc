# Compiling Hooks

A Hook is not C source — it is the compiled **WebAssembly (WASM) module**
stored in [`sfCreateCode`](sethook-fields/createcode.md). Getting from a `.c`
file to an installed hook means passing through a compiler, a cleaning step,
and finally a static validator that runs inside `xahaud` itself before the
`SetHook` transaction is ever queued. This page describes exactly what that
validator checks — the module shape it demands, the toolchain that produces a
conforming binary, and the concrete rejection reasons you'll hit if it
doesn't.

## What compilation produces

The compiler output is a single WASM module. `xahaud` never executes anything
else: no interpreted source, no bytecode format of its own, just the standard
WASM binary format loaded into a WasmEdge VM instance per execution.
[Overview](overview.md)'s "Compilation pipeline" section covers the
toolchain names in brief; this page covers what the validator actually
enforces on the resulting binary.

Every hook must also declare which Hook API ABI it targets via
[`HookApiVersion`](sethook-fields/hookapiversion.md). On this branch the field
is required on `hsoCREATE` and the **only accepted value is `0`** — the
guard-type ABI this page describes. Any other value, or an absent field, is
rejected as `temMALFORMED` (`API_MISSING` / `API_INVALID`) before the WASM
itself is even inspected.
<!-- src/xrpld/app/tx/detail/SetHook.cpp:437-456 — hsoCREATE case: sfHookApiVersion must be present and getFieldU16(sfHookApiVersion) != 0 rejects with "we currently only accept api version 0" -->

Because the whole point of the guard system is to let every node compute an
identical worst-case instruction bound for a hook before running it, the
validator's checks below aren't style preferences — they're what make a
guard-type hook's execution boundable and deterministic across the network in
the first place.
<!-- include/xrpl/hook/Guard.h — compute_wce (~206-263) walks the block tree once, multiplying loop bodies by their declared maxiter, to derive a single worst-case instruction count per hook; this is only possible because every loop's iteration bound is a static literal enforced at the point described in "Guard validation at install time" below -->

## The required module shape

`SetHook` runs the compiled blob through a static, single-pass WASM
validator — followed by a real WasmEdge load-and-validate smoke test,
entirely during **preflight** (before any ledger state is touched, and
identically on every node). Both checks are mandatory and independent;
either failure makes the whole `SetHook` transaction `temMALFORMED`.
<!-- src/xrpld/app/tx/detail/SetHook.cpp:731-849 (SetHook::preflight) calls validateHookSetEntry (line 842) for every sfHook entry, entirely inside preflight, before preclaim/doApply touch the ledger; SetHook.cpp:519-611 is the hsoCREATE case within validateHookSetEntry that runs validateGuards (include/xrpl/hook/Guard.h) then hook::HookExecutor::validateWasm -->

### Entry points: `hook` and `cbak`

A conforming module exports exactly:

```c
int64_t hook(uint32_t reserved);          // required
int64_t cbak(uint32_t reserved);          // optional — only if the hook emits
```

The validator parses the export section looking specifically for entries
named `hook` and `cbak`. `hook` is mandatory (`EXPORT_MISSING` if absent);
`cbak` is optional. For whichever of the two is present, the validator
resolves it to a function type and checks that type has **exactly one
parameter of type `i32`** (`PARAM_HOOK_CBAK` otherwise) and **exactly one
result of type `i64`** (`RETURN_HOOK_CBAK` otherwise). If both `hook` and
`cbak` are exported, they must resolve to the *same* function type
(`HOOK_CBAK_DIFF_TYPES` otherwise) — so `cbak`'s signature can't drift from
`hook`'s even if you never touch it directly.
<!-- include/xrpl/hook/Guard.h:1081-1159 — export-section scan, EXPORT_HOOK_FUNC/EXPORT_CBAK_FUNC/EXPORT_MISSING; Guard.h:1198-1221 — HOOK_CBAK_DIFF_TYPES (hook and cbak func types must match); Guard.h:1306-1381 — PARAM_HOOK_CBAK (param_count must == 1, param_type must == 0x7F i32); Guard.h:1431-1446 — RETURN_HOOK_CBAK (result_count must == 1, result_type must == 0x7E i64) -->

There is no separate "does `hook` return the right thing" check beyond the
type signature — a hook never actually returns a value to the ledger in the
normal sense, since it's expected to terminate via `accept()`/`rollback()`.
See [Overview: Entry points](overview.md#entry-points) for that convention.

### Extra exports vs. custom sections

A raw `clang`-targeting-wasm32 build typically emits more than just `hook`
and `cbak` — helper exports, and (if debug info is on) custom sections. These
are treated very differently:

- **Extra *exports* are silently skipped, not rejected.** The export-section
  loop only special-cases entries literally named `hook` or `cbak`; any other
  export name is walked past without inspection.
  <!-- include/xrpl/hook/Guard.h:1143-1148 — for an export whose name isn't exactly "hook" or "cbak", the loop does `i += name_len + 1; parseLeb128(...)` and moves on with no error path -->
- **A custom section (WASM section id `0`) is a hard reject.** This is the
  actual reason an unprocessed `clang`/`emscripten` build usually fails to
  install — debug-info and name-mapping data land in custom sections, and the
  validator rejects the presence of *any* custom section outright,
  independent of what it contains.
  <!-- include/xrpl/hook/Guard.h:914-921 — section_type == 0 is rejected unconditionally with CUSTOM_SECTION_DISALLOWED, message: "Hook contained a custom section, which is not allowed. Use cleaner." -->

So "hook-cleaner strips extra exports" is a cleanliness step, not something
the validator requires — but "hook-cleaner strips custom sections" **is**
mandatory, because the validator won't accept a binary that still has one.

### Imports: only the Hook API, nothing else

Every function a hook imports must come from the `env` module and must be a
name present in the current Hook API whitelist (amendment-gated per
function). Importing from any
other module name, or importing a name the whitelist doesn't recognize, is
rejected (`IMPORT_MODULE_ENV`, `IMPORT_ILLEGAL`). This whitelist is also
where the mandatory `_g` guard import is discovered.
<!-- include/xrpl/hook/Guard.h:947-1071 — import-section scan: mod_length/name must equal "env" (IMPORT_MODULE_ENV), import name must be found in import_whitelist (IMPORT_ILLEGAL); include/xrpl/hook/Enum.h:410-431 (getImportWhitelist) builds the whitelist from hook_api.macro, amendment-gated per entry -->

A subtlety worth knowing: **every hook must import `_g`, even one with no
loops at all.** After the import section is fully parsed, the validator
unconditionally checks that `_g` was among the imports and rejects the whole
transaction (`GUARD_IMPORT`) if not — this check doesn't depend on whether the
hook contains any guarded loops. In practice this means every hook must
call `_g` at least once somewhere in its source (conventionally `_g(1,1)` as
the first statement of `hook`), or the compiler won't emit the `_g` import
and the binary will never pass validation.
<!-- include/xrpl/hook/Guard.h:1096-1102, 1311-1320 — "if (guard_import_number == -1) { GUARDLOG(hook::log::GUARD_IMPORT) ... return {}; }" runs right after the import section is parsed, and again after all sections for a module with no import section; unconditional on loop presence; xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`. -->

### Tables and linear memory

The validator also checks the module's table and memory sections before it
accepts the hook. Across all declared tables, the minimum element counts must
total no more than **1,024** (`TABLE_EXCESS`); a module may declare at most one
linear memory, with a minimum of at most **64 WASM pages** (`MEMORY_EXCESS`).
A table or memory using an unsupported limits encoding is rejected with
`LIMITS_INVALID`, and a module with no memory of at least one page is rejected
with `MEMORY_MISSING`. The memory minimum is the effective size because hooks
cannot use `memory.grow`.
<!-- evidence: the release validator parses table section 4 and memory section 5, rejects unsupported limits types with `LIMITS_INVALID`, caps total table minimums at `hook_api::max_table_elements` (1024), caps memory minimum at `hook_api::max_memory_pages` (64 pages), rejects more than one memory, and requires at least one declared page (`include/xrpl/hook/Guard.h:1220-1304, 1322-1331`; constants and log codes in `include/xrpl/hook/Enum.h:268-274, 418-425`; xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, release `2026.12.7-release+4453`). -->

### No user-defined function calls

The guard checker disallows calling any function whose index is beyond the
imported functions — i.e., a locally-defined function in the module's own
code section can never legally be the target of a `call` instruction
(`CALL_ILLEGAL`). `call_indirect` (function-pointer/vtable calls) is rejected
outright and unconditionally (`CALL_INDIRECT`).
<!-- include/xrpl/hook/Guard.h:495-520 — call (0x10U): callee_idx > last_import_idx is rejected with CALL_ILLEGAL, comment "disallow calling of user defined functions inside a hook"; Guard.h:522-529 — call_indirect (0x11U) is unconditionally CALL_INDIRECT -->

Note what this means precisely: the mechanism is a **call-graph restriction**,
not an export whitelist and not a "no local functions" ban at the WASM level.
A locally-defined helper function *can* exist in the compiled module's code
section — it's just that no instruction in the module is permitted to call
it, so it can never execute. In practice, always compile with helpers marked
`inline __attribute__((always_inline))` (or written as macros) so the
compiler eliminates the call entirely, rather than relying on the validator
to reject a stray real call after the fact. See
[Best Practices: No user-defined functions — inline everything](best-practices.md#no-user-defined-functions-—-inline-everything).

`memory.grow` is rejected unconditionally (`MEMORY_GROW`); the bulk-memory
`memory.copy` and `memory.fill` instructions are rejected as well.
Small, constant-sized `memcpy`/`memset` calls are typically lowered by the
compiler to plain load/store instructions and are unaffected.
<!-- include/xrpl/hook/Guard.h:686-694 — memory.grow (0x40U) unconditional MEMORY_GROW reject; Guard.h:639-653 — memory.copy (fc_type 10) and memory.fill (fc_type 11) rejected, gated by rulesVersion & GuardRuleFix20250131 (`fix20250131`, enabled on mainnet) -->

The validator also rejects the runtime-sized table operations `table.init`,
`table.copy`, `table.grow`, and `table.fill`. Hooks cannot make indirect calls,
so these operations have no useful role in a Hook and their work cannot be
bounded by the ordinary instruction count. Other table instructions are still
parsed by the validator; this is not a blanket ban on declaring a table.
<!-- evidence: the release guard checker rejects 0xFC table subopcodes 12 (`table.init`), 14 (`table.copy`), 15 (`table.grow`), and 17 (`table.fill`) before parsing their immediates, while handling the remaining table subopcodes separately (`include/xrpl/hook/Guard.h:634-653`; Xahau/xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->

### Guard validation at install time

Every `loop` instruction (WASM opcode `0x03`) must open with the exact byte
pattern `i32.const <guard_id>, i32.const <maxiter>, call <_g's import index>`
— the validator parses these three instructions literally at the top of each
loop body. `maxiter` must be a non-zero literal (`i32.const`, not a computed
value), and the called function index must resolve to the imported `_g`.
Missing or malformed pieces of this pattern reject with `GUARD_MISSING`; a
`maxiter` of zero is rejected the same way.
<!-- include/xrpl/hook/Guard.h:378-422 — loop (instr == 0x03U) branch: first i32.const (GUARD_ERROR "Missing first i32.const..."), second i32.const as the iteration_bound (GUARD_ERROR "Missing second i32.const..."), call to guard_func_idx (GUARD_ERROR "...was not _g"), iteration_bound == 0 rejected ("Guard call cannot specify 0 maxiter") -->

This is the install-time check the [`GUARD`/`GUARDM` macros](macros/guards.md)
exist to satisfy mechanically, and it's what [`_g`](api-reference/control/_g.md)
enforces at runtime once a loop is inside its budget. This page doesn't
duplicate that semantics — see those two pages for the runtime guard model
and the macro forms.

Two more structural limits are enforced in the same pass, both walking the
block/loop/if nesting tree the guard scan builds:

- **Block/loop/if nesting depth** is capped at 32 levels; exceeding it rejects with
  `NESTING_LIMIT`.
  <!-- include/xrpl/hook/Guard.h:794-808 — max_level = 32 under rulesVersion & GuardRuleDepth32 (`fixGuardDepth32`, enabled on mainnet); recursion_limit_reached in compute_wce rejects with NESTING_LIMIT -->
- **Worst-case instruction count**, computed by multiplying each loop's
  instruction count by its declared `maxiter` recursively up the block tree,
  must stay under 65,535; reaching or exceeding it rejects with
  `INSTRUCTION_EXCESS`.
  <!-- include/xrpl/hook/Guard.h:810-823 — wce >= 0xFFFFU rejects with INSTRUCTION_EXCESS -->

There is also a hard cap of 1,025 static `_g` call instructions per function (`hook` or
`cbak`), counting both loop-start guard calls and any other call to `_g`.
<!-- include/xrpl/hook/Guard.h:298-299, 435-436, 528-532 (release 2026.12.7-release+4453) — guard_count is local to check_guard, which runs per function; guard_count++ > MAX_GUARD_CALLS (1024) at both the loop-guard call site and the general call-instruction site -->

### Structural limits: size and the smoke test

Independently of guard validation, the compiled blob itself is size-checked
against a fixed ceiling (65,535 bytes / `0xFFFF`) — this check runs in
`preflight` for *every* `sfHook` entry that carries `sfCreateCode`, before
guard validation even starts, and rejects `temMALFORMED` (`WASM_TOO_BIG`) if
exceeded.
<!-- src/xrpld/app/tx/detail/SetHook.cpp:795-804 — per-sfHook-entry size check against hook::maxHookWasmSize(), runs before validateHookSetEntry is called on that same entry -->

After guard validation passes, `xahaud` independently loads the module into a
real WasmEdge VM instance and asks WasmEdge itself to load and validate the
module — a smoke test that catches malformed WASM the static guard scan
doesn't reject but that genuinely isn't loadable or instantiable. Failure
here is logged as `WASM_TEST_FAILURE` and also produces `temMALFORMED`.
<!-- src/xrpld/app/hook/applyHook.h:369-388 (HookExecutor::validateWasm — WasmEdge_VMLoadWasmFromBuffer then WasmEdge_VMValidate); src/xrpld/app/tx/detail/SetHook.cpp:595-609 (call site, WASM_TEST_FAILURE on failure) -->

Guard validation is also re-run (with ledger access this time, though the
routine itself stays context-free) at apply time for a genuinely new hash,
and its failure there maps to `tecINTERNAL` rather than `temMALFORMED` — see
[CreateCode](sethook-fields/createcode.md) for that
apply-time detail.
<!-- src/xrpld/app/tx/detail/SetHook.cpp:869 (SetHook::doApply), re-run of validateHookSetEntry at ~1798-1799 within doApply, tecINTERNAL on failure at ~1811 -->

## Toolchain pipeline

The recommended way to produce a conforming binary from C source is
[hooks-compiler](tools/hooks-compiler.md): one `npx` command that runs clang,
`wasm-opt`, and `hook-cleaner` as WebAssembly inside Node, needs no toolchain
install, and produces byte-identical output for the same source.

```sh
npx hooks-compiler build hook.c -I include -o hook.wasm -Oz
```

Its output is already the cleaned module, ready for `hook_validate` (see
[Validating Hooks](validating.md)) and `sfCreateCode`:

```text
hook.c  →  hooks-compiler  →  hook.wasm (clean)  →  hook_validate
                                      │
                         hex-encode into sfCreateCode
                                      │
                              SetHook transaction
```

### The underlying tools

hooks-compiler packages the tools the Hooks ecosystem has always used; knowing
them explains what the one command does, and they remain the way to build when
you are not compiling from C (see
[Developing Hooks in Languages Other Than C](other-languages.md)):

1. **`wasmcc`** (from `wasienv`) — a clang-based compiler that targets
   `wasm32`, producing the raw WASM module from C source. hooks-compiler runs
   clang and `wasm-ld` directly for this step.
2. **`hook-cleaner`** (from `hook-cleaner-c`) — strips custom sections and
   non-`hook`/`cbak` exports from the raw compiler output. The custom-section
   strip is what actually makes the difference between "installs" and
   `CUSTOM_SECTION_DISALLOWED`; the export strip is cosmetic (see above), but
   keeps the binary minimal and its behavior easy to reason about.
3. **`wat2wasm`** (from `wabt`) — only needed if you're hand-writing or
   inspecting WebAssembly Text (`.wat`) rather than compiling from C.

Run by hand, the pipeline is:

```text
hook.c  →  wasmcc  →  hook.wasm (raw)  →  hook-cleaner  →  hook.wasm (clean)
```

The reference hooks used throughout these docs are compiled from C source
embedded in xahaud's own test suite, via a repeatable local build task.
<!-- overview.md and best-practices.md document these tool names and the mise task; not independently re-verified against the xahaud checkout in this pass since they are build-tooling names, not consensus-affecting runtime behavior. This project's own test hooks are compiled through src/test/app/build_test_hooks.sh, which extracts embedded C source from SetHook_test.cpp and produces SetHook_wasm.h; the repeatable local command is `mise run build-test-hook`. -->

The final step — hex-encoding the cleaned WASM bytes into `sfCreateCode` — is
mechanical; see [CreateCode](sethook-fields/createcode.md)
for the field itself and [sethook-fields/README](sethook-fields/README.md)
for the rest of a `SetHook` entry's required fields (`HookNamespace`,
`HookApiVersion`, `HookOn`).

## The edit → compile → install → test loop

A practical development cycle:

1. **Edit** the C source, following the mandatory rules in
   [Best Practices: Mandatory rules](best-practices.md#mandatory-rules) — guard discipline,
   inlined helpers only, size/instruction budgets.
2. **Compile** with [hooks-compiler](tools/hooks-compiler.md), which also
   cleans the module (or run `wasmcc` then `hook-cleaner` by hand).
3. **Validate** the module with the [`hook_validate`](validating.md) RPC on
   a node whose amendments match your target network. It runs the same
   checks as `SetHook` preflight and reports the worst-case instruction count,
   so a module that fails never has to cost you a transaction.
4. **Install** with a `SetHook` transaction — `hsoCREATE` for new code, or
   `hsoUPDATE`/`hsoINSTALL` for an existing hash. See
   [sethook-fields/README](sethook-fields/README.md) for the full
   operation-inference rules.
5. **Test** by sending transactions that should trigger the hook and
   inspecting `sfHookExecutions` metadata, or by tracing with
   `trace`/`trace_num`/`trace_float` (see the debugging guidance in
   [Best Practices: Don't ship heavy trace calls in production](best-practices.md#don-t-ship-heavy-trace-calls-in-production)).
6. On a rejection, read the log code (see the table below) and go back to
   step 1. `hook_validate` reports it in its `log` array as `HookSet(<number>)`;
   a rejected `SetHook` transaction records the same code.

## Common install-rejection causes

The number is the code's numeric value, which is how validator log lines
print it (`HookSet(28)` is `GUARD_MISSING`); the
[`hook_validate`](validating.md) RPC returns those lines in its `log` array.
<!-- include/xrpl/hook/Enum.h:134-274 — enum hook_log_code : uint16_t; values listed per row below, verified against xahaud release `2026.12.7-release+4453` at commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`. -->

| Symptom (log code) | Code | Cause |
| --- | --- | --- |
| `WASM_TOO_BIG` | 79 | Compiled (and cleaned) blob exceeds 65,535 bytes. |
| `CUSTOM_SECTION_DISALLOWED` | 86 | Raw compiler output still carries a debug/name custom section — run it through `hook-cleaner`. |
| `EXPORT_MISSING` / `EXPORT_HOOK_FUNC` | 15 / 14 | No export named `hook` at all, or it doesn't have type `int64_t hook(uint32_t)`. |
| `EXPORT_CBAK_FUNC` / `HOOK_CBAK_DIFF_TYPES` | 13 / 82 | `cbak` is exported with the wrong signature, or a different type than `hook`. |
| `PARAM_HOOK_CBAK` / `RETURN_HOOK_CBAK` | 70 / 71 | `hook`/`cbak` doesn't take exactly one `i32` parameter and return exactly one `i64`. |
| `IMPORT_MODULE_ENV` / `IMPORT_ILLEGAL` | 46 / 44 | An import isn't from module `env`, or its name isn't a whitelisted Hook API function. |
| `GUARD_IMPORT` | 27 | `_g` is never called anywhere in the hook, so the compiler never emitted its import. |
| `GUARD_MISSING` | 28 | A loop doesn't open with the literal `i32.const, i32.const, call _g` pattern, or `maxiter` is `0`. The guard checker also uses this code when it rejects `memory.copy`, `memory.fill`, `table.init`, `table.copy`, `table.grow`, or `table.fill`. |
| `CALL_ILLEGAL` | 6 | The module calls a locally-defined (non-inlined) helper function instead of a Hook API import. |
| `CALL_INDIRECT` | 7 | The module uses a function pointer / `call_indirect`. |
| `MEMORY_GROW` | 52 | The module uses `memory.grow`. |
| `TABLE_EXCESS` / `MEMORY_EXCESS` | 88 / 89 | Declared table elements exceed 1,024 in total, or the module declares more than one memory or more than 64 WASM pages. |
| `LIMITS_INVALID` / `MEMORY_MISSING` | 90 / 91 | A table/memory uses an unsupported limits encoding, or the module has no memory of at least one page. |
| `NESTING_LIMIT` | 84 | Block/loop/if nesting exceeds 32 levels. |
| `INSTRUCTION_EXCESS` | 51 | Guard-computed worst-case instruction count reaches 65,535. |
| `WASM_TEST_FAILURE` | 78 | Guard validation passed but WasmEdge couldn't load/validate the module (genuinely malformed WASM). |
| `API_MISSING` / `API_INVALID` | 4 / 3 | `sfHookApiVersion` absent, or not `0`, on `hsoCREATE`. |

<!-- Row-by-row source verification (same checkout as the rest of this page):
WASM_TOO_BIG — SetHook.cpp:824-827; CUSTOM_SECTION_DISALLOWED — Guard.h:948;
EXPORT_MISSING/EXPORT_HOOK_FUNC — Guard.h:1144, 1189, 1335; EXPORT_CBAK_FUNC/HOOK_CBAK_DIFF_TYPES — Guard.h:1166, 1369;
PARAM_HOOK_CBAK/RETURN_HOOK_CBAK — Guard.h:1465, 1517, 1589; IMPORT_MODULE_ENV/IMPORT_ILLEGAL — Guard.h:1018, 1052, 1075;
GUARD_IMPORT — Guard.h:1096-1102, 1311-1320; GUARD_MISSING — Guard.h:136-146 (GUARD_ERROR), 394-436, 642-644 (table ops), 667, 675 (memory.copy/fill); CALL_ILLEGAL — Guard.h:517;
CALL_INDIRECT — Guard.h:539; MEMORY_GROW — Guard.h:711-713; TABLE_EXCESS/MEMORY_EXCESS/LIMITS_INVALID/MEMORY_MISSING —
Guard.h:1236-1296, 1322-1331; NESTING_LIMIT — Guard.h:831-833;
INSTRUCTION_EXCESS — Guard.h:845-847; WASM_TEST_FAILURE — applyHook.h:375-386 + SetHook.cpp:641;
API_MISSING/API_INVALID — SetHook.cpp:528, 539. Paths: include/xrpl/hook/Guard.h,
src/xrpld/app/hook/applyHook.h, src/xrpld/app/tx/detail/SetHook.cpp; all line references above are in
xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4` (`2026.12.7-release+4453`). -->

## Related documents

- [Overview: The Xahau Hook Model](overview.md)
- [Validating Hooks](validating.md)
- [hooks-compiler](tools/hooks-compiler.md)
- [Hook Best Practices](best-practices.md)
- [Guards](macros/guards.md)
- [`_g`](api-reference/control/_g.md)
- [CreateCode](sethook-fields/createcode.md)
- [HookAPIVersion](sethook-fields/hookapiversion.md)
