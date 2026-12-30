# util_random

**Summary.** Write cryptographically derived random bytes to the Hook's own
linear WASM memory. This API is provided by the `featureRNG` amendment.
<!-- evidence: On xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`,
the release wrapper validates the destination region, calls `HookAPI::util_random`,
and writes the requested number of bytes
(`src/xrpld/app/hook/detail/applyHook.cpp:2906-2933`). -->

**Signature.**

```c
int64_t util_random(uint32_t write_ptr, uint32_t write_len);
```

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `write_ptr` | `uint32_t` | Destination offset in the Hook's linear WASM memory. |
| `write_len` | `uint32_t` | Number of bytes to write; must be from `1` through `512`. |

**Return value.** Returns `write_len` on success. The requested bytes are
written beginning at `write_ptr`. Errors:

| Code | Value | Cause |
| --- | --- | --- |
| `OUT_OF_BOUNDS` | -1 | The destination region is outside WASM memory. |
| `TOO_SMALL` | -4 | `write_len == 0`. |
| `TOO_BIG` | -3 | `write_len > 512`. |
| `TOO_LITTLE_ENTROPY` | -46 | The current ledger has no usable random seed, or fewer than 80% of the UNLReport contributed entropy (at least one validator must contribute when there is no UNLReport). |
| `TOO_MANY_NONCES` | -12 | More than 256 RNG draws in one Hook execution. |

<!-- evidence: On xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`,
the wrapper checks WASM bounds before the API call; `HookAPI::util_random`
rejects zero and lengths over 512, while `rng_next` supplies the entropy and
per-execution draw limit (`src/xrpld/app/hook/detail/applyHook.cpp:2906-2933`,
`src/xrpld/app/hook/detail/HookAPI.cpp:1939-1995,2030-2054`,
`include/xrpl/hook/Enum.h:394-408`). -->

**Common failure patterns.**
- Requesting `0` bytes → `TOO_SMALL`; requesting more than `512` → `TOO_BIG`, provided the destination region is in bounds.
  <!-- evidence: On xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, the generated wrapper checks `NOT_IN_BOUNDS` before calling `HookAPI::util_random`, so an invalid destination returns `OUT_OF_BOUNDS` before the length checks (`src/xrpld/app/hook/detail/applyHook.cpp:2913-2918`). -->
- A destination buffer that runs past the end of WASM memory → `OUT_OF_BOUNDS`.
- Drawing in a ledger that has no usable entropy, or has fewer than 80% of the
  UNLReport contributing entropy → `TOO_LITTLE_ENTROPY`.
- Drawing more than 256 times in one execution → `TOO_MANY_NONCES`.

**Caveats / notes.**
- Requires the `featureRNG` amendment; without it the function is not available.
- Each successful call consumes one RNG draw, regardless of `write_len`, from the
  256 draws shared with [`dice`](dice.md).
  <!-- evidence: On xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, both APIs obtain their result through `rng_next`, which increments `hookCtx.rng_draws` once per successful block (`src/xrpld/app/hook/detail/HookAPI.cpp:1997-2051`). -->
- The draw limit reuses the existing `TOO_MANY_NONCES` return code.

**Minimal example.**

```c
uint32_t write_ptr = 1024; // offset in the Hook's linear WASM memory
int64_t written = util_random(write_ptr, 32);
if (written < 0)
    rollback(SBUF("random bytes unavailable"), 1);
```

The returned bytes are written to the Hook's WASM memory beginning at
`write_ptr`; `write_ptr` is an offset, not a host-language pointer.
<!-- evidence: On xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, the wrapper passes `write_ptr` to `WRITE_WASM_MEMORY_AND_RETURN` after checking the WASM range (`src/xrpld/app/hook/detail/applyHook.cpp:2913-2930`). -->

**Related APIs.** [`dice`](dice.md) returns a uniformly distributed integer.
