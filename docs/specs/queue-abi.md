# Queue ABI specification

## Status and intent

This document defines the provisional version-zero SPSC transport. The first
implementation may refine numeric sizes during phase 2, but it must record any
change here and regenerate independent Rust/C/SystemVerilog layout checks.

The version-zero goal is one canonical, boring layout that can be proven. It is
not immediate compatibility with every lock-free queue library.

## ABI principles

- Wire-visible values use fixed-width integer types.
- Version zero is little-endian, matching the intended RV64 platform. A
  big-endian host model must encode/decode explicitly; it may not map the ring
  as native atomics without an adapter.
- No wire type contains a native pointer, `usize`, Rust `bool`, reference,
  slice, trait object, function pointer, or layout-dependent enum.
- Every structure has an explicit representation, size, alignment, and
  reserved bytes initialized to zero.
- Producer and consumer ownership is fixed for one queue epoch.
- Queue contents are authoritative; doorbells and interrupts are notification
  optimizations.
- A driver-admitted operation retains one bounded terminal user disposition,
  and a device-accepted request retains one hardware completion or scoped-reset
  outcome. Neither obligation is silently dropped, and an unread completion is
  never overwritten.

## Queue roles and ownership

The same ring layout can be instantiated at several boundaries, but those
instances are never treated as one queue. The protected Linux version-zero path
uses these owner pairs:

- the hardware submission queue has the driver dispatcher as producer and the
  accelerator endpoint as consumer;
- the hardware completion queue has the accelerator endpoint as producer and
  the driver deferred worker as consumer; and
- the per-open user-delivery queue has the driver as producer and the process
  runtime reactor as its logical consumer. The driver remains the writer of the
  physical, authoritative user-delivery head in both version-zero delivery
  modes.

Many futures first use a process-private MPSC staging queue, which is not this
SPSC wire ABI. The mandatory initial driver UAPI copies bounded submission
batches into trusted state. A later mapped user-submission SPSC queue can have
the runtime as producer and driver admission path as consumer, but it remains a
different queue from the hardware submission queue.

In copied `read` delivery, the driver copies whole records on behalf of the
logical consumer and advances the physical user-delivery head only for records
successfully copied. In mapped delivery, the runtime release-publishes only an
untrusted proposed head. The driver acquire-loads, validates, and commits that
proposal to its physical, authoritative head before reclaiming slots or credits.
Writing the proposal alone does not consume an entry.

The driver validates and terminalizes a hardware result, then secures its
pre-reserved delivery disposition by publishing a user-delivery record,
completing a retained command, or committing an orphan/reset disposition before
it releases the hardware-completion slot. User space advances neither the
hardware-completion head nor the authoritative user-delivery head. A direct
`uring_cmd` uses the kernel-managed io_uring CQ instead of the per-open delivery
queue, but the driver remains the sole hardware-CQ consumer.

An in-process model can collapse adjacent queue roles, and a later trusted
single-process mode can negotiate a direct mapping. Each such backend records
the actual producer/consumer pair and security mode. It may not leave both the
driver and runtime believing that they own the same head or tail.

“Driver-admitted operation” and “device-accepted request” name two different
boundaries. On the protected Linux version-zero path, driver admission occurs
after UAPI validation and one end-to-end reservation covering trusted operation
state, terminal user delivery, retained resources, and hardware-completion or
scoped-reset entitlement, before or while trusted work waits for an `HSQ` slot.
Device acceptance occurs when the accelerator crosses its documented point of
no return and consumes that already-reserved hardware entitlement. A
driver-admitted operation can be cancelled or reset before device acceptance;
it still retains its user terminal disposition but does not invent a hardware
completion.

## Queue identity and epoch

A queue is named by device ID, context ID/generation, queue ID, direction, and
queue epoch. Recreating or resetting a queue increments the epoch before its
memory can be reused. Every endpoint confirms the current epoch when it is
enabled.

A stale interrupt can be ignored by device/context/queue epoch. A stale
completion also carries a request generation and cannot complete a new
operation that reused its slot.

## Memory region layout

The ring region contains an immutable common header, a producer-owned control
line, a consumer-owned control line, and a descriptor array. Each part begins
at a negotiated alignment. Producer and consumer control lines occupy distinct
cache lines or hardware coherence granules.

