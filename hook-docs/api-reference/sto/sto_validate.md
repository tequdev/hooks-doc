# sto_validate

**Summary.** Check whether a buffer is a well-formed serialized object (STO): parse it
field by field and confirm the fields consume exactly the whole buffer.

**Signature.**

```c
int64_t sto_validate(uint32_t tread_ptr, uint32_t tread_len);
```

**Parameters.**

| Name | Meaning |
| --- | --- |
| `tread_ptr`, `tread_len` | The candidate serialized object. |

**Return value.**

| Result | Value | Meaning |
| --- | --- | --- |
| valid | 1 | Fields parse cleanly and end exactly at the buffer end. |
| invalid | 0 | A field failed to parse, or trailing/short bytes remain. |
| `OUT_OF_BOUNDS` | -1 | Region out of bounds. |

<!-- evidence: `sto_validate` returns false for buffers shorter than two bytes when `fix20261005` is enabled; the release test covers empty, one-byte, and one-byte field-code inputs (`src/xrpld/app/hook/detail/HookAPI.cpp:72-81`, `src/test/app/HookAPI_test.cpp:4711-4741`, release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->

**Caveats.** Validation is structural (well-formed field encoding), not semantic — it
does not check that required fields are present for a given object type, nor that
values are in range. A maximum of 1024 fields are scanned. Variable-length fields must
use a length encoding supported by the serializer; unsupported encodings are invalid.
For `STI_AMOUNT`, the scanner sizes the payload from the leading byte: 48 bytes when
`lead & 0x80` is set, 33 bytes when that bit is clear and `lead & 0x20` is set, or 8
bytes otherwise.
<!-- evidence: `get_stobject_length` rejects unsupported variable-length encodings and sizes Amount payloads from the leading flags (`src/xrpld/app/hook/detail/HookAPI.cpp:3235-3252, 3288-3303`, release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->

The scanner does not recognise the `0x99` NOP byte the ledger's deserializer skips, so a
NOP-padded template that `emit` would accept is reported as invalid (`0`) here; see [NOP
Bytes (0x99)](../../nop-bytes.md).

**Minimal example.**

```c
int64_t v = sto_validate(SBUF(blob));
if (v == 1)
    accept(SBUF("well-formed sto"), 0);
```

**Related APIs.** [`sto_subfield`](sto_subfield.md), [`sto_emplace`](sto_emplace.md),
[`slot_set`](../slot/slot_set.md).
