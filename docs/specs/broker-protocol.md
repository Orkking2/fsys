# Privileged broker protocol specification

## Status

This is the provisional version-zero protocol between a process-local `fsys`
runtime and the privileged Linux service `fsysd`. Normative words apply to an
implementation claiming version-zero conformance. Wire constants and structure
offsets will be generated and frozen when the implementation crate is created;
the semantic fields, ownership rules, failure behavior, and bounds in this
document are the contract that implementation must preserve.

The protocol exists to give `fsysd` a system-wide view of aggregate runnable
demand and to coordinate cooperative core grants. It does not put Rust futures
in shared memory, send future pointers to the broker, or authorize `fsysd` to
invoke process code. Each process retains exclusive ownership of its pinned
future storage, wakers, local queues, and executor policy as specified by
[`task-model.md`](task-model.md). The broker schedules execution-domain demand;
the owning executor selects and polls a concrete future.

Version zero is a local Linux protocol. It is not a network protocol, a stable
public multi-host API, a replacement for the accelerator request ABI, or proof
that a pthread exclusively owns a physical core. Ordinary Linux remains the
enforcement and preemption boundary unless a separately recorded cpuset,
scheduling-class, `sched_ext`, or custom-kernel mechanism provides stronger
control.

## Design objectives

The protocol must provide:

- authenticated local peer identity derived from the kernel;
- a kernel lifetime handle that is not confused by PID reuse;
- explicit protocol, feature, topology, and configuration negotiation;
- bounded parsing, storage, ingress, and egress behavior;
- generational identity for sessions, processes, workers, demand classes, and
  core leases;
- monotonic sequences that reject stale or conflicting updates;
- aggregate class demand rather than cross-process future objects;
- race-safe grant, acknowledgement, revocation, and release;
- server authority over weights, resource permissions, and effective affinity;
- backpressure that never silently discards the only runnable transition;
- deterministic recovery from process exit, session loss, and broker restart;
- an explicit distinction between diagnostic liveness and ownership authority;
- enough audit information to explain every privileged scheduling decision;
- and a deterministic model suitable for exhaustive reduced-state testing.

The initial implementation favors inspectability and failure containment over
a shared-memory fast path. A later shared page or delegated scheduler can reuse
the identities and state machines only after measurement demonstrates that the
local socket is a bottleneck.

## Non-goals

Version zero does not:

- serialize, relocate, inspect, or poll a Rust `Future`;
- accept a raw task, worker, process, buffer, or callback pointer;
- make a user-provided PID, TID, UID, cgroup path, or process name authoritative;
- transfer device-buffer or accelerator-context ownership;
- replace driver validation, queue credits, or per-open teardown;
- promise hard real-time deadlines;
- forcibly preempt a future inside `poll`;
- implement remote authentication or encryption;
- reproduce nOS-V shared-memory layout or Delegation Ticket Lock;
- infer process death from a heartbeat timeout;
- or infer exclusive CPU ownership from a cooperative acknowledgement.

## Trust and enforcement model

`fsysd` runs with the minimum privilege needed to inspect peer identity, apply
administrative policy, observe process lifetime, and perform any configured
thread-placement operation. Its Unix socket is owned by a configured user/group
and has an explicit filesystem access mode. Possession of socket access permits
a client to request service; it does not grant arbitrary weight, CPU affinity,
accelerator access, or scheduler priority.

Clients may be buggy or actively malformed. The broker validates every length,
count, identifier, generation, sequence, mask, feature, enum value, and reserved
field before changing canonical state. Client-provided demand counts and
locality estimates are scheduling hints constrained by quotas. Kernel-observed
CPU time, process lifetime, cpusets, online topology, and driver state override
contradictory client claims.

The deployment modes and containment claims in
[`../architecture/trust-and-threat-model.md`](../architecture/trust-and-threat-model.md)
remain authoritative. Protocol conformance in trusted research mode does not by
itself satisfy the mutually untrusted multi-process requirements in that
document.

The first experiments may treat cooperating processes as trusted with respect
to promptly honoring a core revocation. Such a run must be labeled cooperative.
An isolation or exclusive-core claim additionally requires a kernel mechanism
that can stop, move, freeze, or terminate a noncompliant worker. The protocol's
lease state records whether that enforcement exists; it never upgrades an
advisory Linux affinity into an exclusive guarantee by terminology alone.

### Lease authority modes

Every managed core pool has one server-selected lease authority mode in its
canonical configuration. The mode is repeated in every `CoreGrant`, covered by
the configuration digest, and recorded in traces and run manifests. A client
cannot select or upgrade it. Changing mode requires quiescing every lease and
unresolved superseded record in the pool before committing a new configuration
generation.

`AuthoritativeExclusive` means a configured kernel authority adapter can
activate the exact core/worker/lease epoch and later prove that epoch can no
longer execute on the core. Plain pthread affinity, a cpuset, a client message,
or cooperative return alone does not qualify. In this mode one core has at most
one accepted, nonterminal lease epoch. A timeout changes that lease to
`QuarantinedExclusive`; it does not make the core idle and does not permit a
successor epoch. Only a kernel-verified release/deassignment, authoritative
process death, core offline, or a recorded kernel enforcement completion
terminates the epoch and allows another grant. `CoreRelease` is the client's
request for that transition, never its proof.

`AdvisoryAccounting` means Linux remains the only authority over physical CPU
execution and a broker lease is a cooperative dispatch/accounting suggestion.
After revocation timeout, the broker may explicitly supersede the old accounting
epoch and issue a later epoch to another eligible worker. Supersession changes
which epoch is current for broker policy; it does not assert that the old worker
stopped. The old epoch remains an unresolved `SupersededAdvisory` record until
matching late release, process death, core offline, or enforcement closes its
execution-uncertainty interval.

Thus advisory mode still has exactly one current broker accounting epoch, but
its trace may contain one or more older superseded epochs whose workers could
have physically overlapped under Linux. Such overlap is a measured protocol
noncompliance event, not two exclusive owners. The broker caps unresolved
superseded records per core and globally; reaching the cap quarantines the core
from further advisory grants rather than allocating unbounded tombstones.

## Protocol entities and identities

No reusable numeric slot is an identity by itself. An entity reference contains
its scope, slot, and generation. Generations do not decrement and are not reset
while stale messages from the enclosing epoch can still exist.

### Broker epoch

Every `fsysd` instance creates a fresh nonzero 128-bit broker epoch before it
accepts sessions. The value comes from the operating system's cryptographic
random source and is combined in logs with the host boot identity. It is not a
secret, but accidental reuse must be negligibly likely.

Every post-negotiation frame carries the broker epoch. A client rejects a frame
whose epoch differs from the session it joined. A newly started broker rejects
all messages bearing the previous epoch even if a socket, file descriptor,
PID, or numeric session slot was reused.

### Session identity

A session identity contains a broker epoch, server-assigned session slot, and
session generation. It names one authenticated control connection. Reconnecting
creates a new session generation; a client cannot ask to reuse the old one.

Session identity is transport state, not process lifetime. A control socket can
close while the process remains alive, and a process can die while another
process has inherited or received a duplicate socket descriptor. The broker
therefore keeps a separate pidfd-based lifetime authority.

### Process identity

A broker process identity contains a server-assigned process slot and process
generation and is scoped by broker epoch. It is assigned only after credential,
lifetime, version, feature, and configuration checks pass.

The process ID is not the Linux PID. Linux PID, UID, GID, user namespace,
PID namespace, cgroup identity, and optional security label are recorded as
peer attributes. The pidfd is the lifetime authority. A new OS process receives
a new broker process generation even if Linux reuses the same PID.

Version zero permits one active runtime registration per Linux thread group.
Multiple logical executors inside the process are represented as demand classes
and worker sets. A later feature may allow several independently governed
runtime instances, but it must not cause class creation to multiply the
process's administrative entitlement.

### Worker identity

A worker identity contains process identity, worker slot, and worker generation.
It names a process-owned pthread capable of polling local futures. A diagnostic
Linux TID may be registered, but a TID is not the protocol identity and cannot
be used after its worker generation retires.

A worker slot cannot be recycled until every grant and revocation naming its
old generation is terminal. Recycling increments the generation before the
new worker is advertised. A worker can hold at most one current core lease.

### Demand-class identity

A class identity contains process identity, class slot, and class generation.
A class is an aggregate of local tasks that share scheduler-relevant semantics,
including hard CPU eligibility, preferred placement, mobility, service class,
and maximum useful concurrency.