The immutable header records:

- magic value and header byte count;
- ABI major/minor version;
- enabled feature bits;
- context, queue, direction, and epoch;
- capacity, element size, element stride, and descriptor-array offset;
- required control-line alignment and cache/coherence granule;
- notification mode and threshold bounds;
- and zeroed reserved fields.

The producer control line records a 64-bit monotonic tail, producer
notification sequence if used, and diagnostics owned only by the producer.

The consumer control line records a 64-bit monotonic head, consumer capacity
sequence if used, and diagnostics owned only by the consumer.

Other agents can read control fields for diagnosis but only the named owner
writes them. If software needs multiple producers, it serializes them before
this ring or negotiates another ABI version.

The protected Linux `UDQ` uses a trusted-head adapter to this generic SPSC
layout. Its logical consumer decides which records it has consumed, but user
space is not the writer of the committed consumer control line. Copied delivery
executes the consumer copy and head store in the driver. Mapped delivery exposes
a separate user-writable proposed-head field; a driver ioctl validates it and
then performs the committed head store. The queue header advertises this mode so
a runtime cannot mistake a proposed head for the authoritative SPSC head.

## Capacity and counter arithmetic

Capacity is nonzero, fits the descriptor region, and is no greater than the
declared implementation limit. Version zero should use a power of two if RTL
and indexing measurements justify it; the semantic definition uses modulo
capacity and does not depend on masking.

Tail and head are monotonically wrapping unsigned 64-bit counters. Occupancy is
`tail wrapping_sub head` under the invariant that occupancy never exceeds
capacity and capacity is far below half the counter space. Empty means
occupancy zero. Full means occupancy equals capacity. An observed occupancy
greater than capacity is corruption or an epoch mismatch, not a queue state to
guess around.

The slot index for a position is the position modulo capacity. Counter wrap is
part of conformance testing using a reduced-width model and by initializing
test counters near `u64::MAX`.

## Producer publication

To publish one element, the producer:

1. Makes the consumer-owned control line observable according to the backend.
   On a CPU reading non-coherent device-written memory, this means invalidating
   or synchronizing that control line before loading head.
2. Loads consumer head with acquire ordering before deciding that a slot may be
   reused.
3. If occupancy equals capacity, reports full without modifying the slot or
   tail.
4. Writes the entire descriptor slot, including zeroing reserved fields.
5. Performs any backend-specific cache or device synchronization required for
   the consumer to see the slot.
6. Stores the new tail with release ordering.
7. If the producer control line is cached and non-coherent with the consumer,
   cleans or synchronizes the line containing the new tail. The backend orders
   descriptor visibility before tail visibility.
8. Evaluates notification after publication and rings a doorbell or updates a
   sequence only after the backend's required DMA/MMIO write barrier.

The producer does not modify the descriptor again until the consumer's head
shows that the slot was consumed and all service-specific input lifetimes have
ended.

## Consumer acquisition

To consume one element, the consumer:

1. Makes the producer-owned control line observable according to the backend.
   On a CPU reading non-coherent device-written memory, this means invalidating
   or synchronizing that control line before loading tail.
2. Loads producer tail with acquire ordering.
3. If tail equals head, reports empty without reading a descriptor slot.
4. Performs backend-specific cache invalidation or synchronization for the
   acquired descriptor before reading device-written memory where required.
5. Copies or processes the complete descriptor before releasing the slot.
6. Stores the new head with release ordering.
7. If the consumer control line is cached and non-coherent with the producer,
   cleans or synchronizes the line containing the new head. The backend orders
   all descriptor reads before head visibility and slot reuse.
8. Evaluates whether a producer waiting for capacity should be notified, using
   the required barrier before an MMIO doorbell.

The consumer does not publish head before it has finished every read that
depends on the slot contents.

The hardware endpoint must implement ordering equivalent to these
synchronizes-with edges. A coherent load/store path is not sufficient if it
updates tail before descriptor data reaches visibility.

Acquire and release alone describe CPU atomic ordering; they do not fetch a
device-written cache line or write back a CPU-published control line on a
non-coherent transport. Each queue mapping must therefore choose one of two
explicit contracts:

- the descriptor and control regions are coherent or appropriately uncached
  for both endpoints, with supported atomic-width accesses; or
