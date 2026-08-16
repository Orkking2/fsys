# Interrupt and idle specification

## Status and platform constraint

This is the provisional completion-notification and idle contract. It is new
work for the likely public Genesys 2 Cohort target. The inspected Cohort source
connects its existing interrupt to accelerator-MMU page faults, while the sample
queue consumer polls. Completion and page-fault causes therefore must not be
conflated.

## Design principle

The device-to-driver hardware completion ring is authoritative for device
results. After the trusted driver consumes and validates one of those results,
the per-open user-delivery queue or retained kernel command is authoritative
for delivery to user space. The two queues have different owners; user space
never advances the hardware completion head in version zero.

An interrupt means “reinspect one or more sources,” not “exactly one request
completed.” Correctness tolerates coalesced, duplicate, delayed, and spurious
interrupts. It does not tolerate overwriting a completion or sleeping forever
with a pending source under the platform's declared interrupt-delivery
assumptions.

## Interrupt causes

The device exposes persistent cause state for at least:

- completion pending;
- accelerator/device error;
- translation/page fault;
- reset completed or reset required;
- and optional capacity/progress diagnostic events.

If causes share one PLIC source, an interrupt-status register distinguishes
them and retains each until its specific acknowledgement rule is satisfied.
Page-fault data cannot be destroyed by acknowledging a completion.

The platform contract records whether the PLIC source is edge- or level-
triggered. The public source suggests the Cohort line is edge-triggered, so
sticky cause bits and event sequences are especially important.

## Notification state

Each completion context has:

- a mask/enable state;
- an armed state or equivalent generation;
- a monotonically increasing completion-event sequence;
- a coalescing count and/or timer when supported;
- a sticky `completion_pending` cause while the ring is nonempty or an
  equivalent re-trigger rule;
- and counters for interrupts raised, acknowledgements, spurious observations,
  and completions produced.

The device increments the event sequence after publishing one or more
completions that can change the consumer from having no visible work to having
work. Publication ordering precedes cause assertion and interrupt delivery.

## Device completion publication

For every completion batch, the device:

1. Verifies or reserves completion-ring capacity.
2. Writes complete descriptors.
3. Performs the hardware equivalent of release publication by updating tail.
4. Updates event sequence and sticky pending status according to the negotiated
   coalescing rule.
5. Raises the PLIC line if notification is armed/unmasked and the threshold is
   satisfied.

The interrupt must not become observable before descriptors and tail are
observable to the CPU under the platform memory model.

If the ring remains nonempty after software acknowledgement, the device either
keeps a level cause asserted or can generate another edge after re-arm. The
exact rule is tested in RTL.

## Kernel interrupt top half

The top half is bounded and non-sleeping. It:

1. Reads cause status with required MMIO ordering.
2. If no cause belongs to the device, returns the platform's “not handled”
   result for a shared line.
3. Captures minimal fault/error data that acknowledgement would destroy.
4. Masks the relevant completion source or otherwise prevents an interrupt
   storm while deferred work drains it.
5. Acknowledges only causes whose device contract permits immediate
   acknowledgement.
6. Schedules a bottom half, work item, threaded handler, or wakes an internal
   kernel waitqueue. It does not make the user context readable before a result
   has been validated and published to the user-delivery path.
7. Returns without polling a Rust future, invoking user code, allocating from a
   sleeping allocator, or draining an unbounded queue.

Fault causes can schedule a distinct deferred path from normal completion.

## Deferred completion drain

Deferred code is the sole consumer of the hardware completion ring and drains
at most a configured element or time budget. For each completion it validates
context and request generation, records trusted terminal state, and releases
permitted resources. It then publishes a normalized record to the distinct
per-open user-delivery SPSC queue and wakes the file's poll waitqueue, or it
completes the retained `uring_cmd`. The user runtime, not the kernel worker,
turns that delivered result into a process-local task wake.

Driver admission reserves end-to-end result capacity. Before reporting an
operation driver-admitted, the version-zero driver reserves its user-delivery
slot, retained-command object, or other bounded trusted terminal disposition,
plus its hardware-completion or scoped-reset entitlement. Later device
acceptance consumes the already-reserved hardware entitlement. If any capacity
is unavailable, the submission path backpressures. Deferred handling never
overwrites the user-delivery queue and never drops a result merely to make
space in the hardware ring.

If the completion ring remains nonempty after the budget, deferred code
reschedules itself before allowing the notification path to go idle. This
prevents one device from monopolizing a kernel worker while guaranteeing that a
masked source does not strand work.

When the ring appears empty, deferred code begins the re-arm protocol rather
than simply unmasking and returning.

## Re-arm protocol

The protocol closes the interval between observing an empty ring and sleeping
or unmasking.

1. Drain every currently visible completion up to the budget.
2. If work remains, reschedule and stop.
3. Read and remember the device event sequence and queue tail with acquire/MMIO
   ordering.
4. Publish the consumer's armed state for the current context/queue epoch.
5. Clear or acknowledge the previously handled completion cause according to
   the device rule.
6. Unmask completion notification.
7. Execute the required full memory/MMIO barrier that orders arming/unmasking
   against the final check.
8. Re-read event sequence, cause status, head, and tail.
9. If sequence changed, cause is pending, or the ring is nonempty, mask or
   disarm as required and schedule another drain instead of sleeping.
10. Only if all observations still show no work may the path declare the
    context quiescent.

The device and driver may implement an atomic “arm unless pending” register to
simplify this sequence, but its semantics must be equivalent and verified.

