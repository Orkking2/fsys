# Trust and threat model

## Status and purpose

This chapter defines what `fsys` trusts, what it treats as hostile, which
failures it must contain, and which security claims are permitted in each
deployment mode. It is a provisional architecture contract. It does not claim
that the current placeholder crate implements any of these properties.

The distinction between a trusted laboratory experiment and a mutually
untrusted multi-process system is fundamental. A design that is acceptable when
one researcher owns every process may be unsafe when two users can submit
descriptors concurrently. Performance results from the trusted mode must not be
presented as evidence of isolation. Conversely, the isolated mode must not rely
on cooperative behavior that an untrusted process can simply decline to
provide.

This document is prose-first and contains no architecture diagram. Data paths
are stated as ordered ownership transfers so that the component responsible for
each validation, wakeup, and cleanup step is unambiguous.

## Security vocabulary

The words **trusted**, **assumed**, **untrusted**, and **contained** have
different meanings here.

A trusted component is allowed to make a security decision on behalf of the
system. Compromise of that component can invalidate at least one stated
security goal. Trust does not imply that the component is bug-free; it means
that the architecture relies on its correct behavior and therefore subjects it
to stronger review and testing.

An assumption is a condition supplied by the platform or deployment. Examples
are an IOMMU that actually enforces the programmed translation, a PLIC whose
trigger behavior matches the platform contract, or a lab operator who loads the
artifact named in the manifest. An unmet assumption narrows or invalidates a
claim even when all `fsys` code behaves as written.

An untrusted component may be buggy or deliberately adversarial. Data from it
is validated before it becomes a pointer, array index, resource identity,
scheduling authority, DMA address, or device command. Correctness must not
depend on the component eventually calling a cleanup API.

A contained failure can deny or corrupt the failing owner's own work but cannot
escape the declared containment boundary. Some hardware only supports a
device-wide reset, so not every accelerator failure can be contained to one
process. Such limitations are recorded explicitly instead of being called
process isolation.

Security claims always name a deployment mode, platform manifest, software and
gateware revision, enabled features, and residual limitations. There is no
unqualified claim that “`fsys` is secure.”

## Deployment modes

### Trusted single-user research mode

Trusted single-user research mode is the initial bring-up and performance
environment. One researcher or one coordinated team controls the host, all
participating processes, runtime configuration, broker, driver, bitstream, and
software payload. Applications are expected to follow queue ownership and
cooperative scheduling rules. They may still crash or contain ordinary bugs,
so generations, checked arithmetic, bounded queues, reset, and teardown remain
required.

This mode permits explicitly labeled diagnostic or performance shortcuts. A
process may receive a directly mapped submission fast path, use polling, share
a service namespace, omit an IOMMU when the board cannot provide one, or run
with a broker whose shared pages assume cooperative writers. Each shortcut is a
feature in the run manifest. It is never silently enabled by a release build.

Trusted mode supports claims about functional semantics, queue behavior under
conforming clients, performance, and recovery from tested accidental failures.
It does not support claims that one participant is protected from another
participant, that a malicious process cannot program the device incorrectly,
or that CPU time is fairly enforced against a non-yielding task.

The hardware completion queue remains driver-owned in this mode. Keeping that
ownership constant avoids one interrupt and reset design for experiments and a
different one for isolation. A trusted fast path may reduce submission copies,
but it does not give user space the hardware completion head.

### Mutually untrusted multi-process mode

Mutually untrusted multi-process mode treats every user process, including its
Rust runtime, as potentially malicious with respect to every other process and
to system availability. Participating processes may share a Linux user ID or
belong to different users; same-user placement is not itself authorization.
Processes can race syscalls, mutate shared memory, submit malformed values,
duplicate messages, retain stale handles, pass file descriptors, fork, exit
without cleanup, consume their full quota, and execute CPU code that never
yields.

This mode requires all of the following:

- Linux or a custom kernel enforces address spaces, credentials, user-copy, and
  preemption.
- The trusted driver owns MMIO, hardware submission authority, the hardware
  completion head, device reset, interrupt acknowledgement, and DMA or Cohort
  MMU mappings.
- A user descriptor is copied into trusted storage and validated before a
  trusted hardware descriptor is published. Hardware never rereads the
  mutable user descriptor that was validated.
- Every queue, buffer, operation, service namespace, allocation, and scheduler
  domain is bound to a non-reused context identity and generation.
- The device either enforces context-specific memory reachability or is
  quiesced and fully retargeted between contexts. Concurrent contexts are not
  enabled merely because the register interface exposes a context number.
- Quotas and reserved progress prevent one user from consuming memory or
  execution capacity needed to drain completions, resolve faults, reclaim
  mappings, or tear down a dead process.
- Linux timer preemption, `sched_ext`, or an equivalent kernel mechanism bounds
  CPU denial. A cooperative future quantum alone is not enforcement.

An implementation that lacks one of these properties can still run in trusted
research mode, but it cannot advertise mutually untrusted isolation.

### Compatibility and cooperative co-execution

There may be an intermediate configuration in which several applications agree
to share a broker instance, as in an HPC co-execution experiment, but are not
treated as hostile. This is a trusted-mode configuration, not a third security
level. Calling the processes “independent” or placing them in different address
spaces does not imply that malicious shared-memory writes, lock-owner death, or
denial of service are contained.

The nOS-V comparison follows this rule. nOS-V is a user-space runtime whose
cross-process sharing must be configured. Its mechanisms are useful research
inputs, but neither a common node nor a common shared-memory name constitutes an
`fsys` authorization decision.

## Trusted computing base

### Kernel and core operating-system mechanisms

In the Linux-first system, the Linux kernel is the root enforcement component.
The threat model relies on its process address spaces, page tables, credential
checks, file-descriptor semantics, scheduler preemption, memory pinning, DMA and
IOMMU APIs, interrupt subsystem, and object lifetime rules. A kernel compromise
or an attacker with arbitrary kernel-memory access is outside the containment
claim.

The exact kernel revision and configuration are part of the trusted computing
base. Security behavior cannot be inferred from a current upstream manual when
the board runs an older Cohort branch. Required hardening and debugging options,
known vulnerabilities, local patches, module-signing policy, and taint state are
recorded with the platform artifact.

