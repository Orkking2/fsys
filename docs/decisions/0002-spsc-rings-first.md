# ADR-0002: SPSC rings first

- Status: **Proposed**
- Date: 2026-08-14
- Roadmap phases: 2, 4, 7, and 8

## Context

Cohort deliberately presents shared-memory single-producer/single-consumer
queues to software and accelerator endpoints. SPSC ownership makes publication
and backpressure understandable: one side writes the tail, one side writes the
head, and a slot has exactly one writer during each ownership interval.

The planned runtime, however, may have many user futures, pthread workers,
processes, and accelerator instances. Making the first hardware ring MPMC would
add cross-core atomics, arbitration, reservation holes, producer failure,
cache-line contention, and a more complex RTL proof to the already-unresolved
memory-ordering and reset problems. A lock-free label would not remove those
obligations.

The request path and completion path also have distinct ownership. A completion
ring must never overwrite an unread terminal result merely because the request
side driver-admitted more work. Admission credit therefore spans both rings
and any internal accelerator buffering.

## Decision

Version zero uses two bounded SPSC rings per hardware queue pair:

- a hardware submission ring with exactly one trusted driver dispatcher
  producer and exactly one device consumer; and
- a hardware completion ring with exactly one device producer and exactly one
  trusted driver deferred-work consumer.

Multiple application producers submit into a process-local MPSC staging queue.
One runtime owner forms bounded batches; the mandatory v0 UAPI copies and
validates those batches into trusted driver state. A single validated kernel
dispatcher then owns each hardware submission tail and selects among process
contexts. A future mapped user-submission SPSC queue may replace the copied
batch boundary only through explicit feature negotiation; it still ends at the
driver and is not the hardware SQ.

The driver is the only agent that advances a hardware completion head. After
validating context, slot, generation, and reset epoch, it terminalizes the
trusted operation and either publishes a normalized result into a distinct
per-open user-delivery SPSC queue or completes a retained `uring_cmd`. The user
runtime consumes the delivery queue or io_uring CQ; it never also consumes the
hardware completion ring.

The named roles are therefore process-local submission staging, optional
user-to-driver submission, hardware submission, hardware completion, and user
delivery. Only the latter four are SPSC rings when present; the local staging
queue deliberately accepts many future pollers. A software-only transport may
collapse adjacent roles when no protection boundary exists, but it records the
resulting owner pair. A later trusted single-process direct mode may map a
hardware submission ring to user space only through a new feature and ownership
contract; the hardware completion ring remains driver-consumed under the
current threat model. Direct submission is not the version-zero multi-process
security baseline.

The wire ABI uses fixed-width `repr(C)` records, explicit byte order, version
and feature fields, monotonic counters, checked capacity, and generation-tagged
identities. Publication follows the transport-specific memory contract:

1. A producer fills a slot completely.
2. It performs the required release, coherent-interconnect, DMA, or MMIO
   ordering operation.
3. It publishes the new tail.
4. A consumer acquires the tail before reading the slot.
5. The consumer finishes reading before release-publishing the new head.
6. The producer acquires the head before reusing the slot.

Rust atomics express the CPU model for host memory but do not replace device or
MMIO barriers. `volatile` access prevents compiler elision of an MMIO operation
but is not a synchronization protocol.

Submission admission reserves end-to-end capacity in the hardware completion
path and user delivery path, or equivalent bounded trusted storage, so every
driver-admitted operation can eventually publish exactly one terminal user
disposition and every device-accepted request retains a hardware-completion or
scoped-reset outcome. Each producer backpressures before overwriting an unread
entry. Reset increments an epoch and invalidates all prior queue and buffer
handles.

## Consequences

The design can reuse Cohort's natural queue topology and keep RTL arbitration
small. Ring invariants are amenable to property tests, concurrency modeling,
assertions, and reduced-width wraparound exploration. One owner per index also
makes crash and reset diagnosis clearer.

Software staging adds a hop and may add cache traffic. A single hardware-ring
producer can become a throughput bottleneck. Per-process fairness is implemented
before hardware admission rather than by concurrent writes to the ring. More
parallelism therefore comes from multiple SPSC queue pairs or sharded
dispatchers, not by silently violating ownership.

The term SPSC applies to a queue epoch and index pair, not necessarily to one
pthread for the lifetime of the program. Ownership transfer is allowed only
through an explicit quiesce-and-epoch protocol; two producers must never
believe they own the same tail concurrently.

## Alternatives considered

### One MPMC hardware ring

Deferred. It may reduce staging but requires an independently specified
reservation, commit, abandoned-slot, memory-ordering, and device-atomic model.
It should be justified by profiling after sharded SPSC rings are measured.

### One SPSC queue per application thread

Not selected as the universal topology. It can consume excessive MMIO state,
interrupt vectors, Cohort endpoints, and FPGA resources, and complicates fair
global admission. It remains a benchmark point for a small fixed worker count.

### Map the hardware submission queue directly to an untrusted process

Deferred outside a declared trusted single-process mode. It removes submission
staging, but the driver can no longer validate each descriptor before hardware
acceptance. A secure direct-SQ mode would need hardware capability validation,
per-context isolation, and a proof that user-controlled tail updates cannot
block or corrupt other contexts. The driver would still consume the hardware
CQ and terminalize resource lifetime. Direct-SQ performance is a later
baseline, not the v0 UAPI. Letting user space consume the hardware CQ would be a
separate security-architecture change and is not proposed by this ADR.

### Mutex around a nominally MPSC hardware ring

Acceptable only as software staging, not as the wire ABI. A process dying while
holding a shared mutex raises robust-recovery questions, and a userspace lock
does not validate device-visible descriptors.

### Unbounded software queues

Rejected. They move backpressure into memory exhaustion and make latency under
overload meaningless. Every layer has a declared capacity and overload result.

## Acceptance evidence

Acceptance has two evidence stages. Phase 2 closes only the queue-algorithm and
wire-layout portion:

- matches a sequential model under randomized operations;
- passes full, empty, wraparound, batching, corrupt-header, reset, stale epoch,
  and peer-death tests;
- has independently checked Rust and C layout plus matching RTL constants;
- and passes the selected concurrency-model tests for publication and wakeup.

The ADR may become `Accepted` only after later Linux/device integration gates
also:

- demonstrates that a driver-admitted operation cannot lose its terminal user
  disposition and a device-accepted request cannot lose its hardware outcome
  under saturation; and
- shows through Phase 8 or later measurement that software staging is sufficient
  for the first target workload and qualified clock rate.

Those later bullets cannot be claimed by the isolated Phase 2 ring. They are
P7/P8 integration evidence and, where workload selection depends on the
multi-process scheduler, may be repeated at P10. The roadmap remains the source
of phase status; this ADR remains `Proposed` until all acceptance evidence has
been reviewed.

## Revisit conditions

Revisit if the dispatcher is a measured throughput or latency bottleneck after
batching and sharding, if the selected Cohort endpoint requires a different
ownership contract, or if a target offers a proven native MPMC transport. A
replacement must include failure and reset semantics, not only a faster
steady-state enqueue operation.
