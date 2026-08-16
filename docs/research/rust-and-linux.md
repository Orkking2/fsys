# Rust and Linux research notes

## Current repository and toolchain

The local repository currently uses Rust edition 2024 and the host toolchain is
Rust/Cargo 1.97.1 on `aarch64-apple-darwin`. The compiler's target list includes
`riscv64gc-unknown-linux-gnu`, `riscv64gc-unknown-linux-musl`,
`riscv64gc-unknown-none-elf`, and `riscv64imac-unknown-none-elf`. Presence in the
target list does not install the standard library, linker, libc/sysroot, or
board runtime.

The workspace must pin a development toolchain after platform qualification.
The Linux kernel may require a different exact Rust/LLVM/bindgen toolchain from
normal Cargo packages.

## Three Rust environments

### Host `std`

Host simulation, property tests, broker, tools, and the first Linux runtime use
the normal standard library. This is where iteration, sanitizers, filesystem
traces, and process-kill testing are easiest.

### RISC-V Linux user space

A Rust user executable uses `riscv64gc-unknown-linux-gnu` when matching a glibc
Buildroot/sysroot or `riscv64gc-unknown-linux-musl` for a compatible musl
rootfs. The choice is made from the qualified payload, not preference alone.
Cross compilation needs the matching linker and C sysroot for any libc/FFI
dependency.

These binaries are ELFs placed in the Linux root filesystem. They are not the
FPGA bitstream and usually are not `fw_payload.bin` by themselves.

### Freestanding/kernel `no_std`

Portable ABI, ring, task-state, topology, and policy crates should use
`#![no_std]`, adding `alloc` only where required. A standalone program/kernel
can target `riscv64gc-unknown-none-elf` or a custom JSON target once the exact
ISA, code model, linker layout, atomics, and boot ABI are known.

A freestanding ELF still needs startup assembly, linker script, panic path,
allocator if used, trap vector, memory map, and firmware entry. Converting it
to a flat binary with `objcopy` does not supply those components.

## Future fundamentals

