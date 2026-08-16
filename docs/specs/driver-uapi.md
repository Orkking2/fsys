# Linux driver UAPI specification

## Status and architectural decision

This document defines the provisional version-zero Linux user/kernel interface
for `fsys`. It is concrete enough to implement in a fake device, KUnit,
kselftest, and the Rust runtime, but numeric ioctl values and final structure
sizes are assigned only when the UAPI header and independent layout tests are
added.

Version zero makes one deliberate trust-boundary decision:

1. The hardware completion queue has the device as its only producer.
2. A trusted, serialized driver deferred-completion worker is its only consumer.
3. That worker acquires each hardware completion, validates its identity and
   result, performs required memory visibility work, and commits exactly one
   trusted terminal operation state.
4. Only after terminalization does the driver publish a new, sanitized record
   to a distinct per-open user-delivery SPSC queue.
5. The driver is the sole producer of the user-delivery queue and the owning
   runtime is its sole logical consumer; the driver performs the physical,
   authoritative head commit for that consumer.
6. User space never advances, maps, or otherwise controls the hardware
   completion queue head in version zero.

The user-delivery queue is not an alias of the hardware completion queue. It has
its own header, slots, head, tail, event sequence, capacity credits, queue ID,
and epoch. This extra hop is accepted in version zero because it gives the
trusted layer one unambiguous place to validate hardware output, arbitrate
completion against cancellation/reset/exit, retire buffer references, contain a
malformed device response, and enforce per-context backpressure.

An eventual `io_uring` `uring_cmd` path may complete a command directly after
the same trusted terminalization step. It is an alternate user-delivery
mechanism, not permission for user space to consume the hardware completion
queue. `uring_cmd` is not a version-zero requirement.

This specification refines the generic [queue ABI](queue-abi.md),
[interrupt and idle specification](interrupt-and-idle.md),
[execution model](../architecture/execution-model.md), and
[memory/isolation contract](../architecture/memory-isolation-and-coherence.md).
Where the generic queue document calls something a “completion consumer,” the
version-zero Linux hardware-completion consumer is the driver deferred worker,
not the Rust runtime.

## Goals and non-goals

The UAPI must provide a stable, pointer-free operation protocol; isolate one
untrusted process context from another; make all queue ownership auditable;
integrate with ordinary blocking and nonblocking Linux event loops; preserve
completion and resource accounting across process death; support both copied
and mapped user delivery; and leave a compatible path toward `uring_cmd` after
the basic driver is proven.

Version zero does not expose configuration MMIO, physical addresses, the
hardware submission queue, or the hardware completion queue to ordinary user
space. It does not let a kernel thread poll a user `Future`, does not use a user
pointer as a request identity, does not make a passed context fd an unrestricted
cross-process sharing primitive, and does not promise transparent demand faults
for device-accessed user pages. The first safe implementation may require all
queue and data pages to remain resident.

The UAPI describes asynchronous accelerator operations, not CPU scheduling
leases. The broker/control protocol for nOS-V-like core delegation is separate.
A common process-instance identity and trace vocabulary may correlate them, but
an accelerator context fd does not grant a CPU.

## Queue and endpoint registry

Every queue mentioned by this document has a unique name and fixed endpoint
ownership for one epoch. “Worker” below is a logical serialized role. The
implementation may schedule successive invocations on different CPUs, but two
invocations may not concurrently act as one SPSC endpoint.

| Queue | Scope | Sole producer | Sole consumer | User mapping in v0 |
| --- | --- | --- | --- | --- |
| Runtime Local Submission Staging Queue (`LSSQ`) | one runtime process | process-local future pollers through an MPSC implementation | one runtime submission owner | private user memory; not UAPI |
| Hardware Submission Queue (`HSQ`) | one device queue or hardware context | one trusted driver submission worker | the selected device/accelerator request endpoint | never mapped to user space |
| Hardware Completion Queue (`HCQ`) | one device queue or hardware context | the selected device/accelerator completion endpoint | one trusted driver deferred-completion worker | never mapped to user space |
| User Delivery Queue (`UDQ`) | one context open-file description | one trusted driver delivery producer, normally the deferred-completion worker | one owning runtime logical consumer; the driver performs every physical authoritative-head commit | copied through `read` or mapped with split permissions |
| Future User Submission Queue (`USQ`) | one context if a later feature is negotiated | one owning runtime submission producer | one trusted driver admission consumer | not enabled by the mandatory v0 path |

The `LSSQ` is named here only to make the many-futures-to-one-submitter boundary
clear. Its layout and synchronization are runtime-internal. It does not share
indices or slots with the `HSQ`.

For the `UDQ`, logical consumption and physical head ownership are intentionally
separate. In copied mode, `read` copies records and the driver advances the
authoritative head on the runtime's behalf. In mapped mode, the runtime writes a
proposed head, and the driver validates and commits it. User space never writes
the authoritative `UDQ` head in either mode.

The mandatory version-zero submission path uses an ioctl that copies a batch
into trusted kernel memory. Consequently, no `USQ` exists in a basic context.
The driver admission path serializes valid operations and is the sole `HSQ`
producer. A future mapped `USQ` feature would still terminate at the driver: the
driver would acquire and copy each untrusted `USQ` entry, validate it, allocate
an authoritative operation ID and all credits, and only then publish a separate
trusted `HSQ` descriptor. Direct user production into the `HSQ` is not part of
version zero.

The driver may multiplex several per-open contexts onto one physical `HSQ` and
`HCQ`. In that case, the trusted submission worker remains the one logical
`HSQ` producer, the trusted completion worker remains the one logical `HCQ`
consumer, and context selection is carried by driver-installed hardware state
and generational IDs. Per-context locks do not turn one physical SPSC queue into
several producers or consumers.

Linux's internal io_uring submission and completion queues are not any of the
five queues above. If `uring_cmd` is added, io_uring supplies a separately owned
kernel/user command lifecycle around an `fsys` operation.

## Trusted objects and identity

The driver owns the authoritative forms of these identities:

- device ID and device generation;
- context slot and context generation;
- process-instance/owner identity;
- `HSQ` and `HCQ` IDs and epochs;
- `UDQ` ID and epoch;
- operation slot and operation generation;
- registered-buffer slot and generation;
- service ID, service version, and service-instance epoch;
- and allocation or namespace capabilities returned by a service.

