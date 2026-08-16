# Memory, isolation, and coherence

## Why memory is the hard boundary

A queue algorithm can be correct in ordinary Rust and still fail when a device
reads a stale cache line, an MMU translates a reused page, or a process exits
while hardware is using its buffer. Memory design therefore covers four
separate questions:

1. What object is named by the ABI?
2. Which protection domain owns it?
3. How is its address translated for the consumer?
4. What ordering and cache actions make its contents visible?

No transport is described merely as “shared memory” without answering all
four.

## Pointer-free cross-boundary ABI

Version-zero request and completion descriptors contain fixed-width integers
and opaque handles. They contain no Rust references, slices, `usize`, trait
objects, function pointers, or unchecked virtual addresses.

A buffer reference is described by:

- a buffer handle containing a slot and generation;
- an offset from the registered buffer base;
- a length;
- an access direction such as device-read, device-write, or bidirectional;
- and optional alignment or service-specific constraints.

The trusted layer validates `offset + length` with checked arithmetic and
confirms ownership, generation, direction, and lifetime before constructing a
device mapping or a Rust slice. Hardware-provided values are untrusted until
the same checks pass on completion.

## Buffer registration

Registration turns process memory or a trusted arena into a device-accessible
object.

The request identifies a virtual range and intended directions. The driver
checks page alignment and limits, pins or otherwise stabilizes the pages,
creates the coherent/IOMMU/device mapping, allocates a generation-tagged handle,
and records the owner context. It returns only the handle and capabilities to
the process.

Every in-flight operation increments a reference to each buffer it uses.
The ordinary version-zero unregister operation succeeds only after the runtime
has stopped new references and all operations and asynchronous service
references have retired. Otherwise it returns `EBUSY` without changing the
registration. On success the driver removes the mapping, releases pages, and
increments the generation before slot reuse. Forced context teardown separately
marks objects closing, rejects new operations, and performs asynchronous
quiescence before release. A future “mark closing and notify” unregister feature
would need an explicit control-completion contract rather than changing the
version-zero ioctl silently.

User `munmap`, thread exit, or `SIGKILL` cannot be trusted to perform this
sequence. The per-open driver context owns the cleanup path.

## Coherent Cohort path

Cohort integrates its memory transaction engine with OpenPiton's coherent
P-Mesh. It interprets software queue positions, receives coherence
invalidations, and performs coherent memory operations. Its ISA-compatible MMU
can translate process virtual addresses and walk page tables. The published
driver registers an MMU notifier for TLB invalidation and handles device page
fault interrupts.

Using this path requires the project to establish, for the pinned hardware and
kernel revision:

- the supported RISC-V page-table format and address-space root register;
- whether queues and data buffers may fault or must be resident;
- how device TLB entries are tagged by process/context;
- what invalidation range/granularity the driver provides;
- how a faulting request is stalled, resumed, cancelled, or reset;
- whether page-table changes can race queue teardown;
- and what memory-ordering operations the device endpoint performs before
  publishing its position.

The first safe integration may pin all queue and data pages and treat a device
page fault as a test failure, even if the Cohort engine can theoretically
resolve demand faults. Transparent faults are introduced only after invalidation
and teardown tests are reliable.

Coherence does not replace Rust atomics. It can ensure agents observe the same
cache lines; acquire/release publication defines when the descriptor contents
become logically available.

## Non-coherent or DMA path

A non-coherent device sees device addresses rather than ordinary process
pointers. The driver maps registered pages through the available DMA/IOMMU
mechanism and performs the platform's synchronization operations.

Before the device reads a submission, the CPU initializes the descriptor,
cleans or synchronizes the descriptor range, release-publishes the new tail,
then cleans or synchronizes the producer control line containing that tail. A
DMA/MMIO write barrier orders both memory publications before a doorbell. If the
device writes the consumer head, the CPU invalidates or synchronizes that
control line before loading it to decide that a slot can be reused.

The reverse path is equally explicit. Before the CPU decides whether a
device-produced completion exists, it invalidates or synchronizes the producer
control line and then acquire-loads the tail. After observing a new tail, it
invalidates or synchronizes the corresponding descriptor range before reading
the result. Once all result reads finish, it release-stores the new head and
cleans or synchronizes the consumer control line before notifying the device of
capacity.

An alternative backend can place all queue control and descriptor memory in a
region coherent with both endpoints or in appropriately uncached mappings. It
must state that choice and the supported atomic access widths. Rust
acquire/release operations alone order CPU accesses; they neither invalidate a
stale device-written cache line nor clean a newly stored tail on a
non-coherent path.

Exact Linux DMA APIs and direction flags belong in the platform adapter. A
freestanding kernel must implement equivalent cache and IOMMU semantics rather
than using a generic `fence` as a substitute. The platform contract records
whether the soft core caches, interconnect, and accelerator master are actually
coherent.

## Queue metadata placement

Producer- and consumer-written positions occupy separate cache-line-sized
regions according to the negotiated platform value. This reduces false sharing
and makes ownership auditable. Immutable header fields are finalized before a
queue is enabled. Descriptor slots follow a fixed stride and alignment.

The queue header and descriptors remain mapped for the entire queue epoch.
Changing capacity, element size, or base requires disabling and recreating the
queue; live mutation would let consumer and producer interpret the same bytes
differently.