The standard
[`core::future::Future`](https://doc.rust-lang.org/core/future/trait.Future.html)
interface polls a pinned value with a `Context` and returns `Ready` or
`Pending`. The
[`core::task`](https://doc.rust-lang.org/core/task/index.html) module provides
`Poll`, `Context`, `Waker`, and `RawWaker`; these exist in `core` and can support
a `no_std` executor.

Language availability is not an executor. The project must implement task
storage, pinning, ready queues, wake idempotence, park/unpark, cancellation,
timers, and platform reactors.

A future's layout is compiler-generated and can contain references, vtables,
and address-space-local wakers. It is not a stable ABI record. User futures stay
in their process; kernel futures stay in kernel memory. Queue descriptors and
runnable tickets cross boundaries instead.

## Pinning and mobility

Once polled, a future that may be self-referential must remain pinned. Moving a
worker or scheduling the task on another core does not require moving the
future storage; workers access the pinned slot in the same process arena.

Migrating a task among workers requires its state to satisfy `Send` and any
runtime-specific rules. `!Send` and per-core futures need local executors. A
global core broker cannot override Rust's mobility constraints.

## Waker design

A raw waker stores or derives a generational task identity and a lifetime-managed
reference to the executor's task record. Clone, wake, wake-by-reference, and
drop obey the `RawWakerVTable` contract. A stale generation cannot access a
reused future slot.

Wake is an idempotent readiness notification. It does not call the future
directly, does not block, and uses a bounded overflow/rescan path if the ready
queue cannot accept an entry.

Unsafe raw-waker code is small, documented, model-tested, and exercised under
Miri on host.

## Rust for Linux

[Linux's Rust general information](https://docs.kernel.org/rust/general-information.html)
records that initial Rust support was merged in Linux 6.1. That fact alone does
not make every driver API available in Rust, and it places the paper's Linux
5.6-rc4 baseline before the upstream Rust infrastructure entirely.

Current
[Linux Rust architecture documentation](https://docs.kernel.org/rust/arch-support.html)
lists maintained `riscv64` support with LLVM/Clang. The
[Rust quick-start documentation](https://docs.kernel.org/rust/quick-start.html)
explains that the kernel pins compatible Rust, Rust source, bindgen, and LLVM
requirements and builds through Kbuild. The
[kernel Rust API documentation](https://rust.docs.kernel.org/next/) shows the
wrappers available in a particular generated kernel tree.

These current facts do not backport themselves to Cohort's Linux 5.6-rc4 paper
kernel or a 6.2 research branch. A driver needs MMIO, platform-device,
interrupt, mmap/poll/ioctl, memory registration, MMU notifier or DMA, workqueue,
and lifetime APIs. The phase-zero API inventory decides whether those wrappers
exist in the chosen kernel.

If not, reasonable options are:

- use a small C driver on the known-good Cohort kernel and keep Rust in user
  runtime/protocol code;
- port the Cohort platform/driver to a current kernel with sufficient Rust
  support;
- add the required Rust kernel abstractions as a separately reviewed upstream-
  quality effort;
- or delay a Rust kernel driver while using an emulated user transport.

“The project is in Rust” is not a reason to choose an unbootable kernel.

## Kernel async choices

Linux already supplies workqueues, waitqueues, completions, threaded interrupt
handlers, and its normal scheduler. Current Rust kernel APIs wrap some of these,
but there is no assumption that an ordinary user-space async runtime can be
linked into the kernel.

A kernel future executor is justified only if it makes driver operations or
cross-subsystem state substantially clearer while respecting context rules. It
must not poll in hard IRQ, sleep under spinlocks, allocate from invalid context,
or retain user references. Existing kernel work primitives remain the baseline,
and the choice among them is not interchangeable:

- **`workqueue_struct` / `queue_work`**
  ([workqueue documentation](https://docs.kernel.org/core-api/workqueue.html))
  is the concurrency-managed (`cmwq`) shared pool: per-CPU or unbound worker
  pools create and destroy anonymous `kworker` threads on demand, bounded by
  `max_active` (default 1024, max 2048). It does not expose which worker will
  run a given `work_struct`, so `fsys` cannot grant that worker a core lease,
  set its affinity, or account its runtime as a named entity. It remains the
  right tool for ordinary bounded deferred work that does not need per-worker
  identity — interrupt bottom halves, driver teardown, the completion-handling
  path in the accelerator specs — but not for the kernel executor's own
  workers.
- **`kthread_worker`** (`include/linux/kthread.h`; verified against upstream
  `torvalds/linux` `master`, must be repinned against the qualified kernel
  once chosen) is the right substrate for a kernel executor's worker pool
  instead. `struct kthread_worker` owns exactly one `task_struct` and a FIFO
  `work_list` of `kthread_work` items; `kthread_create_worker()` spawns that
  dedicated thread, and `kthread_queue_work()` /
  `kthread_cancel_work_sync()` / `kthread_flush_work()` manage its list.
  Because each worker has a stable, named `task_struct`, it can receive
  affinity, priority, and CPU accounting exactly the way a core lease is
  granted to a pthread worker (see the Worker entity in
  [execution-model.md](../architecture/execution-model.md)). `kthread_worker_fn`
  runs each queued item's `func` in that thread's own process context — never
  hard-IRQ, and it can sleep — which is where a kernel future's `poll` step
  belongs.
- **`struct completion`** (`include/linux/completion.h`) is a one-shot
  wait/signal pair (`init_completion`, `complete`/`complete_all`,
  `wait_for_completion*`) backed by a `swait_queue_head`. It is the concrete
  primitive under a kernel-domain operation proxy: a legitimately blocking
  kernel operation runs on its own kthread and calls `complete()`; the `fsys`
  operation record it backs treats that as the terminal event and issues the
  waiting kernel future's wake from that call site, mirroring the
  user-process blocking pool already described in the execution model.
- **`io_uring`'s `io-wq`** (`io_uring/io-wq.c`) is not built on either
  primitive above; it is a bespoke worker pool and the closest existing
  precedent to `fsys`'s own Worker-pool policy. It tracks separate `bound` and
  `unbound` accounting classes, each with an independent `max_workers` cap
  (`struct io_wq_acct`); it creates workers on demand up to that cap
  (`io_wq_create_worker`), parks idle ones on a free list with a timeout
  before teardown, and gives each worker its own `completion` for safe
  shutdown (`io_worker_exit`). Cancellation scans pending work and each live
  worker's current-work pointer rather than trusting a shared flag. This is
  worth a dedicated study pass before `fsys` finalizes worker-pool sizing and
  teardown policy, since it already answers the “how many concurrent workers,
  created on what demand curve, torn down how” question that
  [scheduler.md](../architecture/scheduler.md)'s Worker-pool policy currently
  leaves as future measurement work.

No current Rust kernel wrapper bridges any of these to `Future`/`poll`. The
`kernel::workqueue` module's safe API (`Work`, `WorkItem`, `WorkItemPointer`,
`Queue`) is callback-based: a type implements `WorkItem::run` and is enqueued
by pointer, with no executor or async/await integration. A kernel future
executor is therefore a thin layer `fsys` writes, not something upstream
already provides: a queued `kthread_work` (or `Work` item) invokes `fsys`'s
own “poll the next ready kernel task” step, and a kernel future's
`RawWaker::wake` implementation ends at `kthread_queue_work` (or the safe
API's `enqueue`) rather than at any executor primitive the kernel supplies.

Current
[Rust kernel testing documentation](https://docs.kernel.org/rust/testing.html)
describes KUnit/doctest, host `rusttest`, and kselftest paths. Driver integration
should use the matching kernel's supported test mechanisms.

## `sched_ext`

Current
[Linux sched_ext documentation](https://docs.kernel.org/scheduler/sched-ext.html)
describes a BPF-defined scheduler class with global/local/custom dispatch
queues, CPU grouping, dynamic enable/disable, watchdog failure detection, and
fallback to the fair scheduler. It also explicitly states that its BPF API has
no stability guarantee.

This can enforce the nOS-V-like global CPU policy more directly than a user
broker. It requires a new enough kernel with BPF, BTF, and JIT configuration;
RISC-V has an eBPF JIT in Linux, but the exact board kernel/configuration still
must be tested. The BPF scheduler itself is a version-specific adapter, while
the Rust policy model, loader/control program, and traces can remain reusable.

The plan uses `sched_ext` only after a broker baseline measures what enforcement
or latency it lacks.

## Custom kernel scope

A custom Rust kernel for the same FPGA would need, before its desired
multi-process future scheduler:

- OpenSBI or machine-mode entry and hart startup;
- linker/memory initialization and UART panic output;
- trap, timer, software, and PLIC interrupt handling;
- physical allocation and kernel heap;
- Sv39 page tables and address-space switching;
- safe user-copy and syscall validation;
- thread contexts and timer preemption;
- process lifecycle and ELF loading;
- device discovery/driver, queue mapping, and teardown;
- and enough user ABI/runtime support to implement pthread-like workers.

The portable crates and simulator remain useful, but this is a separate OS
program. Linux-first progress should not wait for it.

## Unsafe-code policy

The project denies unsafe code in purely semantic crates where possible.
Crates that require unsafe code isolate modules for shared-memory layout, raw
wakers, MMIO, FFI, intrusive pinning, or context switch. Each block documents
alignment, initialization, aliasing, lifetime, concurrency, and device-ordering
invariants.

Miri validates host-reachable Rust rules. Loom or another concurrency model
explores atomics. Sanitizers cover C/FFI host tests. None of them proves FPGA
cache coherence or RTL ordering, which remain separate verification layers.

## Recommended toolchain sequence

1. Keep host tests on pinned stable Rust.
2. Install and compile-check portable crates for RV64 `none` and Linux targets.
3. Build a no-dependency Rust Linux hello binary using the qualified sysroot.
4. Stage and run it in the upstream payload before adding dependencies.
5. Add runtime crates incrementally and audit target support.
6. Evaluate the chosen Linux kernel's `make LLVM=1 rustavailable` and needed
   APIs before choosing driver language.
7. Only create a custom target/linker script for a freestanding artifact after
   the platform boot contract is final.