A custom research kernel becomes the corresponding root only after it
implements and verifies the same classes of mechanism. Rust memory safety does
not substitute for page-table isolation, safe user-copy, timer preemption,
interrupt-context discipline, or DMA containment.

### Device driver

The `fsys` driver is trusted for device discovery, context creation, credential
association, descriptor validation, buffer registration, construction of
hardware-visible commands, MMIO, hardware queue ownership, interrupt handling,
completion validation, reset, and teardown. It is deliberately small compared
with the user runtime and policy experiments.

The driver is the sole consumer of every hardware completion queue. Device
producer state and driver consumer state are not writable by a user process.
The driver converts each valid hardware completion into kernel-owned operation
state and then publishes a sanitized result to a distinct per-context user
delivery queue. That `UDQ` is consumed through one of two modes: copied `read`,
where the driver copies records and advances the physical authoritative head on
the runtime's behalf, or mapped delivery, where the runtime writes only an
untrusted proposed head and the driver validates and commits it. User space
directly advances neither the authoritative `UDQ` head nor the hardware
completion head.

The driver does not poll Rust futures and does not accept user callback or
waker pointers. It signals a pollable file, wait queue, or supported
`io_uring` command after publishing user-visible result state. The process
runtime converts that result identity into a process-local wake.

### Gateware and accelerator logic

The configured bitstream, Cohort engine, memory transaction engine, accelerator
wrappers, completion-notification extension, and generated vendor IP are trusted
to obey the qualified hardware contract. RTL bugs are nevertheless modeled as
fault sources: malformed completions, out-of-range accesses, stale transactions,
interrupt storms, missing interrupts, failure to quiesce, and reset failure all
receive tests and containment behavior.

Loading arbitrary user-supplied gateware is outside mutually untrusted mode. A
bitstream can bypass every driver validation by becoming a bus master, observing
coherent traffic, or forging interrupts. Only an artifact authorized by the lab
deployment policy may be loaded when isolation claims are made.

### Firmware, boot chain, and platform configuration

OpenSBI or other firmware, the Linux payload, device tree, boot ROM behavior,
FPGA configuration, clocks, reset network, PLIC routing, and memory map are
trusted platform inputs. A wrong device-tree range or interrupt trigger mode can
invalidate isolation as effectively as a driver bug.

`system.bit`, `fw_payload.bin`, RISC-V ELF programs, device trees, kernel
modules, and later flat kernel images are separate artifacts. Their identities
and loaders are recorded separately. A matching filename is not an authenticity
check.

### Broker and policy service

The initial `fsysd` broker is trusted for global resource-policy integrity,
fair accounting, admission configuration, and generation of core grants. A
compromised broker may starve processes, leak policy metadata, or cause excessive
handoffs. It is not trusted to map device memory or bypass the driver's context,
buffer, and operation checks.

This separation limits broker compromise: the broker can damage scheduling and
availability, but a forged grant or accelerator choice must not grant access to
another process's memory. Driver UAPI checks use kernel-observed identity and
driver-owned capabilities rather than trusting a PID or buffer address supplied
by `fsysd`.

The deterministic scheduler model is not itself an enforcement boundary. The
broker adapter that authenticates clients, bounds messages, and realizes model
effects is part of the trusted component.

### User runtime and applications

In mutually untrusted mode, the user runtime, its executor, futures, application
code, process-local queues, shared-page contents, mapped user-delivery proposed
consumer position, user tags, and policy hints are untrusted. In copied `read`
mode no user-writable `UDQ` head exists. In mapped mode the proposed position
has no resource-reclamation effect until the driver validates and commits it.
Safe Rust in the runtime is valuable for reducing bugs but does not change this
classification.

The runtime is authoritative only for its private language objects. It owns the
pinned future and decides which local future an authenticated result should
wake. It is not authoritative for hardware completion, resource ownership,
credentials, CPU entitlement, or whether a device mapping may outlive the
process.

### Toolchain and operators

The synthesis tools, compiler, linker, dependency resolver, build scripts,
artifact store, and people permitted to program the board can change executable
behavior. They are supply-chain trust inputs, not incidental conveniences.
Trusted-mode experiments may rely on a manually controlled lab workflow.
Mutually untrusted claims require access control and artifact provenance
appropriate to the lab's threat model.

## Assets and security goals

### Process memory and task state

One process must not read, modify, DMA to, free, complete, cancel, or wake
another process's future storage, registered buffers, queue state, operation
slots, KVS namespace, or arena allocations without an explicit shared
capability. Raw virtual addresses and Rust pointers are never cross-process
authority.

A task is polled only by its owning executor and at most once concurrently. A
malformed device completion or broker message cannot become a `RawWaker`,
function pointer, vtable, or unchecked task pointer. Generation checks prevent
stale events from targeting a reused slot.

### Kernel memory and control flow

User input and device output must not cause an out-of-bounds kernel access,
integer overflow, use after free, double completion, invalid function call,
sleep in atomic context, or unbounded interrupt loop. No user can forge a
kernel task identity or invoke a kernel future's waker.

Every user-derived length, offset, capacity, stride, index, feature bit, and
handle is checked before address formation. Every device completion is parsed
as untrusted input even though the configured RTL belongs to the trusted
computing base; hardware and integration faults remain possible.

### Device and service state

A process must not configure MMIO, change another context's queue addresses,
acknowledge another context's fault, reset a device without authority, or use a
service handle outside its rights. Every driver-admitted operation receives one
terminal user disposition, and every device-accepted request receives one
hardware completion or explicitly scoped reset outcome. Unread hardware
completions are not overwritten.

KVS contents and allocator extents are isolated by context or explicit shared
namespace capability. Reset, reuse, and reassignment do not expose residual data
when the service contract promises scrubbing or zeroing.

### Scheduling and availability

An untrusted process cannot claim an unauthorized strict affinity, priority,
weight, deadline class, CPU mask, accelerator instance, or memory domain.
Unprivileged policy fields are hints or are bounded by an administrator-created
entitlement.