Individual future IDs are not normally sent. If two local tasks have different
hard constraints, the runtime uses different registered classes. A class cap
prevents the runtime from turning every fine-grained future into a global
message stream. Per-task tickets require a future negotiated feature and are
outside version zero.

### Core and topology identity

A logical core reference contains a platform logical-core ID and topology
generation. The broker derives it from the online CPU topology and canonical
platform configuration. A raw Linux CPU number without topology generation is
not sufficient across CPU hotplug or reconfiguration.

### Core lease identity

A core lease contains broker epoch, core reference, and a monotonically
increasing per-core lease epoch. The epoch increments before every new grant
and whenever the broker invalidates uncertain prior ownership. A delayed
release for lease epoch `e` cannot release epoch `e + 1`.

The lease also names its authority mode. In `AuthoritativeExclusive`, advancing
to `e + 1` proves that epoch `e` reached an authoritative terminal condition. In
`AdvisoryAccounting`, advancing can instead be an explicit accounting
supersession. Epoch order alone therefore never proves that an advisory worker
stopped; the old epoch's terminal or unresolved-superseded record supplies that
fact.

## Sequences and idempotence

Each direction of a session has a 64-bit frame sequence. The sender begins at
one after negotiation and increments by one for every successfully enqueued
frame. Unix sequenced-packet transport is reliable and ordered, so a gap means
a sender, receiver, or framing defect rather than ordinary packet loss. A gap
causes a protocol error or a state rescan; it is never silently ignored.

Stateful entities also have domain-specific sequences:

- each demand class has a demand sequence;
- each worker has a worker-state sequence;
- each configuration has a configuration generation;
- each full demand snapshot has a rescan generation;
- each core lease has a lease epoch and a broker control sequence;
- and each request/response exchange has a correlation ID.

Replace-state messages are idempotent. Repeating the same entity sequence with
the same canonical body has no effect beyond returning the prior acknowledgement.
Repeating a sequence with a different body is a protocol violation. A sequence
below the last accepted value is stale and is ignored with an audit counter. A
sequence above the expected value causes the entity to become stale and starts
a rescan unless the message type explicitly permits coalesced sequence jumps.

Counters use checked arithmetic. Sequence exhaustion causes orderly session
replacement before wrap. Wrap is not treated as a valid successor.

## Transport

### Unix sequenced-packet channel

Version zero uses an `AF_UNIX`, `SOCK_SEQPACKET`, close-on-exec, nonblocking
socket at a configured path such as `/run/fsysd/control.sock`. Sequenced packets
preserve message boundaries and make an overlong or truncated frame detectable.
The transport remains local to one Linux kernel and does not listen on a network
address.

The broker uses `recvmsg` with truncation detection. A frame reported larger
than the negotiated maximum, a truncated payload, a truncated ancillary-data
area, or unexpected ancillary data is rejected before parsing its body. File
descriptors received during an authorized handshake use close-on-receive
semantics. Every error path closes unclaimed descriptors.

The default hard frame maximum is 4096 bytes, including header and padding. The
server may negotiate a smaller maximum but not a larger version-zero frame.
Objects larger than one frame use an explicitly bounded begin/chunk/end
protocol; generic implicit fragmentation is forbidden.

### Socket ownership and fork/exec

The runtime creates the connection with close-on-exec and installs fork hooks.
The child side after `fork` closes or disables the inherited broker socket and
must establish a new process registration before advertising demand.

Passing the connected descriptor to another process does not transfer the
session. Per-message credentials are checked where the selected kernel provides
them, and any sender outside the authenticated thread group causes session
quarantine. The process pidfd remains bound to the originally registered
thread group.

Version zero deliberately authenticates a Linux thread-group instance, not an
executable-image identity. The conforming runtime leaves `FD_CLOEXEC` set, so
an ordinary `execve` closes its control descriptor and the broker observes
session loss. A process that deliberately clears that flag can retain the
descriptor across `execve`; its thread-group identity and pidfd remain the same,
so the broker does not claim that the image transition is detected or that the
session is automatically invalidated. The replacement image inherits only that
same process instance's already-bounded session, weights, classes, leases, and
quotas. It cannot register a second identity, expand authority, replay an old
generation, or bypass per-message credential and configuration checks.

An image-sensitive deployment must add a separately qualified, server-observed
exec transition, such as a supervisor or Linux security hook that supplies an
authoritative event. Its policy must quiesce or invalidate leases before
changing the process generation. That mechanism is not part of the version-zero
portable contract. Therefore “close on exec” is a conforming-runtime lifecycle
rule and defense against accidental inheritance, not a containment boundary
against malicious code already running inside the authenticated process.

### Peer credentials

At accept time, `fsysd` obtains kernel-supplied Unix peer credentials, including
PID as observed in the broker's PID namespace, effective UID, and effective GID.
It optionally records the peer security label and namespace/cgroup attributes
according to host policy. Client-supplied copies of these values are diagnostic
only.

The broker enables per-message credentials when supported and verifies that
messages originate from the registered thread group and permitted credential
state. A permitted in-process credential transition must be an explicit policy
event; an unexpected UID, GID, namespace, or security-label transition closes
the session.

### Kernel lifetime handle

Before process registration is accepted, `fsysd` obtains a pidfd naming the
peer thread group. On kernels supporting atomic peer-pidfd retrieval, that is
the preferred mechanism. On an older kernel, the platform adapter may use
`pidfd_open` on the kernel-supplied peer PID and perform the documented
start/liveness validation before and after the operation.

The platform contract records which mechanism is used and its race limitations.
An old-kernel fallback that cannot bind the accepted socket to a pidfd without
an identity race is not sufficient for hostile multi-tenant isolation claims.
A trusted supervisor that already owns the child's pidfd may transfer it during
the one handshake message that explicitly permits exactly one lifetime fd.

`fsysd` polls the pidfd for process exit. Readiness of that handle, followed by
the required kernel confirmation, is authoritative for death. PID disappearance
in `/proc`, socket closure, a missed heartbeat, or an unresponsive worker is
not substituted for the pidfd.

### Ancillary descriptor policy

Ordinary protocol frames carry no file descriptors. The only version-zero
exception is a negotiated lifetime-handle transfer from a trusted launcher on
a kernel that requires it. The receiver checks message type, exact descriptor
count, descriptor kind, close-on-exec state, and correspondence with peer
identity. Extra descriptors, unknown descriptor-bearing message types, or
ancillary truncation fail the handshake.

Accelerator context and buffer descriptors are not passed through this control
protocol. Their ownership remains with the driver API and per-open context.

## Wire envelope

Every frame is little-endian, uses fixed-width integers, contains no native
pointer, and has explicitly zeroed reserved fields. Parsers do not cast
untrusted byte buffers to naturally aligned Rust or C structures. They perform
checked decoding into validated internal types.

The common header contains:

- protocol magic;
- wire major and minor version;
- header length;
- message type;
- message flags;
- total frame length;
- broker epoch, zero only in the first client hello;
- session slot and generation, zero before assignment;
- directional frame sequence, zero during initial hello;
- and correlation ID, zero when no response correlation applies.

The body is a message-type-specific fixed prefix followed, where declared, by
bounded arrays or aligned type-length-value fields. Array counts are validated
against both the frame length and negotiated per-session limits. Text fields
are length-prefixed UTF-8 or opaque bytes as specified, never NUL-terminated
unbounded strings. Human-readable labels and error detail are capped at 128 and
256 bytes respectively and are not identity.

Unknown header flags, nonzero reserved bits, invalid padding, an unknown message
type in the negotiated major version, or a required extension the receiver does
not understand causes a structured protocol error and session close. A
negotiated ignorable extension may be skipped only when its length is valid and
its specification says skipping cannot change ownership or authorization.

## Version and feature negotiation

The client begins with `ClientHello`, which contains:

- supported major-version range and minor version for each supported major;
- optional-feature bitmap;
- required-feature bitmap;
- maximum frame and receive-window limits up to the version-zero caps;
- runtime implementation/build identifier;
- executor ABI/configuration digest;
- a fresh client startup nonce;
- and requested fallback modes.

The broker responds with `ServerHello` or `HelloReject`. `ServerHello` contains:

- fresh broker epoch;
- selected major/minor version;
- enabled feature intersection;
- server implementation/build identifier;
- hard frame and outstanding-message limits;
- topology and policy configuration generations/digests;
- server startup nonce;
- required registration steps;
- and a challenge/correlation value binding later registration to this socket.

