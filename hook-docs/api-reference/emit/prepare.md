# prepare

**Summary.** Take a partially-specified transaction template and fill in the fixed fields an
emitted transaction requires — account, sequence, signing key, fee, ledger-sequence window,
and `sfEmitDetails` — returning a completed blob ready for [`emit`](emit.md). Requires the
`HooksUpdate2` amendment.

**Signature.**

```c
int64_t prepare(uint32_t write_ptr, uint32_t write_len,
                uint32_t read_ptr, uint32_t read_len);
```

**Amendment gate.** Registered with `featureHooksUpdate2`<!-- in hook_api.macro -->; on a network
where that amendment is not enabled, the import is unavailable.

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `write_ptr` | `uint32_t` | Destination buffer for the completed transaction. |
| `write_len` | `uint32_t` | Destination buffer length. |
| `read_ptr` | `uint32_t` | Pointer to the template transaction (serialized). |
| `read_len` | `uint32_t` | Length of the template. |

**Return value.** Returns the length of the completed transaction written to `write_ptr` on
success. Errors: `OUT_OF_BOUNDS` (-1) for a bad buffer; `PREREQUISITE_NOT_MET` (-9) if
`etxn_reserve` was not called; `INVALID_ARGUMENT` (-7) if the template cannot be parsed or the
completed transaction fails to serialize / price; `INTERNAL_ERROR` (-2) if the emit-details
object cannot be built.
<!-- evidence: On xahaud release `2026.12.7-release+4453` at commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, the WASM wrapper checks both input and output ranges before calling `HookAPI::prepare`, while the implementation requires an emission reservation, parses the template, fills the common fields, adds emit details when absent, and recalculates the fee before returning the serialized blob (`src/xrpld/app/hook/detail/applyHook.cpp:2679-2711`; `src/xrpld/app/hook/detail/HookAPI.cpp:421-533`). -->

**Fields filled (verified in `HookAPI::prepare`).**

- `sfFee` — computed via [`etxn_fee_base`](etxn_fee_base.md) and written last.
- `sfSigningPubKey` — forced to all-zero.
- `sfSequence` — forced to `0`.
- `sfAccount` — set to the hook account.
- `sfFirstLedgerSequence` — set to `current seq + 1` if absent.
- `sfLastLedgerSequence` — set to `current seq + 5` if absent.
- `sfEmitDetails` — inserted via [`etxn_details`](etxn_details.md) if absent.

**Common failure patterns.**
- Calling it before `etxn_reserve` → `PREREQUISITE_NOT_MET`.
- A template that is not a valid serialized transaction → `INVALID_ARGUMENT`.

**Caveats / notes.**
- `prepare` replaces the manual "build the fixed fields by hand" work the `ENCODE_*` macros do
  in the older test hooks; you still supply the transaction-specific fields (type, amount,
  destination, etc.) in the template.
- Fields you *do* provide in the template (for example an explicit `sfLastLedgerSequence`) are
  respected — `prepare` only fills the ledger-sequence and emit-details fields when they are
  absent, but always overrides `sfAccount`, `sfSequence`, `sfSigningPubKey`, and `sfFee`.
- The template may contain `0x99` NOP bytes (see [NOP Bytes (0x99)](../../nop-bytes.md)); the
  returned blob is re-serialized from the parsed fields and never contains them, so `prepare`
  also serves to turn a NOP-padded template into a clean blob the `sto_*` APIs can read.

**Minimal example.**

```c
uint32_t write_ptr = 1024; // offset in the Hook's linear WASM memory
uint32_t read_ptr = 2048;  // offset of the serialized template
int64_t n = prepare(write_ptr, 512, read_ptr, template_len);
if (n < 0)
    rollback(SBUF("prepare failed"), n);
```

`write_ptr` and `read_ptr` are offsets in the Hook's linear WASM memory, not host-language
pointers. The completed blob is written beginning at `write_ptr`.
<!-- evidence: On xahaud release `2026.12.7-release+4453` at commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, the wrapper adds `read_ptr` and `write_ptr` to the WASM memory base only after validating each range (`src/xrpld/app/hook/detail/applyHook.cpp:2690-2697`). -->

**Practical example.**
<!-- adapted from `SetHook_test.cpp`, "Test prepare" -->

```c
int64_t hook(uint32_t r)
{
    _g(1, 1);
    etxn_reserve(1);

    // prepare validates its buffers just like emit
    ASSERT(prepare(1000000, 32, 0, 32) == OUT_OF_BOUNDS);

    // The template has already been placed at read_ptr in linear WASM memory.
    uint32_t read_ptr = 2048;
    uint32_t write_ptr = 1024;
    int64_t n = prepare(write_ptr, 512, read_ptr, tmpl_len);
    if (n < 0)
        rollback(SBUF("prepare failed"), n);

    uint32_t hash_ptr = 4096;
    if (emit(hash_ptr, 32, write_ptr, n) != 32)
        rollback(SBUF("emit failed"), 1);

    accept(SBUF("emitted via prepare"), 0);
}
```

**Related APIs.** [`emit`](emit.md), [`etxn_details`](etxn_details.md),
[`etxn_fee_base`](etxn_fee_base.md), [`etxn_reserve`](etxn_reserve.md).
