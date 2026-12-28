---
sidebarTitle: "Control APIs"
---

# Control APIs

This page documents the **control** Hook APIs: the functions that terminate hook
execution, guard loops, and inspect or influence the hook's position and parameters within
the hook chain.

All signatures are copied verbatim from `hook/extern.h`. Return codes reference the shared
error table in [Glossary](../../glossary.md); the values quoted below come from
<!-- include/xrpl/hook/Enum.h and --> `hook/error.h`.

---

## Execution-termination model

A hook is a WebAssembly function that returns control to the ledger in exactly one of two
ways:

- **`accept`** — the originating transaction is applied. Any state changes the hook wrote
  and any transactions it emitted are kept.
- **`rollback`** — the originating transaction is rejected. State changes and emitted
  transactions from *this* hook are discarded.

Both functions **terminate the hook immediately**: internally they set the hook's exit type
and return the special sentinel codes `RC_ACCEPT` (-20) or `RC_ROLLBACK` (-19) to the VM,
which stops execution. Code after an `accept`/`rollback` call in the same path never runs.

If a hook function returns normally (falls off the end of `hook()`) without calling either,
the exit type stays `UNSET` (0) and the transaction fails with `tecHOOK_REJECTED`.
**Always call `accept` explicitly on the success path.**

<!-- evidence: In xahaud release `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`), the hook result is initialised with `exitType = UNSET` under `fixXahauV3` (`src/xrpld/app/hook/detail/applyHook.cpp:1085-1088`); the transaction path logs `no exit type specified` and returns `tecHOOK_REJECTED` for `UNSET` (`src/xrpld/app/tx/detail/Transactor.cpp:1712-1722`). -->

Each hook execution records a metadata entry (`sfHookExecution`) that captures the outcome:

<!-- verified in applyHook.cpp -->

- `sfHookResult` — the exit type as a `uint8_t` (`ExitType`: `WASM_ERROR=1`, `ROLLBACK=2`,
  `ACCEPT=3`; `UNSET=0`).
- `sfHookReturnCode` — the `error_code` you passed to `accept`/`rollback`, stored as
  `uint64_t`. Negative values are encoded by setting the most-significant bit
  (`0x8000000000000000 + (-code)`), so a returned `-16` appears as a large unsigned number.
- `sfHookReturnString` — the reason string you passed (see the per-function notes).
- `sfHookInstructionCount`, `sfHookEmitCount`, `sfHookStateChangeCount`, `sfHookHash`, etc.

This metadata is how off-ledger tooling learns *why* a hook accepted or rejected, so the
`error_code` and reason string you pass are your primary debugging channel.

---

## The guard system

WebAssembly on Xahau is metered by a **guard** mechanism rather than an open-ended gas
counter (Guard-type hooks; `HookApiVersion` 0). Every loop must call `_g` at its very top,
declaring the maximum number of iterations it will run. This makes worst-case execution
cost statically computable, so the network can price a `SetHook` up front and guarantee that
hooks halt.

Two enforcement points exist:

1. **Install time (static validation).** When a hook is set, the server runs the guard
   validator over the WASM. It walks the code
   section and, for every `loop` opcode (`0x03`), requires the *immediately following*
   instructions to be exactly `i32.const <guard_id>`, `i32.const <maxiter>`, `call _g`. A
   loop that is missing this prologue, that specifies `maxiter == 0`, or that calls a
   function other than `_g` there is **rejected** and the `SetHook` fails (log codes such as
   `GUARD_MISSING`). The validator allows at most 1,025 `_g` call instructions in each
   function (`hook` or `cbak`), counting loop guards and other `_g` calls such as
   `_g(1,1)`, and each loop guard's constant `maxiter` must be between 1 and 65,535.

   <!-- validator: include/xrpl/hook/Guard.h (check_guard) -->

2. **Run time (dynamic enforcement).** During execution `_g` counts calls per `guard_id`. If
   a guarded loop exceeds its declared `maxiter`, `_g` sets the exit type to `ROLLBACK` with
   exit code `GUARD_VIOLATION` (`-16`) and terminates the hook. The runtime also caps the
   total `_g` calls for one hook execution at 65,535. `GUARD_VIOLATION` in the metadata
   therefore means a loop ran more times than it promised, or the total guard-call ceiling
   was exceeded.

The developer-facing `GUARD(maxiter)` / `GUARDM(maxiter, n)` macros (in `hook/macro.h`)
build the `guard_id` from the source line number so each loop gets a distinct id; see
[Guards](../../macros/guards.md). You rarely call `_g` by hand except for the mandatory
`_g(1,1)` at the top of `hook()`.

