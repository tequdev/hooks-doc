# hook_param_set

**Summary.** Override (or delete) a parameter value for a hook identified by hash; the override
is read whenever that hook executes, including later lookups in the same execution if you
address the current hook's own hash.
<!-- evidence: In Xahau/xahaud `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`), `HookAPI::hook_param_set` stores overrides under the supplied hash, while `HookAPI::hook_param` checks the current hook hash's override before the hook's own parameters (`src/xrpld/app/hook/detail/HookAPI.cpp:1741-1810`). -->

**Signature.**

```c
int64_t hook_param_set(uint32_t read_ptr, uint32_t read_len,
                       uint32_t kread_ptr, uint32_t kread_len,
                       uint32_t hread_ptr, uint32_t hread_len);
```

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `read_ptr` | `uint32_t` | Pointer to the parameter *value* to set. |
| `read_len` | `uint32_t` | Value length; up to 256 bytes. `0` deletes/hides the parameter. |
| `kread_ptr` | `uint32_t` | Pointer to the parameter *key* (name). |
| `kread_len` | `uint32_t` | Key length; 1..32 bytes. |
| `hread_ptr` | `uint32_t` | Pointer to the 32-byte WASM hash of the target hook. |
| `hread_len` | `uint32_t` | Must be exactly 32. |

**Return value.** Returns the value length written on success. Errors: `OUT_OF_BOUNDS` (-1)
for bad pointers; `TOO_SMALL` (-4) if the key length is 0; `TOO_BIG` (-3) if the key exceeds
32 or the value exceeds 256; `INVALID_ARGUMENT` (-7) if `hread_len != 32`;
`TOO_MANY_PARAMS` (-36) if more than 16 overrides have been set (`max_params`).

**Common failure patterns.**
- Hash length other than 32 → `INVALID_ARGUMENT`.
- Exceeding the 16-override budget → `TOO_MANY_PARAMS`.

**Caveats / notes.**
- Overrides are keyed by the target hook hash. If you target a later hook, that hook sees
  the value when it runs; if you target this hook's own hash, later [`hook_param`](hook_param.md)
  calls in the same execution see the override too. <!-- evidence: The release implementation stores under the supplied hash and reads the current hook hash's override first (`22678ca539b5771a90ee84e7278730dfcfa09ad4`, `src/xrpld/app/hook/detail/HookAPI.cpp:1741-1810`). -->
- A `read_len` of `0` sets an empty override, which causes the target hook's
  [`hook_param`](hook_param.md) lookup for that key to return `DOESNT_EXIST` (an effective
  "delete"). <!-- evidence: The release implementation stores the empty value and `hook_param` treats it as `DOESNT_EXIST` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`, `src/xrpld/app/hook/detail/HookAPI.cpp:1750-1777`, `src/xrpld/app/hook/detail/HookAPI.cpp:1781-1810`). -->
- At most 16 overrides may be set across the hook (`max_params`). <!-- evidence: `hook_api::max_params` is 16 and `HookAPI::hook_param_set` rejects calls once `overrideCount >= max_params` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`, `include/xrpl/hook/Enum.h:407-410`, `src/xrpld/app/hook/detail/HookAPI.cpp:1789-1796`). -->

**Minimal example.**

```c
uint8_t next_hash[32];
hook_hash((uint32_t)next_hash, 32, hook_pos() + 1);
hook_param_set(SBUF("newval"), SBUF("param0"), (uint32_t)next_hash, 32);
```

**Practical example.**

```c
// Pass a computed budget to the next hook in the chain.
uint8_t next[32];
if (hook_hash((uint32_t)next, 32, hook_pos() + 1) == 32)
{
    uint8_t budget[8];
    UINT64_TO_BUF(budget, 1000000ULL);
    hook_param_set((uint32_t)budget, 8, SBUF("BUDGET"), (uint32_t)next, 32);
}
accept(SBUF("configured next hook"), 0);
```

**Related APIs.** [`hook_param`](hook_param.md), [`hook_hash`](hook_hash.md), [`hook_pos`](hook_pos.md).