Numeric slot reuse is normal. Equality always includes the relevant generation
and parent context. The driver never authorizes an operation using a PID, user
tag, queue index, or buffer slot alone.

Every submission carries a runtime-chosen client token and an opaque user tag.
The client token is unique among live or not-yet-delivered submissions in one
context and lets a caller reconcile a driver-admitted batch if copying submission
receipts back to user space fails. The driver-assigned operation ID is the
authoritative cancellation, trace, and hardware-completion identity. The user
tag is echoed for application convenience but is never dereferenced, used as a
kernel address, or treated as unique.

The driver keeps an admission ledger from live client token to descriptor
digest, operation ID, and state. Repeating the same token with an identical
request returns the existing admission result rather than submitting a second
operation. Reusing a live token with different contents is rejected. Once its
delivery has been consumed and the retention window ends, reuse follows the
documented runtime token-generation rule.

The client token exists only for UAPI admission reconciliation. It is distinct
from the driver-assigned operation ID, the opaque user tag, and any optional
service-level idempotency key carried in validated service arguments. A future
KVS deduplication feature scopes that separate key by namespace and
service-instance epoch; the driver does not let a caller choose or reuse an
authoritative operation ID to request deduplication.

Hardware receives the driver-generated context/operation generations. A
completion containing an old or unknown identity is never passed through as an
ordinary user result. If the driver can safely identify the affected operation,
it synthesizes a terminal hardware/protocol error for that operation. If it
cannot establish the scope safely, it fails or resets the smallest context the
hardware can isolate.

## Control node and context file descriptor

The platform exposes one factory/control character device per physical `fsys`
device or a control node capable of enumerating devices. Opening the factory
does not map queues or create a device address space. It permits capability
query and context creation subject to the device-node permissions, LSM policy,
namespace policy, and resource quotas.

`FSYS_IOC_CREATE_CONTEXT` creates a new kernel context and returns a new context
file descriptor. The returned descriptor has close-on-exec set. It refers to a
new open-file description with its own context generation, owner `mm`, captured
credentials, queue setup, operation table, registered-buffer table, waitqueue,
credits, error state, and statistics. The factory fd can be closed immediately
afterward.

The context fd is the authority on every context ioctl, data submission, read,
poll, and mapping operation. User-supplied context IDs are diagnostic
cross-checks, not lookup authority. An ioctl on context A cannot name a buffer,
operation, or queue belonging to context B merely by guessing its numeric ID.

A context moves through these logical states:

1. `New`: identity exists, but queues and address-translation state are not
   enabled.
2. `Configured`: versions, delivery mode, limits, and queue memory have been
   chosen and mappings may be established.
3. `Active`: submissions can be admitted and hardware can access registered
   resources.
4. `Quiescing`: new admission is closed while driver-admitted work and any
   device-accepted requests are completed, failed, or reset.
5. `Resetting`: hardware access is stopped at the defined boundary, operations
   are terminalized, and epochs advance.
6. `Dead`: no new operation or mapping is allowed; remaining user deliveries
   may be read according to the close rule, after which reads return end of
   file and poll reports hangup.

Transitions are serialized in the driver. Queue and operation fast paths check
the state and generation after acquiring the reference that protects them from
teardown.

## UAPI representation and versioning

The Linux UAPI and the device queue protocol have separate version numbers. A
driver can keep the same Linux ABI while supporting a newer hardware service,
and a hardware bitstream can remain fixed while the Linux UAPI adds an optional
query structure. Run manifests record both.

All UAPI structures use Linux fixed-width integer types and explicit alignment.
They contain no native pointer-sized integers, Rust types, C `long`, implicit
padding with unspecified contents, bitfields, kernel pointers, or process-local
function pointers. A user address needed for buffer registration is represented
as an explicitly aligned 64-bit integer and converted through the kernel's
checked user-address path. The 32-bit compatibility layout is identical or has
an explicit compat implementation and conformance test.

Every extensible structure begins with `size`, UAPI major/minor, and flags.
Reserved fields and unknown input tail bytes must be zero. The driver copies
only through established bounded user-copy helpers, zero-initializes its kernel
structure, accepts a shorter structure only when all omitted fields have
defined zero defaults, and rejects an unknown mandatory flag. Increasing a
structure size under an existing ioctl adds only optional zero-default fields.
An incompatible meaning receives a new ioctl or UAPI major.

Ioctl command numbers, directions, and encoded base sizes become permanent once
released. They are never reused. The initial implementation publishes one C
UAPI header, generated or independently verified Rust bindings, layout tests on
32- and 64-bit hosts, and byte-level golden encodings.

Feature negotiation is explicit. The factory reports supported UAPI ranges,
devices, services, delivery modes, queue limits, buffer modes, notification
modes, and reset scopes. Context creation requests a UAPI major plus an
acceptable minor range and required/optional feature masks. Creation fails if
any required feature is unavailable. The resulting immutable negotiated set is
returned by context information and included in traces.

## Control-plane operations

The symbolic ioctl names below define roles. Final names and numeric values are
fixed with the first public header.

### Factory operations

`FSYS_IOC_QUERY_DRIVER` reports the driver/UAPI version range, build identity,
maximum structure sizes, and global feature bits without creating a context.

`FSYS_IOC_ENUM_DEVICE` returns one device's stable boot-instance identity,
hardware protocol range, service capabilities, online/reset state, topology
hints, queue and registration maxima, and isolation limitations. Enumeration
does not expose physical addresses or configuration-register contents.

`FSYS_IOC_CREATE_CONTEXT` requests a device, UAPI range, services, delivery
mode, desired maximum in-flight operations, `UDQ` capacity, notification mode,
and quota hints. It returns the context fd and negotiated immutable values. The
driver can lower requested limits but cannot silently omit a required feature.

### Context query and setup

`FSYS_IOC_GET_CONTEXT_INFO` reports context/device generations, state,
negotiated versions/features, queue identities/epochs, limits, owner policy,
delivery mode, and reset scope. It does not return kernel or physical addresses.

`FSYS_IOC_GET_MMAP_LAYOUT` returns versioned mapping-region tokens, exact page
lengths, required protections, queue stride/capacity, and an overall layout
generation. The returned tokens are opaque `mmap` selectors, not physical page
frame numbers.