The system reserves progress for interrupt handling, completion draining,
device-fault work, memory reclaim, process teardown, and broker control. One
tenant's full queue or non-yielding future cannot permanently prevent those
paths from running when mutually untrusted availability is claimed.

Availability is scoped to the hardware's real failure domains. If a device
offers only a global reset, a faulty context may disrupt other contexts during
recovery. The report states that limitation and measures the disruption.

### Research evidence and artifacts

Run manifests, traces, conformance vectors, benchmark results, source locks,
and artifact hashes are integrity-sensitive research assets. Results must remain
associated with the exact code, bitstream, payload, configuration, security
mode, and invalidation events that produced them.

An attacker or accidental script must not be able to replace a bitstream while
retaining its old manifest, delete failed runs from the evidence set, or relabel
a trusted-mode result as an isolated-mode result.

## Threat actors and failure sources

The mutually untrusted model includes a local process that can issue any UAPI
call available to its credentials, use many threads, create adversarial timing,
map and unmap memory, change page protections, fork, execute another image, pass
file descriptors, send signals, exit abruptly, and submit every possible byte
pattern. It may coordinate with another process.

The model also includes a buggy but nonmalicious runtime that violates SPSC
ownership, publishes before initialization, reuses a stale handle, loses its
local wake, passes the wrong direction, forgets to drain, or crashes while
holding local state.

Device and platform failures include malformed or duplicate completion records,
stale epoch output, out-of-order completion, translation faults, interrupt loss
or storms, queue-position corruption, reset during every request phase, failure
to quiesce, clock/reset-domain bugs, and DMA continuing after software believes
the device stopped.

Broker failures include malformed client messages, process-ID reuse, duplicate
grant acknowledgement, a client dying during handoff, broker restart, shared
page corruption, policy event flooding, and a broker that stops making progress.

Operational and supply-chain failures include loading the wrong `system.bit`,
pairing a bitstream with the wrong `fw_payload.bin`, booting an unexpected
kernel or device tree, using unpinned submodules, accepting generated IP from a
different tool version, exposing a debug feature in a result, losing raw data,
or programming the wrong shared board.

## Explicitly out-of-scope attackers

The initial mutually untrusted process claim does not defend against an
attacker with arbitrary kernel execution, root-equivalent board-programming
authority, physical probes, malicious FPGA configuration authority, compromised
synthesis or compiler binaries, or invasive attacks on DRAM and buses. These
actors control or bypass the declared trusted computing base.

Remote network attackers are out of scope until a network-facing `fsys` API is
defined. If remote control is later added, authentication, encryption, replay
protection, request limits, and network-parser hardening require their own
threat-model extension.

Strong timing- and power-side-channel resistance is also out of scope for the
first isolated mode. This limitation does not permit direct reads of another
process's data; it means shared-resource timing may reveal workload-dependent
information. Side-channel scope is described in more detail below.

## Process identity and credentials

### Per-open context identity

The kernel creates a fresh context for each successful device open or explicit
context-creation request. Its identity contains a driver-owned slot, a
generation, and a random or otherwise non-guessable cookie where useful for
defense in depth. The file object, not a PID written in a descriptor, is the
primary authority.

The driver records the creating credential and memory context needed by the
selected mapping model. Linux PIDs are diagnostic fields because they wrap and
can be observed or reused. A process-instance identity used by the broker is
bound to a kernel-observed lifetime object such as a pidfd and to the driver's
context generation.

Threads sharing the authorized process memory context may use the context
according to the runtime's serialization rules. A caller from a different
memory context does not gain buffer or queue authority merely because it has the
same numeric UID, PID namespace view, or copied context ID.

### Credential changes

Administrative operations recheck current credentials when required. The
driver documents whether normal data operations use credentials captured at
open, current credentials, or both. Set-user-ID transitions, user namespaces,
and container boundaries are not left to accidental file-descriptor behavior.

The broker authenticates a local connection from kernel-provided peer
credentials and binds it to a process lifetime. It never trusts a client-sent
UID or PID. Administrative policy changes use a separate endpoint and stronger
authorization from ordinary demand publication.

### File-descriptor passing

The default context is non-transferable. Sending its file descriptor with
`SCM_RIGHTS`, duplicating it through another process, or reopening a path does
not transfer the registered buffers, queue mappings, or service allocations.
Operations from a non-owner memory context fail without modifying the context.

If cross-process sharing becomes necessary, it uses an explicit export/import
operation. The owner chooses a rights subset and the driver creates a new
revocable capability tied to the recipient's kernel-observed identity. The
export states whether it permits submission, completion observation, buffer
use, namespace access, reset, or administration. A shared capability does not
implicitly transfer ownership of existing in-flight operations.

Revocation stops new use, waits for or fails in-flight work according to the
contract, invalidates the exported generation, and wakes blocked holders with a
terminal status. Revocation is not considered complete while the device can
still access a mapping obtained through the capability.

### Fork and exec

Driver mappings are non-inheritable by default where Linux permits, and context
file descriptors are opened close-on-exec by the supported runtime. A forked
child that nevertheless inherits a descriptor cannot submit, propose mapped
user-delivery consumption, invoke the driver commit operation, or unregister
parent memory until it explicitly creates or imports an authorized context.

The driver defines behavior for `fork` at every point: before queue creation,
with registered buffers, with in-flight requests, while blocked in `poll`, and
during reset. The supported default is that the parent retains ownership and
the child sees operations fail closed. This avoids two processes accidentally
becoming producers or consumers of one SPSC endpoint.

After `exec`, the old address space and its mappings are gone. Any descriptor
that survives a missing close-on-exec flag remains unusable for data operations
until the documented ownership rule is satisfied. The trusted cleanup path does
not assume that the new image understands `fsys`.

## Capabilities and handles

A numeric handle is not secret and is not authority by itself. Authority comes
from the per-open context plus a live driver-owned object whose slot, generation,
owner, type, and rights match the operation. Guessing another process's handle
number must yield the same rejection as any other invalid handle.

Capabilities are typed. Queue, buffer, operation, KVS namespace, arena,
allocation, scheduler-domain, and administrative capabilities cannot be
substituted for one another even if their integer fields coincide. Rights such
as device-read, device-write, submit, observe, allocate, free, share, reset, and
administer are explicit and monotonically reduced on delegation.