A major version changes incompatible semantics. The selected major must appear
in both ranges. A minor version may add fields whose flags and lengths permit
safe omission. Every client-required feature must be enabled or the broker
rejects the connection. The broker may require a security or lifecycle feature
that the client did not offer and reject rather than weakening policy.

Feature bits describe actual implemented behavior, not intent. Relevant future
features may include accelerator-demand summaries, dynamic configuration,
strict-affinity classes, local fallback, topology hotplug, or a shared-memory
fast path. A bit is not enabled until its conformance tests pass on the selected
kernel.

## Session establishment

The complete startup sequence is:

1. The runtime connects to the protected socket.
2. The broker obtains credentials and a kernel lifetime handle.
3. The runtime sends `ClientHello` with no scheduler state.
4. The broker selects a version/features and returns `ServerHello`.
5. The runtime sends `RegisterProcess`, describing requested capabilities and
   configuration but no runnable demand.
6. The broker authorizes the peer and returns `ProcessAccepted` with assigned
   identity, effective limits, and canonical configuration, or rejects it.
7. The runtime registers bounded demand classes and workers.
8. The broker returns the effective configuration of each class and worker.
9. The runtime applies local requirements and sends `ConfigurationAck` naming
   the exact configuration generation and digest.
10. The broker sends `SessionReady` and initial demand-update credit.
11. The runtime sends a complete demand snapshot, initially including zero
    state for every registered class.
12. Only after `SnapshotAccepted` may the broker issue a core grant.

Demand or lease messages received before the corresponding state are rejected.
A handshake has a bounded completion time and bounded staged memory. Timeout
closes the session without creating a process identity visible to policy.

## Registration and configuration compatibility

### Process registration

`RegisterProcess` contains a bounded diagnostic name, runtime instance nonce,
base worker limit, requested process service class, observed base CPU/cpuset
mask, requested accelerator service classes, and configuration digest. It does
not contain a PID or credential that overrides the kernel observation.

Authorization maps kernel peer attributes to:

- process-level scheduling weight and allowed weight range;
- allowed CPU set and whether strict affinity is permitted;
- worker and class limits;
- maximum simultaneous grants;
- demand-update rate and credit;
- allowed accelerator service classes and metadata visibility;
- fallback policy;
- and audit/trace policy.

`ProcessAccepted` returns those effective values. The client either acknowledges
the complete canonical configuration or closes; silently applying only part is
forbidden.

### Compatibility digest

The broker serializes scheduler-relevant canonical configuration in a stable
form and hashes it. The digest covers selected wire semantics, identity widths,
topology generation, CPU-ID mapping, class definitions, affinity interpretation,
weight scale, lease authority mode and behavior, fallback mode, demand limits, and enabled
features. Cosmetic labels and local executor tunings that cannot change broker
interpretation are excluded.

Clients do not need byte-identical private runtime configuration. They must
acknowledge the broker's canonical interpretation. A digest mismatch prompts a
bounded structured difference or rejection; it is not ignored because the
version number happens to match.

### Dynamic configuration

Version zero may operate with immutable session configuration. If the dynamic
configuration feature is enabled, the broker sends `ConfigurationPrepare` with
a new generation, digest, effective values, and activation rules. The runtime
answers accept or a bounded rejection reason. Affinity narrowing or removal of
a core first revokes incompatible leases. `ConfigurationCommit` activates the
new generation, after which the broker requests a full demand snapshot.

No demand update or grant is interpreted under an ambiguous configuration. A
frame names the configuration generation on which its masks and classes depend.
An unexpected generation makes the relevant state stale and triggers rescan or
re-registration.

### Class registration

A class registration defines:

- class slot and generation proposed by the runtime;
- bounded semantic class kind;
- mobility class;
- requested hard CPU mask;
- requested preferred CPU mask;
- maximum useful concurrency;
- process-local relative share request;
- latency/throughput category, if authorized;
- whether ordinary local fallback is semantically safe;
- accelerator dependency summary schema;
- and whether blocking work is excluded or routed to a separate pool.

The broker validates masks against topology and the process's allowed CPU set.
It may narrow a preferred mask, cap concurrency, and normalize class shares.
It never widens a hard mask supplied as a correctness constraint. If no allowed
CPU satisfies a hard mask, registration fails explicitly rather than treating
it as preference.

Creating additional classes does not create additional process entitlement.
Scheduling first applies the server-owned process weight, then divides that
service among the process's registered classes according to authorized local
shares and policy.

### Worker registration

A worker registration contains worker slot/generation, worker kind, mobility
capabilities, optional diagnostic TID, allowed class set, and initial state.
The broker checks that a diagnostic TID belongs to the authenticated thread
group before using it for observation or a privileged placement operation.
TID validation is repeated before an operation vulnerable to reuse.

Blocking-pool threads register as a different worker kind and are never offered
a cooperative async core grant. A completion/reaper worker may have reserved
progress semantics. Worker availability is replace-state with its own sequence;
it is not inferred from a heartbeat.

## Aggregate demand model

### Meaning of demand

Demand reports process-local executor state by registered class. It never
contains a future address, vtable, waker, stack pointer, arbitrary callback,
or user-memory descriptor. A normal class demand record contains:

- class identity and configuration generation;
- demand sequence;
- capped ready-task count;
- a saturation flag if the true count exceeds the representable or authorized
  maximum;
- maximum currently useful additional CPU concurrency;
- count of workers already polling that class;
- oldest-ready age or age bucket;
- last-core and memory-domain hints where enabled;
- cooperative-overrun and local-backpressure flags;
- and bounded accelerator-demand metadata when the feature is enabled.

`ready_count` counts local tasks eligible for polling now. A future that is
only awaiting an accelerator, timer, socket, or other external completion does
not contribute CPU-ready demand. When completion makes it runnable, the local
executor changes the aggregate and wakes its broker-control path.

Counts are hints constrained by quotas. The broker uses observed grants and
kernel accounting for service charging. A client cannot obtain more process
weight by exaggerating ready count, splitting classes, reporting impossible
age, or claiming a shorter task duration.

### Replace-state updates

`DemandUpdate` replaces the broker's state for each included class; it is not an
increment/decrement delta. This makes coalescing safe. Several local transitions
may produce one later update containing the latest count and age.

The runtime sends promptly on zero-to-nonzero and nonzero-to-zero transitions,
on a change to maximum useful concurrency, on an overrun, and when a scheduler-
relevant dependency changes. Count-only changes while a class remains nonzero
may be coalesced within a bounded delay.

An update may contain several class records within the frame cap. It carries a
process-level demand generation and the highest local aggregation sequence
included. The broker applies all valid records from one frame atomically with
respect to policy selection.

### Demand acknowledgement and credit

The broker sends `DemandAck` after canonical state accepts an update. The
acknowledgement returns demand-message credit and names the highest accepted
class sequences. A session has only a small negotiated number of unacknowledged
demand frames, normally one to four.

The client may continue changing its local aggregate while out of credit. It
retains the latest state in bounded local cells and a sticky dirty/rescan bit;
it does not queue one message for every wake. Once credit or socket writability
returns, it sends the newest replace-state update.

### Full rescan

A full rescan occurs after initial registration, broker restart, configuration
change, demand-sequence gap, local coalescer overflow, or explicit diagnostic
request. Either peer may mark `rescan_required`, but the broker assigns the
rescan generation used to replace canonical state.

For a small registered class set, `DemandSnapshot` contains every live class in
one frame, including zero-demand classes. For a larger set, the bounded
sequence is:

1. `SnapshotBegin` declares rescan generation, exact class count, exact chunk
   count, and configuration generation.
2. Ordered `SnapshotChunk` messages contain unique bounded class records.
3. `SnapshotEnd` carries a hash of the canonical concatenated records.
4. The broker validates completeness, uniqueness, generations, and hash.
5. The broker atomically replaces the process demand view and sends
   `SnapshotAccepted`.

The broker stages at most one snapshot per session, with configured byte and
time limits. Policy continues using the old view marked stale or grants no new
capacity according to failure policy; it never applies half a snapshot. A
missing, duplicate-conflicting, oversized, or timed-out chunk discards staged
state and consumes bounded retry budget.

The runtime retains `rescan_required` until it receives `SnapshotAccepted`.
An update racing a snapshot increments its class sequence and is sent after
the snapshot, ensuring the accepted snapshot cannot erase newer local demand.

### Stale demand

When demand becomes stale, the broker issues no new grant based solely on that
class. Existing leases continue only according to their own state and policy.
A stale nonzero record is not treated as proof of current work; a stale zero
record is not treated as proof that no work appeared. Rescan restores authority.

