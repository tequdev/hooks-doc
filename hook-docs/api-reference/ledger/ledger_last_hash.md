# ledger_last_hash

**Summary.** Write the 32-byte hash of the last closed ledger into hook memory.
<!-- evidence: `HookAPI::ledger_last_hash` returns `view().info().parentHash` (`src/xrpld/app/hook/detail/HookAPI.cpp:1882-1886`); the WASM wrapper rejects out-of-bounds or shorter-than-32-byte buffers and copies exactly 32 bytes (`src/xrpld/app/hook/detail/applyHook.cpp:1890-1909`); `HookAPI_test.cpp:2637-2651` compares the API result with the parent ledger hash, from xahaud commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, release `2026.12.7-release+4453`. -->

**Signature.**

```c
int64_t ledger_last_hash(uint32_t write_ptr, uint32_t write_len);
```

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `write_ptr` | `uint32_t` | Destination buffer. |
| `write_len` | `uint32_t` | Must be at least 32. |

**Return value.** Returns `32` (bytes written) on success. Errors: `OUT_OF_BOUNDS` (-1) for a
bad buffer; `TOO_SMALL` (-4) if `write_len < 32`.

**Common failure patterns.**
- A buffer shorter than 32 bytes → `TOO_SMALL`.

**Caveats / notes.**
- This is `view().info().parentHash` — the hash of the most recently closed ledger.
  <!-- evidence: the release implementation reads `hookCtx.applyCtx.view().info().parentHash`
  (`src/xrpld/app/hook/detail/HookAPI.cpp:1879-1883`). -->

**Minimal example.**

```c
uint8_t h[32];
ledger_last_hash((uint32_t)h, 32);
```

**Related APIs.** [`ledger_seq`](ledger_seq.md), [`ledger_nonce`](ledger_nonce.md).
