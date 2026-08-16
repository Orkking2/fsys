# Task model specification

## Status

This is the provisional version-zero task contract. It defines semantics for
the host model and the future executor before choosing the final atomic bit
encoding. Normative words apply to implementations claiming conformance to this
version.

## Task identity

A task is identified by an execution-domain ID, task-slot index, and task-slot
generation. All three participate in equality. The execution-domain ID also
has a generation, so a newly started process cannot inherit wakes intended for
an earlier process that reused the same numeric slot or PID.

Task handles exposed inside one Rust process may store a compact local form,
but trace, broker, and kernel boundaries use the full generational identity.
No task identity contains a future pointer.

## Ownership

Exactly one executor owns a task for its lifetime. The executor owns the pinned
future storage, waker state, ready-queue membership, cancellation state, join
state, and slot generation.

A task can migrate among workers of the owning executor if its mobility class
allows it. It cannot migrate to another process or kernel executor. Passing a
task handle to another process can grant the ability to request cancellation or
observe a result through an explicit IPC capability; it does not transfer the
future object.

## Mobility classes

A `Migratable` task may be polled by different workers in the same executor and
therefore must satisfy the executor's `Send` and lifetime requirements.

A `WorkerSetLocal` task may be polled only by an explicitly named worker set.
This supports runtimes whose local resources are shared within a subset.

A `CoreLocal` task may be polled only on one logical CPU/executor. It cannot be
placed on the general migratable queue. If that core goes offline, the task
receives a defined terminal platform error unless its creator supplied a safe
migration procedure.

The mobility class is immutable after spawn unless the task is quiescent and a
reviewed transition proves that no local reference survives.

## Logical states

The implementation may encode states as bits, but it must preserve these
logical meanings.

`Allocated` means the slot and future exist but are not yet visible to a ready
queue.

`Ready` means at least one wake or spawn makes the task eligible, and exactly
one ready-queue entry is present or reserved.

`Polling` means exactly one worker owns the right to call `poll`. A concurrent
wake records a pending notification but does not create a concurrent poll.

`Waiting` means the last poll returned `Pending` and no unconsumed wake is
known. The future's dependency has a waker capable of changing this state.

`Terminal` means one result—success, task error, cancellation, panic boundary,
domain exit, or platform reset—has won. The future will not be polled again.

`Reapable` means terminal observers and resource references have been handled
and the slot may be recycled. Recycling increments the generation before a new
handle becomes visible.

## Spawn transition

The executor fully initializes and pins the future, task metadata, cancellation
token, and waker backing object before publishing the task. Spawn then changes
`Allocated` to `Ready` and creates exactly one ready-queue entry.

If spawn fails before publication, the task is destroyed locally and no handle
or runnable ticket escapes. If it fails after a public handle exists, the task
reaches a terminal `SpawnFailed` result so joiners do not wait forever.

## Poll claim

A worker removes or reserves a `Ready` entry and atomically claims `Polling`.
If the task is stale, terminal, outside the worker's allowed mobility, or
already polling, the worker does not call the future. It records the reason and
continues.

The executor calls `poll` without holding the local ready-queue lock, global
scheduler lock, device-context lock, or any lock whose holder can be needed by
the future. The worker records poll begin and end for watchdog and accounting.

The future contract requires `poll` to return promptly. It must not wait on a
condition variable, synchronous queue, blocking file descriptor, or accelerator
completion. Such operations return pending after registering a wake or are
sent to an explicitly separate blocking pool.

## Wake transition

`wake` and `wake_by_ref` validate domain and task generation. For a valid,
nonterminal task:

- A wake of `Waiting` changes it to `Ready` and arranges exactly one queue
  entry.
- A wake of `Ready` is coalesced; it does not add another entry.
- A wake of `Polling` records `NotifiedDuringPoll`. It does not call `poll`
  recursively and does not enqueue until the current poll resolves.
- A wake of `Allocated` before spawn is either impossible by construction or
  recorded for delivery when spawn publishes; the chosen implementation must
  test this boundary.
- A wake of `Terminal` or a stale generation has no semantic effect and is
  counted for diagnostics.

Cloning a `Waker` increments a lifetime reference to the waker backing object,
not to a raw future pointer. Dropping the final waker cannot free a task that is
still owned by the executor or referenced by a join handle.

## Poll result transition