`FSYS_IOC_ENABLE_CONTEXT` performs the final queue/device negotiation and
changes a correctly configured context to `Active`. Enabling is all-or-nothing.
If it fails, no hardware endpoint retains a pointer to partially configured
memory.

### Buffer operations

`FSYS_IOC_REGISTER_BUFFER` validates a user virtual range, length, access
directions, flags, alignment, ownership, and quotas. It stabilizes the pages,
creates the required coherent or DMA/device mapping, installs trusted bounds,
and returns a generation-tagged buffer handle plus actual capabilities. It does
not return a physical address.

`FSYS_IOC_UNREGISTER_BUFFER` succeeds only when no operation can still cause
device access and no asynchronous free/reference transition owns the object.
The basic version-zero call returns `EBUSY` without partially destroying a live
registration. Orderly runtimes stop new references, wait for terminal
operations, and retry. Forced context teardown owns the asynchronous quiesce and
release path, so process death does not depend on this ioctl.

A later feature may add “mark closing and notify when released,” but it requires
a distinct control completion and does not change the meaning of the basic
operation.

### Delivery consumption and notification

`FSYS_IOC_CONSUME_AND_ARM` is used by mapped-delivery mode. It reports the
consumer head and observed delivery sequence, asks the driver to validate and
account newly consumed `UDQ` entries, and optionally arms one-shot notification
for delivery and/or submission capacity. It is described in detail under the
re-arm protocol.

Copied `read` mode advances the trusted consumer position inside `read`, so it
does not need a separate consume call. It may use `FSYS_IOC_ARM` with an
observed sequence when explicit one-shot wake suppression is negotiated.

### Cancellation, orphaning, reset, and diagnostics

`FSYS_IOC_CANCEL_OPERATION` requests a negotiated device/service cancellation
for a driver-assigned operation ID. The ioctl reports whether the request was
issued, unsupported, already terminal, or unknown. It does not report the
operation's terminal outcome; the ordinary delivery path does that exactly
once.

Version zero guarantees cancellation of user interest, not hardware execution.
`FSYS_IOC_ORPHAN_OPERATION` tells the driver that no user future wants the
result. If the result is not already committed to the `UDQ`, the driver retains
the hardware operation and buffers until terminalization, consumes its reserved
delivery credit internally, and suppresses the user record. If delivery was
already published, orphaning is too late and the runtime must drain the record.
This operation is idempotent.

`FSYS_IOC_SHUTDOWN_CONTEXT` is the named orderly-teardown trigger. It
atomically stops new admission, begins the ordered quiesce/drain sequence, and
is idempotent. The request declares whether already published user deliveries
will be drained by the owner or converted to authorized orphan accounting, and
the driver may reject an unsafe combination. It returns completed or
in-progress state; a live owner may keep the fd only to drain/query shutdown
until the context reaches `Dead`. Reset is not an alias for shutdown because a
successful reset can return the same context to `Active`.

`FSYS_IOC_RESET_CONTEXT` begins an authorized context reset. It can return after
reset completes or return an in-progress result according to an explicit flag
and timeout policy. Reset success is reported only after hardware access has
quiesced, all driver-admitted operations have one terminal user disposition,
all device-accepted requests have a hardware completion or scoped-reset outcome,
translations and epochs have advanced, and queues are safe to reinitialize.

`FSYS_IOC_GET_STATS` returns an epoch-tagged, self-sized snapshot of admission,
queue, completion, error, interrupt, buffer, reset, stale-record, and trace-drop
counters. Statistics are diagnostic and never replace queue state.

`FSYS_IOC_GET_FATAL_INFO` returns the first fatal context/device reason, affected
epochs, and privacy-safe fault metadata after poll reports `POLLERR`. Reading
diagnostics does not acknowledge an operation completion or make a dead context
active.

## Submission data plane

### Mandatory copied batch path

`FSYS_IOC_SUBMIT_BATCH` is the mandatory version-zero submission mechanism even
though it is encoded as an ioctl. It accepts a bounded array of fixed-size user
submission records and a same-length receipt area. A batch limit prevents
unbounded allocation or monopolization inside one syscall.

A user submission record contains the client token, opaque user tag, service
and service version, opcode, flags, inline arguments, and compact registered
buffer references. It does not contain an authoritative context ID, hardware
queue pointer, device virtual address, or driver operation ID.

For each element, the driver:

1. Copies the complete record into trusted memory and never rereads mutable user
   fields for execution.
2. Checks version, reserved bytes, opcode, flags, sizes, checked range
   arithmetic, buffer generations, ownership, access direction, service
   capability, context state, and client-token admission state.
3. Reserves an operation slot, one eventual user-delivery disposition, required
   buffer/service references, trusted staging, and the hardware completion
   credit required before device acceptance.
4. Assigns the authoritative operation ID and constructs a separate `HSQ`
   descriptor solely from the trusted copy and trusted object metadata.
5. Publishes that descriptor through the driver submission worker and records
   whether hardware has reached the defined device-acceptance boundary.
6. Returns a per-element receipt containing client token, operation ID,
   disposition, and any rejection reason.

Rejection before step 3 or rollback before hardware visibility produces no
later delivery. Once an element is reported driver-admitted, exactly one
terminal delivery or an explicitly requested orphan disposition follows. A
full batch may be partially admitted. Receipts distinguish driver-admitted,
duplicate-reconciled, rejected, would-block/not-examined, and structurally
invalid entries so the runtime retries only the correct subset.

A fault while copying the input before side effects rejects the affected batch.
If copying receipts back to user space fails after operations were
driver-admitted, those operations remain driver-admitted. The caller must not
blindly resubmit under new tokens. It drains deliveries, which echo the client
tokens, or repeats an identical token to retrieve the admission result. This
rule closes a common
“syscall succeeded in the kernel but its result was lost” duplication window.

`write` is reserved in the initial UAPI and returns `EOPNOTSUPP`. Defining one
mandatory copied submission path avoids two subtly different admission and
partial-write contracts. It may later become a byte-compatible convenience
only if measurements justify it.

### Runtime serialization