Every lookup validates:

- capability type and ABI version;
- owner context and context generation;
- object slot and object generation;
- requested rights and access direction;
- current lifecycle state;
- reset or device epoch;
- and operation-specific ranges, alignment, and quotas.

Generation wrap is specified rather than dismissed as impossible. Reduced-width
models test wrap behavior. A production namespace with exhausted safe identity
space is retired or reset through a larger epoch before reuse.

Capabilities cross a process boundary only through a kernel-mediated transfer.
A broker ticket may refer to a driver context by opaque identity, but the broker
cannot mint a usable device capability.

## Queue ownership and trusted data paths

### Why four logical queue stages exist

Mutually untrusted mode distinguishes user intent from device commands and raw
device output from user results. The logical data path has four queue roles,
which may use copying APIs instead of literal shared rings in an early
implementation:

1. A process publishes intent to its user submission queue or issues a submit
   syscall. The process is the untrusted producer and the driver is the trusted
   consumer.
2. The driver copies and validates the intent, retains referenced resources,
   assigns canonical operation identity, and publishes a trusted descriptor to
   the hardware submission queue. The driver is its sole producer and the
   device is its sole consumer.
3. The device publishes to the hardware completion queue. The driver is the sole
   consumer; it acquires and copies an entry without yet advancing the hardware
   completion head.
4. The driver validates and terminalizes the outcome, then secures its
   pre-reserved disposition by publishing a sanitized result to the per-context
   user delivery queue or committing another defined terminal disposition. Only
   then does it advance the hardware completion head. The driver is the sole
   user-delivery producer and that process runtime is the sole logical consumer;
   the driver performs the physical user-delivery head commit under the selected
   copied or mapped delivery mode.

The hardware completion queue and user delivery queue are different objects
with different trust and lifetime rules. A driver interrupt bottom half drains
the former. A user reactor awakened through `poll`, `epoll`, or
`IORING_OP_POLL_ADD` drains the latter. Saying that both “drain completions”
must never be interpreted as both advancing one hardware head.

The operation table in trusted kernel memory connects the two. It remembers
the hardware request identity, owner, retained buffers, expected service,
terminal state, and user-visible request tag. It does not contain a process
future pointer.

### User submission validation

A mapped user submission page is mutable while the driver reads it. The driver
copies a complete bounded record into kernel-owned storage before interpreting
it. It then validates the snapshot and constructs a new hardware descriptor.
Validation followed by letting hardware reread the mutable user slot is
forbidden because it creates a time-of-check/time-of-use race.

A torn or concurrently modified snapshot is still treated as arbitrary untrusted
bytes. Validation therefore cannot rely on two fields having been written by a
well-behaved producer in a particular order for memory safety. A sequence field
or publication protocol can reject instability, but every accepted combination
must independently be safe.

The driver assigns or validates the canonical context, request generation,
buffer mapping, address, length, access direction, and service limits. User tags
are copied as opaque data and never dereferenced. Unknown reserved bits and
unsupported versions are rejected before hardware publication.

### Hardware submission ownership

The driver is the default hardware submission producer in isolated mode. It
serializes multiple process and thread sources onto one or more SPSC hardware
queues, or owns one producer endpoint per hardware context. The selected
topology is a platform capability and cannot change SPSC ownership implicitly.

A trusted-mode direct submission experiment may allow a process runtime to own
a hardware submission tail after exclusive registration. That feature disables
mutually untrusted isolation claims for the context unless an independently
verified device-side validator and memory-protection mechanism makes every
descriptor safe. It remains visible in the artifact and run manifest.

### Hardware completion ownership

Only the driver reads and advances a hardware completion head. The hardware
tail, descriptors, interrupt cause, and head are not user writable. The driver
checks queue and device epoch, context, request slot and generation, service,
status, returned lengths and handles, and terminal-state legality before
validating and terminalizing a completion.

Before release-advancing the hardware completion head, the driver commits one
terminal operation state and secures its pre-reserved downstream disposition by
publishing a `UDQ` record, completing a retained command, or committing the
defined orphan/reset disposition. Releasing the hardware slot therefore returns
only its hardware-completion credit. A published `UDQ` record retains its
delivery credit until copied `read` advances the physical head or the driver
validates and commits a mapped proposed head.

A malformed completion cannot select an arbitrary process or task. The owner is
recovered from the kernel operation table indexed by a validated hardware
identity. A device-supplied user tag is compared with or replaced by the trusted
stored value before delivery.

Duplicate and stale completions are counted and ignored or trigger the defined
context reset. A completion that would access an absent operation, release the
wrong buffer, exceed a declared output length, or complete an already terminal
state is a device fault, not a request to improvise recovery.

### User delivery queue

Each context receives a distinct bounded delivery stream. The simple baseline
uses `read`: after each whole sanitized record is copied successfully, the
driver advances the physical, authoritative `UDQ` head on behalf of the logical
runtime consumer. A mapped fast path places driver-written descriptors and
producer state on pages that are read-only to user space and isolates an
untrusted proposed consumer head on a user-writable page.

In mapped mode, writing the proposal does not advance the authoritative head or
reclaim anything. A context ioctl acquire-loads the proposal, validates current
epoch, monotonic progress, published tail, and capacity bounds, and only then
commits the physical `UDQ` head and returns credits. A malicious proposal can at
most request discarding that context's own unread results; it cannot expose
another context, release resources outside already terminal delivery records,
or move the hardware completion head. Copied and mapped consumption are
mutually exclusive for one `UDQ` epoch.

The kernel operation reaches its terminal state independently of whether the
process drains promptly. Delivery backpressure is bounded. When a user delivery
queue is full, version zero relies on the delivery disposition reserved before
each operation was driver-admitted, so terminal records for all
driver-admitted operations still fit and new driver admission stops. A later
negotiated bounded trusted backlog must participate in the same credit
calculation. The driver may close or reset a persistently stalled context under
documented policy, but it never overwrites an unread result or allocates
unbounded kernel memory.

Poll readiness is derived from trusted delivery state or a terminal context
condition. A user cannot forge readiness for another context by modifying its
own mapped consumer page.

### Notification and lost interrupts

