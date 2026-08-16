# Accelerator substrate

## Purpose

The accelerator substrate lets software, models, and hardware implementations
participate in one service contract. Its public abstraction is an asynchronous
request with a completion. The queue is the transport, the accelerator is one
implementation, and the scheduler decides when CPU work runs around it. These
roles remain separate.

## Layering

The service layer defines operations and results: echo, KVS, and arena
allocation. It says nothing about MMIO addresses or interrupts.

The client layer converts typed Rust values into ABI descriptors, manages
operation slots and registered resources, and exposes futures.

The transport layer owns queue endpoints, publication, backpressure,
notification, and reset. Host channels, shared memory, a Cohort coherent
endpoint, and a future non-coherent DMA backend all implement this semantic
layer without pretending their memory mechanics are identical.

The trusted platform layer discovers devices, validates queue and buffer
registration, controls MMIO, handles interrupts, and tears contexts down.

The hardware endpoint layer turns queue elements into valid/ready streams for
service logic and turns service results into completion elements. A Cohort
engine can perform this translation using coherent software queue semantics.

## Why queues

Bounded queues decouple CPU execution from device execution, allow several
requests to be outstanding, make backpressure explicit, and provide a natural
correlation point for futures. They also support accelerator chaining: the
producer endpoint of one service can feed the consumer endpoint of another.

Queues do not eliminate the need for control MMIO. Device discovery, feature
negotiation, queue registration, interrupt configuration, reset, and fault
status still need a privileged control plane. The design avoids per-data-word
MMIO on the normal path.

## Cohort mapping

Cohort focuses on lock-free SPSC software queues. Its queue descriptor can
describe read/write positions, base, element size, and length. The hardware
consumer watches coherent changes to the producer position, fetches elements,
and presents them through a valid/ready or AXI-Stream-style interface. The
producer endpoint performs the inverse for results. The Cohort engine contains
configuration registers, a memory transaction engine, an ISA-compatible MMU,
and producer/consumer endpoints.

The published paper's device-side MMU can use process virtual addresses, walk
page tables, interrupt on a translation fault, and participate in TLB
invalidation through the Linux driver. Those abilities are not generic
properties of every queue backend.

The public Genesys 2 source introduces two critical constraints for `fsys`:

- The documented 1-by-2 recipe appears to instantiate one Ariane CPU tile and
  one Cohort tile, not the paper's two-core/two-accelerator U200 system.
- The existing Cohort interrupt is associated with MMU page faults, while the
  sample queue pop uses a polling/backoff loop. Completion-nonempty notification
  therefore needs a new device cause and driver path.

The first hardware milestone can reuse Cohort's dummy accelerator wrapper as an
echo/delay endpoint. It must not claim that KVS or allocation already work on
the public FPGA flow.

## Canonical transport versus Cohort compatibility

Version zero defines one canonical `fsys` ring layout so Rust, C, simulator,
and RTL can agree exactly. Cohort supports describing several existing queue
formats; broad compatibility can be added after the canonical format passes
hardware tests.

There are two possible Cohort integrations:

1. Configure the Cohort engine to consume the canonical `fsys` SPSC rings.
   This is preferred if its descriptor supports the counter/stride layout.
2. Add an adapter transport that maps `fsys` operation semantics onto the
   existing Cohort queue layout. This keeps the public service API stable but
   may require a serialized request owner and separate completion metadata.

The project should not modify the portable ABI merely to expose internal
Cohort cache or MMU details. Those belong in negotiated transport features.

## Contexts and queue ownership

A device context is owned by one process instance or the kernel. It has a
context ID/generation, feature set, a per-open user-delivery queue, optional
future mapped user-submission queue, one or more driver-owned hardware SQ/CQ
pairs selected by the dispatcher, registered buffers, trusted and process-local
operation records, notification state, and reset epoch.

Each version-zero ring has exactly one producer and one consumer for its epoch.
Because a process can have many runtime workers, it first uses a process-local
MPSC staging queue. One runtime owner sends bounded copied batches through the
mandatory initial UAPI; the trusted driver validates and admits them. A future
mapped user-submission SPSC queue can replace that copy boundary without
becoming the hardware SQ. After validation and admission, one dispatcher
publishes to each hardware SQ; the device consumes it. An alternative trusted
direct mode or one hardware pair per worker requires a different negotiated
ownership/security mode and increases area, registration, fairness, and
interrupt complexity.