Many user futures may prepare operations concurrently, but the reference Rust
runtime places them in the bounded `LSSQ`. One runtime submission owner batches
them into `FSYS_IOC_SUBMIT_BATCH`. This makes local backpressure and operation
receipt handling explicit. Applications that invoke the ioctl concurrently are
still safe because the driver serializes admission and remains the single
logical `HSQ` producer, but they must coordinate client-token uniqueness and
receipt ownership themselves.

### Future mapped submission

The optional `USQ` is not enabled merely by mapping a writable request ring.
Before it can become a negotiated feature, the design must specify how the
runtime obtains or reconciles authoritative operation IDs, how admission errors
are returned, how client-token duplication is handled, and how the driver
obtains an immutable trusted descriptor when a malicious producer can mutate
shared bytes.

If implemented, the `USQ` has runtime producer and driver admission-consumer
ownership. The driver acquires a published slot, copies it once into trusted
memory, validates every possible copied value, reserves all end-to-end credits,
then advances `USQ` head and separately publishes to the `HSQ`. The driver never
acts later on a pointer into the mutable `USQ`. `USQ` support does not grant
direct `HSQ` access.

## Hardware completion and trusted terminalization

The hard interrupt top half reads persistent cause state, captures any
destructive fault information, masks or acknowledges according to the device
contract, and schedules deferred work. It does not advance `HCQ` head and does
not publish a user result.

One serialized deferred-completion worker owns `HCQ` consumption. For each
acquired hardware completion it:

1. Applies the backend's required synchronization to the device-written `HCQ`
   producer control line before acquire-loading tail.
2. After observing an entry, synchronizes its device-written descriptor range
   and copies the complete entry into trusted storage before releasing the
   hardware slot.
3. Validates device, context, `HCQ` epoch, operation slot/generation, service
   identity, status namespace, returned sizes/handles, and completion flags.
4. Locates the outstanding trusted operation and rejects a duplicate, stale, or
   impossible transition.
5. Performs any separate output-buffer device-to-CPU synchronization before
   treating buffer contents as visible, then arbitrates normal completion
   against cancellation, orphaning, process exit, and reset so exactly one
   terminal state wins.
6. Stores a sanitized terminal record in the trusted operation state, performs
   idempotent resource/reference retirement permitted at terminalization, and
   updates conservation counters.
7. Secures the pre-reserved downstream disposition by publishing the sanitized
   record to the reserved `UDQ` slot, completing the future negotiated
   `uring_cmd`, or committing the defined orphan/reset disposition.
8. Only after step 7 succeeds and every hardware-slot read is finished,
   release-advances `HCQ` head, then applies any non-coherent
   clean/synchronization of the consumer control line and the required barrier
   before a capacity doorbell. Failure to secure the disposition escalates
   without releasing the `HCQ` entry; admission reservations make the normal
   path bounded and non-allocating.

No user-space action is required to make step 8 occur. A user that stops
draining its `UDQ` loses new admission through its own delivery credits, but it
does not own `HCQ` head and cannot directly prevent the driver from draining
hardware completions already owed by device-accepted requests.

If a hardware completion is malformed but names one unambiguous live operation,
the driver terminalizes it with a protocol/hardware-fault status rather than
copying untrusted result fields. If its identity or corruption prevents safe
attribution, the driver records the raw diagnostic in a bounded privileged
trace, resets/fails the smallest isolatable scope, and synthesizes terminal
reset/fault results for every known affected operation. It never scans memory
for a plausible request ID.

## User-delivery record and queue

A `UDQ` record is produced by the driver, not copied verbatim from hardware. It
contains a record size/version, record kind, context ID/generation, `UDQ` epoch,
driver operation ID, client token, opaque user tag, service ID/version,
terminal generic or service status, completion flags, validated scalar results,
actual lengths where applicable, service/device epoch, and zeroed reserved
bytes.

Record kinds include ordinary operation terminal, reset-failed operation, and a
small reserved set of context control events. A control event never impersonates
an operation completion. Unknown status values remain numeric and are not
treated as success.

The `UDQ` capacity is at least the negotiated maximum simultaneously
driver-admitted operations plus a reserved number of context-control records,
unless the driver also declares and accounts a bounded trusted terminal
backlog. The simpler version-zero implementation should avoid a spill backlog:
it reserves one `UDQ` terminal disposition before admitting each request.
Out-of-order hardware completion does not affect the reservation because any
free physical delivery slot can carry the corresponding record.

The driver publishes a complete record and then stores `UDQ` tail with release
ordering. In copied mode, `read` copies a whole record and the driver then
release-advances the physical, authoritative `UDQ` head. In mapped mode, the
runtime acquire-loads tail, reads the record, and release-publishes only a
proposed head. The driver acquire-loads and validates that proposal, then
release-commits its authoritative head before reclaiming the slot and delivery
credit. The proposal alone has no reclamation effect.

The driver treats the user-written mapped head as untrusted. It verifies that
the new value is monotonic relative to the last committed head, does not pass the
published tail, advances by no more than capacity, and belongs to the current
epoch. An invalid head fails the context or mapped-delivery channel; it can
never index arbitrary kernel memory or release unrelated operation state.

## Copied delivery with `read`

Context creation can select copied delivery. In this mode the `UDQ` remains
kernel-owned memory. The driver is its producer, and the context's one logical
user-delivery consumer invokes `read` to have the kernel copy and consume
records on its behalf.

`read` accepts a buffer large enough for one or more complete fixed-stride
records. A length smaller than one record or not representable as whole records
is rejected. A blocking fd waits until at least one record, fatal/close state,
or signal. `O_NONBLOCK` returns `EAGAIN` when no record is ready and the context
is otherwise live.

The driver never returns half a record. It advances `UDQ` head and releases
credits only for records successfully copied to user space. If a later element
in a batch faults, `read` may return the earlier whole records as a short read;
the failed and later records remain queued. If zero records were copied, it
returns `EFAULT` without consuming one.

Concurrent `read` calls are serialized as one logical consumer. They do not
create an MPMC completion queue. The runtime should dedicate one reactor owner
and demultiplex operation IDs to task wakers locally.

After irreversible close, `read` drains already published records and then
returns zero. A fatal-but-still-readable context can report both `POLLIN` and
`POLLERR`; the runtime drains terminal records and queries fatal information.

## Mapped delivery and page permissions

Context creation can instead select mapped delivery. Delivery mode is immutable
for one `UDQ` epoch. Mixing `read` consumption with a mapped consumer is
rejected because it would create two head owners.