## Accelerator-demand metadata

Accelerator demand informs policy without replacing the accelerator queue ABI
or driver. Version-zero metadata may contain:

- registered accelerator service class;
- count of CPU-ready tasks able to prepare submissions;
- capped count of locally prepared operations waiting for device capacity;
- observed in-flight operation count;
- oldest prepared-operation age or bucket;
- requested operation-size bucket and ordering class;
- allowed and preferred accelerator attachment-domain IDs;
- memory-reachability class represented by a registered opaque ID;
- whether CPU work is required to drain or transform completions;
- and a local device-backpressure flag.

It contains no key, value, payload, virtual address, raw buffer handle, device
descriptor, or future identity. Actual submission remains a versioned,
driver-validated operation. Actual queue credits, context ownership, registered
memory, device reset epoch, and completions are authoritative in the driver or
accelerator dispatcher, not in client demand metadata.

An accelerator-waiting future does not justify retaining a CPU grant. A class
advertises CPU demand only for work that can run now, such as preparing a
request or consuming a drained completion. Device demand can influence instance
selection and locality, but accelerator instance selection remains separate
from the core lease lock as required by
[`../architecture/scheduler.md`](../architecture/scheduler.md).

Client estimates are capped and audited. A false service or reachability claim
cannot bypass driver authorization. If accelerator metadata is unsupported or
stale, the broker schedules CPU demand conservatively and the driver remains
the final gate.

## Weight and affinity authority

### Process and class weights

Administrative configuration, derived from authenticated peer attributes,
owns process weight. A client may request a lower weight or a class-local share;
it cannot raise its process entitlement. The broker returns effective fixed-
width weights and uses checked/saturating policy arithmetic.

Class weights subdivide process service. Registering more classes, reconnecting,
or changing names cannot multiply total process credit. Observed CPU runtime,
not a client-reported duration, is the authoritative charge where the kernel
can provide it. Client poll counts and durations remain useful diagnostics.

### Hard affinity

Hard affinity is a correctness constraint. The client may narrow its effective
allowed CPU mask. The broker intersects the requested mask with topology,
cpuset/cgroup constraints, administrative policy, and worker capabilities. It
does not grant outside the result.

Permission to register strict affinity is itself server-controlled because
many tiny strict classes can fragment capacity. If the intersection is empty,
the class is unschedulable or registration fails according to declared policy;
the broker never silently converts hard affinity into preference.

### Preferred affinity

Preferred CPU, memory-domain, and accelerator-domain placement are hints. The
broker may ignore them to preserve fairness or work conservation and records
every fallback. A client cannot describe a preferred mask outside its allowed
set to influence another process's capacity.

### Applying Linux affinity

The grant names the required core or effective mask. In the ordinary Linux
prototype, the process worker applies and verifies its own affinity before
acknowledging. If administrative policy requires `fsysd` to perform a privileged
placement operation, it revalidates that the target TID belongs to the process
and worker generation immediately before the syscall.

Affinity success does not prove exclusive use. The run manifest records CFS,
cpuset, isolation, priority, or `sched_ext` enforcement separately.

## Core-grant protocol

### Preconditions

The broker may grant only when:

- the session is active and its full demand snapshot is synchronized;
- process, class, worker, topology, and configuration generations are current;
- the class has nonzero eligible CPU demand;
- the worker is registered and available for that class;
- the core is online and is either idle or advisory-eligible after an explicit
  supersession in the current broker view;
- hard affinity includes the core;
- process/class concurrency and quota permit another grant;
- and reserved kernel/completion progress remains available.

### Grant

The broker increments the core lease epoch, moves the core to `Granting`,
reserves the worker, and sends `CoreGrant`. The message contains:

- core/topology identity and lease epoch;
- lease authority mode;
- process, worker, and selected class identities;
- configuration generation;
- cooperative budget or lease duration;
- acknowledgement timeout as a duration, not an uncalibrated cross-clock
  absolute timestamp;
- effective affinity requirements;
- grant reason/policy class;
- and broker control sequence.

The runtime validates every generation, verifies the worker is still available,
reserves it locally, and applies affinity. If demand disappeared, the worker is
unavailable, affinity fails, shutdown began, or the grant is stale, it returns
`CoreGrantNack` with a bounded reason and sends current demand.

If accepted, the runtime atomically binds the worker to the provisional lease
and sends `CoreGrantAck`.

In `AdvisoryAccounting`, the worker may begin polling the selected class only
after the ack frame has been successfully enqueued to the socket and local
grant state is published. Because broker receipt may lag execution, an
acknowledgement timeout does not prove the worker never ran; it starts
revocation or loss handling.

In `AuthoritativeExclusive`, `CoreGrantAck` means only that the exact worker is
ready. It may not poll yet. The broker asks the configured kernel authority
adapter to activate the core/worker/lease tuple. After a matching kernel event
confirms activation, the broker records it and sends `CoreGrantCommit`; only
then may the worker poll under that epoch. Adapter failure or timeout sends the
lease through revoke/quarantine and never emits commit. Thus a client cannot
create exclusive execution merely by forging an acknowledgement.

Unless class-substitution is separately negotiated, the worker polls only the
selected class during the lease. If the class becomes empty it releases rather
than silently consuming another class's entitlement.

### Cooperative running and accounting

While running, the worker polls one task at a time and reaches a scheduling
point after every poll. The lease budget asks the runtime to stop admitting new
polls at or before a local deadline derived from the duration. It cannot unwind
a poll that fails to return.

The runtime records actual class polled, polls, ready/pending completions,
over-budget polls, and local elapsed time. These values accompany release for
diagnosis. The broker charges service from kernel-observed thread/process CPU
time when available and treats self-reported accounting as untrusted.

### Voluntary release

When selected demand becomes zero, the cooperative budget expires, the worker
must park, or local shutdown begins, the runtime stops starting new polls. Once
the current poll returns and no grant-owned critical section remains, it sends
`CoreRelease` naming the exact lease epoch and terminal reason. The message is a
claim/request, not kernel evidence that a malicious worker stopped.

In `AdvisoryAccounting`, the broker validates the identity, records accounting,
marks the worker available or parked, changes the current accounting state to
`Idle`, and sends `CoreReleaseAck`. This closes the advisory interval but makes
no exclusive-execution claim.

In `AuthoritativeExclusive`, a valid release enters `ReleaseVerifying`. The
broker asks the authority adapter to revoke/deassign the exact epoch and waits
for a matching kernel event proving that the worker is no longer executing and
cannot resume under that grant. Only then does it mark the worker
available/parked, make the core `Idle`, and send terminal `CoreReleaseAck`.
Failure or timeout enters `QuarantinedExclusive`; no successor is granted. A
duplicate release receives the same pending or terminal disposition, and a
stale release cannot change current state.

The runtime considers the old lease locally terminal after sending release and
never resumes it, even if release acknowledgement is delayed. It retains enough
tombstone state to answer a duplicate broker control message until the broker
acknowledges or the session ends.

### Revocation

To reclaim a running or uncertain grant, the broker sends `CoreRevoke` with
lease epoch, control sequence, reason, cooperative stop duration, and whether
kernel enforcement will occur at a stated boundary.

The runtime validates the epoch, marks the worker `RevokePending`, prevents it
from claiming another local task after its current poll, and sends
`CoreRevokeAck` promptly from the control thread. This acknowledgement means
“the runtime observed the request.” It does not mean the worker stopped.

After the worker reaches the scheduling point, the runtime sends `CoreRelease`.
Only its matching kernel-verified deassignment, authoritative process death,
core offline, or a separately documented kernel enforcement event proves that
the broker may safely end exclusive ownership. A release frame, heartbeat,
revoke acknowledgement, elapsed timeout, or absence of messages does not.

### Revocation timeout and lost lease

If release does not arrive within the diagnostic bound, the core changes to
`LostAdvisory` or `QuarantinedExclusive` according to the configured authority
mode. The broker stops granting that process new work and records an overrun.
Under a cooperative ordinary-Linux experiment it must not claim that it safely
reassigned an exclusive core: the old worker may still be executing and Linux
remains the real scheduler.

If configured kernel enforcement freezes, moves, or terminates the worker and
provides an authoritative completion event, the broker can invalidate the old
lease, increment epoch, and make the core available. The audit record names the
mechanism.

