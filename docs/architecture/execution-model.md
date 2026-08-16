# Execution model

## Central separation

`fsys` separates the language object that performs work from the system object
that advertises demand. A Rust `Future` is a pinned value owned by one executor
inside one address space. A runnable ticket is an opaque, fixed-layout identity
and policy record understood by the system scheduler. The scheduler may grant a
core because a ticket exists, but only the owning executor may dereference and
poll the future.

This is the boundary that makes “kernel and user-initiated futures” practical.
They can share scheduling concepts, resource accounting, affinity vocabulary,
and trace events. They cannot share a pointer representation or executor.

## Executor contract

Every execution domain instantiates the same shape rather than a bespoke
mechanism per domain: one or more local ready queues naming concrete task
slots, a worker pool of accountable execution contexts capable of receiving a
core lease, `Context`/`Waker` construction bound to that domain's identity,
slot, and generation, and the poll loop that removes a ready task, builds a
`Context`, and calls `Future::poll`. Execution domains, System entities, and
the lifecycles below describe one shared contract, not independent designs
that happen to look similar.

A process joins the system by registering with the broker and instantiating
its own copy of this contract inside its own address space; it does not
attach to the kernel's instance or to any other process's instance. The
kernel hosts exactly one privileged instance, over kernel futures and kernel
worker contexts. Every user process hosts an independent instance, over its
own user futures and pthread workers. Domains share ticket format, lease
semantics, and trace vocabulary through the broker; they never share a future
arena, a waker table, or a worker pool. This is the Central separation above,
restated as a property of the executor rather than of the future.

## Execution domains

An execution domain is a protection and ownership boundary. Version zero has
three domain kinds.

A user-process domain owns its virtual address space, future arena, waker table,
local run queues, registered-buffer handles, and pthread workers. A stable
process-instance ID combines a kernel- or broker-issued slot with a generation;
a PID by itself is insufficient because PIDs are reused.

The kernel domain owns kernel futures or conventional asynchronous kernel jobs,
their storage, their wakers, driver objects, interrupt state, and kernel worker
contexts. Kernel work may be divided into classes or per-CPU executors, but it
never becomes process-owned merely because the global policy selected it.

An accelerator domain owns device pipeline state and its side of one or more
queue pairs. It does not execute Rust futures. It consumes versioned request
descriptors, accesses only authorized memory, and produces completion
descriptors.

A software accelerator model is still considered an accelerator domain for
protocol testing, even if a host thread implements it. This forces the model to
obey the same descriptor and ownership rules as RTL.

## System entities

### Task slot

A task slot is an executor-local allocation containing a pinned future, its
atomic state, a generation, join/cancellation state, and metadata. The slot is
not shared with the system scheduler. A `TaskId` is meaningful only together
with its execution-domain identity and generation.

### Runnable ticket

A runnable ticket contains enough information for policy but not execution:

- execution-domain ID and generation;
- task class or aggregate ready class;
- local slot ID and generation when per-task visibility is needed;
- hard and preferred CPU masks;
- memory-domain and accelerator affinities;
- weight, priority class, deadline hint, or age according to enabled policy;
- last CPU and measured or declared cost hints;
- a monotonic ticket sequence used to reject stale updates.

The initial multi-process protocol should normally publish aggregate demand per
class rather than one global operation per future. The local executor can
choose a concrete task after its process gets a core. Per-task tickets are
reserved for strict affinity, deadlines, debugging, or policy experiments that
genuinely need them.

### Worker