Completion draining has one owner at each boundary. A deferred driver worker is
the only consumer of a hardware CQ and publishes validated results to a
per-open user-delivery SPSC queue. One runtime reactor consumes that queue and
can hand results to any process-local task through operation proxies and
wakers. No driver and runtime ever advance the same head. Direct `uring_cmd`
delivery replaces the user-delivery queue for those commands; it does not
change hardware-CQ ownership.

Per-context admission state and delivery queues provide isolation and natural
backpressure. A shared device front end may multiplex several contexts fairly
onto one accelerator instance. One process with a full user-delivery queue must
stop new admission for that context before it consumes global hardware-CQ
capacity; it must not indefinitely block every other context unless the
hardware's limitation is explicitly documented and tested.

## Control-plane registers

The minimum control plane should expose or derive:

- device identity and ABI version;
- service and transport feature bits;
- maximum contexts, queue capacities, element sizes, alignments, and address
  width;
- context registration and enable state;
- interrupt status, mask, acknowledge, coalescing threshold, and sequence;
- fault cause and faulting context/address where safe;
- reset request, reset completion, and device epoch;
- progress counters for driver admissions, hardware-SQ publications, device
  acceptances, completions produced, stalls, faults, interrupts, and drops
  (drops must remain zero for admitted work).

Only the trusted driver maps configuration registers. A user process sees
validated ioctls or another stable UAPI plus mapped queue memory where safe.
Reserved register bits are written with documented values, and register access
uses the platform's required width and ordering.

## Submission and completion

A prepared user request is not admitted or device-owned merely because it
entered local staging, a copied UAPI batch, or a future user-submission queue.
Driver admission occurs only after the driver validates the trusted copy,
assigns the authoritative operation identity, and reserves operation, buffer,
hardware-completion, and terminal user-delivery capacity. An accepted UAPI
receipt means driver-admitted. From that point, the trusted operation ledger
owes the process one terminal delivery disposition even if reset prevents the
request from ever reaching hardware.

A request becomes device-owned after its fully initialized trusted descriptor
is published to the hardware SQ. Neither the driver nor the client may alter
that slot or its referenced input buffers until the service contract permits
reuse. Device acceptance is a still later boundary: version zero defines it as
hardware-SQ consumption, while a future transport may negotiate another
explicit handshake. Hardware must produce one terminal completion for every
device-accepted request or participate in a reset protocol that fails it
explicitly. A service error completion is a terminal result and never
retroactively retracts device acceptance.

A hardware completion is authoritative even if its interrupt is coalesced or
duplicated. The driver drains until the hardware CQ is empty or its bounded
budget expires. If work remains after the budget, deferred processing
reschedules itself before unmasking or sleeping. After validation, a user
delivery record is separately authoritative for the runtime. Durable state
survives a notification failure, but interrupt liveness still depends on the
platform's declared level or retrigger guarantee.

Out-of-order completion is permitted. FIFO-only implementations advertise a
feature but clients still correlate by operation ID rather than assuming ring
position.

## Backpressure and credits

Process-local staging and the copied-batch limit bound prepared demand; an
optional mapped user-submission queue has its own credits. Hardware-SQ slots
bound driver-to-device admission. Hardware-CQ slots bound device results, and
user-delivery slots or retained-command objects bound delivery to the process.
An accelerator operation may be driver-admitted only if the trusted path has
reserved enough end-to-end capacity to retain its result without overwriting
either an unread hardware completion or an unread user result. Bounded internal
operation storage may participate in the credit calculation, but unbounded
kernel memory may not.

The client future that finds no local or admission credit registers for a
capacity change and returns pending. Each queue or admission consumer publishes
the relevant capacity transition after progress. Wakes can be coalesced because
the producer rechecks actual space. A process that stops draining user delivery
loses new admission before it can exhaust another context's reserved progress.