The sleep proof includes an external liveness assumption. While a completion
cause remains pending and notification is enabled, the qualified platform must
either hold a level interrupt asserted or generate a fresh edge when software
arms/unmasks the source. Sticky status alone preserves data but cannot wake a
CPU that is already asleep after a permanently lost edge. A diagnostic timer
may detect violation of the delivery assumption and capture state, but any run
rescued that way fails the interrupt-driven milestone.

## User runtime reactor

The user runtime does not receive raw PLIC interrupts. The driver exposes a
pollable context file, eventfd, or equivalent notification. The reactor combines
that source with timers, I/O completion, broker messages, signals/shutdown, and
local ready work.

Before a worker blocks, the runtime:

1. Drains local ready queues, per-open user-delivery queues, io_uring CQEs, and
   other known completion sources within fairness budgets. It does not read or
   advance the hardware completion ring.
2. Registers or refreshes interest in every external source.
3. Records source sequences where available.
4. Publishes its parked/armed worker state.
5. Rechecks local ready queues, operation completions, source sequences, and
   shutdown.
6. If any work appeared, clears the parked state and continues.
7. Otherwise enters one blocking syscall with the nearest timer deadline.
8. On return, treats the wake as a hint, drains sources, and validates why it
   woke.

The reactor may use `epoll`, `io_uring` poll operations, or a simpler wait
primitive. `io_uring_enter(..., IORING_ENTER_GETEVENTS)` can block for CQEs,
but the project does not make Linux's ring the internal format of FPGA queues.
The accelerator context can first become a pollable fd integrated into the
reactor.

## Custom-kernel idle

A custom kernel performs the same logical protocol around the RISC-V `wfi`
instruction. It disables or controls local interrupt delivery only according to
the RISC-V/PLIC race-free sequence, checks runnable and device state, and enters
`wfi` only when an interrupt capable of making progress is enabled.

A timer remains armed for deadlines and diagnostic recovery. The timeout is not
the correctness mechanism for completion; it helps detect a violated interrupt
contract and prevents an unrecoverable lab hang during development.

## Coalescing

Version zero supports an interrupt threshold of one for correctness and a
bounded count/timer coalescing mode for measurement. Coalescing parameters are
per context where hardware permits and appear in the run manifest.

The timer starts only when the first unnotified completion is published. The
device raises an interrupt when count reaches the threshold or the timer
expires. A full or high-water completion ring overrides coalescing and raises
notification immediately.

Software reports completions per interrupt and publication-to-drain tail
latency. A throughput improvement that produces unbounded tail latency is not
accepted.

## Poll/hybrid modes

Busy polling, immediate sleep, and hybrid spin-then-sleep are explicit runtime
modes. Hybrid mode checks queue/sequence for a bounded iteration or time budget,
then executes the arm/recheck/block protocol. It never spins indefinitely by
accident.

Polling remains valuable as a performance baseline and as a diagnostic when
new interrupt hardware is faulty. A test passing only in polling mode fails the
interrupt milestone.

## Fault handling interaction

A translation fault can stop the request whose eventual completion a user is
awaiting. The fault handler owns resolution and must have reserved scheduler
progress. It records the faulting context, address, access, request if
available, and device epoch. It validates that the process and registered
mapping still exist before resolving and flushing the device TLB.

If resolution fails, the request receives a fault completion or the context is
reset. Merely acknowledging the PLIC edge without resuming/failing the request
would create a permanent pending future.

Fault storms are rate-limited and can escalate to context reset without
starving normal completions from other contexts.

## Shutdown and reset interaction

Teardown marks the context closing before masking notification. Deferred drains
can still process already published completions, but they do not wake destroyed
user tasks; they finalize operation/resource state. After hardware quiesces,
the driver advances the epoch and removes waiters.

A blocked user reactor wakes with context control/readiness state, drains every
authoritative terminal record still deliverable, and completes each operation
future with the outcome already selected by normal-versus-reset arbitration.
Only operations classified as close/reset failures receive that terminal error;
an already selected normal result is not overwritten. The reactor then
unregisters the fd according to the close contract.

No handler accesses queue memory after it is unmapped. Reference counting and
work cancellation/flush order are tested under repeated open/close and module
unload.

## Required race tests

The deterministic test harness injects completion:

- before the first empty check;
- after empty but before sequence read;
- before and after publishing armed state;
- before and after acknowledgement;
- before and after unmask;
- between the final check and blocking entry;
- while the top half masks the source;
- while the bottom half exhausts its budget;
- during process exit, reset, and fault resolution.

It also injects duplicate edges, an edge suppressed before the final recheck,
a pending cause present when notification is armed/unmasked, a stale edge from
the prior epoch, a spurious shared-line interrupt, completion-ring full, and
continuous production faster than one drain budget. The first suppressed edge
must be recovered by the final state check; the pending-on-arm case must cause
the platform's promised level assertion or fresh edge.

A separate negative test permanently suppresses delivery only after the CPU is
asleep. Durable queue and sticky-cause state must remain intact, but the
diagnostic watchdog is expected to report an interrupt-liveness failure. That
case is not required to wake without another event because doing so would be
physically impossible under the stated model.

On RTL and FPGA, a controllable echo/delay service positions completions at the
same boundaries. Acceptance requires an idle CPU to block, receive the hardware
event, drain the correct completion, and poll the future with no diagnostic
timeout rescue.

## Measurements

Every run records interrupts per completion, maximum completion occupancy,
time in top and bottom halves, batches per wake, spurious/stale causes,
notification-to-drain latency, completion-publication-to-next-poll latency,
idle CPU use, hybrid spin time, diagnostic timeouts, and trace drops.