The completion ring is authoritative for data, but durable data alone cannot
wake a CPU after a permanently lost edge. The hardware/driver contract must
provide a level condition, a guaranteed retrigger when an armed pending cause is
unmasked, or another qualified liveness mechanism. Sticky status without a
delivery guarantee preserves safety but not wakeup liveness.

Interrupt handlers perform bounded work. The hard handler captures and masks or
acknowledges causes; deferred driver work owns hardware CQ draining. The user is
notified only after sanitized delivery state is published. Page-fault and
completion causes remain distinct even if they share a PLIC source.

## Memory registration and device access

### Registration boundary

The driver accepts a virtual range, access direction, and limits through a
versioned UAPI. It checks arithmetic, ownership, page permissions, quotas,
alignment, and platform constraints; pins or otherwise stabilizes the pages;
creates the device mapping; and returns a typed generation-tagged handle.

An in-flight operation retains references to every mapping it can access.
Unregistration first prevents new lookup, then waits, cancels, fails, or resets
until hardware can no longer access the mapping. Only then does it unmap and
unpin pages and advance the generation.

User `munmap`, `mprotect`, thread exit, process `SIGKILL`, and skipped Rust
destructors are expected events. Trusted per-open teardown owns the final
cleanup.

### Cohort MMU path

For a Cohort engine using process virtual addresses, the driver programs only
the page-table root and context state belonging to the operation owner. MMU
notifiers, page-table changes, device TLB invalidation, page faults, and context
reuse are part of the security boundary.

Before one hardware context ID is assigned to a new process, the old engine is
quiescent, pending walks have ended, the device TLB is invalidated, the old
epoch is rejected, and the new translation root is installed. An address match
after PID or virtual-range reuse does not make an old request valid.

Demand fault recovery is optional. The first isolated implementation may pin
all device-accessible pages and treat a Cohort page fault as a request failure.
If faults are recoverable later, the fault record is bound to context and
request generation before mapping changes are made.

### Conventional DMA or IOMMU path

For a DMA backend, the driver uses device addresses returned by the platform's
DMA/IOMMU API. It does not expose physical addresses or accept a user-provided
DMA address as authority. Direction, lifetime, cache synchronization, and
unmapping follow the qualified platform API.

If an IOMMU exists, each context receives an isolated domain or a reviewed
shared-domain scheme whose mappings cannot overlap without explicit sharing.
IOMMU faults identify the context where the platform permits and trigger
bounded fault handling and teardown.

If no IOMMU or coherent context-tagged MMU exists, mutually untrusted concurrent
device access is allowed only if hardware is restricted to a driver-owned
staging region and the driver copies data across the process boundary. Direct
DMA to arbitrary process buffers is not called isolated on such a platform.

### Coherent and non-coherent queue memory

The platform contract states whether queue control fields, descriptor arrays,
and data buffers are coherent, uncached, or streaming-DMA memory. These may have
different answers.

For non-coherent queue memory, CPU acquire/release atomics do not refresh or
clean cache lines by themselves. Device-written control state is synchronized
before the CPU loads it. CPU-written descriptor contents and the newly published
tail are made device-visible in the required order before a doorbell. The
consumer's newly published head is likewise made visible before the producer
uses it as credit. A backend that cannot express these operations must use
coherent or uncached control storage instead of pretending the ordinary atomic
ring is sufficient.

## Broker isolation and scheduling authority

### Client registration

The broker creates a fresh process-domain generation only after authenticating a
local control connection and associating it with a kernel-observable process
lifetime. Registration includes protocol version, declared runtime capabilities,
administrator-provided entitlement, and the driver context identities the
caller is permitted to reference.

Client shared pages and messages are untrusted. The broker bounds lengths and
counts, rejects stale sequence numbers, copies mutable records before use, and
never follows a user pointer. One client's parse failure or queue overflow does
not corrupt canonical policy state.

### Tickets and hints

A runnable ticket is policy input, not executable authority. It names an owner
generation and bounded class, affinity, concurrency, and cost fields. It never
contains a future, callback, waker, kernel pointer, raw user pointer, file
descriptor number assumed to be valid in another process, or DMA address.

Unprivileged clients cannot increase their weight, priority class, CPU set,
accelerator rights, memory reachability, or maximum concurrency beyond their
entitlement. Preferred affinity and declared cost are hints. Strict constraints
are intersected with permitted resources and rejected if the result is empty.

### Core grants

A broker grant authorizes a process runtime to use an opportunity; it does not
transfer a future or override the kernel. Every grant carries core, process,
worker, epoch, and bound. The client acknowledges the exact epoch. Late accept,
release, or revoke messages cannot affect a newer lease.

In `AuthoritativeExclusive`, that acknowledgement reports readiness only. The
kernel authority adapter must activate the exact tuple and the broker must send
the matching commit before polling; a later client release likewise remains a
request until the adapter proves deassignment. Advisory mode makes neither
enforcement claim.

On ordinary Linux, grants are cooperation and accounting unless enforced by
cpusets, the kernel scheduler, or `sched_ext`. The security report says which
mechanism is active. A pthread affinity mask alone is not proof that no other
task runs on the core or that a non-yielding process can be evicted on the
broker's desired boundary.

### Broker failure and compromise

Clients detect broker generation change. They stop accepting old grants and
invalidate them for new polling and control, mark their local workers
revoke-pending, and retain enough old lease and uncertainty state to reconcile
mode-specific quiescence. An authoritative pool needs the kernel adapter's
whole-pool restart fence before a new commit; an advisory pool preserves any
restart uncertainty even if policy later supersedes its accounting. Fallback to
ordinary Linux scheduling is permitted only when server policy authorizes
fallback and protocol
negotiation classified the affected task class as fallback-safe. Without both
conditions, the client fails closed: it starts no more broker-governed tickets
and quiesces or shuts down the affected local execution domain. The driver
continues to own mappings, hardware queues, completions, and reset; broker loss
cannot strand the driver behind a broker-owned lock, and already driver-admitted
operations still reach their defined terminal dispositions.

A broker watchdog and service manager can restart the process, but restart does
not restore fairness automatically. Canonical entitlements and administrative
configuration come from protected files or another trusted controller, not
from reconnecting clients.