If `poll` returns `Ready(output)`, the task atomically attempts the normal
terminal transition. If cancellation or domain teardown already won, the
normal output is discarded according to the typed cleanup contract and the
existing terminal result remains. The future is dropped only in an allowed
executor context.

If `poll` returns `Pending` and `NotifiedDuringPoll` is clear, `Polling` changes
to `Waiting`. If the notification is set, it changes to `Ready` and creates one
new queue entry. This check and state change are one atomic protocol; a wake
between them must choose one branch and cannot be lost.

The future must have installed or refreshed the waker for every dependency
before returning pending. Runtime operation futures store the latest waker in
their operation slot before observing the final nonterminal state.

## Ready-queue ownership

At most one logical ready entry exists for a task generation. An implementation
can use an intrusive link, index queue plus ready bit, or queue token. It must
prove that:

- repeated wakes do not duplicate entries;
- consuming an entry and claiming `Polling` cannot race a wake into losing
  readiness;
- a stale entry after cancellation is harmless;
- and slot reuse cannot make an old entry name the new generation.

If a bounded ready queue is full, readiness cannot be dropped. The runtime must
retain a rescan bit/list, apply backpressure to spawn, reserve capacity, or use
another proven overflow path. An unbounded heap allocation inside `wake` is not
acceptable for kernel or interrupt-adjacent use.

## Cancellation

Cancellation begins as a request, not immediate destruction. Any authorized
holder sets `CancelRequested` idempotently and wakes the task. The future or
runtime reaches a cancellation point, stops creating new child work, and
attempts the terminal cancellation transition.

For a task awaiting an external operation, cancellation of the task's interest
is distinct from cancellation of the operation. If the operation cannot be
aborted, its slot and buffers remain until a completion or reset. A detached
reaper consumes that result after the task becomes terminal.

Normal completion, cancellation, panic containment, process exit, and device
reset compete for one terminal state using a compare-and-transition or
equivalent serialized rule. Exactly one wins. Joiners observe one stable
result.

Cancellation propagates down a task group according to structured concurrency
rules. Detached tasks are explicit and belong to a runtime root group so
process shutdown can still find them.

## Join and result lifetime

A join handle either observes the terminal result, registers a waker, or
requests cancellation according to its API. Dropping a join handle does not by
itself cancel a task unless the type explicitly represents scoped ownership.

Task output remains until all required join observers have consumed it or a
single-consumer result has been transferred. Result storage cannot be reused
while a join waker or handle for the generation remains valid.

## Panic and fault boundary

Host user executors may catch an unwind only where Rust and all called code
permit it. No unwind crosses FFI, kernel, interrupt, or hardware callbacks. A
panic in a task becomes a typed terminal result or terminates the process
according to the configured panic strategy.

In a freestanding kernel, task panic policy distinguishes recoverable user
task termination from a kernel invariant failure. A kernel future cannot assume
that unwinding across arbitrary kernel frames is supported.

## Process and executor shutdown

Orderly shutdown stops new spawns, requests cancellation of root task groups,
wakes workers, drains terminal cleanup, orphans uncancellable operations to the
reaper, parks workers, and only then destroys task arenas.

Forced process exit is handled by the kernel/driver boundary. The executor's
private future destructors may never run. Device resources therefore cannot
rely only on Rust `Drop`; trusted per-open/context teardown owns them.

## Atomic ordering requirements

State transitions that publish initialized task metadata to another worker use
release ordering, and claims that consume it use acquire ordering. Queue
publication follows the queue ABI. Reference-count decrements synchronize with
destruction according to the selected allocation primitive.

Relaxed operations are allowed for independent statistics. They are not used
merely for speed on state bits that control polling or destruction. The
implementation documents the synchronizes-with edge for every unsafe access to
future storage.

## Required tests

Conformance includes:

- spawn then immediate completion;
- wake before the first poll;
- wake immediately before and after the pending transition;
- self-wake during poll;
- many concurrent wakes during poll and waiting;
- cancellation before first poll, during poll, and racing completion;
- task-group cancellation with children spawning at the boundary;
- stale waker after slot reuse;
- stale ready-queue entry after terminal state;
- process/executor shutdown with ready, polling, waiting, and orphaned tasks;
- local task presented to the wrong worker/core;
- deliberate over-budget poll detection;
- and bounded-queue overflow/rescan.

The deterministic model enumerates reduced races; stress tests run millions of
transitions; Miri checks safe/unsafe Rust assumptions that do not involve real
device memory.

