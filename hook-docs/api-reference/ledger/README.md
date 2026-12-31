---
sidebarTitle: "Ledger APIs"
---

# Ledger APIs

These APIs read ledger-level data — the current ledger's sequence and base fee, the
last-closed ledger's time and hash, a general-purpose nonce, and keylet range enumeration.
They were originally documented together with the [slot family](../slot/README.md) on a
single "Ledger and Slot APIs" page; that page has been split in two, and this page covers
the ledger-info half.

All signatures are copied verbatim from `hook/extern.h`. Return codes reference the shared
error table in [Glossary](../../glossary.md); values come from <!-- include/xrpl/hook/Enum.h and -->
`hook/error.h`. The implementation is split between core lookup/read logic and the
WASM-facing wrappers that marshal arguments across the guest boundary.
<!-- core logic: `src/xrpld/app/hook/detail/HookAPI.cpp`; WASM-facing wrappers: `src/xrpld/app/hook/detail/applyHook.cpp` -->

---

## Index

| Function | Purpose |
| --- | --- |
| [`fee_base`](fee_base.md) | Base fee (drops) of the current ledger. <!-- evidence: `HookAPI::fee_base()` reads `view().fees().base.drops()` (`src/xrpld/app/hook/detail/HookAPI.cpp:1871-1874`, `src/xrpld/app/hook/detail/applyHook.cpp:3394-3401`, Xahau/xahaud release `2026.12.7-release+4453` (`22678ca539b5771a90ee84e7278730dfcfa09ad4`). --> |
| [`ledger_seq`](ledger_seq.md) | Current ledger sequence number. <!-- evidence: `HookAPI::ledger_seq()` reads `view().info().seq` (`src/xrpld/app/hook/detail/HookAPI.cpp:1873-1877`, `src/xrpld/app/hook/detail/applyHook.cpp:1875-1882` from xahaud commit `d20e8ffb561034101d24668adbe9a513f639cb37`, release `2026.10.13-release+4119`). --> |
| [`ledger_last_time`](ledger_last_time.md) | Close time of the last closed ledger. <!-- evidence: `HookAPI::ledger_last_time()` returns `parentCloseTime.time_since_epoch().count()` (`src/xrpld/app/hook/detail/HookAPI.cpp:1888-1895`), and the wrapper returns it (`src/xrpld/app/hook/detail/applyHook.cpp:1911-1918`); `HookAPI_test.cpp:2655-2671` verifies the parent close time, from xahaud commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, release `2026.12.7-release+4453`. --> |
| [`ledger_last_hash`](ledger_last_hash.md) | Hash of the last closed ledger. <!-- evidence: `HookAPI::ledger_last_hash` returns `view().info().parentHash` (`src/xrpld/app/hook/detail/HookAPI.cpp:1882-1886`), and the wrapper validates the destination then copies 32 bytes (`src/xrpld/app/hook/detail/applyHook.cpp:1890-1909`); `HookAPI_test.cpp:2637-2651` verifies the parent hash, from xahaud commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, release `2026.12.7-release+4453`. --> |
| [`ledger_nonce`](ledger_nonce.md) | A unique per-call nonce. <!-- evidence: In xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`, `HookAPI::ledger_nonce` hashes ledger/transaction context with a per-execution counter and rejects requests after `max_nonce` (`src/xrpld/app/hook/detail/HookAPI.cpp:1897-1913`, `include/xrpl/hook/Enum.h:405-408`). --> |
| [`ledger_keylet`](ledger_keylet.md) | Enumerate the first existing keylet strictly after `lo` and no later than `hi`. <!-- evidence: `HookAPI::ledger_keylet` delegates to `succ`, which uses `upper_bound(key)` and rejects results at or above `hi.next()` (`src/xrpld/app/hook/detail/HookAPI.cpp:2058-2076`, `src/xrpld/app/ledger/Ledger.cpp:471-478`, xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). --> |

## Related documents

- [../../README](../../README.md) — documentation index.
- [Overview](../../overview.md) — hook execution model and lifecycle.
- [Glossary](../../glossary.md) — full error-code and term reference.
- [Helper Macros](../../macros/README.md) — `SBUF`, `GUARD`, and buffer helpers.
- [Best Practices](../../best-practices.md) — slot budgets and iterating ledger objects.
- [Slot APIs](../slot/README.md) — `slot_set`, `slot_subfield`, `meta_slot`, `xpop_slot`, and the rest of the slot family.
- [Control APIs](../control/README.md) — `hook_again` and the strong/weak execution model.
- [Transaction APIs](../transaction/README.md) — `otxn_slot`, `otxn_field`, and originating-txn access.
- [Emit APIs](../emit/README.md) — `etxn_fee_base`, `etxn_nonce`, and emission.
- [Utility APIs](../utility/README.md) — `util_keylet` for building the keylets `slot_set`/`ledger_keylet` consume.