## Service and accelerator data isolation

### Echo and diagnostic services

Echo returns only bytes from the caller's inline request or registered buffers.
Test-only fault injection and selected-error operations require a diagnostic
capability and are disabled for ordinary untrusted contexts. One process cannot
delay, corrupt, or inspect another process through a globally writable test
register.

### KVS namespaces

The default KVS namespace is private to one device context. The service resolves
namespace authority from trusted context configuration, not a numeric namespace
chosen in each descriptor. Shared namespaces require an explicit capability
that defines participants and rights such as get, store, replace, or administer.

Keys and values are treated as sensitive user data. Hardware table tags include
namespace identity and epoch. Collision handling, eviction, reset, debug readout,
and trace records cannot cross namespaces. If physical storage is reassigned,
the implementation scrubs residual values before the new owner can observe it
or states clearly that mutually untrusted confidentiality is unsupported.

### Arena allocations

The allocation service operates only on driver-registered arenas. A returned
allocation handle contains no dereferenceable cross-process pointer. Owner,
arena, offset, length, alignment, slot generation, and service epoch are checked
on every use and free.

An extent is not recycled while any CPU or device operation retains it. Memory
given to another security domain is zeroed or scrubbed at the boundary promised
by the service contract. Invalid, stale, cross-owner, and double frees do not
change allocator state.

Shared arenas require explicit rights and a revocation protocol. They are not
created by passing an allocation's numeric handle to another process.

### Accelerator scratch state and context switches

Accelerator registers, pipelines, caches, TLBs, BRAM tables, partial results,
debug FIFOs, and performance counters can retain context data. The platform
contract identifies which state is tagged, flushed, partitioned, or shared.

A switch between mutually untrusted contexts either preserves state only behind
context tags with checked access, or reaches a quiescent boundary and clears the
state that could reveal or affect the prior owner. If the accelerator cannot do
this, it is dedicated to one security domain or restricted to trusted mode.

Counters exposed to a user are scoped or sanitized. A global counter that
reveals another process's exact activity is administrative telemetry, not an
ordinary per-context mapping.

## Quotas and denial of service

### Resource quotas

Each process context has bounded limits for:

- contexts, hardware queues, user submission queues, and delivery queues;
- registered and pinned bytes, mappings, pages, and arenas;
- task tickets, broker ingress records, workers, and blocking workers;
- outstanding, driver-admitted, device-accepted, cancellable, and orphaned
  operations;
- KVS entries and bytes, allocation objects and live bytes;
- delivery records retained after user backpressure;
- interrupt, fault, reset, cancellation, and control-operation rate;
- trace bandwidth and stored diagnostic data;
- and CPU and accelerator service entitlement.

Limits exist at per-context, credential/cgroup, device, and system levels where
needed. A process cannot create many contexts to multiply a per-context quota
without also encountering an aggregate owner quota.

### Admission and backpressure

Admission checks all resources needed to finish or fail an operation. On the
protected Linux version-zero path, driver admission atomically reserves an
operation slot, retained mapping references, bounded user-delivery capacity or
a terminal-state retention slot, and hardware-completion or scoped-reset
capacity. Device acceptance consumes that already-reserved hardware entitlement
and never creates an unbudgeted completion obligation.

A generic backend may defer only the hardware-completion reservation after
driver admission if it atomically acquires that credit before device acceptance
and backpressures publication or device consumption until then. The
driver-admitted operation keeps its bounded terminal user disposition throughout
that wait. Broker acceptance reserves bounded ingress or coalesces demand with
a rescan obligation.

Backpressure is returned as a typed state; it is not converted to unbounded
allocation. A malicious process that stops draining is throttled or its context
is closed according to policy. Other contexts continue where the hardware
provides independent progress.

### Interrupt and fault denial of service

The driver masks and rate-limits a source that storms while preserving enough
status to diagnose and resolve device-accepted work. Hard interrupt work is
bounded; draining, fault resolution, and reset happen in deferred contexts with
budgets.

Rate limiting cannot discard the only completion or fault state needed for
correctness. If a context repeatedly faults or produces invalid completions, the
driver isolates and resets that context when supported, otherwise escalates to
the documented device reset and reports collateral impact.

### CPU denial of service

The local future executor is cooperative, but mutually untrusted process
availability relies on kernel preemption. A future that loops inside one poll
can monopolize its pthread but cannot be allowed to monopolize every CPU or
reserved completion worker indefinitely.

The broker caps event rates, decision work, and grant churn. Scheduling
arithmetic is checked or saturating. Tie breaking is deterministic. Reserved
kernel/device progress is independent of user-reported readiness.

### Service-level denial of service

KVS hot keys, allocator fragmentation, long accelerator requests, and service
chains can create head-of-line blocking. The service advertises bounds or an
admission class for expensive operations. Per-context queues and fair device
arbitration prevent one context from occupying all device-acceptance and
completion credits where hardware resources permit.

Initial accelerator graphs are acyclic. A future cyclic graph requires a credit
and escape proof that remains valid when one participant stops consuming.

## Reset, teardown, and recovery

### Process exit

The kernel observes file and memory-context lifetime without relying on a user
heartbeat or destructor. On owner death, the driver rejects new submissions,
marks the context closing, stops user delivery, quiesces its hardware work,
resolves driver-admitted operations and the hardware outcomes owed by
device-accepted requests, invalidates mappings and epochs, and only then unpins
or reallocates memory.

The broker invalidates the process generation, demand, and grants from a
kernel-observed lifetime event. Late shared-memory messages and PID reuse cannot
resurrect the domain.

### Context reset

Reset authority is a capability distinct from submission. An unprivileged
process can request reset of its own context, but the driver decides whether the
hardware supports that scope and whether escalation affects other contexts.
Device-wide reset requires administrative authority or an automatic recovery
rule declared by the platform.

Reset proceeds in this security order:

1. Stop and reject new user intent for the affected context.
2. Stop trusted hardware publication and mark the epoch closing.
3. Mask or route notifications while retaining fault and completion evidence.
4. Quiesce device fetches, stores, page walks, and service execution, or record
   that a larger reset is required.