`FSYS_IOC_GET_MMAP_LAYOUT` exposes separate page-aligned regions so page-table
permissions match field ownership. The version-zero regions are:

| Region | User protection | Contents and owner |
| --- | --- | --- |
| `UDQ_HEADER` | read-only | immutable negotiated layout, IDs, versions, capacity, stride, and epoch; initialized by driver |
| `UDQ_PRODUCER` | read-only | driver-owned tail, delivery event sequence, and producer diagnostics |
| `UDQ_SLOTS` | read-only | driver-produced sanitized delivery records |
| `UDQ_CONSUMER` | read-write, non-executable | runtime-owned proposed head and consumer diagnostics |

The regions use opaque selector offsets returned by the layout ioctl. An mmap
request with an unknown selector, wrong exact length, writable protection for a
read-only region, executable protection, expansion, remap, or stale layout
generation is rejected. VMAs are non-executable, excluded from core dumps by
default, and not implicitly copied across `fork`.

The kernel retains its own mappings and trusted last-seen positions. Read-only
user page tables prevent ordinary accidental corruption of driver-produced
records, but the security design still validates every consumer-head update and
does not treat user mappings as trusted kernel objects.

The runtime drains until its local head equals an acquire load of tail, publishes
the new proposed head with release ordering, then calls
`FSYS_IOC_CONSUME_AND_ARM` or a consume-only form. The ioctl validates and
commits consumption, releases delivery/operation credits, and wakes submission
waiters if capacity returned. Advancing the mapped word without informing the
driver may delay credit return; it never grants the process extra credit.

The initial implementation should keep queue metadata and slots in
driver-allocated pages. Mapping user-supplied pages as the `UDQ` would make
permission enforcement and lifetime unnecessarily fragile. Configuration MMIO,
`HSQ`, and `HCQ` are never included in the mmap layout.

## Poll readiness and one-shot re-arm

The context fd exposes level state through `poll`, `epoll`, and io_uring poll:

- `POLLIN` means at least one complete `UDQ` record or context control record is
  available through the selected delivery mode.
- `POLLOUT` means the context is active and the driver presently has enough
  operation, delivery, and admission credit to consider at least one minimum
  request. It is advisory; a racing submit can still return would-block.
- `POLLERR` means a fatal context/device/protocol condition is present. It can
  coexist with `POLLIN` while terminal records remain.
- `POLLHUP` means the context is irreversibly dead or its owner address space is
  gone. No new submission can succeed.

Recoverable reset is delivered as explicit terminal/control records and a
temporary submission failure, not as an unexplained permanent hangup. A context
that cannot be re-enabled moves to `Dead` and reports error/hangup.

Readiness is level-derived from trusted state, even when one-shot wake
suppression is negotiated. The driver never clears semantic readiness merely
because it emitted one waitqueue wake. Ordinary level-triggered poll therefore
works without a special arm ioctl; users may also use Linux `EPOLLONESHOT` and
rearm through `epoll_ctl`.

For mapped queues, an optional driver one-shot mode reduces redundant wakeups
and combines consumption with a race-free arm operation. The runtime:

1. Drains all visible `UDQ` records within its fairness budget.
2. Publishes its proposed consumer head.
3. Reads and remembers the driver delivery sequence.
4. Calls `FSYS_IOC_CONSUME_AND_ARM` with context/`UDQ` epoch, head, observed
   sequence, and requested delivery/capacity arm bits.
5. The driver validates and commits head, releases credits, records the arm,
   then rechecks trusted tail, sequence, context state, and capacity under the
   ordering needed by the waitqueue protocol.
6. If readiness already exists or the sequence changed, the ioctl returns an
   “already ready” result and leaves level readiness observable; the runtime
   drains instead of sleeping.
7. Otherwise, the next false-to-true transition increments sequence, emits one
   wake, and clears the corresponding one-shot arm.
8. The runtime registers/waits through poll and, after wake, treats it as a hint
   and rechecks the queue.

The ioctl and poll wait-registration path must close the final check-to-sleep
race. A completion between steps 6 and 8 either makes the fd level-readable or
observes the arm and wakes it. A periodic timeout is a diagnostic and fails a
test if it is the only source of progress.

Hardware interrupt re-arm is separate and remains entirely in the driver as
specified by the interrupt contract. User `CONSUME_AND_ARM` never acknowledges
a PLIC cause or advances `HCQ` head.

## End-to-end credits and no-drop guarantee

No layer may cross driver-admission or device-acceptance boundaries for more
work than every mandatory downstream terminal state can retain. “Admit or
accept now and hope the user drains later” is not a credit protocol.

Before the driver reports that an operation is driver-admitted, it reserves:

- one trusted operation-table slot;
- one eventual `UDQ` record/disposition, or later one live `uring_cmd` delivery
  object;
- all buffer/service object references needed until device access ends;
- bounded driver submission/internal state;
- and one hardware terminal-completion entitlement under the device's `HCQ`
  credit rule.

The device does not consume an `HSQ` request unless it has an `HCQ` slot or
bounded internal response credit reserved for that request. The driver does not
publish an `HSQ` request unless the user-delivery disposition is already
reserved. The runtime does not consider a future submitted until it receives an
driver-admitted or reconciled admission result.

Credits are released at different boundaries. Hardware `HCQ` credit returns
only after the trusted completion worker finishes reading the entry,
terminalizes the operation, secures its pre-reserved downstream disposition,
and advances `HCQ` head. Buffer/device references return after trusted
terminalization and required visibility synchronization, or later if the
service contract retains them. The user-delivery credit and operation slot
return only after copied `read` advances the authoritative `UDQ` head, the
driver validates and commits a mapped proposed head, or a valid orphan/reset
disposition retires them.

If a runtime stops consuming its `UDQ`, its reserved delivery credits exhaust
and new submissions receive would-block. Terminal records for all
driver-admitted operations still fit their reservations, hardware completions
for device-accepted requests retain `HCQ` credit, and the driver can continue
draining the `HCQ`. One stalled context must not consume unbounded kernel memory.
Where hardware has a shared global queue or reset and cannot isolate
head-of-line pressure, the limitation is exposed in device capabilities and
measurements.