A worker is the context that calls `Future::poll`. User workers are long-lived
pthreads belonging to their process. Kernel workers are `kthread_worker`
instances: each owns exactly one `task_struct`, which is what lets the
scheduler grant it a core lease, set its affinity, and account its runtime the
same way it does a pthread worker. A bare `workqueue_struct` submission does
not name a worker this way — the concurrency-managed pool may run it on any
anonymous `kworker` it creates — so it remains the right tool for ordinary
bounded deferred work that does not need a lease-granted identity, not for the
kernel executor's own workers. See
[the kernel async choices research](../research/rust-and-linux.md#kernel-async-choices)
for the primitive comparison. Workers are reusable; spawning one pthread per
future would recreate blocking thread costs and make core handoff
unnecessarily expensive. A worker preempted before it reaches a cooperative
scheduling point is not returned to the pool; see Stackful preemption below.

### Core lease

A core lease describes the scheduler's current authorization for an execution
domain to use a logical CPU. It contains the core, owner domain, worker, grant
epoch, start time, policy budget, and revocation state. “Lease” is used instead
of “ownership” because Linux can preempt the pthread, higher scheduling classes
can run, and a cpumask alone does not isolate a CPU.

In a custom kernel, the same record can describe true dispatch ownership, but
the protocol still uses epochs so that late grant or release messages cannot
affect a new owner.

### Stackful preemption

A worker normally releases its lease at a cooperative scheduling point: after
a `poll` call returns, at an explicit yield, or when the task completes. A
worker can also be interrupted before it reaches one, either because Linux's
own preemption removed the pthread from the CPU or because an enforcement
mechanism revoked the lease mid-execution. This is distinct from a stackless
future returning `Pending`: the worker's native stack, registers, and any
in-flight non-`'static`, non-`Send` local state remain exactly as they were,
and the runtime does not attempt to unwind or move them.

A preempted worker publishes a runnable ticket describing itself rather than a
task slot. The ticket enters the same demand and lease competition as any
other class; the runtime does not treat the interruption as merely a
diagnostic overrun. Granting that ticket a lease resumes the same OS thread in
place. It does not invoke `Future::poll`, select a task from a ready queue, or
require anything of the resuming core beyond what the task's mobility class
already demands.

A frozen worker continues to occupy one worker-pool slot for the entire
interval between preemption and resumption; it is accounted identically to a
leased/running worker, not as available or parked. Because the pool is capped,
this bounds how many stackful preemptions a process can have outstanding at
once, independently of and in addition to any per-class maximum useful
concurrency. A process that exhausts its pool this way cannot accept further
work until a frozen worker resumes and either completes or reaches a
cooperative point.

This state applies only to the interval before a task voluntarily yields. The
instant a future's `poll` legitimately returns `Pending`, the task follows the
ordinary stackless lifecycle described above and its worker returns to the
pool; a worker must never remain attached to a task solely because that task
is pending. Retaining a worker is valid only while the task has not yet handed
control back and the runtime has no safe way to make it do so.

Choosing the exact preemption instant is a kernel capability, not a broker
capability. A privileged broker on stock Linux can only observe that the OS
already preempted the pthread; it cannot select an arbitrary instruction
boundary. Preempting at a chosen point requires `sched_ext` or a custom-kernel
timer context switch, consistent with the enforcement options in
[the scheduler document](scheduler.md#cooperative-quantum-and-enforcement).
Without one of those, stackful preemption on Linux describes reintegrating an
event Linux already performs, not a new interruption mechanism `fsys` adds.

### Operation

An operation is a request submitted to the kernel, I/O layer, or accelerator.
It has an operation ID and generation, a state record owned by the submitting
domain, and zero or more registered resource references. A user-facing future
is a proxy for this state. Dropping the proxy is not necessarily equivalent to
cancelling the device operation.

## User future lifecycle

The intended lifecycle of a user future is explicit.

1. The runtime allocates a task slot and pins the future. It initializes the
   slot generation before exposing the task handle.
2. Spawning transitions the task to ready and performs an idempotent enqueue.
   If this makes a previously empty runnable class non-empty, the runtime
   updates its demand summary and notifies the global resource broker.
3. A worker with a valid core lease removes a task from a process-local queue.
   It atomically claims the polling state. Any second worker observing the task
   must fail to claim it and move on.
4. The worker constructs a `Context` with a waker tied to the task's domain,
   slot, and generation and calls `poll` without holding a scheduler or device
   lock.
5. If polling returns `Ready`, the worker commits exactly one terminal result,
   wakes joiners, releases operation references, and eventually recycles the
   slot with a new generation.
6. If polling returns `Pending`, the task clears its polling state. A wake that
   raced or occurred from inside `poll` must cause re-enqueue after the current
   call returns. A task with no wake pending remains parked.
7. When the process has no ready work, its demand summary drops. Its workers
   can return leases or enter their notification wait according to policy.

A future must not perform a blocking syscall inside `poll`. If legacy code must
block, the runtime sends it to a separate blocking pool whose workers and core
accounting are explicit.

## User accelerator operation lifecycle

An accelerator future uses a two-level state machine: task readiness and
operation progress.

On its first poll, it validates arguments and attempts to allocate an operation
slot. On the protected Linux path, the runtime stores the current waker and
places a prepared request in its process-private bounded staging queue. One
runtime owner submits a copied batch through the mandatory v0 UAPI. The driver
revalidates ownership and ranges, reserves end-to-end result capacity,
driver-admits valid operations, and then publishes trusted descriptors to the
hardware SQ. If local staging or admission credit is unavailable, the future
registers interest in capacity and returns pending without publishing a
partial request. A future mapped user-submission queue or a software-only
transport can change or collapse stages but must preserve the distinction
between driver admission, hardware publication, device acceptance, and their
lifetime obligations.

The device accepts requests independently and may complete them out of order.
The trusted driver is the sole hardware-CQ consumer. It validates
device/context/operation generation, commits terminal state, releases permitted
registered-resource references, and publishes a normalized result into a
distinct per-open user-delivery queue or completes a retained `uring_cmd`. The
runtime drains the user-delivery path, copies the result into its process-local
operation proxy, and requests a task wake. Neither the driver nor the interrupt
handler calls the future directly, and the runtime never advances the hardware
completion head.

On the next poll, the future reads the operation state. It returns the typed
result if terminal, installs a replacement waker if still pending, or submits a
cancel request when structured cancellation has requested one. A waker
replacement protocol is necessary because futures can move among process
workers even though the pinned future object itself does not move.

If the user drops the future while hardware cannot cancel, the operation
becomes orphaned. Its buffers and slot remain alive until completion or device
reset. A reaper consumes the terminal result without trying to wake a destroyed
task.

## Kernel asynchronous work lifecycle

Kernel futures, if implemented, live in kernel memory and use a separate slot
table. A hard interrupt never polls them. The interrupt top half records or
acknowledges the cause and enqueues bounded deferred work. A kernel executor
later consumes that work in a context with the allocation and sleeping
permissions required by the future.

Concretely, that kernel executor is a pool of `kthread_worker` instances (see
Worker above), and “enqueues bounded deferred work” is a `kthread_queue_work`
call onto the instance the executor's own dispatch logic selects — the same
decision a process executor makes when it picks which pthread polls a ready
task. `kthread_worker_fn` runs the queued item's function in that worker's own
process context, never hard-IRQ, which is where the poll step belongs. A
kernel future's `RawWaker::wake` ends at the same call: it re-queues the work
item that will next poll this task rather than polling anything itself.
Nothing in the kernel or its current Rust bindings provides this bridge
already; `fsys` writes it as a thin layer over `kthread_worker`, detailed in
[the kernel async choices research](../research/rust-and-linux.md#kernel-async-choices).

A kernel operation proxy that must wait on a genuinely blocking kernel
operation, rather than a future that is merely pending, can use `struct
completion` as its terminal signal: the blocking side calls `complete()` on
its own kthread, and that call site is what issues the waiting kernel future's
wake — mirroring the user-process blocking pool in the lifecycle above, with
`complete()`/`wait_for_completion()` as the kernel-side primitive under it.

Kernel futures that can migrate must own `'static` state and satisfy the
kernel's equivalent of `Send`. A future that borrows per-CPU state, has disabled
interrupts, or holds a non-migratable guard belongs to a core-local executor.
No future may cross an `.await` or return `Pending` while holding a spinlock,
an IRQ-disabled region, an RCU/read-side constraint that forbids sleeping, or
an unchecked user pointer.

The kernel executor publishes kernel runnable tickets to the common policy.
The policy reserves progress for completion handling, reclaim, and other work
that user tasks depend on. User load is not allowed to consume the last core or
budget required to turn device completions into wakes.

Before building a custom kernel executor, compare the needed composition with
existing Linux workqueues, wait queues, and completions. A common trace/ticket
model can still be valuable even if conventional work primitives are the safer
executor.

## Core handoff on Linux

A Linux prototype cannot hand a physical core from one process to another as a
normal library object. It can change which pthreads are runnable, adjust
affinity within allowed cpusets, use isolated CPUs, and eventually participate
in `sched_ext`; Linux still enforces scheduling and may preempt a worker.

The initial handoff sequence is therefore explicit, with an advisory Linux path
and a kernel-enforced path:

1. The broker issues a revocation request for lease epoch `e` to the current
   process worker.
2. The worker reaches a scheduling point after its current poll, stops taking
   new local work for that core, and submits a release request for epoch `e`.
3. In `AdvisoryAccounting`, the broker may close the current accounting interval
   on that cooperative request. In `AuthoritativeExclusive`, the request enters
   release verification and only a matching kernel-observed deassignment,
   process death, core-offline event, or configured enforcement completion makes
   the core available.
4. The broker issues grant epoch `e + 1` to a worker belonging to the selected
   process only after the applicable prior-epoch rule permits a successor.
5. The selected worker applies or verifies affinity and acknowledges readiness.
   An advisory worker may begin polling after publishing that acknowledgement.
   An authoritative worker waits while the kernel adapter activates the exact
   worker/core/epoch tuple and begins polling only after the matching broker
   commit.
6. Late epoch-`e` messages cannot alter or release the current successor lease.
   Exact duplicates may receive idempotent replies, and a matching late advisory
   release may close only its old supersession tombstone.

If the old worker blocks or runs forever, cooperative handoff stalls. Linux
preemption can still schedule other allowed threads, but the broker's exclusive
lease model is no longer accurate. The watchdog records an overrun. In
`AuthoritativeExclusive`, timeout quarantines the lease and permits no successor
until a client release is followed by kernel-verified deassignment, process
death, core offline, or a recorded enforcement event. In
`AdvisoryAccounting`, policy may explicitly supersede only the accounting epoch
while retaining an unresolved record that says the old worker may still run;
that mode makes no exclusive-core claim. A kernel scheduling mechanism or
process termination ends execution only when the trust model authorizes it and
the corresponding authoritative event actually occurs.

## Core handoff in a custom kernel

A native kernel can enforce a grant with timer interrupts and context switches.
It saves the current thread context, charges elapsed execution, changes the
core lease epoch, loads a worker from the chosen process, switches address
space, and returns to user mode. This is conventional preemptive thread
scheduling surrounding a cooperative future executor.

The distinction is useful: futures yield frequently for efficient local
scheduling, while timer preemption provides inter-process liveness when they do
not. Calling the overall system “cooperative” must not obscure the latter
requirement.

## Progress agents

The system must always identify which context can advance each dependency.

- A process worker polls user futures.
- A runtime submission owner serializes process-local MPSC demand into bounded
  copied batches or a future mapped user-submission SPSC queue; a trusted
  dispatcher validates and publishes hardware SQ entries.
- An accelerator or software service consumes requests.
- A kernel deferred worker, as sole hardware-CQ consumer, validates device
  results and publishes per-open user-delivery records.
- A runtime delivery owner consumes those records and wakes process-local task
  slots.
- Kernel deferred work also handles interrupt causes and driver teardown.
- A global broker allocates leases and detects failed domains.
- A timer source expires waits and policy budgets.

It is a deadlock if every agent capable of producing a needed wake is itself
waiting for that wake. Examples include all process workers blocking in legacy
syscalls, a completion consumer scheduled only as a normal user future behind
the operations it completes, or cyclic accelerator queues with no reserved
credit. The simulator must model progress agents independently so such designs
fail before RTL.

## Affinity and mobility classes

The executor recognizes at least three mobility classes.

A migratable task can be polled by any worker in its process whose core lease
satisfies the task's hard constraints. A process-local task can move among a
restricted worker set but not across the process or runtime instance. A
core-local task is permanently associated with one logical CPU or executor and
cannot follow a general core grant.

Accelerator affinity is separate. A task awaiting accelerator instance 2 does
not need to occupy a CPU near that instance while pending. When it becomes
runnable, locality can be a preferred placement cost if the physical topology
supports a meaningful distinction.

## Completion and cancellation ownership

Exactly one state transition wins between completion, cancellation, process
teardown, and device reset. The losing paths observe the selected terminal
status and perform only idempotent cleanup. There is never both a normal and a
cancelled user-visible result for one operation generation.

Cancellation has three meanings that APIs must distinguish:

- cancel the future's interest in a result;
- request that queued but unaccepted device work be removed;
- abort already executing hardware work.

Version zero is required to support the first. The second and third are feature
negotiated. A device that cannot cancel still must eventually complete or be
reset, and registered resources remain alive until that boundary.

## Exit and teardown

An orderly process asks the runtime to stop accepting work, cancels task
groups, drains or orphans device operations, returns core leases, unregisters
queues, releases registered buffers, and unregisters the process instance.

An unorderly exit skips user cleanup. The broker independently observes its
pidfd-like process lifetime, invalidates that process generation's demand, and
releases, quarantines, or records uncertainty for core leases according to the
configured authority mode. It does not own the device context, and a broker
notification to the driver is diagnostic rather than the cleanup trigger.

The trusted driver independently observes its open-file, owner-mm, and device
lifetime triggers. It stops new submissions, quiesces the device context,
captures and reconciles the hardware-completion or scoped-reset outcome for
every device-accepted request, and then terminalizes every driver-admitted
operation exactly once. Only after that accounting and proof that hardware
access stopped does it invalidate the context generation, unpin memory, and
reclaim service-owned handles. If access cannot be stopped, the context/device
becomes fatal and its memory remains quarantined rather than being reused. Other
processes continue unless the hardware exposes only a global reset; if a global
reset is necessary, all affected contexts receive an explicit reset result.

## Invariants

The execution model is correct only if all of these remain true:

- A future is polled only by its owning executor.
- At most one worker polls a task generation at a time.
- Every pending transition either has a valid wake path or is deliberately
  waiting for an external event whose owner is known.
- A wake racing a poll or park is not lost.
- Task, operation, process, lease, queue, buffer, and device generations reject
  stale messages.
- No global scheduler or device lock is held while calling `poll`, invoking
  user code, blocking, or waiting for queue space.
- A process's task and buffer handles cannot name another process's objects.
- A device cannot access memory after its context is quiesced and unregistered.
- Mandatory kernel/completion progress remains possible under user overload.
- Cooperative overruns are observable and never mistaken for policy-compliant
  core use.
- A worker frozen by stackful preemption occupies its worker-pool slot until
  it resumes or its task completes; it is never counted as available or
  parked.