5. Drain and validate hardware completions already published.
6. Give every driver-admitted operation one terminal normal, cancelled, fault,
   or reset user disposition in trusted operation state, using a hardware
   completion or scoped-reset outcome for every device-accepted request.
7. Publish bounded sanitized terminal results to surviving authorized users, or
   retain accounting when the process is dead.
8. Invalidate device translations, context tags, queue epochs, service handles,
   and exported capabilities.
9. Remove mappings, unpin memory, scrub reassigned service state as required,
   and release quotas.
10. Reinitialize and renegotiate before driver admission or device acceptance
    under a new epoch.

Timeout of quiescence does not permit memory release. The driver escalates to a
reset boundary that the platform proves stops access, or marks the device unsafe
and prevents reuse until operator recovery.

### Driver, broker, and device removal

Module unload and hot removal first prevent new opens. They cancel or flush all
interrupt, workqueue, timer, and fault callbacks before freeing referenced
state. A handler cannot touch queue memory after unmap.

Broker removal does not own device cleanup. Runtimes stop grants and reconnect
or shut down, while driver contexts remain governed by their file lifetimes.

An unrecoverable device is taken offline. Continuing with a diagnostic timeout
or software fallback is recorded as a new mode and cannot be mixed silently into
hardware correctness or isolation results.

## Timing, resource, and physical side channels

Processes sharing CPU caches, memory bandwidth, Cohort coherence, accelerator
queues, service state, interrupts, broker decisions, and power rails can infer
activity from latency and throughput. The first mutually untrusted mode does not
claim constant-time execution or protection against these channels.

The architecture nevertheless avoids unnecessary direct leakage. Per-context
telemetry omits another context's identifiers and exact counters. Traces redact
payloads and raw addresses. Debug registers and global service dumps require
administrative authority. KVS comparisons and cryptographic accelerators, if
added, receive service-specific side-channel review rather than inheriting a
generic claim.

Experiments involving sensitive tenants can use static partitioning, dedicated
accelerators, cache or memory-domain placement, coarser counters, interrupt-rate
obfuscation, or disabled cross-tenant tracing. These reduce channels but do not
constitute a proof without a separate threat model and measurement campaign.

Physical observation of board power, JTAG, UART, DDR buses, or FPGA internal
logic-analyzer signals is outside the initial attacker model. Lab access control
protects those interfaces when real user data is present. Research test data
should be synthetic unless an approved data-handling plan says otherwise.

## Supply-chain and artifact security

### Source and dependency control

Every security-bearing build pins the `fsys` revision, Cohort/OpenPiton tree,
CVA6/Ariane submodules, Linux, firmware, SDK or Buildroot, Rust crates, C
libraries, RTL cores, generated IP inputs, and local patches. Branch names and
floating package versions are orientation aids, not build identities.

Dependencies are minimized at trusted boundaries. Unsafe Rust, C, kernel code,
RTL, code generators, and build scripts receive explicit review. An SBOM or
equivalent machine-readable component inventory records licenses and versions
for distributed artifacts.

Private upstream source is not replaced by an opaque binary and then described
as reproducible. If a binary dependency is unavoidable for a lab experiment,
its hash, provenance, access restriction, and effect on claims are recorded.

### Artifact identity and authenticity

A cryptographic hash identifies bytes but does not prove who authorized them.
The trusted lab workflow controls who can publish, select, and program an
artifact. Where mutually untrusted users can request runs, manifests and
artifacts are signed or stored behind an authenticated immutable service rather
than accepted from the requester.

The artifact manifest associates `system.bit`, `fw_payload.bin`, firmware,
kernel, device tree, root filesystem, driver, user binaries, configuration,
tool versions, and tests. The loader or operator verifies the intended bundle
before use. Hardware and software from different manifests are not combined
without creating a new manifest and rerunning the affected gates.

Debug, fault-injection, test-service, JTAG, unrestricted reset, and trace modes
are declared capabilities. Production-like isolation runs disable them or
restrict them to an administrator. A hidden test opcode is a security defect.

### Reproducibility limits

Vendor synthesis can contain nondeterminism or proprietary generated content.
When bit-for-bit reproduction is unavailable, the project preserves logical
inputs, tool and license environment, reports, output hash, timing result, and
independent functional tests. Reproducibility limitations narrow provenance
claims but do not justify omitting artifact identity.

## Logging, observability, and privacy

Security-relevant events include context creation and destruction, credential
or capability transfer, rejected UAPI input, quota and rate-limit decisions,
mapping creation and invalidation, IOMMU/MMU faults, invalid or stale
completions, interrupt storms and diagnostic timeouts, resets, broker restarts,
grant overruns, artifact identity, and trace drops.

Logs are bounded and rate-limited. An attacker cannot allocate unbounded memory
or monopolize UART and storage by causing repeated errors. Suppressed events
increment counters so an apparent quiet period cannot conceal a flood.

Normal logs do not contain KVS keys or values, buffer contents, raw virtual or
physical addresses, page-table roots, credentials beyond the minimum audited
identity, capability cookies, or user-provided strings without escaping and
length bounds. Stable pseudonymous context and generation IDs support
correlation without exposing process memory layout.

Trace files and failure snapshots have access control and retention policy.
Targeted privileged debug can include sensitive fields only for one authorized
context, is visibly enabled in the run manifest, and produces protected output.

Security logs are not synchronization. Removing tracing cannot remove a fence,
reference, wakeup, or validation step. Conversely, observing an invariant only
in a log is not enforcement.

## Verification strategy

### Requirements and evidence

Every security claim maps to a test, review, platform assumption, or explicit
out-of-scope statement. The verification index identifies the deployment mode
and feature profile for each result. A trusted-mode pass never closes an
isolated-mode requirement.

The isolated-mode gate includes source review of driver ownership and lifetime,
kernel UAPI tests, randomized protocol models, concurrency tests, malicious
process tests, device fault injection, RTL assertions, IOMMU or Cohort MMU
tests, process-death matrices, reset tests, and physical FPGA checks.

### UAPI and credential tests

