# meta_slot

**Summary.** Load the originating transaction's provisional metadata object into a slot.
<!-- evidence: `HookAPI::meta_slot` requires `hookCtx.result.provisionalMeta`, stores that object in the requested slot, and returns the slot number (`src/xrpld/app/hook/detail/HookAPI.cpp:2600-2626` in release commit `d20e8ffb561034101d24668adbe9a513f639cb37`). -->

**Signature.**

```c
int64_t meta_slot(uint32_t slot_no);
```

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `slot_no` | `uint32_t` | Destination slot, or `0` to allocate a free slot. |

**Return value.** Returns the slot number the metadata was loaded into on success. Errors:
`PREREQUISITE_NOT_MET` (-9) if provisional metadata is not available in the current execution;
`INVALID_ARGUMENT` (-7) if `slot_no` exceeds `max_slots`; `NO_FREE_SLOTS` (-6) if
`slot_no == 0` and none are free.
<!-- evidence: the release implementation checks for `provisionalMeta` first, then validates the slot number and free-slot condition (`src/xrpld/app/hook/detail/HookAPI.cpp:2602-2618` in release commit `d20e8ffb561034101d24668adbe9a513f639cb37`). -->

**Common failure patterns.**
- Calling it during a strong execution → `PREREQUISITE_NOT_MET`. Strong executions run before
  the transaction is applied and have no provisional metadata; weak executions, including the
  re-run requested with [`hook_again`](../control/hook_again.md), and callbacks receive it.
  <!-- evidence: strong executions pass no metadata to `executeHookChain`/`doTSH`, while the post-apply path builds a provisional `TxMeta` and passes it to the callback, weak TSH, and again-as-weak executions (`src/xrpld/app/tx/detail/Transactor.cpp:2066-2082,2483-2524`); `SetHook_test.cpp` expects `meta_slot(1) == PREREQUISITE_NOT_MET` after `hook_again()` in the strong run and `meta_slot(1) == 1` in the weak run (`src/test/app/SetHook_test.cpp:8877-8895`), both in release commit `d20e8ffb561034101d24668adbe9a513f639cb37`. -->

**Caveats / notes.**
- The slotted object is the transaction's `TxMeta`; drill into it with
  [`slot_subfield`](slot_subfield.md) / [`slot_subarray`](slot_subarray.md) the same way as any
  other slotted object.
- Passing a non-zero slot replaces that slot's entry; passing `0` allocates a free slot.
  <!-- evidence: `meta_slot` selects a free slot only when `slot_into == 0`, then assigns the provisional metadata entry to that slot (`src/xrpld/app/hook/detail/HookAPI.cpp:2612-2623` in release commit `d20e8ffb561034101d24668adbe9a513f639cb37`). -->

**Minimal example.**

```c
int64_t m = meta_slot(0);   // PREREQUISITE_NOT_MET during a strong (pre-apply) execution
```

**Related APIs.** [`hook_again`](../control/hook_again.md), [`slot_subfield`](slot_subfield.md),
[`xpop_slot`](xpop_slot.md).