In `AuthoritativeExclusive`, timeout enters `QuarantinedExclusive`. The broker
does not increment the epoch, make the core grantable, or send a successor grant
until kernel-verified release/deassignment, process death, core offline, or
kernel enforcement authoritatively terminates the lease. A timeout is never a
supersession event in this mode.

In `AdvisoryAccounting`, timeout first enters `LostAdvisory`. If policy chooses
to reuse the accounting slot, it performs an explicit `AdvisorySupersede`
transition before granting again. That transition:

1. records the old process, worker, class, epoch, last confirmed state, timeout,
   and open execution-uncertainty interval;
2. changes the old record to `SupersededAdvisory` without marking it released;
3. emits a `CoreLeaseSuperseded` notice and audit/trace event naming the old
   epoch and the next accounting epoch;
4. advances the core's current-accounting epoch;
5. excludes the old worker and process from further grants until their state is
   resolved according to policy;
6. and only then permits a grant to a different eligible worker.

A matching late `CoreRelease` for the superseded epoch changes its tombstone to
`ReleasedAfterSupersession`, closes the uncertainty interval, and is
acknowledged, but it cannot release or alter the successor epoch. Authoritative
process death, enforcement, or core offline closes the interval with its own
terminal reason. If none occurs before run end, the interval remains open in
the result manifest. Reports show the number and duration of advisory overlaps
and may not use such a run as evidence of exclusive ownership or an enforced
fairness bound.

### Grant rejection and races

`CoreGrantNack` reason codes distinguish stale identity, no demand, unavailable
worker, affinity failure, configuration mismatch, process quiescing, local
backpressure, and internal error. Rejection does not consume process service
credit except a bounded anti-abuse cost if policy declares one.

A demand update racing a grant is resolved by identities and current local
state. A stale nonzero broker view may cause a no-demand NACK. A new local wake
after a zero update produces a newer demand sequence. Neither race authorizes
polling without a current accepted grant in managed mode.

## Backpressure and bounded resource use

### Global bounds

The server advertises hard limits for sessions, workers, classes, staged
snapshot bytes, frame size, outstanding demand frames, control replies,
registered affinity profiles, and messages per time window. Each allocation is
charged to the authenticated process before parsing dependent objects.

The initial defaults are deliberately small and platform configurable. The wire
major caps one frame at 4096 bytes, one process at 64 demand classes and 256
workers, and affinity representation at 1024 logical CPUs. A target may expose
far lower values. Raising a cap requires memory and denial-of-service analysis,
not only a wider integer.

### Runtime send path

Future wake and poll paths never block on the broker socket and never allocate
an unbounded message. They update bounded per-class aggregate cells and set a
dirty flag. A dedicated control path serializes the latest state.

`SOCK_SEQPACKET` sends are atomic for a valid frame: success queues the whole
frame; `EAGAIN` queues none. On `EAGAIN`, the runtime retains the critical
message or latest aggregate state and waits for writability. It does not drop a
zero-to-nonzero transition.

Demand frames consume explicit broker credit and are coalescible. Critical
lease acknowledgement, NACK, revoke acknowledgement, release, process-quiesce,
and error messages use a separately bounded priority outbox and do not require
demand credit. The runtime reserves enough local entries for one terminal
message per current grant plus shutdown. It never fills that reserve with
telemetry or count-only updates.

If a critical message cannot be queued within its diagnostic bound, the
runtime stops taking new grant-managed work and quiesces affected workers. It
does not pretend the broker received release. Session failure policy then
applies.

### Broker receive path

The broker drains each session with a fairness budget so one client cannot
starve others. It validates frames before inserting bounded canonical events.
Replace-state demand can be coalesced; lease transitions, configuration, and
failure events cannot.

When global policy ingress is pressured, the broker withholds demand credits
and requests a later rescan rather than dropping canonical state transitions.
It reserves capacity for process death, core release, completion/reclaim
progress, and administrative shutdown.

An abusive peer that exceeds message rate, sends repeated malformed frames, or
creates persistent incomplete snapshots is throttled and then disconnected
according to policy. Existing leases enter safe revocation/loss handling rather
than vanishing from state.

## Liveness and diagnostics

### Progress expectations

The protocol has bounded diagnostic timers for handshake, configuration ack,
demand ack, rescan, grant ack, revoke observation, release, and quiesce. These
timers detect a stalled component and trigger conservative state changes. They
are not proof of process death or ownership transfer.

The broker preserves progress capacity for its control loop and for kernel or
driver completion/reclaim work. A user process cannot consume the final worker,
queue slot, or message credit required to release resources that would relieve
backpressure.

### Heartbeats

`Ping` and `Pong` carry broker epoch, session identity, correlation ID, sender
monotonic sample, and last observed receive sequence. They diagnose a stalled
control loop, estimate local round-trip time, and help annotate traces.

Heartbeats are explicitly not ownership authority. A missed heartbeat does not:

- declare the process dead;
- close or unmap a driver context;
- release a core lease;
- permit reuse of a process, worker, class, or buffer generation;
- prove that a worker stopped;
- or authorize another process to consume a supposedly exclusive resource.

Process death comes from the pidfd. Device/context death comes from the driver
lifetime and reset protocol. Advisory accounting can close on a matching
release; exclusive core authority closes only after the kernel adapter verifies
deassignment or another authoritative terminal event occurs. Heartbeat failure
marks the session `Suspect`, stops new grants, requests revocation where
possible, and captures diagnostics.

### Connection liveness

Socket EOF or error proves the control session ended, not that the process died.
The broker moves a still-live process to `Detached`, stops new grants, and
handles current leases conservatively. The client treats connection failure as
loss of broker coordination and follows its negotiated fallback policy only
after quiescing old lease state.

## Broker restart and fallback

### Restart epoch

Every broker restart creates a new broker epoch even under systemd socket
activation. Listener ownership and a host singleton lock prevent two authorized
brokers from claiming the same active endpoint. Accepted sockets owned by the
old broker close on its death; the new broker never adopts their canonical
scheduler state.

Clients discovering EOF reconnect to the endpoint and receive the new epoch.
All old session, process, worker, class, demand, configuration, and lease IDs are
invalid in the new epoch. A client cannot replay `CoreRelease` or demand from an
old epoch to reconstruct state piecemeal.

Changing the broker epoch fences protocol messages; it does not by itself stop
a worker that was running when the old broker died. The new broker therefore
starts every managed core pool in `RestartFenced`, before accepting any new
grant decision.

For an `AuthoritativeExclusive` pool, the configured kernel authority adapter
must implement a restart barrier. It rotates or invalidates the kernel-held old
broker/dispatch generation, deassigns or freezes every worker that could execute
under it, and emits a matching whole-pool completion event. The new broker logs
that event before leaving `RestartFenced`. Client quiescence claims are
insufficient in mutually untrusted mode. If the adapter cannot establish this
barrier after a crash, the pool remains quarantined/fail-closed until process
death, core offline, or operator recovery; no new exclusive epoch is emitted.

For an `AdvisoryAccounting` pool, the new broker cannot reconstruct lost
per-lease truth. It creates a `RestartUncertainAdvisory` record covering the old
broker epoch, pool, affected interval, and possibly executing workers. Only an
explicit server policy may supersede that lost accounting and permit new
advisory grants. The uncertainty remains in the run manifest until
re-registration/release, process death, enforcement, or core offline closes it,
and the run makes no exclusive-ownership or enforced-fairness claim.

The new broker requires full credential/lifetime registration, class and worker
registration, configuration acknowledgement, and an atomic full demand
snapshot before granting. It also requires the mode-specific restart fence
above. A surviving process receives a new broker process generation while
retaining its own private task generations.

The broker persists administrative policy and audit data if configured, but no
raw process pointer, socket-owned object, outstanding cooperative lease, or
client claim is irreplaceable persistent state.

### Client reaction to broker loss

On confirmed connection loss, a client:

1. stops accepting messages and grants from the old epoch;
2. marks all old broker leases revoke-pending locally;
3. prevents grant-managed workers from starting another poll;
4. waits for current polls to return at cooperative scheduling points;
5. restores each worker to a declared safe base affinity if permitted;
6. continues mandatory completion, cancellation, and teardown progress;
7. selects fail-closed or authorized local fallback;
8. reconnects and performs full registration/rescan;
9. and resumes managed work only after the new session is ready.

A worker stuck inside a poll is recorded as an overrun. Broker loss does not
make unsafe asynchronous thread cancellation permissible.

### Fail-closed mode