- the backend synchronizes descriptor data and the producer/consumer control
  lines in the order above using the selected DMA/cache API.

The header records which contract was negotiated. Control and descriptor
regions are aligned so a cache-maintenance operation cannot write back stale
bytes owned by the peer. A design that cleans the descriptor but leaves the new
tail dirty, or loads a cached tail before invalidating its line, fails the
publication contract.

## Descriptor envelope

Version zero uses fixed-size, naturally aligned request and completion slots.
The phase-2 prototype should start with 64-byte slots because they are easy to
align, carry two compact buffer references or several scalar arguments, and
map cleanly onto an eight-beat 64-bit Cohort stream. This size is provisional
until RTL/resource and service-layout checks pass.

A request envelope contains:

- service ID/version, opcode, and request flags;
- request ID containing operation slot and generation;
- an opaque user tag copied to completion but never dereferenced by the kernel
  or hardware;
- service-specific scalar arguments or compact buffer references;
- and reserved bytes set to zero.

The queue context and epoch come from the registered ring, so repeating them in
every descriptor is optional corruption defense rather than identity authority.
If included, hardware validates them.

A completion envelope contains:

- request ID and echoed user tag;
- signed or numeric status from the stable status namespace;
- completion flags;
- service-specific result scalars such as actual length or allocation handle;
- device/service epoch when needed for reset diagnosis;
- and zeroed reserved bytes.

Completion order is unconstrained unless a negotiated feature promises FIFO.
Clients always correlate by request ID.

## Buffer reference

A compact buffer reference contains a 64-bit handle and fixed-width offset and
length. The handle includes a slot and generation according to the registered
buffer namespace. A direction is encoded in request flags or the service field
definition.

The trusted layer validates handle ownership and checked `offset + length`
before the descriptor becomes device-visible. Hardware also bounds accesses
against trusted context metadata; it does not trust a length merely because
the driver once inspected a mutable user descriptor.

Inline scalar data is preferred for small fixed keys or echo payloads. Large or
variable data uses registered buffers rather than enlarging every ring slot.

## Generic status namespace

Generic terminal statuses include success, invalid opcode, invalid flags,
unsupported version/feature, invalid handle, bounds/alignment error,
permission denied, queue/context reset, cancelled, cancellation unsupported,
service busy, no capacity, internal device error, and hardware fault.

Service-specific statuses occupy a versioned subrange, such as KVS `NotFound`
or arena `StaleAllocation`. Unknown statuses are preserved numerically and
reported as unknown; they are not treated as success.

## Feature negotiation

The trusted layer reads device capabilities and chooses an ABI major, compatible
minor, slot size, capacity, notification mode, service versions, maximum buffer
sizes, ordering guarantee, cancellation support, and reset scope. It initializes
the header and enables the queue only after both endpoints accept the result.

An ABI major mismatch fails queue creation. A minor version adds behavior only
through feature bits or fields previously required to be zero. Reserved bits
set by a peer are rejected unless the negotiated version defines them.

Software records the negotiated feature set in trace and artifact metadata so
results are interpretable.

## Notification sequences

The completion producer maintains a monotonic event sequence or sticky pending
cause whenever it publishes work that may need to wake a sleeping consumer.
Software may coalesce interrupts, but the sequence/status remains observable
until the consumer's arm/recheck protocol proves the ring empty.

The request consumer can similarly publish a capacity sequence when it advances
head from a state that was full. Local runtimes can implement this wake without
a hardware interrupt if the request owner is already active.

Notification fields do not replace head and tail. A missed or duplicate
sequence transition causes a recheck, never element duplication or loss.

## Queue full and completion pressure

On request full, the producer returns a typed `Full`/pending result and leaves
memory unchanged. It registers for capacity and retries after a wake.

Before driver admission on the protected Linux version-zero path, the trusted
path reserves the operation state, user-delivery queue or retained-command
capacity, every bounded resource needed to produce one terminal user
disposition, and hardware-CQ or bounded internal response capacity for one
hardware completion or scoped-reset outcome. Device acceptance consumes the
already-reserved hardware entitlement; it does not create an unbudgeted
completion obligation. If any end-to-end credit is unavailable, driver
admission stalls.