Backpressure through an accelerator chain must be end to end. A downstream
full queue deasserts ready, which stops the upstream producer. Cycles are
forbidden in the initial service graph because bounded queues in a cycle can
deadlock without an explicit credit proof or drain escape.

## Accelerator binding and topology

“Core substrate bound to accelerator functions” is represented as topology and
capability, not initially as permanent core reservation. Every accelerator
instance reports its service class and attachment domain. Policy can prefer a
CPU or memory domain with lower measured access cost, and strict reachability
constraints can forbid invalid combinations.

A task awaiting an accelerator releases its CPU. When the result arrives, it
can be scheduled on an eligible core; it is not required to resume on the core
that submitted the request unless its future is core-local.

If experiments show that one CPU must remain as an accelerator service core to
drain queues or handle interrupts, that is modeled as reserved progress
capacity and compared against deferred or distributed draining. It is not
smuggled into the design as an unmeasured binding.

## Reset and recovery

Reset has a larger semantic scope than zeroing hardware registers.

1. The trusted layer prevents new submissions and marks the context or device
   quiescing.
2. Notifications are masked while status remains readable.
3. Hardware stops fetching new descriptors and reaches a defined boundary for
   in-flight memory access.
4. The driver waits for quiescence or escalates to a documented larger reset.
5. Driver-admitted operations receive completion, cancellation, or reset
   failure in their operation table; device-accepted requests are reconciled
   against hardware completion/reset accounting.
6. Registered buffers remain pinned until hardware can no longer access them.
7. Queue, context, and device epochs advance.
8. Ring counters and service state are reinitialized, feature negotiation is
   repeated, notification is armed, and clients may submit again.

A late descriptor or interrupt from the old epoch is ignored and counted. A
KVS hardware reset also defines whether stored entries disappear; version zero
uses volatile service state and reports the reset epoch.

## Service implementation progression

### Echo/delay

The service returns the request payload and ID, optionally after a configured
logical or cycle delay. It supports deterministic error injection. It is used
to validate queue width adaptation, batching, completion order, interrupt
coalescing, saturation, and reset.

### KVS

The software model implements the full version-zero contract. The first RTL
subset uses bounded BRAM, fixed maximum key/value sizes, deterministic
collision handling, and explicit `Unsupported` or `NoSpace` results. It is
differentially tested against the model.

### Arena allocation

The software model manages registered arenas and returns handles. The first RTL
subset may select free extents or size classes but does not install process
page-table entries or return unchecked virtual pointers. Trusted software maps
or interprets the returned region.

The service only advances from model to RTL when the earlier implementation
passes the same conformance vectors and there is a stated research question
about its hardware implementation.

## Alternative non-coherent transport

If Cohort is unavailable or a future board exposes conventional DMA, the
transport can use pinned/registered memory and explicit cache synchronization.
Its descriptor semantics stay the same, but the backend must define:

- device-visible address formation;
- ownership and direction of each buffer;
- descriptor and producer-control clean/synchronization before device read;
- producer-control invalidation before observing a device-written tail and
  descriptor invalidation before CPU payload read;
- consumer-head clean/synchronization before the device may reuse a slot;
- IOMMU mapping and teardown;
- doorbell ordering after descriptor publication;
- and completion ordering before interrupt/status observation.

The existence of a coherent Cohort path does not justify omitting these rules
from a DMA backend. Conversely, the portable client should not flush caches
itself when the coherent backend guarantees visibility.

## Acceptance properties

The substrate is not correct unless:

- every driver-admitted operation has one terminal user disposition or an
  explicitly authorized orphan outcome, and every device-accepted request has
  one terminal hardware completion or reset resolution;
- no unread completion is overwritten;
- no device access escapes its registered context;
- reset and process death cannot reuse memory prematurely;
- queue-full state eventually wakes an eligible producer when capacity returns;
- duplicate or coalesced interrupts and an edge suppressed before the final
  recheck do not alter queue semantics, while a permanently failed delivery
  path preserves data and is reported as a liveness failure;
- software and RTL services agree on every conformance vector;
- finite service graphs either are acyclic or include a reviewed credit proof;
- and traces correlate CPU task, operation, queue, interrupt, and service
  execution without relying on wall-clock coincidence.
