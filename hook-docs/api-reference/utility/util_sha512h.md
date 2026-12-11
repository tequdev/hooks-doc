# util_sha512h

**Summary.** Compute the SHA-512Half of a buffer — the first 32 bytes of the SHA-512
digest. This is the hashing primitive Xahau uses throughout (ledger hashes, transaction
IDs, and, when combined with a namespace prefix, keylet indices).
<!-- evidence: release commit `d20e8ffb561034101d24668adbe9a513f639cb37` implements
`util_sha512h` with `ripple::sha512Half`, returning the 32-byte `uint256` digest
(`src/xrpld/app/hook/detail/HookAPI.cpp:60-63`). -->

**Signature.**

```c
int64_t util_sha512h(
    uint32_t write_ptr,   // 32-byte output buffer
    uint32_t write_len,   // must be >= 32
    uint32_t read_ptr,    // input data
    uint32_t read_len);   // input length
```

**Parameters.**

| Name | Meaning |
| --- | --- |
| `write_ptr`, `write_len` | Output buffer. `write_len` must be at least 32; exactly 32 bytes are written. |
| `read_ptr`, `read_len` | Input data of any length within memory bounds. |

**Return value.** On success, 32 (bytes written). Errors:

| Code | Value | Cause |
| --- | --- | --- |
| `TOO_SMALL` | -4 | `write_len < 32`. |
| `OUT_OF_BOUNDS` | -1 | A region is out of bounds. |

<!-- evidence: the release wrapper requires at least 32 output bytes, checks both
WASM regions, writes exactly 32 digest bytes, and the release test covers the
`TOO_SMALL` and `OUT_OF_BOUNDS` cases (`src/xrpld/app/hook/detail/applyHook.cpp:2996-3021`,
`src/test/app/SetHook_test.cpp:15788-15802`). -->
**Common failure patterns.**
- Sizing the output buffer at 64 bytes and assuming a full SHA-512 — only the first
  32 bytes (SHA-512Half) are produced.
- If `write_len < 32`, the wrapper returns `TOO_SMALL` before checking either memory
  region for bounds errors.
  <!-- evidence: the release wrapper checks `write_len < 32` before its two
  `NOT_IN_BOUNDS` checks (`src/xrpld/app/hook/detail/applyHook.cpp:3007-3012`). -->

**Caveats.** SHA-512Half ≠ SHA-256. Do not use this where a counterpart expects a
plain SHA-256 or full SHA-512 digest.

**Minimal example.**

```c
uint8_t hash[32];
int64_t r = util_sha512h(SBUF(hash), SBUF("hello world"));
if (r != 32)
    rollback(SBUF("hash failed"), r);
```

**Related APIs.** [`util_verify`](util_verify.md), [`util_keylet`](util_keylet.md),
[`ledger_nonce`](../ledger/ledger_nonce.md).
