# ADR-0001: Linux-first split runtime

- Status: **Proposed**
- Date: 2026-08-14
- Roadmap phases: 0, 5, 7, 10, and 11

## Context

The long-term research question asks whether kernel-visible, system-wide policy
can coordinate CPU workers, user-initiated asynchronous operations, kernel
work, and accelerators. It is tempting to describe all of those things as
futures in one global queue. That description crosses several real ownership
boundaries.

A compiled Rust `Future` is an object in one address space. It can contain
process virtual pointers, allocator-owned state, a vtable, thread-local
assumptions, and self-references protected by `Pin`. The kernel cannot safely
dereference or poll it. Kernel asynchronous work has different allocation,
locking, interrupt-context, and teardown constraints. Linux schedules threads,
not language-level futures. Cohort transports queue elements between memory
and an accelerator. `io_uring` reports kernel I/O completions. Sharing policy
metadata does not make these execution representations interchangeable.

nOS-V supplies a useful precedent without erasing this boundary. Its shared
scheduler can select work created by another process, but the callback still
runs on a pthread belonging to the creator process. If selection crosses a
process boundary, nOS-V relinquishes the current worker and wakes or creates a
worker in the owning process. Its delegation lock delegates scheduler
requests; it does not execute arbitrary code in a foreign address space.

The qualified Cohort Linux branch may be old enough to predate both upstream
Rust-for-Linux and modern `io_uring` device commands. Starting by replacing its
kernel or by writing a new Rust kernel would combine platform bring-up,
language-runtime work, driver work, and scheduler research before any layer has
an independent oracle.

## Decision

The baseline is Linux-first and uses separate execution domains:

1. Linux remains responsible for preemption, protection, process address
   spaces, and scheduling kernel threads and pthreads onto CPUs.
2. Each process owns its Rust futures, pinned task storage, ready queues, and
   executor workers. Only that process polls those futures.
3. Kernel asynchronous work uses Linux workqueues, kthreads, completions, or a
   separately justified kernel executor. A kernel future, if introduced, is a
   kernel-owned object and is never represented by a user future pointer.
4. A system-wide broker may see opaque runnable-demand tickets, priorities,
   affinity constraints, quotas, and accelerator requests. It grants CPU or
   device opportunities to an owner; it does not invoke the owner's callback.
5. Accelerator submission crosses a versioned, validated request/completion
   ABI. Completion wakes the owning process executor through a pollable driver
   path or a later `uring_cmd` path.

The first broker is a separate privileged service, `fsysd`, because a crash can
be diagnosed and restarted without corrupting a shared lock embedded in every
client. A kernel broker remains a later experiment after policy and lifecycle
semantics have been proven. Normal Linux scheduling, affinity, and cpusets are
the first thread-placement mechanisms. `sched_ext` is a later comparison on a
compatible kernel, not a dependency of the baseline.

A freestanding Rust research kernel may proceed as an optional branch after
the portable ABI is established, but it does not replace the Linux path until
it independently supplies traps, memory protection, user processes,
preemptible threads, interrupts, and device isolation.

## Consequences

This choice gives the project a debuggable host implementation and a path to
run Rust user software even if the qualified board kernel cannot compile Rust
modules. It preserves Linux as the enforcement boundary when a cooperative
task fails to yield. It also permits meaningful comparisons between a user
broker, kernel mechanisms, static partitioning, and `sched_ext`.

The cost is that the word “global” describes policy visibility, not a literal
queue containing every executable object. Cross-process handoff has at least
one wakeup and may require affinity migration. The runtime, broker, and driver
need separate lifecycle protocols and correlated tracing. A user-space broker
can fail and must use epochs, authenticated client identities, quotas, and a
defined restart procedure.

No phase may claim that it “schedules user futures in the kernel.” The precise
claim is that the kernel or broker schedules owner-bound tickets and wakes a
worker whose process-local executor selects a future. Likewise, pthread
affinity alone is not exclusive core ownership; isolation requires Linux
cpusets, boot isolation, a scheduler extension, or another measured mechanism.

## Alternatives considered

### Put raw user futures in a kernel queue

Rejected as an architecture. The object is not a stable cross-address-space
ABI, and kernel polling would violate pointer validity, pinning, allocator,
fault-handling, and trust boundaries.

### Begin with a custom Rust kernel

Deferred. It would offer complete control, but basic OS facilities are
prerequisites to the intended experiment. The optional research-kernel gates in
the roadmap make that cost explicit.

### Backport Rust-for-Linux and modern `io_uring` into the historical Cohort kernel

Not selected as the baseline. This creates a large, difficult-to-validate
kernel maintenance project. A small C driver plus Rust user runtime is a valid
legacy-kernel bridge; forward-porting the platform to a selected modern kernel
is the preferred route if kernel Rust and `uring_cmd` remain essential.

### Use one crash-sensitive shared-memory scheduler with no broker

Deferred until measurements justify it. Shared state can reduce crossings but
greatly complicates robust-owner recovery and hostile or buggy-client
containment. Algorithms inspired by nOS-V remain candidates inside a trusted
single-tenant experiment.

## Acceptance evidence

This ADR may become Accepted after:

- the exact board and Linux baseline are qualified;
- two independent processes run process-local executors and receive brokered
  opportunities without cross-address-space callback execution;
- process death, broker restart, stale ticket reuse, and device reset pass the
  lifecycle tests;
- traces correlate a broker decision, Linux worker wake, local future poll,
  accelerator request, and completion without using a raw future pointer at an
  ABI boundary; and
- the split implementation provides a stable baseline against which a kernel
  variant can be compared.

## Revisit conditions

Revisit if a proven language/runtime mechanism makes pinned user continuations
safe kernel objects, if broker crossings dominate measured workloads, if the
qualified platform cannot run Linux, or if a research kernel passes every gate
listed in the roadmap. A performance concern alone justifies an experiment,
not removal of the ownership boundary.
