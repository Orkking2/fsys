# Accelerator service specifications

## Status

These are provisional version-zero service contracts for executable models.
The hardware implementations may advertise a strict subset through capability
negotiation, but they may not silently change the meaning of supported
operations.

## Common operation rules

Every request has a unique generational request ID within its device context.
The service returns exactly one terminal completion for each device-accepted
request unless a documented reset boundary fails the entire context. A service
error is such a completion, not a retraction of acceptance. Completion can be
out of submission order.

Input buffer contents remain owned by the service from request publication
until terminal completion unless a service explicitly reports earlier
consumption. Output buffers remain unavailable to the client until completion
and the backend's visibility synchronization has occurred.

Services validate flags, sizes, alignments, handles, offsets, and permissions.
Unsupported operations complete with `Unsupported`; they do not hang. Generic
transport errors and service errors remain distinguishable.

All version-zero service state is volatile across device reset and power loss.
No persistence claim is made.

The driver-assigned operation/request ID is transport identity, not a
client-chosen retry key. The UAPI client token reconciles admission and receipt
loss; it is also not a service idempotency key. Version zero advertises no KVS
deduplication. If a later service version negotiates deduplication, it adds a
separate fixed-width client idempotency key. Its scope includes the authorized
namespace generation and service-instance epoch, and the service retains a
bounded key-to-request-digest/result record for a negotiated window. Reusing a
key with the same canonical request returns the recorded result; reusing it
with different contents returns a conflict/protocol error. Reset ends the scope
unless a future persistent-dedup feature explicitly says otherwise.

## Echo and delay service

### Purpose

Echo is the first service because it exposes transport bugs directly. It tests
descriptor layout, scalar and buffer payloads, request identity, delay,
backpressure, completion ordering, notification, and reset without mutable
application state.

### Operations

`ECHO_INLINE` returns the inline scalar bytes and user tag unchanged.

`ECHO_BUFFER` copies a declared input range to a declared output range and
returns the byte count. Overlapping ranges are either rejected or given
`memmove` semantics; version zero should reject overlap until a concrete need
exists.

`DELAY_ECHO` performs the same operation after a logical delay in the simulator
or a bounded cycle count in RTL. Maximum delay is advertised and prevents
unbounded counter use.

`FAIL` is a test-only capability that produces a selected permitted error after
normal request acceptance. Production contexts can disable it.

### Semantics

Echo has no ordering dependency among requests. An implementation may complete
shorter delays first. It reports `InvalidLength`, `InvalidBuffer`, `Overlap`,
or `UnsupportedDelay` precisely.

The RTL implementation should begin with inline echo, then buffer echo only
after device memory access is proven. The public Cohort dummy accelerator's
serialization/wait/deserialization behavior is a candidate host for this
milestone.

## Key-value service

### Purpose and scope

The KVS is a bounded, volatile mapping within a namespace. It is not a durable
database, distributed store, transactional system, or transparent host-memory
cache. Its value is exercising state, variable data, capacity, isolation, and
linearization across queued requests.

### Namespace and ownership

Every context receives a KVS namespace or an explicit capability for a shared
namespace. The default is private per process context. Cross-process sharing is
configured by trusted software and cannot be requested merely by choosing
another numeric namespace.

Namespace reset removes all entries and increments its service epoch. A
completion records the epoch used for the operation.

### Key and value representation

The portable service supports byte-string keys and values through registered
buffer references. Capabilities advertise maximum key length, maximum value
length, maximum entries or bytes, and alignment. A small fixed key/value subset
can be encoded inline for the first RTL implementation.

Keys are compared byte-for-byte. Version zero applies no Unicode,
case-folding, or locale normalization. Zero-length keys are rejected unless a
later contract explicitly supports them. Values may be zero length if the
implementation advertises it.

### `KVS_STORE`

The request supplies key and value input ranges plus flags. On success, the
mapping contains a copy independent of client buffers. Storing an existing key
replaces its value atomically unless `INSERT_ONLY` is set, in which case it
returns `AlreadyExists`.

The operation linearizes at one point between device acceptance and completion.
After success, a later-linearized get observes the new complete value, never a
partial write. If capacity is insufficient, it returns `NoSpace` and leaves the
prior mapping unchanged.

`KVS_STORE` is not automatically idempotent across an unknown retry. Receipt
loss is reconciled with the same UAPI client token. A later new operation may
reuse a negotiated service idempotency key, never the driver operation ID, and
only inside that key's declared namespace, service-epoch, and retention scope.
Without that feature, the client waits for recovery to classify the original
operation or reports an unknown application outcome.

### `KVS_GET`

The request supplies a key input and output buffer. If the key exists, the
service copies the value as it existed at the operation's linearization point,
returns its actual length, and succeeds. If the output buffer is too small, it
returns `BufferTooSmall` plus the required length and does not write a partial
value in version zero.

If the key does not exist at linearization, it returns `NotFound`. A concurrent
store can linearize before or after the get; the result must match one complete
ordering.

### Ordering

Within one service instance, successful operations must be linearizable even if
completion is out of order. The simple software and first RTL models may
serialize all operations, which trivially supplies this property.