Reset does not create unbudgeted records. Each driver-admitted operation already
owns one terminal user disposition, each device-accepted request has hardware
completion or scoped-reset capacity, and context setup reserves control-record
capacity.
If a device produces an impossible extra or duplicate completion, the driver
does not overwrite the `UDQ`; it records a protocol violation and uses the
reserved control/fatal path.

Conservation counters continuously reconcile submitted, rejected,
driver-admitted, device-accepted, hardware-completed, driver-terminal,
user-delivered, orphan-reaped, reset-failed, and currently outstanding
operations. A timeout is not a terminal disposition.

## Buffer registration and memory visibility

A registered buffer belongs to one context generation. Its handle contains a
slot and generation; trusted metadata contains owner, original range, page or
device mapping, length, permitted directions, service constraints, reference
count, and closing state.

Registration uses checked arithmetic for address plus length, enforces page and
device alignment, rejects forbidden VMAs and directions, charges per-context and
system pinned-memory limits, stabilizes pages with the correct long-term policy,
and creates the coherent or DMA/IOMMU mapping required by the qualified
platform. Failure unwinds every partially acquired resource in reverse order.

For the coherent Cohort path, the driver also installs and tears down device
address-space roots, context tags, MMU notifiers, TLB invalidation, and page-fault
state as required by the pinned design. The first version may require resident
pages and turn a device page fault into a terminal fault/reset while the demand
fault protocol is being verified.

Each driver-admitted operation takes references after validating every compact
`handle + offset + length` with checked arithmetic and direction. Hardware never
receives an unchecked user virtual address from a mutable submission. A device
result that returns a length, offset, or allocation handle is validated again
before the driver terminalizes it.

CPU-to-device synchronization of input buffers and the `HSQ` descriptor
completes before tail publication. On a non-coherent mapping, the driver also
cleans/synchronizes the newly stored `HSQ` producer tail and orders those writes
before a doorbell. On completion, it synchronizes the `HCQ` producer control
line before loading tail, synchronizes the descriptor and output buffers before
reading them, and synchronizes the newly published consumer head before
notifying capacity. On a coherent platform these steps may reduce to the
documented acquire/release and device rules; they are not omitted merely
because the memory is mapped in both domains. The exact sequence is the one in
the queue ABI and selected platform contract.

Unregistration and context teardown ensure no DMA, coherent transaction,
device page-table walk, deferred worker, or service reference can touch the
range before unmapping and unpinning it. User `munmap`, `exec`, `SIGKILL`, or fd
passing cannot be relied on to run a Rust destructor.

## Fork, exec, duplication, and fd passing

Version zero binds a context to the creating process address space (`mm`) and
captured owner credentials. Threads sharing that `mm` can use the context.
Ordinary `dup` creates another descriptor for the same open-file description;
it does not create another context, `UDQ`, producer, or consumer. The runtime
must still maintain one logical submission owner and one logical delivery
consumer.

The returned context fd has close-on-exec set. Clearing that flag does not make
the device mapping valid after `exec`: replacing the owner `mm` begins logical
context teardown. Any surviving descriptor refers to a closed/dead context and
reports hangup/terminal errors.

`fork` duplicates file descriptors, but version-zero queue VMAs are marked not
to copy and the child has a different `mm`. Data-plane operations, mappings,
buffer registration, reset, and mutable context ioctls from the child are
rejected. The child may close its inherited descriptor. Its reference must not
prevent teardown when the original owner `mm` exits; the driver's owner-mm
lifetime hook starts quiescence even if foreign or inherited file references
remain.

Passing a context fd through `SCM_RIGHTS`, pidfd APIs, or another descriptor
transfer gives the recipient a reference it may close, but does not authorize
data-plane use in version zero. Mutating/read/mmap operations verify the owner
`mm` and context generation and fail for another process. This deliberate
restriction preserves SPSC endpoint ownership and buffer-address-space
semantics.

A future UAPI may support explicit export/import or a shared context with named
participant roles. It must allocate new endpoint identities, authorize each
credential, define buffer sharing, and prove process-death behavior. It will not
be implemented by silently relaxing the owner-mm check on the existing context.

## Credentials, permissions, and trust model

Device-node permissions and LSM hooks decide who may query and create contexts.
Context creation captures the relevant effective credentials, user namespace,
security label, and resource-accounting identity. Later authorization uses the
context's recorded owner plus current policy; a user cannot gain access by
writing another UID or PID into an ioctl.

Ordinary user contexts are mutually untrusted, including contexts owned by the
same Unix UID. Same-user trust may be an explicitly configured research mode,
but it is not the UAPI safety assumption. Shared KVS namespaces, arenas, or
accelerator chains require driver-issued capabilities and policy checks.

The driver enforces per-context and system quotas for queue pages, registered
and pinned bytes, outstanding operations, service allocations, interrupt/fault
rate, and control-message rate. Exhaustion returns a bounded error or
backpressure and cannot allocate indefinitely in interrupt context.

Users cannot map configuration registers, physical queue pages, device page
tables, `HSQ`, or `HCQ`. Debug access that can violate isolation belongs behind
a privileged, explicitly unsafe development configuration and is disabled in
normal kernels. Trace and fatal records redact other contexts' addresses and
payloads.

Every mapped user page and every submitted descriptor remains untrusted even
when the official Rust runtime created it. Rust types in user space do not make
kernel input safe. Conversely, hardware output is untrusted until the driver
validates and terminalizes it; a coherent accelerator is not automatically a
trusted kernel agent.

## Teardown and close

Ordered teardown begins on `FSYS_IOC_SHUTDOWN_CONTEXT`, release of the final
reference to the context open-file description, release of the bound owner
`mm`, device removal, or an unrecoverable fault. Owner-`mm` release is observed
through the registered MMU-notifier/lifetime hook required by this UAPI; it
therefore starts teardown even when a forked or passed foreign descriptor keeps
the open-file description alive. Process kill reaches the same owner-`mm`
release path. Teardown does not wait for user destructors.

The driver performs these steps in order:

1. Atomically changes the context to `Quiescing` and rejects new admission,
   buffer registration, and queue mapping.
2. Stops or detaches any runtime notification path and wakes blocked syscalls so
   they observe shutdown.
3. Prevents new `HSQ` publication for the context and removes queued but not yet
   hardware-visible trusted submissions.
