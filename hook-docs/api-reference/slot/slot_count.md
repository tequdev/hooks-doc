# slot_count

**Summary.** Return the number of elements in a slotted array (`STI_ARRAY`).
<!-- evidence: In Xahau/xahaud release `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`), `HookAPI::slot_count` returns `DOESNT_EXIST` for a missing slot, `INTERNAL_ERROR` for a null entry, `NOT_AN_ARRAY` for a non-array entry, and otherwise returns the `STArray` size (`src/xrpld/app/hook/detail/HookAPI.cpp:2279-2290`). -->

**Signature.**

```c
int64_t slot_count(uint32_t slot);
```

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `slot` | `uint32_t` | Slot holding an array. |

**Return value.** Returns the element count on success. Errors: `DOESNT_EXIST` (-5) if the
slot is empty; `INTERNAL_ERROR` (-2) if corrupt; `NOT_AN_ARRAY` (-22) if the slotted object is
not an `STI_ARRAY`.
<!-- evidence: In the same release, `HookAPI::slot_count` checks the slot map, null entry, and `STI_ARRAY` type in that order before returning `STArray::size()` (`src/xrpld/app/hook/detail/HookAPI.cpp:2281-2290`); the release unit test covers missing-slot, non-array, and two-element array cases (`src/test/app/HookAPI_test.cpp:3418-3452`). -->

**Common failure patterns.**
- Calling it on a non-array slot (e.g. a plain object or leaf field) → `NOT_AN_ARRAY`.

**Caveats / notes.**
- Pair with [`slot_subarray`](slot_subarray.md) to iterate: `slot_count` gives the loop bound,
  and `slot_subarray(parent, i, new)` extracts element `i`.

**Minimal example.**

```c
int64_t n = slot_count(arr_slot);
```

**Practical example.**

```c
// Iterate a slotted array.
int64_t n = slot_count(arr_slot);
for (int i = 0; GUARD(256), i < n; ++i)
{
    uint32_t elem = slot_subarray(arr_slot, i, 0);
    // ... inspect elem ...
}
```

**Related APIs.** [`slot_subarray`](slot_subarray.md), [`slot_count`](slot_count.md).