Across independent service instances, there is no shared ordering unless they
share a trusted namespace implementation. A client needing a barrier uses an
explicit later service version rather than relying on queue drain timing.

### Hardware subset

The first hardware KVS uses a small BRAM table, fixed advertised maxima, and a
deterministic collision rule such as bounded probing. It must report `NoSpace`
or `Unsupported` rather than evicting silently. Replacement, collision,
not-found, maximum lengths, and reset are differentially tested against the
software model configured to the same limits.

If only hashing is worth implementing in hardware, the service is renamed or
advertises a hashing sub-operation; it must not claim complete KVS semantics.

## Arena allocation service

### Purpose and naming

This service asynchronously reserves byte ranges from registered arenas. It is
called an arena allocation service because it does not initially implement
ordinary synchronous `malloc` or Rust `GlobalAlloc` semantics.

### Arena registration

Trusted software creates an arena from device-accessible memory and assigns it
an owner or shared capability, byte size, supported alignments, zeroing policy,
and service epoch. The accelerator sees an arena ID and trusted extent, not an
arbitrary user base address from each request.

### Allocation handle

A successful allocation returns a handle containing allocation slot and
generation, arena ID, offset, usable length, and guaranteed alignment. It does
not return a pointer. The driver/runtime validates the handle and constructs a
process-local view or passes it to other device operations.

The handle remains owned by its context. Transfer to another context requires
an explicit trusted operation that updates access and outstanding references.

### `ARENA_ALLOC`

The request supplies size, power-of-two alignment, arena capability, and flags
such as `ZEROED` only when supported. Size zero is either rejected or returns a
distinct non-dereferenceable handle; version zero should reject it to reduce
edge cases.

The service checks overflow, quota, maximum size, and alignment. On success it
reserves a non-overlapping extent and returns the handle. On failure it returns
`NoSpace`, `QuotaExceeded`, `InvalidAlignment`, or `UnsupportedFlag` without
changing allocation state.

Zeroed success means every byte in the usable range is zero before the
completion becomes visible. Implementations that cannot guarantee this do not
advertise the feature.

### `ARENA_FREE`

The request names a live allocation handle. The service validates owner,
arena, generation, and that the handle is not already closing. If device or
service operations still reference it, free either waits asynchronously until
they finish or returns a defined `Busy`; the chosen behavior is advertised.
Version zero should allow asynchronous waiting in the service model and use an
explicit completion when reclamation is final.

Invalid, stale, cross-owner, and double free return distinct errors and never
release another allocation. After successful free, the slot generation
increments before its extent can be returned under a new handle.

### Drop behavior

A Rust wrapper's `Drop` cannot await. It can enqueue a best-effort free to a
runtime reaper only while that runtime is alive. Trusted process-exit teardown
is the final reclamation authority. APIs expose explicit async `free` for code
that must observe errors or release timing.

### Hardware subset

The first RTL allocator operates over a fixed pre-reserved region and can use a
simple bitmap, fixed-size classes, buddy subset, or free list selected after
resource modeling. It returns handles/offsets and keeps trusted generation
metadata. It does not edit CPU page tables or synthesize process virtual
addresses.

The research question is whether accelerating metadata selection improves the
target workload after queue and mapping costs. If it does not, the correct
result is to keep allocation in software.

## Service chaining

An acyclic chain can connect an upstream completion/data queue to a downstream
request endpoint when descriptor formats and buffer ownership are compatible.
Configuration names every endpoint, service version, queue capacity, and
ownership transfer.

The first system permits only directed acyclic service graphs. Every edge has
bounded credits, and the sink has an independent consumer capable of progress.
A KVS that allocates values from an arena service must not wait while holding
the only queue credit the allocator needs to complete. CPU-mediated orchestration
is preferred until a credit analysis proves the hardware chain.

Dynamic reconfiguration first quiesces affected queues and in-flight operations,
increments configuration epochs, then reconnects endpoints. It does not switch
a live producer to a differently interpreted consumer.

## Reference-model authority

The deterministic Rust model is the semantic oracle. It consumes a stream of
versioned commands and emits completions without relying on hash-map iteration
order or wall time. Random seeds, capacity limits, and injected delays are in
the run manifest.

Concurrent software and RTL implementations run the same conformance vectors.
For linearizable KVS tests, a checker verifies that observed concurrent results
admit a legal sequential history; simply comparing completion order is
insufficient.

## Required service tests

Echo tests every payload boundary, overlap rejection, delay limit, out-of-order
completion, queue saturation, cancellation, and reset.

KVS tests empty/full tables, replacement, insert-only collision, not-found,
buffer-too-small, all size boundaries, hash collisions, concurrent histories,
namespace isolation, quota, cancellation, reset, and retry ambiguity.

Arena tests every supported size/alignment class, exhaustion, fragmentation,
live-range non-overlap, zeroing, quota, invalid/stale/cross-owner/double free,
references during free, process death, reset, generation wrap model, and
reallocation of the same extent.

Every unsupported hardware case must return a completion within a bounded
service time. A timeout is a transport or device failure, not the encoding of
`Unsupported`.