Tests attempt every invalid structure size, version, reserved bit, handle type,
generation, context, direction, offset, length, alignment, opcode, and state.
They race validation with memory mutation, `mprotect`, unmap, close, fork,
`exec`, file-descriptor passing, credential changes, cancellation, reset, and
process death.

Separate processes deliberately reuse PIDs and numeric handle slots. Passing a
context fd without explicit export must fail closed. Version zero tests that
fail-closed transfer rule; it does not implement export/import. If a later UAPI
negotiates explicit capability export, that feature's promotion gate additionally
tests every rights subset, revocation boundary, recipient death, and stale
import before shared use is enabled.

Fuzzing and a scoped syzkaller description complement directed tests once the
UAPI stabilizes. KASAN, KCSAN, UBSAN, lockdep, refcount checking, fault
injection, and kmemleak run on applicable kernel configurations. A sanitizer or
kernel warning fails the security gate even if user output looks correct.

### Queue-boundary tests

Tests assert that exactly one agent advances each queue position. In particular,
only the driver advances the hardware completion head, and only the driver
commits the physical, authoritative user-delivery head. In copied mode it does
so after a successful whole-record copy. In mapped mode the authorized runtime
may publish only a proposed head, which reclaims no entry until the driver
validates and commits it. Instrumentation records queue identity, proposal, and
commit so hardware completion and user-delivery operations cannot be confused.

Malicious user submission tests mutate descriptors before, during, and after
copy. Hardware receives only the validated kernel snapshot. Device fault tests
produce corrupt, duplicate, stale, cross-context, oversized, and impossible
completions; none reaches another process or releases the wrong resource.

Delivery-queue tests stop the consumer, exercise copied-read faults, lie about
the mapped proposed head with every relevant value, fill kernel retention,
close while blocked, and kill the process. The driver remains bounded, advances
the physical head only across successfully copied or validated records,
preserves canonical terminal accounting, and continues other contexts where
hardware permits.

Notification tests distinguish completion durability from wakeup liveness. A
missing edge passes only when the qualified device provides level or retrigger
semantics that wake an already blocked consumer. Recovery by diagnostic timer is
recorded as a failed interrupt test.

### Memory-isolation tests

Buffer tests attempt cross-context handles, range overflow, permission mismatch,
unmapped pages, page reuse, invalidation during device access, and process death
at every mapping state. An IOMMU or Cohort MMU fault is injected for addresses
immediately below, inside, and above each mapping.

Context-switch tests verify quiescence and TLB invalidation before translation
root and epoch reuse. Delayed old-epoch device accesses must fault or be rejected
without reaching a new owner's page.

If the platform lacks hardware isolation and uses staging, tests prove the
device can address only the staging region. If neither direct isolation nor
staging containment is demonstrated, the multi-process hardware isolation gate
cannot pass.

### Service-isolation tests

KVS tests use identical key bytes in private namespaces and verify no cross-read,
collision, counter, reset, or debug leakage through the functional interface.
Shared namespaces exercise explicit rights and revocation.

Arena tests repeatedly reassign the same physical extent across owners, verify
generation rejection and required zeroing, and kill owners with live and
freeing allocations. Device references prevent early reuse.

Accelerator context tests populate every retained hardware state, switch owners,
and inspect all permitted outputs and counters. Untagged residual state requires
scrub, dedication, or disabling mutually untrusted use.

### Availability tests

One adversarial process saturates each resource separately: CPU, broker ingress,
submission queue, user delivery queue, pinned memory, faults, interrupts,
resets, KVS capacity, allocation capacity, and trace output. Surviving contexts'
progress, kernel completion latency, memory use, and recovery bound are
measured.

A non-yielding future runs in a sacrificial process. The test distinguishes
ordinary Linux preemption from the broker's cooperative quantum and verifies
that mandatory kernel and device progress continues.

Global-reset platforms measure collateral outage and state loss. The result is
reported as a limitation rather than normalized away.

### Supply-chain and operational tests

Automation refuses artifact bundles whose hashes, platform ID, ABI versions,
or security feature profile do not match. Programming scripts display and
confirm the exact board and do not overwrite removable media as an implicit
Cargo side effect.

Release or decision-bearing isolation runs record secure/debug feature state,
kernel taint, loaded modules, bitstream and payload hashes, driver build ID,
broker policy hash, and whether any fallback occurred. A fallback from IOMMU to
direct physical access, hardware to software, interrupt to polling, or isolated
to trusted mode invalidates the original claim.

## Permitted claims by mode

After trusted single-user gates pass, the project may claim that conforming
components implement the stated queue and service semantics on the named
artifact, that selected accidental failures recover as tested, and that the
reported performance was measured under the declared trusted configuration.
It must state that malicious-process isolation was not evaluated.

After mutually untrusted gates pass, the project may claim functional memory
and capability isolation among unprivileged participating processes within the
tested kernel, driver, gateware, mapping mode, reset boundary, quotas, and
feature profile. It may claim bounded availability only for resources and
failure cases whose enforcement and bounds were measured.

Neither mode initially permits claims of protection from root, malicious
gateware, compromised build tools, physical attackers, remote attackers, or
general timing and power side channels. Neither mode turns a research prototype
into a production security certification.

## Review and change control

This threat model is reviewed whenever any of the following changes:

- board, FPGA part, soft-SoC topology, memory path, or interrupt wiring;
- kernel, driver language, UAPI, DMA/MMU implementation, or reset scope;
- hardware or user queue ownership;
- broker authentication, shared-memory layout, scheduler enforcement, or
  privilege;
- file-descriptor transfer, fork/exec, capability export, or namespace rules;
- KVS, allocator, service chaining, or new accelerator retained state;
- bitstream-loading, signing, artifact storage, or remote access;
- logging fields, trace access, or use of non-synthetic data;
- or a test reveals a new cross-context effect or unbounded resource.

A change that moves validation from the driver to user space, maps new MMIO,
lets user space consume a hardware CQ, introduces direct device access, or
weakens reset/quiescence is a security-architecture change and requires an ADR
or equivalent review. It cannot be hidden as a performance optimization.

Open risks remain in the risk register and implementation-specific security
findings remain in issue tracking. This document records the durable boundary:
which component may decide, which bytes are hostile, who owns each queue, and
what evidence is required before an isolation claim is made.