Fail-closed is the default for classes whose correctness, isolation, strict
affinity, quota, or accelerator access depends on broker coordination. After
old workers quiesce, those classes remain parked. The runtime may execute only
the reserved control, completion, cancellation, and teardown work needed to
recover or exit.

Fail-closed does not discard local futures. Their demand remains in process
memory for the new full snapshot. External operations already driver-admitted
retain their driver-owned lifetime; device-accepted requests are drained or
reset-resolved according to driver semantics.

### Local fallback mode

Local fallback is enabled per process/class only by server policy and explicit
feature negotiation. It is intended for safe local computation under ordinary
Linux scheduling, not for preserving a fiction of old core ownership.

Before entering fallback, all responsive workers stop using old leases and
restore a server-approved base CPU mask within their cpuset. The local executor
then schedules only classes marked fallback-safe. It makes no exclusive-core,
global-fairness, or broker-accounting claim. Classes requiring strict reserved
cores, global ordering, broker-controlled accelerator capacity, or unavailable
isolation remain parked.

Existing accelerator operations may complete because the driver, not `fsysd`,
owns their lifetime. New accelerator submissions follow the independent driver
authorization and quota contract; if that contract depends on live broker
admission, they fail closed. Fallback never manufactures device credits from
stale demand metadata.

When a new broker becomes ready, the runtime quiesces fallback workers at poll
boundaries, sends a complete snapshot, and transitions back only on explicit
configuration and session acceptance. Work run during fallback is reported so
benchmark accounting does not compare it with broker-managed intervals.

### Same-broker session loss

If a socket closes while pidfd says the process remains alive, the old broker
marks the process detached. Version zero does not silently attach a fresh
socket to the old session. A new registration is accepted only after old
cooperative workers are known quiescent by the configured trust/enforcement
mechanism and all old lease epochs are terminal or quarantined.

In a hostile setting, a self-reported recovery acknowledgement is insufficient
to reclaim exclusive resources. The broker freezes/terminates the old process,
uses scheduler enforcement, or keeps affected resources quarantined. Trusted
development mode may permit cooperative re-registration but labels the reduced
assurance.

## Process, worker, and session death

### Authoritative process death

When the pidfd becomes ready and the kernel confirms exit, `fsysd`:

1. marks the process generation dead;
2. rejects every later session frame naming it;
3. removes all aggregate demand from policy;
4. invalidates or terminally releases its cooperative core leases;
5. retires worker and class generations;
6. notifies the driver/control adapter to observe its independent per-open
   teardown state without pretending to own it;
7. returns policy capacity to surviving processes where safe;
8. records the terminal audit event;
9. and retains bounded tombstones long enough to reject late messages.

Because the Linux process is dead, it cannot continue polling futures. Device
work may still exist and is reclaimed by the driver using context and operation
epochs. `fsysd` does not free user memory or assume Rust destructors ran.

### Orderly process unregister

An orderly runtime sends `ProcessQuiesce` after it stops new demand, releases
leases, and begins task/device shutdown. The broker stops grants and returns
`QuiesceAck`. After all worker, class, and lease state is terminal, the runtime
sends `ProcessUnregister`, receives acknowledgement, and closes.

Socket close before acknowledgement is still safe: pidfd and detached-session
handling determine lifetime. An unregister message never overrides evidence
that grants or device contexts remain active.

### Worker retirement

The runtime retires a worker only when it holds no lease and has no pending
grant/revoke message. `WorkerRetire` increments local worker-state sequence;
the broker acknowledges before the slot can be reused with a higher generation.

Unexpected thread loss is reported by the runtime if possible. The broker does
not infer an individual worker's death from process pidfd, which tracks the
thread group, or from heartbeat. A lease held by a vanished thread follows lost
lease handling until Linux accounting or configured enforcement establishes
the terminal state.

## Canonical message families

Version-zero implementations define stable numeric message codes for these
families. Request and response bodies remain bounded and contain the identities
and sequences described above.

### Negotiation and registration

- `ClientHello`, `ServerHello`, and `HelloReject`;
- `RegisterProcess`, `ProcessAccepted`, and `ProcessRejected`;
- `RegisterClass`, `ClassAccepted`, `ClassRejected`, and `ClassRetire`;
- `RegisterWorker`, `WorkerAccepted`, `WorkerRejected`, `WorkerState`, and
  `WorkerRetire`;
- `ConfigurationAck`, `ConfigurationPrepare`, `ConfigurationCommit`, and
  `ConfigurationReject`;
- and `SessionReady`.

### Demand and rescan

- `DemandUpdate` and `DemandAck`;
- `RescanRequest`;
- `SnapshotBegin`, `SnapshotChunk`, `SnapshotEnd`, `SnapshotAccepted`, and
  `SnapshotRejected`;
- and `DemandStale` for explicit diagnostics.

### Lease control

- `CoreGrant`, `CoreGrantAck`, `CoreGrantCommit`, and `CoreGrantNack`;
- `CoreRevoke` and `CoreRevokeAck`;
- `CoreRelease` and `CoreReleaseAck`;
- `CoreLeaseSuperseded` for an explicit advisory-only accounting supersession;
- and `LeaseLost` or `LeaseEnforced` notifications.

### Lifecycle and diagnostics

- `ProcessQuiesce`, `QuiesceAck`, `ProcessUnregister`, and `UnregisterAck`;
- `Ping` and `Pong`;
- `ProtocolError` with bounded machine and human detail;
- `SessionNotice` for nonfatal stale/pressure conditions;
- and `Goodbye` for an orderly transport close.

An error response does not undo a previously accepted state transition unless
the message specification explicitly defines rollback. Correlation IDs match
responses; they are not entity generations.

## State machines

The prose states below are normative logical states. Implementations may encode
them differently but must preserve transitions and terminal behavior.

### Session state

`Disconnected` has no socket. A successful accept creates `Authenticating`, in
which credentials and pidfd are acquired but no client state is trusted.
Successful hello enters `Negotiating`; process acceptance enters `Registering`;
configuration acknowledgement plus accepted full snapshot enters `Active`.

`Active` may enter `Suspect` after diagnostic timeout, `Quiescing` after orderly
shutdown, `Detached` after transport loss while pidfd remains alive, or `Dead`
after authoritative process exit. `Suspect` issues no new grants until progress
or rescan restores confidence. `Quiescing`, `Detached`, and `Dead` never return
to the same active session identity. `Closed` is terminal after resources and
tombstones are accounted for.

### Process state

`Unregistered` has no broker identity. `Registering` has staged configuration
but cannot receive grants. `Active` has synchronized demand and may receive
grants. `Draining` accepts releases and teardown but no new demand that expands
service. `Detached` is alive without a valid control session. `Dead` follows
pidfd exit. `Retired` means policy resources are reclaimed and only bounded
tombstones remain.

### Demand-class state

`Unregistered` has no effective class contract. `SynchronizedZero` and
`SynchronizedRunnable` are canonical broker views after a full snapshot or
accepted update. A sequence/configuration problem enters `Stale`; a full
snapshot in progress enters `Rescanning`. `Retiring` accepts no new demand and
waits for class leases to terminate. `Retired` rejects all generations at or
below its tombstone.

Policy can select only `SynchronizedRunnable`. `Stale` is not interpreted as
zero or nonzero truth.

### Worker state

`Registering` cannot receive a grant. `Available` can be reserved by one grant.
`GrantPending` has received or is processing `CoreGrant`. In
`AdvisoryAccounting`, a successful local bind/ack enters `Leased`. In
`AuthoritativeExclusive`, it enters `AckedAwaitingCommit`; only a matching
`CoreGrantCommit` after kernel activation enters `Leased`. Revocation enters
`RevokePending`; stopping after the current poll enters `Releasing`. Advisory
release/ack returns the worker to `Available` or `Parked`; authoritative release
enters `ReleaseVerifying` and returns it only after the kernel deassignment
event and terminal ack.

`Parked` remains registered but is not a grant candidate. `Retiring` has no new
grant and waits for terminal control state. `Lost` means worker status cannot
be established. An advisory worker whose lease was superseded enters
`SupersededAdvisory`; it is not grantable and retains an open execution-
uncertainty interval until late release, process death, enforcement, or core
offline records a terminal reason. `Retired` is terminal for its generation.

### Core state

`Offline` cannot be scheduled. An online unowned core is `Idle`. Sending a new
epoch grant enters `Granting`. In advisory mode, matching acknowledgement enters
`Running`. In authoritative mode, acknowledgement enters `Activating`; the
matching adapter event and `CoreGrantCommit` enter `Running`. A NACK before
execution returns it to `Idle` while retaining an epoch tombstone.

