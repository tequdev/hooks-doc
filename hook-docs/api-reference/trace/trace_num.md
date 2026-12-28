# trace_num

**Summary.** Write a debug line consisting of a message label and a signed 64-bit
integer. <!-- evidence: In Xahau/xahaud release `2026.12.7-release+4453`
(`22678ca539b5771a90ee84e7278730dfcfa09ad4`), the generated `trace_num` wrapper
accepts an `int64_t number` and writes it to the `HookTrace[<account>]` journal
line (`src/xrpld/app/hook/detail/applyHook.cpp:1122-1158`). -->

**Signature.**

```c
int64_t trace_num(uint32_t read_ptr, uint32_t read_len, int64_t number);
```

**Parameters.**

| Name | Meaning |
| --- | --- |
| `read_ptr`, `read_len` | Label string, truncated to 128 bytes, trailing NUL stripped. May be empty. |
| `number` | The signed value to log. |

<!-- evidence: The release wrapper checks the label range before the trace-level
short circuit, truncates `read_len` to 128, and removes a trailing NUL before
writing the label and signed number (`src/xrpld/app/hook/detail/applyHook.cpp:1129-1158`,
commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->

**Return value.** `0` on success; `OUT_OF_BOUNDS` (-1) if the label is out of bounds.
No-op (returns `0`) when the server is below trace level. <!-- evidence: The
release wrapper returns `OUT_OF_BOUNDS` for an invalid guest-memory range and
returns `0` immediately when `j.trace()` is disabled (`src/xrpld/app/hook/detail/applyHook.cpp:1131-1135`,
commit `22678ca539b5771a90ee84e7278730dfcfa09ad4`). -->

**Minimal example.**

```c
trace_num(SBUF("balance drops"), balance);
```

**Related APIs.** [`trace`](trace.md), [`trace_float`](trace_float.md),
[`TRACEVAR`](../../macros/tracing.md).