4. Masks new completion notification as required while retaining persistent
   fault/completion cause information and keeping the trusted drain path alive.
5. Quiesces the hardware context or reaches the documented reset boundary for
   every device-accepted request, establishing whether each has a published
   hardware completion or requires a scoped-reset outcome; this step does not
   terminalize the driver operation.
6. Lets the sole deferred worker drain and classify remaining `HCQ` entries,
   then arbitrates exactly one terminal disposition for every driver-admitted
   operation from the captured normal completion, cancellation/orphan state, or
   reset outcome, without waking destroyed task state.
7. Cancels and flushes interrupt, workqueue, timer, MMU-fault, poll, and future
   uring callbacks that hold context references.
8. Ensures no device transaction, DMA, page-table walk, or service reference can
   access registered memory.
9. Invalidates device translations and advances context, hardware queue,
   service, and delivery epochs as applicable.
10. Invalidates user mappings, releases queue pages, unmaps/unpins buffers,
    reclaims service-owned resources, and releases quotas.
11. Marks the context `Dead`, preserves bounded final diagnostics/counters, and
    recycles numeric slots only with incremented generations.

Published `UDQ` records can be drained during orderly close while their memory
is still valid. On owner-mm death they are accounted and discarded by trusted
teardown rather than copied to a foreign fd holder. Closing one duplicate fd
does not tear down a still-owned context; owner-mm death does even if a child or
recipient retains a duplicate. Linux does not provide a “last descriptor in the
owner mm” release callback, so this contract does not depend on one. If an owner
closes its own descriptors while its `mm` remains alive and a foreign duplicate
keeps the open-file description referenced, resources remain charged to that
owner until explicit shutdown, owner-mm release, or final open-file-description
release; the foreign holder still cannot use the data plane.

No completion worker, interrupt handler, VMA callback, or poll callback may
touch queue memory after step 10. Reference counts protect execution of the
ordered teardown; they do not authorize new operations after step 1.

## Reset behavior

Context reset is recoverable only if the hardware advertises context-scoped
quiesce and the driver can prove memory isolation. A device with only global
reset reports that scope during enumeration, and all affected contexts receive
explicit reset terminal states.

Reset rejects new submissions, preserves existing causes, stops hardware
access, and drains/classifies already-published `HCQ` entries before selecting
terminal outcomes. It then terminalizes every driver-admitted operation exactly
once through its pre-reserved delivery disposition, using the captured hardware
completion or a scoped-reset outcome for each device-accepted request. Only
after accounting does it invalidate remaining old `HSQ`/`HCQ` entries, advance
all affected epochs, reinitialize queues, renegotiate features, and return to
`Active` if every endpoint agrees.

The `UDQ` is not reset by merely zeroing its counters while old user mappings
exist. The driver either delivers all reset outcomes in the existing epoch and
then performs a negotiated mapped-queue epoch transition, or invalidates the
old mapping and requires a fresh layout/mmap setup. Old mapped heads,
notifications, and records are rejected after epoch advance.

A reset timeout or hardware that continues memory access makes the context
fatal. The driver does not unpin memory to make a timeout disappear. Device
removal follows the same safety rule and may retain/quarantine resources until
the kernel can guarantee access stopped.

## Error model

The UAPI distinguishes syscall/control failure from a driver-admitted
asynchronous operation's terminal status.

An ioctl returns a negative errno when its envelope cannot be processed: bad
user pointer, incompatible UAPI, invalid size/reserved fields, wrong fd owner,
invalid state, permission failure, unsupported control operation, or no current
admission credit. A batch also provides per-entry dispositions for elements
whose individual descriptors were examined.

Once an element is driver-admitted, ordinary service errors, invalid service
arguments that are defined as asynchronous validation, cancellation outcome,
hardware fault, and reset outcome arrive exactly once through the selected
delivery mechanism. The driver does not return an ioctl error and silently
discard an already driver-admitted operation.

The initial errno vocabulary includes:

- `EINVAL` for malformed control envelopes and impossible local values;
- `EPROTONOSUPPORT` for incompatible UAPI major/version negotiation;
- `EOPNOTSUPP` for a recognized but unavailable optional operation;
- `EACCES` or `EPERM` for policy and owner violations;
- `EAGAIN` for transient admission/readiness backpressure;
- `EBUSY` for a live buffer, active mapping, or transition that cannot proceed;
- `ESTALE` for a recognized generational handle from an old epoch where safe to
  distinguish;
- `ESHUTDOWN` for quiescing/resetting contexts that admit no new work;
- `ENODEV` for removed or irrecoverably dead devices;
- and `EFAULT` for failed user copies.

Exact errno choices are frozen with kselftest. Applications must not infer
terminal operation success from poll wake or ioctl return alone.

Generic delivery statuses use the queue ABI namespace: success, invalid or
unsupported operation, invalid handle/range/alignment, permission, cancelled or
too late, no capacity, context reset, device fault, and internal protocol error.
Service-specific statuses remain versioned subranges. Unknown numeric statuses
are preserved and surfaced as unknown failures.

## Later `uring_cmd` integration

`uring_cmd` is considered only after copied/mapped `UDQ` delivery, reset, and
process-death semantics pass their gates on the target kernel. It is negotiated
through a feature bit and a new command opcode; older drivers return
`EOPNOTSUPP`.

Each driver-admitted command pins a live io_uring command object as its
user-delivery credit. The driver still copies and validates input, assigns its
own operation ID, publishes through the sole `HSQ` producer, consumes `HCQ`
through the sole trusted deferred worker, validates/terminalizes once, then
completes the specific command. It never stores a user `Waker` in the kernel and
never lets io_uring consume `HCQ` directly.

A request uses exactly one delivery mode. It cannot both publish a `UDQ` record
and complete an `uring_cmd`. Cancellation of the io_uring command follows the
same distinction between dropping user interest, cancelling queued device work,
and aborting executing hardware. If hardware cancellation is unsupported, the
driver retains buffers and the command's internal orphan/reaper state until
completion or reset.

The `uring_cmd` design must separately test ring teardown, task exit, linked
timeout/cancel, io_uring fd passing, registered-buffer interaction, and
completion racing context reset. It is not described as a performance win until
compared against batched submit plus mapped `UDQ` delivery.

## Observability