<!-- evidence: `check_guard` enforces the 1–65,535 constant bound and the per-function
static `_g` call limit (`include/xrpl/hook/Guard.h:298-299, 405-436, 528-532`, release commit
`22678ca539b5771a90ee84e7278730dfcfa09ad4`). The runtime `_g` wrapper enforces the
65,535 total-call ceiling and reports `GUARD_VIOLATION` (`src/xrpld/app/hook/detail/applyHook.cpp:3461-3477`,
same release commit). -->

---

## Index

| Function | Purpose |
| --- | --- |
| [`accept`](accept.md) | Terminate the hook and let the originating transaction proceed. |
| [`rollback`](rollback.md) | Terminate the hook and reject the originating transaction. |
| [`_g`](_g.md) | Loop/branch guard; required at the top of every loop. |
| [`hook_account`](hook_account.md) | Write the AccountID the hook is installed on. <!-- evidence: `HookAPI::hook_account` returns `hookCtx.result.account` in Xahau/xahaud `2026.12.7-release+4453` (`src/xrpld/app/hook/detail/HookAPI.cpp:1699-1703`, commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). --> |
| [`hook_hash`](hook_hash.md) | Write the WASM hash of a hook in the chain. <!-- evidence: In Xahau/xahaud `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`), the wrapper validates the 32-byte output buffer and `HookAPI::hook_hash` returns the current hook hash for `hook_no == -1` or the selected on-ledger `sfHookHash` (`src/xrpld/app/hook/detail/applyHook.cpp:2782-2804`, `src/xrpld/app/hook/detail/HookAPI.cpp:1704-1723`). --> |
| [`hook_pos`](hook_pos.md) | Return this hook's position within the hook chain. <!-- evidence: In Xahau/xahaud release `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`), `HookAPI::hook_pos()` returns `hookCtx.result.hookChainPosition`, and the generated wrapper returns it directly (`src/xrpld/app/hook/detail/HookAPI.cpp:1862-1866`, `src/xrpld/app/hook/detail/applyHook.cpp:4033-4036`). --> |
| [`hook_param`](hook_param.md) | Read this hook's install-time parameter value by key. <!-- evidence: In Xahau/xahaud `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`), `HookAPI::hook_param` checks `hookParamOverrides[hookHash]` before `hookParams` and returns `DOESNT_EXIST` for empty override values (`src/xrpld/app/hook/detail/HookAPI.cpp:1741-1777`). --> |
| [`hook_param_set`](hook_param_set.md) | Override a parameter for a hook in the chain, identified by hash. <!-- evidence: The release implementation stores overrides under the target hash, and `hook_param` checks the current hook's hash-specific override before its own parameters (`22678ca539b5771a90ee84e7278730dfcfa09ad4`, `src/xrpld/app/hook/detail/HookAPI.cpp:1741-1810`). --> |
| [`hook_again`](hook_again.md) | Request a weak (post-apply) re-execution of the hook. <!-- evidence: `HookAPI::hook_again` sets the weak re-execution flag only during strong execution and the transaction processor runs nominated hooks after apply (`src/xrpld/app/hook/detail/HookAPI.cpp:1727-1738`, `src/xrpld/app/tx/detail/Transactor.cpp:2755-2773`, release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). --> |
| [`hook_skip`](hook_skip.md) | Skip (or un-skip) a hook in the chain by hash. <!-- evidence: In Xahau/xahaud release `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`), `HookAPI::hook_skip` validates the flags, checks the current account's `sfHooks` array, and adds/removes the hash from `hookSkips` (`src/xrpld/app/hook/detail/HookAPI.cpp:1812-1859`). --> |

## Related documents

- [../../README](../../README.md) — documentation index.
- [Overview](../../overview.md) — hook execution model and lifecycle.
- [Glossary](../../glossary.md) — full error-code and term reference.
- [Helper Macros](../../macros/README.md) — `GUARD`, `ASSERT`, `NOPE`, `SBUF`, and other helpers.
- [Best Practices](../../best-practices.md) — guarding loops and structuring accept/rollback.
- [Transaction APIs](../transaction/README.md) — the `otxn_*` originating-transaction APIs.
- [State APIs](../state/README.md) — persistent state read/write.
- [Emit APIs](../emit/README.md) — emitting transactions from a hook.
- [Utility APIs](../utility/README.md) — `util_raddr`, `util_keylet`, STO helpers.
