# state_foreign_set

**Summary.** Write a state entry on another account's namespace. Writing to the hook's own
account is always allowed; writing to a *different* account requires that account to have
granted permission.

**Signature.**

```c
int64_t state_foreign_set(uint32_t read_ptr, uint32_t read_len,
                          uint32_t kread_ptr, uint32_t kread_len,
                          uint32_t nread_ptr, uint32_t nread_len,
                          uint32_t aread_ptr, uint32_t aread_len);
```

**Parameters.**

| Name | Type | Description |
| --- | --- | --- |
| `read_ptr` | `uint32_t` | Pointer to the value. `read_ptr == 0` **and** `read_len == 0` deletes the entry. |
| `read_len` | `uint32_t` | Value length; up to `256 * scale` bytes, where `scale` is read from the target account. |
| `kread_ptr` | `uint32_t` | Pointer to the key. |
| `kread_len` | `uint32_t` | Key length; 1..32 bytes. |
| `nread_ptr` | `uint32_t` | Pointer to a 32-byte namespace. |
| `nread_len` | `uint32_t` | Namespace length. `0` (local only) or exactly 32. |
| `aread_ptr` | `uint32_t` | Pointer to a 20-byte AccountID; read only when `aread_len` is 20. Must be `0` when the namespace is also omitted (`nread_ptr == 0`, `nread_len == 0`). |
| `aread_len` | `uint32_t` | Account length. `0` selects the hook account; exactly 20 selects the supplied foreign AccountID; any other value → `INVALID_ARGUMENT`. |

<!-- evidence: the wrapper resolves the foreign AccountID (or the hook account for a local
write), reads that account's `sfHookStateScale`, and rejects a larger value with `TOO_BIG`
before dispatching the write (`src/xrpld/app/hook/detail/applyHook.cpp:1344-1361`,
Xahau/xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->

**Return value.** Returns the value length on success. Errors: `OUT_OF_BOUNDS` (-1);
`TOO_BIG` (-3) if `kread_len > 32` or `read_len` exceeds the size limit; `TOO_SMALL` (-4) if
`kread_len < 1`; `INVALID_ARGUMENT` (-7) if `nread_len`/`aread_len` are invalid, or if a
namespace is omitted while an account is supplied; `NOT_AUTHORIZED` (-34) if a foreign write
is not covered by a grant; `PREVIOUS_FAILURE_PREVENTS_RETRY` (-35) if a previous foreign write
already failed authorization during this execution; `RESERVE_INSUFFICIENT` (-38);
`TOO_MANY_STATE_MODIFICATIONS` (-44); `TOO_MANY_NAMESPACES` (-45);
`INTERNAL_ERROR` (-2).
<!-- evidence: `foreignStateSetDisabled` is stored in the per-execution hook result, checked before every foreign write, and set by both NOT_AUTHORIZED paths, so one failure latches all later foreign writes regardless of target account (`src/xrpld/app/hook/detail/HookAPI.cpp:2133-2134, 2166, 2238`, Xahau/xahaud release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->

**How the grant check works.** <!-- Source: `HookAPI.cpp`. -->
When the target account differs from the hook account, `state_foreign_set` looks up the
foreign account's hook object and scans each installed hook for `sfHookGrants`.
<!-- The hook object is looked up with `keylet::hook(account)`. -->
A grant authorizes the write if:

- the granting hook's namespace matches the namespace you are writing to (the grant applies to
  the granter's `sfHookNamespace`, taken from the hook object or its `HookDefinition`), and
- a grant entry's `sfHookHash` equals the currently executing hook's hash, and
- the grant either has no `sfAuthorize` field, or its `sfAuthorize` account equals the hook
  account.

If no matching grant is found the write returns `NOT_AUTHORIZED` and, importantly, the hook
is given **only one attempt**, so subsequent foreign writes in the same execution return
`PREVIOUS_FAILURE_PREVENTS_RETRY`. <!-- The internal `foreignStateSetDisabled` flag is set. -->
A successful grant is cached per (account, namespace) so later writes skip the expensive scan.

**Common failure patterns.**
- Attempting a foreign write with no grant → `NOT_AUTHORIZED`, and every later foreign write
  that execution → `PREVIOUS_FAILURE_PREVENTS_RETRY`.
- Supplying an account but a zero-length namespace → `INVALID_ARGUMENT` (a foreign write must
  name a 32-byte namespace).
- Under-funded foreign account for a new entry → `RESERVE_INSUFFICIENT` (reserve is charged
  against the *target* account).

**Caveats / notes.**
- Writing to your own account (`aread_len == 0` or the supplied account equals
  [`hook_account`](../control/hook_account.md)) never needs a grant and never touches the grant
  logic.
  <!-- evidence: the WASM wrapper rejects `aread_len` other than 0 or 20, requires `aread_ptr == 0` when the namespace is omitted, and selects the hook account when `aread_len == 0`; `HookAPI::state_foreign_set` bypasses grants when the selected account equals the current hook account (`src/xrpld/app/hook/detail/applyHook.cpp:1306-1344`, `src/xrpld/app/hook/detail/HookAPI.cpp:1903-1917`). -->
- Because the grant scan is expensive and single-shot, validate authorization assumptions
  before attempting foreign writes; a single unauthorized attempt blocks the rest.
- Reserve for new foreign entries is charged to the foreign (target) account, not the hook
  account.
- A successful foreign state write also touches the target account once
  per transaction. This keeps the target AccountRoot as a transaction stakeholder; it does not
  change the grant requirement or the reserve account.
  <!-- evidence: `touchHookStateOwners` touches each account returned by `finalizeHookState`, including foreign Hook State owners, only when `fix20261005` is enabled; the transaction calls it after successful state finalization (`src/xrpld/app/tx/detail/Transactor.cpp:1415-1424`, `src/xrpld/app/tx/detail/Transactor.cpp:2319-2325`, release commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->
- Deletion (zero-length value) works the same as for [`state_set`](state_set.md).

**Minimal example.**

```c
// write into a foreign account's namespace (requires a grant on that account)
state_foreign_set((uint32_t)val, val_len,
                  (uint32_t)key, 32,
                  (uint32_t)ns, 32,
                  (uint32_t)foreign_accid, 20);
```

**Practical example.**

```c
// A "collector" hook records the sender into a shared registry account's state.
// The registry account must grant this hook's hash write access to `ns`.
uint8_t ns[32];        // registry namespace
uint8_t key[32];       // e.g. the sender's AccountID left-padded into 32 bytes
uint8_t sender[20];
otxn_field((uint32_t)sender, 20, sfAccount);

int64_t r = state_foreign_set(SBUF("seen"),
                              (uint32_t)key, 32,
                              (uint32_t)ns, 32,
                              (uint32_t)REGISTRY, 20);
if (r == NOT_AUTHORIZED)
    rollback(SBUF("registry has not granted this hook"), __LINE__);
accept(SBUF("recorded"), 0);
```

**Related APIs.** [`state_set`](state_set.md), [`state_foreign`](state_foreign.md); see the
[foreign state example](../../examples/foreign-state.md).
