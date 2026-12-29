# accept

**Summary.** Terminate the hook successfully and allow the originating transaction to be
applied, keeping this hook's state changes and emitted transactions.

**Signature.**

```c
int64_t accept(uint32_t read_ptr, uint32_t read_len, int64_t error_code);
```

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `read_ptr` | `uint32_t` | Pointer to an optional reason string in WASM memory. May be `0` for no string. |
| `read_len` | `uint32_t` | Length of the reason string. Capped at 256 bytes (longer is truncated). |
| `error_code` | `int64_t` | An arbitrary application-defined code recorded in metadata as `sfHookReturnCode`. |

**Return value.** Does not return to the caller in the normal sense — it terminates hook
execution. Internally returns the sentinel `RC_ACCEPT` (-20) to the VM. If a supplied reason
string is out of bounds, the hook terminates as a visible rollback with `OUT_OF_BOUNDS` (-1)
recorded as its exit code.

<!-- evidence: In Xahau `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`),
`HOOK_EXIT` caps `read_len` at 256, skips the memory read when `read_ptr` is zero, validates
non-zero pointers after truncation, stores the reason, and returns `RC_ACCEPT`. An out-of-bounds
reason sets `ExitType::ROLLBACK`, records `OUT_OF_BOUNDS`, and returns `RC_ROLLBACK` because
`fix20260929` is supported and DefaultYes (`include/xrpl/hook/Macro.h:235-275`,
`include/xrpl/protocol/detail/features.macro:40-43`). The release test verifies both accept and
rollback out-of-bounds reasons produce a rollback result, the encoded `OUT_OF_BOUNDS` return code,
and an empty return string (`src/test/app/SetHook_test.cpp:3756-3824`). -->

**Common failure patterns.**
- Passing a non-zero `read_ptr` with a `read_len` that runs past the end of memory does not
  accept: the hook rolls back with `OUT_OF_BOUNDS` recorded as the exit code.
- Expecting code after `accept` to run — it does not.

**Caveats / notes.**
- Terminates execution immediately; treat it like `return`.
- The reason string is stored in `sfHookReturnString`. If the buffer looks like UTF-16LE it
  is transcoded to a UTF-8-ish byte string first (`HOOK_EXIT`).
- `error_code` is yours to define; use it to signal *which* success path was taken.

**Minimal example.**

```c
accept(0, 0, 0);   // accept with no reason string, code 0
```

**Practical example.**

```c
// Write the hook account id into the return string on success.
uint8_t acc[20];
if (hook_account((uint32_t)acc, 20) != 20)
    rollback(SBUF("hook_account failed"), 1);
accept((uint32_t)acc, 20, 0);   // return the accid as the reason string
```

**Related APIs.** [`rollback`](rollback.md), [`hook_account`](hook_account.md).