Sending revocation from `Running`, `Activating`, or uncertain `Granting` enters
`Revoking`. Advisory matching release can return current accounting to `Idle`.
Authoritative release enters `ReleaseVerifying`; only matching adapter
deassignment, authoritative owner death, core offline, or documented kernel
enforcement returns it to `Idle`. Timeout without authority is mode-specific.

In `AuthoritativeExclusive`, timeout enters `QuarantinedExclusive`. That state
has no transition to `Idle` or a successor `Granting` epoch without matching
kernel-verified release/deassignment, authoritative death, core offline, or
enforcement completion.

In `AdvisoryAccounting`, timeout enters `LostAdvisory`. An explicit
`AdvisorySupersede` moves the old lease into a separate unresolved tombstone,
advances the single current-accounting epoch, and permits the current core state
to enter successor `Granting`. The old tombstone is not `Idle` and remains
trace-visible even though it is no longer the current accounting epoch. A late
release closes only that tombstone.

Hot-unplug moves current state through revocation or enforcement to `Offline`
with a new topology generation and closes or annotates every unresolved
advisory interval according to the platform's stop guarantee.

### Broker restart state

A client with a broken old session enters `BrokerAbsent`. After local workers
quiesce it is either `FallbackClosed` or `FallbackLocal` according to authorized
policy. Connection to a new epoch enters `Reconnecting`; registration and full
snapshot enter `Resynchronizing`; only `SessionReady` and `SnapshotAccepted`
enter `Managed` again.

Old-epoch traffic has no transition in any new-epoch state.

## Error handling

Errors are classified as:

- negotiation incompatibility;
- authentication/authorization failure;
- malformed frame or invalid reserved value;
- limit/quota exhaustion;
- stale identity or sequence;
- configuration/topology mismatch;
- invalid state transition;
- temporary backpressure;
- liveness timeout;
- cooperative overrun;
- and internal broker failure.

A response includes stable numeric category and detail codes. Human text is
bounded, sanitized, and not parsed by clients. Temporary backpressure says
which credit or resource can make progress. Permanent authorization and major-
version errors close after the response when safe.

Malformed framing, conflicting duplicate sequences, unexpected descriptors,
credential substitution, or repeated invalid transitions quarantine and close
the session. Stale generations are normally harmless and counted, but a flood
triggers rate enforcement. Internal inability to preserve ownership state makes
the broker fail closed and restart with a new epoch rather than guess.

## Audit and security requirements

### Audit events

The broker records bounded structured events for:

- accept, credential/lifetime validation, and rejection;
- selected version/features and configuration digest;
- process, class, and worker registration/retirement;
- every effective weight, quota, hard-affinity, and permission change;
- demand stale/rescan and backpressure escalation;
- grant, acknowledgement, NACK, revoke, release, timeout, loss, advisory
  supersession, late advisory release, and enforcement;
- process pidfd death and session detach;
- broker epoch creation and restart recovery;
- local fallback authorization and entry/exit;
- malformed, stale, conflicting, or rate-limited messages;
- and driver/device reset observations relevant to policy.

Events carry broker epoch, session/process/entity generation, frame/control
sequence, authenticated UID/GID and policy identity, topology/configuration
generation, reason code, and trace-run ID. They avoid task payloads, KVS keys or
values, raw virtual addresses, secrets, and unrestricted client strings.

An advisory-supersession record additionally carries authority mode, core,
old and successor epochs, old owner identities, supersession time and reason,
and the eventual terminal time/reason if known. Trace reconciliation fails if a
successor advisory grant lacks that record, if an old epoch disappears without
a terminal reason or open-interval marker, or if any authoritative-exclusive
epoch is superseded.

### Least privilege and policy

The daemon drops unnecessary capabilities after opening required resources and
uses a service manager sandbox, filesystem restrictions, resource limits, and
seccomp/LSM policy where practical. Administrative policy is loaded from
root-controlled files and has a stable digest. Clients cannot select a policy
file or inject a cgroup path that the broker follows without kernel validation.

The socket directory is not writable by clients. Stale socket cleanup verifies
ownership and service-manager state. Only one authorized broker owns the active
endpoint and host singleton lock.

### Parser and memory safety

All message decoding uses checked addition/multiplication and validates count
times element size before allocation. The parser allocates only after charging
against per-session limits. Fuzzing covers the Rust decoder and any C boundary.
No input controls a stack-sized variable array, format string, filesystem path,
or unbounded log entry.

Unknown feature-dependent fields fail closed when they affect identity,
authorization, ordering, or ownership. Reserved fields are required to be zero
so future meanings cannot be smuggled through old implementations.

### Replay and spoofing

Unix credentials authenticate the local peer; broker epoch, session identity,
entity generations, and monotonic sequences prevent stale replay within the
local protocol model. There is no cryptographic message authentication because
version zero never leaves the kernel-local Unix socket. Copying a captured frame
to a new connection fails epoch/session/sequence checks.

A same-UID process does not inherit another process's broker identity. Passing
a socket fd, PID reuse, worker TID reuse, or replaying a class slot cannot bypass
pidfd and generational validation.

### Separation from driver security

`fsysd` metadata does not authorize memory access. The driver independently
checks context ownership, operation ABI, buffer handles, lengths, mappings,
queue credits, cancellation, reset epochs, and process teardown. A broker bug
must not let an accelerator DMA to arbitrary memory or complete another
process's request. The concrete Linux boundary is specified in
[`driver-uapi.md`](driver-uapi.md).

## Protocol invariants

All implementations and models assert:

- The broker never receives or dereferences a user future pointer.
- Only the authenticated process executor polls its futures.
- One process generation has at most one active version-zero session.
- One worker generation has at most one current lease.
- In `AuthoritativeExclusive`, one core has at most one accepted nonterminal
  lease epoch, and timeout alone can never create a successor.
- In `AuthoritativeExclusive`, a ready acknowledgement never authorizes polling;
  the worker may poll only after the authority adapter activates the exact
  tuple and the broker sends the matching `CoreGrantCommit`.
- A client `CoreRelease` never terminates an authoritative lease by itself; a
  matching kernel-observed deassignment or another declared authoritative
  terminal event does.
- In `AdvisoryAccounting`, one core has at most one current accounting epoch;
  every older unresolved epoch is explicitly `SupersededAdvisory`, is not
  represented as released, and remains traceable until a terminal event.
- Old broker, session, process, worker, class, configuration, topology, and
  lease generations cannot change current state.
- Demand is replace-state and a zero-to-nonzero transition is retained through
  backpressure or rescan.
- A partial full snapshot is never policy-visible.
- Process/class splitting cannot increase administrative process weight.
- Hard affinity is never widened or silently weakened to preference.
- A grant does not permit polling before local validation and ack enqueue.
- Revoke acknowledgement does not mean release.
- Heartbeat timeout does not mean process death or resource release.
- Process death is tied to the kernel lifetime handle.
- Socket loss does not mean process death.
- Broker restart invalidates every old protocol grant and requires full rescan.
  An authoritative pool remains `RestartFenced` until its kernel adapter proves
  a whole-pool generation barrier; an advisory successor retains explicit
  restart uncertainty.
- Local fallback never claims managed/exclusive service.
- Driver-owned device lifetime is not inferred from broker lifetime.
- Mandatory completion, release, and teardown paths retain bounded progress
  capacity under overload.

## Test matrix

### Wire-format and parser tests

Test the smallest valid frame, exact 4096-byte frame, every one-byte-short and
one-byte-long fixed body, maximum arrays, zero arrays where permitted, alignment
padding, endian fixtures, all reserved bits, unknown types/features, invalid
UTF-8 labels, integer overflow, count/length disagreement, ancillary truncation,
payload truncation, and multiple unexpected descriptors.

Round-trip golden vectors are decoded by independent implementations or a
separate reference decoder. Structure layout tests ensure compiler padding is
never wire interpretation. Fuzzers preserve malformed corpus cases that reached
stateful parsing.

### Credential and lifetime tests

Connect as authorized and unauthorized UID/GID, change permitted and forbidden
credentials, pass or inherit the socket across `fork`, attempt descriptor
transfer to another process, reuse a Linux PID after exit, enter PID/user
namespaces, close the socket while alive, die while the socket is duplicated,
and kill the process at every handshake step.