Every context trace begins with negotiated UAPI, hardware protocol, service
versions, device/context/queue epochs, limits, delivery mode, and credential
policy hash. Hot-path events use generational identities and never depend on a
raw pointer for correlation.

The driver records admission-examined, driver-admitted, admission-reconciled,
and admission-rejected events; each credit reservation/release class; `HSQ`
publication; device acceptance where visible; interrupt cause; deferred drain;
raw-completion validation result; terminal winner; `UDQ` publication and
consumption; poll arm/wake; buffer reference changes; stale identity; reset
stage; and teardown stage. High-volume events can be sampled, but conservation
and high-water counters remain enabled.

Timeout or invariant failure captures bounded `HSQ`, `HCQ`, `UDQ`, operation,
credit, interrupt, mapping, and reset summaries. Ordinary user diagnostics see
only their context and redacted addresses. Privileged raw hardware completion
bytes are retained only in a targeted debug mode.

## Required verification

The complete verification methodology is in
[simulation and verification](../testing/simulation-and-verification.md). The
UAPI adds the following mandatory cases.

### Layout and compatibility

Tests compare C and Rust structure size, alignment, offsets, ioctl numbers, and
golden byte encodings on 32- and 64-bit builds. They cover the minimum accepted
size, known larger size with zero tail, unknown nonzero tail, every flag bit,
minor-version fallback, major mismatch, and compatibility ioctl path.

### Queue ownership and mapping

Tests prove that user space cannot map `HSQ` or `HCQ` at all; cannot map
`UDQ_HEADER`, `UDQ_PRODUCER`, or `UDQ_SLOTS` writable; cannot make any queue
mapping executable; and receives read-write permission only for the mapped
`UDQ_CONSUMER` proposed-head page. They reject stale, partial, wrong-selector,
wrong-length, and fork-copied layouts. They attempt a second mapped/read
consumer, malicious proposed-head leaps and rollback, epoch mismatch, and
concurrent consumption notification. An invalid proposed head cannot release
an operation or address outside the queue.

An instrumented fake device asserts one logical `HSQ` producer and one logical
`HCQ` consumer. The hard-IRQ path is tested to ensure it never advances `HCQ`
head. Deliberately invoking two deferred drains must serialize or make one a
no-op.

### Submission and receipts

Tests cover single and partial batches, every validation error, zero and maximum
sizes, duplicate identical client token, conflicting token reuse, receipt-copy
fault after driver admission, would-block and retry, concurrent ioctl callers,
buffer unregistration race, and context transition during admission.
Conservation proves that every driver-admitted receipt has exactly one
terminal/orphan disposition and every rejected entry has none.

### Completion and delivery

The fake device injects valid, duplicate, stale, malformed, unknown,
out-of-order, old-epoch, oversized-result, and wrong-context completions. The
driver must synthesize or escalate errors without relaying unchecked fields.
Tests fill the `UDQ`, stop the runtime consumer, and prove that all already
reserved results for driver-admitted operations fit while new admission stops
and `HCQ` continues to drain the hardware completions owed by device-accepted
requests.

Both `read` and mapped modes test short buffers, copy faults, nonblocking reads,
concurrent readers, whole-record guarantees, release/acquire publication,
consume accounting, stale mapped heads, and terminal drain before EOF. The same
operation vectors must yield equivalent sanitized records in both modes.

### Poll and re-arm

Completion is injected before interest registration, during every
`CONSUME_AND_ARM` step, between the final check and sleep, after one-shot wake,
and while delivery remains level-ready. Tests combine `POLLIN`, `POLLOUT`,
`POLLERR`, and `POLLHUP`; use poll, epoll level, `EPOLLONESHOT`, and io_uring
poll; and prove that a diagnostic timer is never the only wake source.

### Ownership and lifetime

kselftests cover threads, `dup`, close of one duplicate, `fork`, child misuse,
owner exit while a child retains the fd, exec with close-on-exec cleared,
`SCM_RIGHTS`, credential change, pid/slot reuse, `SIGKILL`, mm release during
buffer access, and device removal. Foreign descriptors cannot use data-plane
operations, and they cannot keep hardware access alive after owner-mm teardown.

### Teardown, reset, and fault injection

Every teardown/reset step is paused while interrupts, deferred work, page faults,
submissions, completions, mappings, reads, poll waiters, buffer references, and
future uring commands race it. Allocation/pinning/mapping failures are injected
at every construction step. Reset timeout and non-quiescent hardware retain
memory safely and report fatal state rather than releasing it early.

KUnit tests validation, credit arithmetic, operation terminal arbitration,
queue-head validation, cause decoding, reset state, and reverse cleanup.
kselftest exercises the public fd/ioctl/mmap/read/poll behavior. KASAN, KCSAN,
UBSAN, lockdep, refcount checking, kmemleak, and fault-injection kernel runs have
no warning. A scoped UAPI fuzz description follows after the ioctl structures
stabilize.

## Version-zero exit criteria

The driver UAPI is ready for the real Cohort endpoint only when all of these are
true:

- Every named queue has exactly the producer and consumer specified here, and
  instrumentation observes no second endpoint.
- No ordinary user mapping can alter or advance the `HCQ`, and the sole trusted
  deferred worker drains it under interrupt, polling-diagnostic, reset, and
  process-death tests.
- All hardware results are validated and terminalized before a sanitized `UDQ`
  record becomes visible.
- Copied and mapped delivery pass the same conformance vectors and race-free
  sleep tests.
- End-to-end credits permit zero lost or overwritten records when the user stops
  draining, under a twenty-four-hour fake-device soak and forced full queues.
- Buffer mappings outlive every possible device access and are reclaimed after
  orderly close, `SIGKILL`, exec, reset, and device removal.
- Forked or passed fds cannot violate SPSC ownership or access the creator's
  address-space resources.
- KUnit, kselftest, compatibility-layout, debug-kernel, and fault-injection
  suites pass on the development host and the pinned RV64 target kernel.
- The UAPI header, Rust bindings, semantic model, fake device, tests, and this
  specification agree on versions, states, errors, and structure layouts.

Direct hardware-submission mapping or `uring_cmd` does not block this gate.
Those are later optimizations with their own feature negotiation and evidence;
the hardware CQ remains driver-consumed under the current threat model. The
version-zero boundary remains valid if the optimizations are never needed.