A generic backend may defer only the hardware-completion reservation until
after driver admission when it can atomically acquire that reservation before
device acceptance and backpressure publication or device consumption until it
does. The driver-admitted operation must retain its terminal user disposition
while it waits. If either permitted boundary lacks its required credit,
admission or request consumption stalls. Overwriting an unread hardware or user
completion and driver-admitting or device-accepting unbounded work are
forbidden.

For the protected Linux path, the trusted consumer does not return the reserved
hardware-CQ credit merely after copying an entry. It first validates and
terminalizes the operation and secures the already-reserved downstream
disposition. Only then does it release-publish hardware-CQ head. The downstream
user-delivery credit remains reserved until the driver commits consumption of
the corresponding `UDQ` record or an orphan/reset disposition retires it.

If a user process stops draining its delivery queue, the driver stops admitting
new work for that context before reserved delivery capacity is exhausted. Only
that context should stall where hardware permits. A device with global
head-of-line blocking documents that limitation and exposes it as an
experiment, not an invisible failure.

## Cancellation descriptor

Cancellation is represented as an ordinary request naming the target request
ID or through a dedicated control ring if the service needs separate progress.
It is feature-negotiated.

If cancellation wins before execution, exactly one cancelled completion is
produced. If normal completion wins, cancellation reports `TooLate` or the
client observes the existing normal result. A cancellation request never
causes both terminal completions for the target.

Version zero clients cannot assume hardware cancellation. Dropping interest
uses local orphan/reaper semantics.

## Reset protocol

A queue reset:

1. Marks the endpoint quiescing and stops new publication.
2. Masks notification while preserving readable causes.
3. Stops or reaches a defined boundary for device memory access.
4. Drains and classifies already-published completion descriptors under trusted
   control before selecting reset outcomes.
5. Resolves every driver-admitted operation exactly once through one terminal
   user disposition; every device-accepted request contributes its captured
   hardware completion or a scoped-reset outcome to that resolution.
6. Invalidates remaining unread request/descriptor state only after it has been
   accounted.
7. Advances device, context, and queue epochs as applicable.
8. Reinitializes head, tail, sequence, header, and slots.
9. Renegotiates features and enables endpoints.

Zeroing counters without quiescing is not reset. Old-epoch descriptors and
interrupts after enable are rejected and counted.

## Corruption behavior

Invalid magic, header size, alignment, capacity, stride, reserved bits,
occupancy, context, or epoch prevents queue enable or triggers context reset.
The consumer does not try to recover by scanning for a plausible tail.

An invalid service descriptor produces a terminal error only if its request ID
can be read safely from a fully acquired slot. Severe layout or memory faults
escalate to context/device reset.

## Host multi-worker adaptation

Many user futures may attempt to submit simultaneously, but the device request
ring remains SPSC. The reference runtime has a bounded process-local MPSC queue
of prepared operations and one request owner. The owner drains batches,
submits each bounded copied batch to the trusted driver path, and wakes capacity
waiters from the resulting admission state. The driver validates its trusted
copy and is the only producer that publishes descriptors to the hardware SQ.
A separately negotiated trusted/direct backend would need its own ownership and
isolation contract; version-zero Linux does not infer one from this adaptation.

The MPSC queue is an internal runtime data structure and does not become part
of the hardware ABI. Its backpressure must propagate to futures without
unbounded allocation.

## Required conformance tests

Tests cover:

- every capacity from the supported minimum through representative large
  values;
- empty/full transitions and batch boundaries;
- producer/consumer delays at every algorithm step;
- head/tail wrap and invalid occupancy;
- descriptor initialization visibility under modeled weak ordering;
- slot reuse only after head publication;
- multiple local producers through the staging owner;
- notification before arm, during recheck, and after sleep entry;
- duplicate/coalesced notification, suppression before final recheck,
  retrigger-on-arm, and permanent-delivery-failure injection;
- out-of-order completion correlation;
- cancellation/completion races;
- reset with requests in every stage;
- stale queue, context, request, and buffer generations;
- corrupt header/descriptor fields and integer overflow;
- process death with a full request or completion ring;
- and Rust/C/SystemVerilog agreement on every layout offset.

At least one long stress transfers a billion descriptors or the maximum
practical equivalent in simulation/host testing with no loss, duplication, or
misordering for a FIFO service.
