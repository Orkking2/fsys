# ADR-0004: Completion interrupt is an explicit extension

- Status: **Proposed**
- Date: 2026-08-14
- Roadmap phases: 7 and 8

## Context

The intended idle path blocks until timers, Linux I/O, accelerator completions,
or control work can make a future runnable. That requires a race-free way for
the accelerator path to wake the CPU.

Public Cohort material establishes coherent queue-pointer observation inside
the accelerator and an interrupt used for Cohort MMU page-fault handling. It
does not establish a general host interrupt meaning “the accelerator completion
queue became nonempty.” The sample queue path may poll. Treating the existing
fault interrupt as a completion source would conflate an exceptional address
translation event with ordinary service progress.

An edge sent for every completion is also not automatically safe. Interrupts
can coalesce, a completion can arrive while software is transitioning to sleep,
and an interrupt may remain pending while more entries arrive. Correctness must
come from durable queue state; notification is only a hint that state should be
checked.

## Decision

Completion notification is a new, separately versioned hardware/driver
extension. Its first implementation uses a level condition equivalent to
“completion work is present and notification is enabled,” with explicit status,
mask/arm, acknowledgement, and reset semantics.

The ordering and handling contract is:

1. The accelerator writes the result descriptor and payload.
2. It applies the transport-required ordering operation.
3. It publishes the completion tail.
4. It asserts the completion condition according to the negotiated coalescing
   policy.
5. The hard interrupt handler performs only bounded status capture and
   mask/acknowledgement work, then schedules a threaded handler, workqueue, or
   equivalent deferred context.
6. Deferred handling, as the sole hardware-CQ consumer, acquires the published
   tail and copies and validates a bounded batch by
   context/slot/generation/epoch. For each acquired entry it commits exactly one
   trusted terminal operation state and secures the pre-reserved downstream
   disposition by publishing the sanitized result to the distinct per-open
   user-delivery queue, completing a retained device command, or committing the
   defined orphan/reset disposition. Only after that disposition is secure and
   all hardware-slot reads are finished does it release-publish the hardware
   completion head and return the hardware-CQ credit.
7. Before sleeping or unmasking, software drains, arms, and rechecks the durable
   condition. If work appeared in the interval, it continues without sleeping.

For an older Cohort-compatible kernel, the driver first exposes readiness from
its file `poll` operation. User space can wait using `epoll` or one-shot
`IORING_OP_POLL_ADD`; one readiness CQE may correspond to many accelerator
completions, so the runtime drains until empty and rearms. On a qualified modern
kernel, `IORING_OP_URING_CMD` is a later direct-command option. A readiness CQE
causes the runtime to drain the user-delivery queue, not the hardware CQ already
consumed by the driver. `SQPOLL` and `IOPOLL` are not substitutes for the
device completion interrupt.

Page-fault and completion causes remain distinct even if they share a physical
interrupt line. Status bits must let the driver service faults without
inventing completions and drain completions without clearing an unresolved
fault.

## Consequences

The executor can enter a genuinely blocking idle state without periodic queue
polling. The hardware ring remains the source of truth under duplication,
coalescing, and notification races covered by the arm/recheck protocol. Durable
ring state preserves safety after notification loss, but it cannot wake an
already sleeping CPU by itself. Liveness additionally requires the qualified
platform to guarantee a level assertion while work is pending, or a fresh edge
when a pending source is armed/unmasked. Permanent delivery failure is detected
by a diagnostic watchdog and is a failed run, not a successful recovery.
Batching lets one interrupt cover a completion burst and bounds hard-interrupt
work.

This adds RTL registers, an interrupt-controller connection, device-tree data,
driver state, and several race cases. Level interrupts can storm if software
does not drain or mask correctly. Bounded deferred draining needs a reschedule
rule so it neither monopolizes a CPU nor leaves an asserted source unattended.
The completion ring and driver must reserve forward progress under user-task
overload.

For the protected Linux version-zero path, driver admission reserves both the
eventual hardware-CQ slot and a downstream user-delivery record,
retained-command object, or other bounded terminal disposition. Consequently
the deferred worker never needs unbounded allocation between acquiring an
`HCQ` entry and making its disposition secure. Advancing `HCQ` head returns only
the hardware credit; a `UDQ` credit remains occupied until copied `read`
advances its physical head, or a mapped proposed head is validated and committed
by the driver.

## Alternatives considered

### Busy-poll the completion tail

Retained as a baseline and possible high-load policy, but not as the only idle
mechanism. It consumes a core when no work exists.

### Reuse Cohort's page-fault interrupt

Rejected as a semantic shortcut. A shared physical line is possible only with
independent cause bits and handling paths.

### Generate one edge per completion

Deferred. It can lose wakeups without a careful armed-state protocol and can
produce excessive interrupt rates. Correctness must not depend on a one-to-one
edge count.

### Register an eventfd and call it an FPGA-to-`io_uring` path

Not selected as the primary terminology. An `io_uring` registered eventfd is
normally signaled when the ring posts CQEs; it does not by itself turn a device
IRQ into an `io_uring` operation. A driver-owned eventfd notification can be a
compatibility backend, but a pollable file or `uring_cmd` has clearer ownership.

## Acceptance evidence

This ADR may become Accepted after tests demonstrate:

- result data is visible whenever the published completion tail is visible;
- a completion at every point in the drain/arm/recheck transition cannot be
  lost;
- duplicate, coalesced, and delayed interrupts preserve exactly-once terminal
  completion; an edge suppressed before final recheck is recovered by pending
  state or retrigger;
- a pending source armed or unmasked while the CPU sleeps produces a level or
  fresh edge under the qualified interrupt-delivery contract;
- permanent interrupt-delivery suppression is detected and classified as a
  liveness failure rather than credited to durable ring state;
- full completion rings backpressure rather than overwrite;
- the driver cannot release a hardware-CQ entry before its operation is
  terminal and its pre-reserved user-delivery, retained-command, orphan, or
  reset disposition is secure;
- copied delivery advances the physical `UDQ` head only after a successful
  whole-record copy, while mapped delivery reclaims nothing until the driver
  validates and commits the runtime's proposed head;
- page fault, completion, and simultaneous causes are distinguished;
- reset and driver removal leave no sleeping waiter stranded;
- hard interrupt work and deferred batch size are bounded and observable; and
- a real Rust future reaches `Pending`, the CPU blocks, the physical FPGA wakes
  it, and the correct generation-tagged request completes.

## Revisit conditions

Revisit the level policy if measured interrupt storms or latency justify a
different negotiated mode, or if the qualified platform provides a proven
completion mechanism with stronger semantics. Any replacement must retain the
durable-state and arm/recheck guarantees.