Exercise `execve` twice: first with the conforming close-on-exec descriptor and
then after deliberately clearing `FD_CLOEXEC`. The first case must end the
session. The second must remain the same authenticated process generation and
must gain no new class, weight, affinity, quota, lease, or accelerator authority.
It must not be reported as an automatically observed exec transition. If an
image-sensitive platform adapter is implemented, its separate tests must prove
that the kernel/supervisor event precedes lease invalidation and any successor
grant.

Verify that pidfd readiness, not heartbeat or `/proc` polling alone, triggers
authoritative death. Exercise the exact old-kernel pidfd acquisition path and
record whether it qualifies only for trusted mode.

### Negotiation and configuration tests

Test exact version match, overlapping minor versions, no major overlap,
unsupported required features, ignored optional features, server-required
security feature absence, maximum-frame negotiation, configuration digest
match/mismatch, class/worker caps, dynamic prepare accept/reject, commit ordering,
and topology generation change during registration.

No grant may occur before configuration acknowledgement and accepted initial
snapshot.

### Identity and sequence tests

Reuse every numeric slot with a higher generation. Deliver delayed frames for
the prior generation, duplicate identical frames, duplicate conflicting frames,
lower and skipped sequences, near-exhaustion sequences, correlation-ID reuse,
old topology/configuration references, stale releases, and every old-broker-
epoch message after restart.

Assert that no stale input changes current canonical state.

### Demand and rescan tests

Exercise zero-to-nonzero, nonzero-to-zero, count changes, saturation flags,
maximum useful concurrency, wake storms, updates racing grant, updates racing
snapshot, out-of-credit coalescing, socket `EAGAIN`, withheld broker credit,
sequence gap, coalescer overflow, explicit rescan, and configuration-triggered
rescan.

For chunked snapshots, drop, duplicate, reorder, conflict, exceed limits, time
out, use wrong generation, repeat class records, omit zero classes, and change
demand during staging. Assert that only a complete validated snapshot becomes
visible and the following newer update is retained.

### Grant lifecycle tests

Cover idle/grant/ack/run/release, grant NACK for every reason, revocation before
ack, revocation during poll, voluntary release racing revoke, duplicate grant,
duplicate ack, duplicate release, stale release after regrant, ack enqueue
followed by socket loss, grant timeout when worker may have run, over-budget
poll, affinity-application failure, worker retirement, class retirement, and
core hotplug.

Kill or stop the client control thread and worker separately at every transition.
Under cooperative mode, verify timeout enters lost/quarantined rather than
claiming authoritative release. In `AuthoritativeExclusive`, verify no successor
epoch is emitted until a client release request has been followed by matching
kernel-verified deassignment, or until death, offline, or another recorded
authoritative kernel event terminates the old epoch. Forge `CoreGrantAck`, omit
the adapter activation event, and prove that no `CoreGrantCommit` or task poll
occurs. Forge `CoreRelease`, omit the adapter deassignment event, and prove that
the core enters release verification or quarantine rather than becoming idle.
In `AdvisoryAccounting`, verify every successor after timeout is preceded by an
explicit supersession record; the old worker is not grantable; late release
closes only the old tombstone; unresolved overlap remains in the run manifest;
and the unresolved-record cap eventually quarantines the core. Under an
enforcement-enabled test, verify the recorded kernel event precedes exclusive
epoch reuse.

### Authority and policy-abuse tests

Attempt to raise process weight, multiply entitlement through many classes,
claim a CPU outside cpuset, widen hard affinity, register conflicting strict
classes, lie about ready count/oldest age, register excessive workers, spoof a
worker TID, advertise an unauthorized accelerator service, and use accelerator
metadata as a fake device credit.

Assert that server-effective policy and driver authorization remain controlling
and that abuse cannot starve reserved completion/reclaim capacity.

### Backpressure and overload tests

Fill client and server socket buffers, policy ingress, demand credits, snapshot
staging, audit buffer, and per-session quotas independently. Generate wake storms
while the socket is unwritable. Ensure the latest aggregate and sticky rescan
survive, critical grant/release messages use reserved capacity, and no unbounded
allocation occurs.

Run one abusive high-rate client beside conforming clients and verify fair
draining, throttling, bounded memory, surviving-process progress, and complete
audit counts.

### Liveness and heartbeat tests

Delay every response below and above its diagnostic bound. Drop or delay
heartbeats while demand and leases remain healthy. Keep heartbeats flowing while
a worker is stuck. Verify heartbeat state changes diagnostics and grant policy
but never releases ownership, declares process death, reuses a generation, or
triggers driver teardown.

Verify pidfd death without a final message, socket EOF while process lives, and
broker event-loop stall with open sockets.

### Broker restart and fallback tests

Terminate `fsysd` during authentication, registration, snapshot staging,
granting, running, revoking, release processing, configuration update, and
process quiesce. Start a new broker and verify a fresh epoch, complete
re-registration, complete snapshot, and rejection of every old frame.

For `AuthoritativeExclusive`, inject restart with a worker in every grant state
and prove that no `CoreGrantCommit` in the new epoch precedes the kernel
adapter's whole-pool restart-barrier event. Suppress or fail that event and
verify the pool remains `RestartFenced`/quarantined indefinitely rather than
trusting client quiescence. For `AdvisoryAccounting`, verify restart creates an
open `RestartUncertainAdvisory` record before any policy-authorized successor,
retains unresolved physical-overlap uncertainty, and disqualifies exclusive or
enforced-fairness claims.

For fail-closed classes, verify no new ordinary task poll occurs after old
workers quiesce and that completion/teardown still progresses. For authorized
local fallback, verify base affinity restoration, exclusion of unsafe classes,
absence of managed/exclusive claims, fallback interval accounting, and clean
quiescence before joining the new broker.

Test a stuck poll across broker death. It must be reported as overrun; restart
must not invoke unsafe thread cancellation or claim the old worker stopped.

### Process and worker death tests

Kill the process with zero demand, queued demand, a grant pending, a running
lease, a revocation pending, in-flight accelerator operations, staged snapshot,
and a full outbound socket. Verify surviving processes make progress, all
broker generations retire, and the driver independently drains or fails device
work without relying on Rust `Drop`.

Exit an individual worker while the process remains alive, reuse its TID,
retire/recreate its worker slot, and inject late lease messages.

### Accelerator metadata tests

Verify that accelerator-waiting futures produce no CPU-ready demand, completion
creates CPU-ready demand only when local processing is needed, metadata contains
no payload/address, unsupported services are rejected, counts saturate safely,
device-reset epoch makes observations stale, and actual driver queue credit
overrides client claims.

### Deterministic model and concurrency stress

The model enumerates reduced interleavings of demand update, grant, local wake,
ack, revoke, release, socket loss, process death, broker restart, and rescan.
Properties assert the protocol invariants after every event. Model traces use
the same message vocabulary as the implementation and become replay fixtures.

Host stress runs multiple real processes and workers for long intervals with
random bounded delays, signals, process kills, broker restarts, CPU hotplug where
safe, socket pressure, and affinity changes. It reconciles every grant epoch and
terminal process state.

### Audit and observability tests

For every accepted and rejected transition, verify one bounded structured audit
record with correlation identifiers and no payload, raw address, or unrestricted
string. Force audit-buffer pressure and verify drop counters or fail-closed
policy. Correlate demand, decision, grant, worker first poll, revoke, and release
with the event vocabulary in
[`../architecture/observability.md`](../architecture/observability.md).

## Acceptance criteria

Version zero is ready for performance experiments only when:

- independent wire fixtures and parser fuzzing pass;
- kernel peer credentials and pidfd lifetime behavior are demonstrated on the
  selected kernel;
- two processes publish aggregate demand without exposing future pointers;
- complete backpressure/rescan tests show no lost runnable transition;
- grant, revoke, release, epoch, and stale-message model tests pass;
- process death and broker restart pass at every modeled transition;
- authoritative grants require adapter activation plus `CoreGrantCommit`,
  releases require adapter deassignment, and crash restart requires the
  whole-pool fence before any successor commit;
- heartbeat loss is shown not to change ownership authority;
- fail-closed and any enabled local fallback behave as specified;
- authority tests cannot self-raise weight, affinity, quota, or accelerator
  access;
- mandatory completion and teardown progress survives client overload;
- and traces can reconstruct a core grant through a process-local future poll
  without implying that `fsysd` executed that future.

Any benchmark using cooperative leases additionally states whether grants were
advisory under ordinary Linux, constrained by affinity/cpuset, or enforced by a
kernel scheduler mechanism. Protocol conformance alone is not evidence of
exclusive physical-core ownership.
