# FreeRTOS Port — Divergences from the Porting Plan

This page documents how the **implemented** FreeRTOS port (branch `freertos-port-m7`, Phase 1–4) diverges from the plan in [`docs/freertos_port_plan.md`](https://github.com/KartikAiyer/cutils/blob/freertos-port-m7/docs/freertos_port_plan.md). These are bugfixes and corrections discovered during bring-up that the plan either got wrong or couldn't have anticipated.

Tracking issue: [#11](https://github.com/KartikAiyer/cutils/issues/11).

---

## Phase 0 — Incorrect assumptions about `malloc` / `_sbrk`

The plan's biggest incorrect assumptions were in Phase 0's static-allocation audit.

### 1. "No code calls `malloc`/`free`" — wrong

**Plan said:** After converting `notifier_tests.c` to static `.bss`, "no code in the tree calls `malloc`/`free`," so `configSUPPORT_DYNAMIC_ALLOCATION=0` and no `_sbrk`/heap is needed.

**Reality:** `pool_tests.c` also calls `malloc` — it dynamically allocates task store structs (`TASK_STATIC_STORE_T`) for 1000 retainer tasks and the launcher task. The Phase 0 audit missed this.

**Consequence:** A real `_sbrk` and a heap region are required. The plan's "heap size is 0" in the linker script was changed to 2 MB.

### 2. "newlib `rand()` doesn't use the heap" — wrong

**Plan said:** newlib-nano's `rand`/`srand` are usable without a heap.

**Reality:** On the Arch `arm-none-eabi-newlib` build, `rand()` accesses `_REENT_RAND_NEXT(ptr)` → `(ptr)->_r48->_rand_next`, where `_r48` is a pointer to a `struct _rand48` that is **lazily allocated** on first use via `_REENT_CHECK` → `_malloc_r` → `_sbrk`. Without a working `_sbrk`, `rand()` triggers the assertion `"REENT malloc succeeded"` and aborts.

**Consequence:** `rand()` (used by `asyncio_test.c`, `state_event_loop_tests.c`, `notifier_tests.c`, `pool_tests.c`) requires a working heap. This also required `_sbrk` to be implemented.

### 3. Semihosting `SYS_EXIT` — as planned

Implemented exactly as planned: `bkpt 0xAB`, `r0=0x18`, `r1=0x20026`, QEMU `-semihosting`. No divergence.

---

## Phase 3 — Toolchain & runtime fixes

### 4. `-ffreestanding` removed

**Plan said:** The toolchain file should use `-ffreestanding`.

**Reality:** `-ffreestanding` routed `#include <stdint.h>` to GCC's own `stdint-gcc.h` (the freestanding branch), which skips newlib's `__int64_t_defined` sentinel. Newlib's `<inttypes.h>` keys `PRIu64`/`PRIu32` off that sentinel, so the format macros were undefined → compile error in `asyncio_test.c`.

**Fix:** Removed `-ffreestanding`. We link newlib-nano (a hosted libc) and supply syscalls in `retarget.c`, so the build is hosted. `CMAKE_SYSTEM_NAME = Generic` already handles the build-system-level "not a POSIX host" signal.

### 5. 64-bit atomic helpers added

**Not in plan.** `ring_buffer.h` uses `atomic_ullong` (64-bit atomics). On the 32-bit Cortex-M7, GCC lowers these to calls to `__atomic_load_8`/`__atomic_store_8`/`__atomic_fetch_add_8`. These are normally provided by `libatomic`, but the Arch `arm-none-eabi-gcc` package does **not** ship `libatomic` for the ARM target.

**Fix:** Implemented the three helpers in `retarget.c` using PRIMASK save/disable/restore (interrupt masking). Save PRIMASK before disabling to be nest-safe (caller may already be in a critical section).

### 6. Newlib syscall stubs added

**Plan said:** Only `_write` (UART), `_sbrk` (stub returning -1), and a few stubs were needed.

**Reality:** newlib-nano's reentrant I/O layer also references `_exit`, `_getpid`, `_kill`, and `_gettimeofday`. These are pulled in transitively by `abort()` (used by `configASSERT`) and newlib's reent machinery.

**Fix:** Added four stubs to `retarget.c`:
- `_exit(int)` → calls `semihost_exit(status)` (noreturn)
- `_getpid()` → returns 1
- `_kill(pid, sig)` → returns -1
- `_gettimeofday(tv, tz)` → zeroes `tv`, returns 0

### 7. Heap size grown from 0 to 2 MB

**Plan said:** `__HEAP_SIZE = 0x00000000` ("heap size is 0").

**Fix:** `__HEAP_SIZE = 0x00200000` (2 MB). Required by `rand()` and `pool_tests.c`'s `malloc` (see divergences #1 and #2 above). RAM is 4 MB; `.bss` uses ~210 KB; the main stack is 1 KB, so 2 MB of heap is comfortable.

---

## Phase 2 — Platform abstraction fixes

### 8. Task wrapper uses `vTaskSuspend`, not `vTaskDelete`

**Plan said:** `task_wrapper` calls the user function then `vTaskDelete(NULL)`.

**Reality:** `vTaskDelete(NULL)` (self-delete) caused a **double-delete**: the task wrapper deletes itself, then the caller's `task_destroy_static` calls `vTaskDelete` again on the already-deleted handle → FreeRTOS internal state corruption → scheduler hang.

**Fix:** Changed to `vTaskSuspend(NULL)`. The wrapper suspends (doesn't delete); the caller's `task_destroy_static` → `vTaskDelete` cleanly removes the suspended task. Required adding `INCLUDE_vTaskSuspend` to `FreeRTOSConfig.h`.

### 9. `task_new_static` derives `tcb` when caller omits it

**Not in plan.** `pool_tests.c` constructs `task_create_params_t` with a designated initializer that doesn't set `.tcb` (a FreeRTOS-specific field). It defaults to NULL → `xTaskCreateStatic` → `configASSERT(pxTaskBuffer)` → hang.

**Fix:** `task_new_static` now stores `func`/`ctx` into the `task_t` struct and derives `tcb` from the embedded `StaticTask_t` (`&task->tcb`) when `params->tcb` is NULL. See [issue #15](https://github.com/KartikAiyer/cutils/issues/15) for the proper long-term fix (test suites should use `TASK_STATIC_INIT_CREATE_PARAMS` macro, not direct field access).

### 10. Event flag 24-bit mask

**Not in plan.** FreeRTOS event groups reserve the upper 8 bits of `EventBits_t` for internal control (tracking blocked tasks). The cutils `event_flag` API uses `uint32_t` (all 32 bits). `asyncio_test.c` calls `event_flag_clear(&evt, 0xFFFFFFFF)` ("clear all"), which tripped `configASSERT((uxBitsToClear & eventEVENT_BITS_CONTROL_BYTES) == 0)` → hang.

**Fix:** Added `EVENT_FLAG_VALID_BITS = 0x00FFFFFFU` and masked all flag arguments in `event_flag_send`/`event_flag_clear`/`event_flag_wait`. The pthread flavor is unaffected. **Note:** cutils event flags on FreeRTOS only support 24 bits, not 32.

### 11. `ts_queue_init` power-of-2 validation

**Not in plan.** The pthread `ts_queue_init` validates that the queue size is a power of 2 (`(size & (size - 1)) == 0`). The FreeRTOS `ts_queue_init` didn't — it just called `xQueueCreateStatic`, which accepts any size. The test `tsQueueFailIfSizeNotPowerOfTwo` (size=10) expected failure but got success.

**Fix:** Added the power-of-2 check to the FreeRTOS `ts_queue_init` to match the cutils API contract.

---

## Phase 4 — Test runner

### 12. `TestRunner_failureCount()` accessor

**Not in plan.** The plan said "prints the embUnit summary, then calls `semihost_exit(0|1)`" but didn't address *how* the runner programmatically knows whether any tests failed. embUnit's `TestRunner_end()` only prints; it returns nothing.

**Fix:** Added a 1-line accessor `unsigned short TestRunner_failureCount(void)` to vendored embUnit (`TestRunner.c`/`.h`), reading the file-static `result_.failureCount`. The runner calls `semihost_exit(TestRunner_failureCount() ? 1 : 0)`.

### 13. Target named `embtest_runner`, not `all_embunit_tests_freertos`

**Plan said:** Target named `all_embunit_tests_freertos`.

**Reality:** Named `embtest_runner`. Cosmetic divergence; the ctest name matches the target name. Reconcile if desired.

### 14. Per-suite labels and unbuffered stdout

**Not in plan.** The runner prints `\n[suite_name] ` before each suite and uses `setvbuf(stdout, NULL, _IONBF, 0)` for immediate output. These are quality-of-life additions for debugging — not debug logging — and are worth keeping.

---

## Test suite fixes

### 15. `queue_test.c` use-after-return

`queueShouldInsertAndUpdateCount` inserts a stack-local struct into a kqueue but never dequeues it. `tearDown` → `kqueue_drop_all` traverses the corrupted list → hard-fault on the small FreeRTOS task stack (works on the host only by luck of the 8 MB stack). Fixed by adding `kqueue_drop_all(&s_kqueue)` at the end of the test.

### 16. `os_test.c` mutex_unlock on never-locked mutex

`mutexApiShouldReturnValidData` called `mutex_unlock` on a freshly-created (never-locked) mutex. FreeRTOS mutexes track ownership; `xSemaphoreGive` on an unheld mutex returns `errQUEUE_FULL` (assert failure). Fixed by removing that assertion.

---

## Open items (not yet addressed)

| Item | Status |
|---|---|
| `RTOS_TASK_IMPLEMENTATED` never defined for freertos → `os_task` and `queue_ts_queue` real tests silently skip (2 dots each are skip stubs) | ❌ pending |
| Phase 5 docs (`docs/freertos_port.md`, `README.md` flavor list, FetchContent pin docs) | ❌ pending |
| Host pthread build verification (no regressions) | ❌ pending |
| `pool_tests.c` `NUM_OF_THREADS=1000` (works but slow ~1.2s on QEMU; plan assumed no malloc needed) | Works with heap; no change |
| [Issue #15](https://github.com/KartikAiyer/cutils/issues/15): test suites directly addressing `task_create_params_t` fields | Created, not fixed |
| [Issue #10](https://github.com/KartikAiyer/cutils/issues/10): pre-existing segfaults on host build — may now be fixed by our changes, but unverified | ❌ pending |
| `ts_queue` timeout edge-case standalone confirm test (Phase 0 residual risk) | Deferred; validated indirectly via passing suites |