Counters use naturally aligned widths supported atomically by the CPU and the
hardware endpoint. If the endpoint cannot perform the chosen atomic access, the
ABI must use a different publication mechanism rather than hope that aligned
loads are atomic.

## Process isolation

Every trusted object records its owning process-instance or kernel-context
generation. Access checks compare the current file/context identity rather than
only a PID supplied in a descriptor.

The driver enforces quotas for contexts, queue pages, registered bytes,
outstanding operations, service allocations, and interrupt rate. Configuration
MMIO and physical addresses are not mapped to ordinary users. Shared user
memory is considered mutable and malicious; immutable registration fields are
copied to trusted storage or protected by a protocol that makes their mutation
detectable.

Inter-process queues can be supported later by creating an explicit shared
context whose participants and directions are authorized. They are not
obtained by passing one process's raw queue pointer to another.

## Kernel access to user memory

The kernel does not retain an unchecked user reference across a scheduling
point. It copies small descriptors through the kernel's safe user-copy
mechanism or pins and maps registered pages under an object whose lifetime
survives the operation.

A Rust kernel wrapper must encode these lifetimes in owned driver objects; Rust
types do not make a raw pointer safe after process exit. Faultable user access
is performed only in a context where faults and sleeping are permitted.

## Arena allocation service

An asynchronous allocation service operates over a pre-registered arena. An
allocation completion returns an `AllocationHandle` with owner, slot,
generation, arena, offset, usable length, and alignment. It does not return a
universal virtual address.

Trusted software validates the range and creates a process-local mapping or
safe view. An operation that references an allocation holds a reference so
`free` cannot recycle it while the device is still using it. `free` marks the
handle closing and completes only after those references are gone, unless the
API explicitly exposes deferred reclamation.

The allocator defines:

- whether newly allocated bytes are zeroed;
- whether freed bytes are scrubbed before another owner receives them;
- per-owner byte/object quotas;
- maximum size and alignment;
- fragmentation and `NoSpace` behavior;
- deterministic rejection of invalid, stale, cross-owner, or double frees;
- and reset/process-death reclamation.

Rust's synchronous `GlobalAlloc` and ordinary `malloc` cannot await a queue.
The first API is an explicit async buffer/arena service. A later synchronous
cache can draw from previously acquired arena blocks, but it is a separate
layer and must not recursively depend on the executor allocation path.

## Page-fault handling

Completion notification and translation faults are different causes. The
public Cohort Genesys 2 interrupt evidence indicates a page-fault source, not a
queue-completion source. A shared PLIC line can multiplex them only if a status
register records both causes until acknowledged.

For a device fault, the top half records context, address, access type, and
hardware request state, then masks or acknowledges according to the device
contract. Deferred code validates that the context still exists, resolves or
fails the mapping, flushes the appropriate device TLB state, and resumes the
specific fault. A fault on a dead or resetting context becomes a terminal
request error or reset.

Nested faults, repeated faults on the same request, fault storms, invalid page
tables, and process exit during resolution are explicit tests. Device fault
handling may never accept a mapping solely because user memory now happens to
occupy the same virtual address.

## TLB and context epochs

Every device address-space selection is paired with a context generation.
Before a slot is reused for another process, hardware is quiesced, its TLB is
invalidated, prior page-table walks are complete, and the new epoch is
installed. A delayed request carrying the old epoch is rejected.

If hardware lacks context tags, only one address space can be active per engine
or every switch requires a full flush and quiescence. This cost becomes a
scheduler/service-routing input rather than an undocumented race.

## Memory pressure and reclaim

Pinned pages reduce memory available to the kernel and can deadlock reclaim if
unbounded. Registration has per-context and system limits. Long-lived queues
use a small fixed allocation; large values use bounded registered arenas rather
than pinning arbitrary memory per request.

Reclaim and completion work receive reserved progress in the scheduler. A user
cannot consume all operation slots and then prevent the kernel work required
to release them from running.

## Unsafe Rust boundary

Unsafe code is concentrated in:

- construction of typed views over shared/device memory;
- MMIO volatile access and fences;
- creation of raw wakers;
- FFI and kernel UAPI conversion;
- pinned intrusive task storage;
- and target-specific context switching in a custom kernel.

Every unsafe block states the alignment, initialization, aliasing, lifetime,
concurrency, and device-ordering invariants it relies on. Safe constructors
validate headers before returning typed endpoints. Producer and consumer
capabilities are non-clonable unless a wrapper adds deliberate serialization.

Host tests use Miri for language-level undefined behavior, sanitizers for FFI
and concurrent model backends, and a concurrency model for atomic ordering.
These tools cannot prove device coherence, so RTL assertions and physical
stress remain necessary.

## Teardown order

For each context, teardown proceeds in this order:

1. Reject new operations and stop publishing descriptors.
2. Revoke or park workers that can touch the context.
3. Mask new device notifications while retaining fault visibility.
4. Ask hardware to quiesce and establish whether each device-accepted request
   has a published completion or requires a scoped-reset outcome; do not yet
   terminalize its driver operation.
5. Drain and classify all remaining completions, then arbitrate exactly one
   terminal disposition for every driver-admitted operation.
6. Ensure no DMA, coherent request, or page-table walk remains.
7. Invalidate device translations and context epoch.
8. Remove queue and buffer mappings.
9. Release pinned pages and service allocations.
10. Recycle IDs with incremented generations.

Changing this order requires a proof that memory cannot be accessed after
release. “The process is gone” is not such a proof.
