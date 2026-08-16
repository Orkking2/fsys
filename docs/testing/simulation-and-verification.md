# Simulation and verification

## Purpose

This chapter defines how the project will establish that its task executor,
cross-process scheduler, shared-memory queues, accelerator services, Linux
driver, RTL, and FPGA integration implement the same semantics. It is a
verification plan, not merely a list of commands to run after implementation.
The tests described here are design inputs: if a proposed interface cannot be
observed, controlled, reset, or compared with a model, the interface is not yet
ready to implement.

The normative behavior comes from the [task model](../specs/task-model.md),
[queue ABI](../specs/queue-abi.md),
[interrupt and idle contract](../specs/interrupt-and-idle.md),
[accelerator service contracts](../specs/accelerator-services.md),
[scheduler architecture](../architecture/scheduler.md), and
[execution model](../architecture/execution-model.md). This chapter does not
quietly redefine those contracts. If a test reveals an ambiguity, the contract
is clarified first, the executable model is changed second, and production code
is changed last.

The project deliberately uses several verification layers. A host unit test
cannot prove that RTL honors release ordering. An RTL simulation cannot detect
undefined behavior in a Rust `RawWaker`. A successful FPGA demonstration cannot
show that a process-death race is safe unless that race was deliberately
injected and its outcome checked. Each layer answers a different question, and
passing a higher, slower layer never excuses a failure in a lower, more precise
one.

## Verification principles

Correctness is expressed as observable invariants and legal histories, not as
the absence of a crash. A run that returns all expected values can still be
wrong if it polled one future concurrently, temporarily gave one core to two
lease epochs, read a descriptor before publication, reused an allocation before
an old completion was retired, or relied on a diagnostic timeout to recover a
lost interrupt.

Every driver-admitted operation, device-accepted request, task, queue, process
instance, lease, allocation, and reset epoch has a generational identity. Tests
compare the complete identity, not only a slot number or PID. Intentional reuse
is a routine part of the test suite because stale references commonly look
correct when only an index is printed.

Safety and liveness are checked separately. Safety properties say that a bad
thing never happens: no concurrent poll, no unread completion overwrite, no
cross-owner free, and no strict-affinity violation. Liveness properties say
that progress eventually occurs under stated assumptions: an eligible process
eventually receives service and a published completion eventually wakes its
future. Teardown eventually revokes process authority and reaches either
proven-safe reclamation or explicit fatal/offline quarantine with inaccessible
resources retained. Every liveness claim names its assumptions and bound. A
cooperative user task that never yields, a permanently failed device, or an
adversarial process that owns an unpreemptible critical section cannot be
hidden behind an unconditional "eventually."

Test counts are evidence floors, not proofs. Ten million queue operations are
valuable, but do not replace a small-state exhaustive model. Conversely, a
small-state proof does not replace an FPGA test of the actual coherence and
interrupt path. Promotion gates therefore require both reduced exhaustive
evidence and representative long-running evidence.

Performance measurements do not weaken correctness. Busy polling may be a
diagnostic baseline, but it does not satisfy an interrupt-driven-idle gate.
Tracing may expose an ordering bug, but logging is not allowed to provide the
memory barrier that accidentally fixes it. Benchmark configurations always
state whether tracing, sanitizers, assertions, and debug kernels were enabled.

## The semantic verification ladder

### Written contract

The first layer is the prose specification. Each normative rule must be
testable or explicitly identified as a trusted platform assumption. Examples
include the rule that a task generation has at most one logical ready entry,
the rule that completion publication precedes interrupt visibility, and the
rule that a successful arena allocation does not overlap any other live
allocation.

The verification index should eventually map every normative `must`, `must
not`, and version-zero choice in the specifications to at least one test ID.
Code coverage is useful for finding unexercised implementation paths, but this
requirements-to-test mapping is the meaningful coverage measure. One hundred
percent line coverage would not demonstrate the absence of a lost-wake
interleaving.

### Pure executable model

The second layer is a deterministic Rust model with no threads, syscalls,
device mappings, or wall clock. It consumes explicit commands and advances
logical time. The model owns the authoritative abstract state for tasks,
operation slots, queue positions, process demand, core leases, interrupts,
service state, allocation extents, and epochs.

Every nondeterministic choice is an input event: which runnable command is
selected, whether a device accepts a request, how long a service waits, when an
interrupt is delivered, whether a process exits, and whether reset begins.
The model must not obtain hidden nondeterminism from hash-map iteration order,
random thread scheduling, address layout, or the host clock. A seed expands to
an explicit command trace that can be serialized and replayed without the
original random generator.

The model emits the semantic events defined by
[observability](../architecture/observability.md). It asserts invariants after
every transition, not merely at the end of a scenario. When a generated test
fails, shrinking removes commands and reduces values while retaining the first
invariant violation. The minimized command trace becomes a permanent regression
test.

### State-machine and property testing

The third layer generates legal and deliberately illegal command sequences
against the pure model and against host implementations. Stateful property
tests maintain a shadow model and compare every return value, state summary,
and terminal event. Generators emphasize boundaries rather than drawing all
values uniformly: zero, one, capacity minus one, capacity, capacity plus one,
maximum supported sizes, maximum alignment, counter wrap, stale generation,
old epoch, and values that overflow when added.

The property suite uses reduced-width counters and small queue capacities to
make wraparound and full-state exploration common. Separate tests initialize
the real 64-bit counters near `u64::MAX`; waiting for a natural wrap is neither
practical nor responsible. The generator creates duplicate, reordered, and
stale commands because production code must reject them even though a correct
client would not issue them.

For concurrent KVS histories, the oracle is a linearizability checker. It asks
whether the observed invocations and responses admit at least one legal
sequential ordering that respects real-time precedence. Comparing completion
order with submission order is insufficient because the service permits
out-of-order completion.

### Concurrency model checking and unsafe-code validation

The fourth layer exercises the actual atomic protocols in a controlled host
environment. Different tools answer different questions and their limits must
be kept visible.

Loom is used for small concurrent kernels: task wake versus poll completion,
ready-bit versus queue insertion, join wake versus terminal publication,
operation completion versus cancellation, SPSC head/tail publication, worker
park versus notification, and lease release versus process death. Loom models
atomic reorderings and thread schedules within the code compiled for it. It
does not model a RISC-V cache-coherence implementation, arbitrary MMIO, the
Linux scheduler, or SystemVerilog. Atomic protocol code should therefore be
factored so the same algorithm can use Loom atomics under test and production
atomics normally, without maintaining an unrelated test rewrite.

Each Loom scenario remains deliberately small: one or two slots, two or three
threads, and a bounded number of transitions. The desired result is exhaustive
completion of the declared bound with no assertion failure, deadlock, or model
branch silently discarded. If state explosion requires a smaller bound, the
test documents what was and was not explored.

Miri runs host-exercisable unsafe Rust paths. It is particularly important for
`RawWaker` reference counts, task-slot reuse, pinned future destruction,
`MaybeUninit` descriptor storage, creation of references into mapped ring
memory, pointer arithmetic, and buffer-view lifetimes. Miri can find invalid
aliasing, use after free, misalignment, and other undefined behavior. It does
not establish device visibility, interrupt correctness, or general thread
race freedom, and code that depends on unsupported OS facilities may need a
small memory-backed test adapter rather than being skipped entirely.

Coverage-guided fuzzing targets parsers and long stateful byte/command streams.
Initial fuzz targets include ABI header negotiation, descriptor decoding,
buffer range validation, request and allocation handle decoding, trace parsing,
driver control-message decoding in a host harness, and the model command
interpreter. Fuzzers must retain the input and model seed for every crash,
timeout, excessive allocation, or invariant failure. A fixed regression corpus
runs in ordinary CI; open-ended fuzz campaigns run on a schedule.

AddressSanitizer and LeakSanitizer check host integration tests for invalid
memory access and leaks. UndefinedBehaviorSanitizer covers C/C++ adapters and
simulator code where applicable. ThreadSanitizer exercises native threaded
stress tests and C/Rust boundaries. ThreadSanitizer is not a substitute for
Loom: it observes only interleavings that happened, and it may not understand
all custom synchronization or device mappings. Sanitizer suppressions must be
narrow, reviewed, stored in the repository, and linked to an explanation. A
broad suppression that hides the runtime or driver adapter fails the gate.

Normal Rust tests also run with overflow checks and debug assertions. Clippy,
formatting, documentation tests, and an unsafe-code inventory are build hygiene,
not concurrency proofs, but they are part of the evidence package. Any panic or
unwind that could cross FFI, kernel, interrupt, or RTL simulator callbacks is
tested under the selected panic boundary.

### Host integration

The fifth layer replaces model components one at a time with production Rust
components while retaining deterministic adapters around them. The real ring
can connect to the model service. The real executor can consume model-timed
completions. The real scheduler policy can receive a recorded demand trace.
The real Linux reactor can listen to a software event source. This substitution
style localizes divergence: replacing every layer simultaneously would make a
hang difficult to attribute.

Native stress tests add real pthread scheduling, affinity, signals, process
creation, shared mappings, futexes or eventfds, and the chosen reactor. They
repeat generated scenarios across multiple CPU counts and load levels. Results
are checked against invariants and terminal counts, not exact native scheduling
order.

### Kernel driver

The sixth layer validates the Linux UAPI, trusted resource ownership, memory
registration, interrupt split, pollability, and teardown. KUnit provides
in-kernel white-box tests. kselftest provides user-to-kernel black-box tests.
Debug kernels and fault injection expose races that a release kernel can hide.

### RTL and full-system simulation

The seventh layer validates hardware stream handshakes, queue/coherence
adapters, service state, interrupt registers, reset, and backpressure. It uses
assertions and randomized stalls in fast standalone simulation, then reuses the
same semantic traces in the complete SoC simulation with the real CPU and
driver.

### Physical FPGA

The final layer validates the qualified clocks, reset network, cache-coherence
path, PLIC routing, memory controller, generated bitstream, Linux image, and
long-duration behavior. The FPGA runs the same conformance vectors used by the
software and RTL models before it runs performance benchmarks.

## Model structure and invariant catalog

The simulator should distinguish commands, state transitions, and observations.
A command requests an action such as spawn, wake, publish request, deliver
interrupt, revoke lease, kill process, or reset context. A transition changes
model state if the command is legal, or produces a defined rejection if it is
not. An observation is an event, return value, completion, or state digest that
an implementation can expose for comparison.

Logical time advances only through explicit steps. A delayed accelerator
completion is scheduled at a logical deadline. Fairness tests advance a service
clock or charged work count rather than measuring host nanoseconds. Host and
FPGA tests later measure physical latency but compare semantic ordering with
the model.

The model asserts at least the following global invariants after every step:

- Every live task slot has one execution-domain and generation owner.
- A task is polled by at most one worker at a time.
- A ready task has exactly one ready token or a documented overflow/rescan
  obligation; readiness is never represented by neither.
- A terminal task is never polled again, and exactly one terminal cause wins.
- A stale task or operation generation cannot affect the new object in the
  reused slot.
- Every driver-admitted operation has exactly one eventual terminal user
  disposition or one explicitly authorized orphan outcome. Every
  device-accepted request has exactly one hardware completion or explicit reset
  resolution, and the two ledgers reconcile.
- Request and completion occupancy stay between zero and capacity.
- A producer never reuses an unconsumed slot, and a consumer never reads an
  unpublished slot.
- One SPSC epoch has exactly one producer and one consumer identity.
- On the Linux hardware path, only the driver advances the hardware completion
  head. The runtime is the distinct user-delivery queue's sole logical
  consumer, while only the driver commits its authoritative head: copied
  `read` copies and commits on the runtime's behalf, and mapped delivery lets
  the runtime read records and propose a head that the driver validates and
  commits. No second logical consumer or authoritative committer can consume a
  result at either layer.
- A completion never names an unregistered buffer range, and registered memory
  remains retained while device access is possible.
- In `AuthoritativeExclusive` mode, one logical core has at most one current
  committed, nonterminal lease epoch. A ready acknowledgement cannot authorize
  polling, a client release cannot end authority, and a broker restart cannot
  issue a new commit without the kernel adapter's activation, deassignment, or
  whole-pool restart-fence evidence at the applicable transition. In
  `AdvisoryAccounting` mode, timeout may
  supersede an old accounting epoch; the old epoch immediately loses current
  grant authority, while any still-running Linux worker is recorded as physical
  overlap that disqualifies exclusive-ownership claims rather than a second
  current accounting lease.
- A strict CPU affinity is never violated.
- A process-death or broker-generation transition invalidates every older
  runnable ticket and lease message from that instance.
- No two live arena allocations overlap.
- An allocation extent cannot be reused until the previous generation is free
  and every outstanding reference has retired.
- A KVS operation is consistent with its namespace and service epoch.
- Interrupt acknowledgement does not erase an unrelated persistent cause.
- The idle path cannot declare quiescence while local work, a visible
  completion, a changed event sequence, shutdown, or reset is pending.
- Reset never re-enables a queue under the old epoch.

Liveness monitors are expressed as bounded obligations. Examples include a
ready task receiving a poll within a configured model step bound when an
eligible worker repeatedly becomes available; a nonempty completion ring being
drained within a bounded number of interrupt/deferred-work steps; and a dead
process losing all authority within a teardown bound, followed by either
proven-safe resource release or a bounded transition to explicit fatal/offline
quarantine with retained mappings and quotas accounted. The simulator prints
the oldest unsatisfied obligation and the transitions that could have discharged
it when a bound expires.

## Executor test plan

Executor tests begin with handcrafted schedules because each race should be
understandable before random generation is added. A controllable future can
return ready, return pending after installing a waker, self-wake before pending,
request another-thread wake at a selected boundary, panic, block deliberately,
or hold an operation reference. A test executor exposes barriers immediately
before and after its atomic state changes so Loom and deterministic tests can
place events precisely.

| Area | Required cases | Required observations |
| --- | --- | --- |
| Spawn and publication | immediate completion; wake before first poll; spawn failure before and after handle publication; ready-queue full | fully initialized state is visible before dequeue; exactly one ready token; failed public spawn has a terminal result |
| Poll ownership | two workers race for one task; stale token is dequeued; wrong mobility class reaches a worker | at most one poll; stale/wrong-worker token is rejected and counted; no future code runs under scheduler locks |
| Wake protocol | wake while waiting; repeated wakes while ready; self-wake; wake immediately before, during, and after pending transition | no lost wake; repeated wakes coalesce; wake during poll produces one later poll; latest waker is used |
| Completion | immediate ready; output races cancellation; output races process shutdown; join registers during terminal publication | one terminal winner; output destroyed once in an allowed context; join never sleeps after terminal state |
| Cancellation | before first poll; during poll; while waiting on cancellable and uncancellable operations; group cancellation while a child spawns | request is idempotent; no premature buffer release; child belongs either to the cancelled group or a defined rejected spawn |
| Waker lifetime | clone/drop in every order; stale waker after task-slot reuse; wake after executor teardown | backing reference count is exact; stale generation has no effect; task storage is not freed while referenced |
| Capacity | bounded ready queue fills from spawn and wake; overflow path also fills; consumer races rescan | readiness is retained or spawn receives explicit backpressure; no task disappears |
| Mobility | migratable task changes workers; worker-set-local and core-local tasks are offered to invalid workers; core goes offline | only legal polls occur; core-local failure/migration follows the contract |
| Poll budget | task returns slowly; task never returns in a sacrificial process; many short tasks coexist | watchdog attributes the overrun; other progress claims state whether OS preemption, process isolation, or cooperative return supplied them |
| Shutdown | ready, polling, waiting, reapable, joined, detached, and orphaned tasks exist at shutdown | new spawn stops; terminal accounting balances; uncancellable operations move to a reaper; no destructor is assumed after forced death |

The deterministic suite enumerates these boundary schedules. Loom covers the
small atomic races. A native stress suite then executes at least one million
task lifecycle iterations across several worker counts, with repeated task-slot
reuse and a checksum of created, polled, completed, cancelled, and destroyed
generations. The counts must reconcile exactly.

## Scheduler and broker test plan

The scheduler policy is tested as a pure function of topology, demand classes,
lease state, and accounting before pthread handoff is involved. Golden tests
cover simple decisions, but property tests are more important: adding an
ineligible process must not change a decision among eligible candidates;
strict-affinity choices must always be inside the mask; debt must not decrease
for a process that received no service; and an idle eligible core must not
remain unused while runnable demand exists unless a documented grant transition
is in progress.

| Area | Required cases | Required observations |
| --- | --- | --- |
| Demand publication | zero-to-one runnable transition; repeated local wakes; demand update reordered or duplicated; ingress ring full | one current demand record per process/class generation; stale sequence ignored; overflow/rescan preserves runnable demand |
| Policy | equal and unequal weights; concurrency caps; strict and preferred affinity; topology cost ties; age override; kernel/device progress reservation | deterministic tie-breaking; configured service ratios; no strict violation; preference can fall back; reserved work progresses under user saturation |
| Lease grant | idle core grant; grant rejected by process; ready acknowledgement races revoke; forged acknowledgement without adapter activation; duplicate/stale commit; advisory timeout supersedes a non-returning worker | `AuthoritativeExclusive` polling starts only after matching kernel activation and broker commit and has at most one committed nonterminal epoch; `AdvisoryAccounting` has one current accounting epoch and explicitly records any physically overlapping superseded worker; failed grant returns capacity; stale messages are harmless and counted |
| Lease return | empty local queue; cooperative quantum end; task completion; return races new demand; forged authoritative release without deassignment; duplicate or late return | charged service is recorded once; new demand is not lost; an authoritative client claim alone cannot free the core; old epoch cannot release a new lease; an exact late advisory release closes only its old tombstone |
| Process death | death while queued, granted, accepting, running, returning, or holding device work | all tickets and leases become stale by generation; core becomes recoverable; unrelated processes continue |
| Broker restart | restart before and after grant persistence; client misses restart event; old shared-memory messages remain; authoritative whole-pool fence succeeds or fails | broker epoch invalidates old protocol messages but is not proof that an old worker stopped; authoritative commits wait for the kernel restart barrier; advisory uncertainty stays explicit; clients fail closed or use only authorized fallback; no old lease resurrects |
| CPU topology | core online/offline in each lease state; allowed cpuset shrinks; preferred NUMA node unavailable | work is revoked or failed by rule; strict masks are intersected with actual availability; no task silently migrates illegally |
| Cooperative overrun | task exceeds budget then returns; task never yields; process ignores revoke | overrun is diagnosed; reclaim bounds are claimed only where Linux scheduling, sched_ext, or termination enforces them |
| Overload | all processes saturated; control ingress saturated; completion work arrives continuously; one tenant floods updates | bounded memory; control and teardown progress; weighted service remains measurable; abusive source is rate-limited |

Fairness is measured over charged service, not task count, because tasks can
have different durations. For a sustained synthetic workload with preemptible or
bounded tasks, four processes and four logical cores should achieve service
shares within ten percent of configured weights over a sixty-second host run.
The report must separately identify nonpreemptible overruns; excluding them
without reporting them would conceal the scheduler's main limitation.

In deterministic tests, every continuously eligible class must receive service
within the configured maximum number of policy decisions. In native tests, the
starvation report gives maximum runnable wait by class and explains any wait
caused by a task that violated the cooperative bound.

Process-death injection uses both orderly exit and `SIGKILL`. The latter is
essential because Rust destructors and user cleanup do not run. Each lease
transition boundary is killed in at least one thousand seeded trials before the
multi-process gate closes. Recovery must use kernel-owned or broker-observed
lifetime state such as pidfds and generations, never a heartbeat alone.

## Queue and operation test matrix

The queue is tested independently from services. Echo payloads make every slot
byte observable, including reserved bytes. Tests poison unused memory so an
early or partial read is unlikely to look valid.

| Dimension | Values and schedules |
| --- | --- |
| Capacity | 1 only if supported; 2; 3 for modulo implementations; powers of two; implementation maximum; malformed zero and oversized values |
| Counter position | zero; capacity boundary; reduced-width wrap; `u64::MAX` minus capacity; head/tail combinations representing empty, one item, full, and corruption |
| Publication | consumer before slot write; between each slot field write in the model; after slot complete but before release tail; immediately after tail; batched publication |
| Consumption | producer observes old/new head; consumer pauses after acquire tail; consumer pauses before release head; producer attempts early reuse |
| Descriptor | every opcode/status boundary; nonzero reserved bytes; bad version, size, stride, alignment, offset, flag, context, direction, and epoch; integer-overflow ranges |
| Identity | duplicate request ID; stale request generation; slot reuse; stale queue/context epoch; delayed completion after reset |
| Pressure | process-local staging/admission, hardware SQ, hardware CQ, and user-delivery queue full independently; optional mapped user-submission queue full; service stalled; each consumer stalled; capacity wake before/after waiter arm; continuous producer faster than drain budget |
| Ordering | in-order and out-of-order service completion; descriptor/tail visibility skew; head published too early in a deliberately broken test implementation |
| Notification | no doorbell; duplicate doorbell; coalesced notification; stale notification; notification before publication in a deliberately broken endpoint |
| Ownership | correct SPSC owners; attempted second producer or consumer; endpoint changes without quiesce; owner process dies |
| Memory | cache-line separation; minimum and excessive alignment; mapping boundary; buffer on first/last registered byte; unmap/invalidation during in-flight access |

The suite has negative controls: deliberately broken ring variants must cause
the model checker, assertion set, or differential test to fail. This guards
against tests that pass without actually observing publication ordering.

For every run, conservation accounting maintains separate equations. Examined
user requests equal rejected-before-driver-admission plus driver-admitted
operations. Driver-admitted operations equal terminal user dispositions,
explicitly authorized orphans, and currently live admitted operations. Device
acceptances equal hardware completions, explicit reset resolutions, and
currently in-flight device-accepted requests. Hardware completions and reset
resolutions must reconcile to exactly one driver terminal winner. The same
ledger applies to operation slots and retained buffers. A timeout is never
counted as a completion.

## Interrupt, idle, and reactor test matrix

The interrupt harness controls completion publication, persistent cause bits,
edge delivery, mask state, deferred-work scheduling, and the user's blocking
entry independently. It injects a completion at every boundary named by the
interrupt specification.

| Boundary or fault | Expected result |
| --- | --- |
| Completion before the first empty check | normal drain without requiring a new edge |
| Completion after empty but before sequence read | sequence/cause or queue recheck discovers it |
| Completion before and after publishing armed state | either immediate drain or a guaranteed later wake; never sleep indefinitely |
| Completion before and after cause acknowledgement | persistent state or retrigger retains the event |
| Completion before and after unmask | final barrier and recheck close the window |
| Completion between final check and blocking syscall | kernel wait registration or persistent readiness causes immediate return |
| Completion while top half masks the source | deferred drain observes it and reschedules before quiescence |
| Drain budget expires with work remaining | work is rescheduled while the source remains safely masked/owned |
| Duplicate or spurious edge | no duplicate completion and no unrelated cause acknowledgement |
| Edge suppressed before final recheck | sticky cause, event sequence, or hardware-CQ state is observed by the recheck; no sleep occurs |
| Pending source at arm/unmask | the qualified level assertion or retrigger-on-arm rule supplies delivery |
| All interrupt delivery suppressed after sleep | queue/result state remains safe; a diagnostic watchdog reports a liveness failure, and the run fails rather than claiming recovery |
| Edge from an old epoch | ignored and counted; it cannot wake a new operation generation |
| Completion ring reaches high-water/full | coalescing is overridden, drain runs, and hardware backpressures rather than overwrites |
| Continuous production | bounded batches allow fairness while repeated scheduling guarantees eventual drain |
| Shared page-fault and completion line | each persistent cause is preserved and sent to its correct deferred path |
| Reactor shutdown while blocked | context-close/reset notification wakes it with a terminal result |

Tests distinguish an edge-triggered PLIC source from a level-triggered source and
exercise both abstract contracts even if the first board implements only one.
The RTL test then selects the qualified platform behavior. An implementation
that works only because a periodic timer polls the completion ring fails the
interrupt correctness gate. The timer may record and recover a development
hang, but every such recovery is a test failure with a captured snapshot.

Host acceptance includes a sixty-second truly idle run below one percent of one
CPU, subject to documented measurement noise, followed by an externally timed
completion that wakes and polls the correct future. Polling, immediate-block,
and hybrid modes use the same semantic tests. Hybrid spin time must stay within
its configured bound.

## Reset matrix

Reset is a protocol, not zeroing head and tail. The harness can begin queue,
context, service-instance, accelerator, and whole-device reset in every
meaningful lifecycle state.

| Object state at reset | Required checks |
| --- | --- |
| Queue disabled or empty | new epoch is visible before re-enable; old notifications remain stale |
| Prepared request not driver-admitted | software rejects or retries it by rule; no terminal delivery is owed and hardware never consumes it |
| Driver-admitted but hardware descriptor not published | the trusted operation receives one defined terminal reset result; hardware never consumes it |
| Hardware request published but not device-accepted | the operation receives one defined terminal reset result and device-acceptance accounting remains zero |
| Device-accepted, service not started | exactly one reset/normal terminal winner; buffers remain retained until ownership ends |
| Service executing | service state becomes defined; no partial KVS store or visible half-zeroed allocation result |
| Completion written but tail unpublished | old descriptor is not consumed after epoch advance |
| Completion published but undrained | drain or reset accounting resolves it once; old completion cannot target a reused slot |
| Completion drained but task not yet woken | operation terminal state survives reset; wake remains generation-correct |
| User future dropped/orphaned | trusted reaper retires the request and buffers without waking destroyed task state |
| Interrupt top or bottom half active | handler references remain valid until cancellation/flush; no queue memory access after unmap |
| KVS namespace populated | service epoch advances and version-zero volatile state is cleared deterministically |
| Arena allocations live | all handles become stale by epoch; trusted teardown accounts for each extent and retained reference |

Reset testing also injects failure of the reset itself, a device that never
acknowledges quiescence, and a global reset needed for one faulty context. The
driver must bound the wait, report which contexts were affected, and never
silently claim that unrelated operations completed normally.

At least one reduced model wraps reset and request generations. Real systems
need not execute `2^64` resets; the reduced model establishes the arithmetic
rule, and the ABI documents the practical exhaustion behavior.

## Process-death and teardown matrix

Forced process death is tested independently of task cancellation. The driver
and broker must be correct when no future, join handle, arena wrapper, or runtime
reactor executes `Drop`.

Death is injected while the process has each combination of runnable tickets,
pending or accepted core grants, parked and running workers, registered queues,
reserved and published requests, driver-admitted operations, device-accepted
requests, published but undrained completions, KVS namespaces, live arena
allocations, in-progress free requests, MMU/page-fault work, and deferred
interrupt work.

The oracle requires that the process-instance generation closes; old tickets
and grants become inert; no new device acceptance occurs for the closing
context; in-flight access is drained, failed, or reset before memory is
unmapped; outstanding completions are reaped without touching destroyed user
state; and every pinned mapping/allocation quota is either safely released or
retained in an explicit fatal/offline quarantine when hardware quiescence cannot
be proven. Quarantined resources cannot be reallocated and remain visible in
accounting/diagnostics. Other contexts continue unless hardware exposes only a
documented global reset.

Repeated fork, registration, `exec`, `SIGKILL`, close, and immediate slot/PID
reuse are part of the test. A new process deliberately receives numeric IDs
similar to the old process so generation checks, rather than accidental ID
separation, provide safety.

## KVS verification

The deterministic KVS model is the semantic oracle. It uses a deterministic
representation and never lets host hash iteration determine results. The model
can be configured to the exact advertised hardware limits: maximum key and
value length, entry or byte capacity, probing bound, namespace count, and
supported flags.

Sequential conformance covers empty lookup, store then get, replacement,
`INSERT_ONLY`, zero-length and maximum-length boundaries, output buffer one byte
too small and exactly large enough, capacity exhaustion, colliding keys,
unsupported flags, private and explicitly shared namespaces, and reset.
Failure cases verify atomicity: `NoSpace`, `BufferTooSmall`, invalid buffer, and
unsupported operations do not leave a partial store or partial output.

Concurrent histories include get racing store of a missing key, get racing
replacement, two stores of one key, capacity exhaustion by several keys, reset
racing operations, and operations from several contexts sharing an authorized
namespace. Invocation and response intervals are recorded. The linearizability
checker either finds a legal sequential history or emits the minimized history
and constraints that made it impossible.

Retry tests distinguish a request rejected before driver admission, a
driver-admitted request not yet device-accepted, a device-accepted request with
a delayed completion, and a request whose service outcome became unknown due to
reset. The trusted layer still supplies one terminal user disposition for every
driver admission. Receipt loss is reconciled by repeating the identical UAPI
client token, never by choosing or reusing a driver operation ID. The client
must not blindly issue a new non-idempotent store after an unknown outcome. If
service deduplication is later advertised, tests use its separate idempotency
key and cover identical versus conflicting request digests, namespace and
service-epoch scope, retention expiry, capacity, and reset. They prove that
client token, user tag, operation ID, and idempotency key are not
interchangeable.

Software, RTL, full-system, and FPGA implementations consume the same encoded
request trace. Their completion order may differ when legal, so comparison uses
request identities, status/results, real-time constraints, and final namespace
state rather than byte-for-byte chronological output alone.

Before the KVS service gate closes, at least ten million generated operations
must match the reference model across the fixed CI seed set, and all minimized
regression histories must pass. The count complements, but does not replace,
the linearizability and boundary tests.

## Arena verification

The arena model keeps an interval set, slot generations, owners, service epoch,
quota accounting, outstanding-reference counts, zeroing state, and pending
free state. It checks non-overlap after every transition and verifies that the
sum of live, free, and reserved metadata regions agrees with the configured
arena accounting policy.

Generated allocation sequences emphasize every supported size and alignment,
size zero, non-power-of-two alignment, arithmetic overflow, exact fit,
one-byte-short exhaustion, fragmentation, quota boundaries, and repeated
allocate/free of the same physical extent. Returned offsets are checked for
alignment and containment before any process-local view is created.

Handle tests alter each field independently: arena ID, owner, slot, generation,
offset, length, and epoch. Stale, fabricated, cross-owner, double, and already
closing frees must return their defined errors without changing any live
allocation. A successful free increments generation before the extent can
appear in a new handle.

Reference-retention tests submit device operations using an allocation and race
them with asynchronous free. Depending on the negotiated version-zero rule,
free remains pending or returns `Busy`; it never releases the extent while the
device can access it. Dropping the Rust wrapper tests best-effort reaper behavior,
whereas `SIGKILL` tests trusted context teardown without `Drop`.

For a `ZEROED` allocation, every usable byte is checked after adversarial prior
contents and before completion becomes visible. Reset and process death verify
that stale handles cannot observe data from a later owner. If the policy requires
zero-on-reassignment rather than zero-on-free, the test checks the actual
specified boundary.

The hardware allocator subset is differentially checked against a model with
the same algorithmic limits. Fragmentation or `NoSpace` differences are legal
only when the advertised policy permits them; returning an overlapping extent
or accepting a stale handle is never an implementation choice.

## Linux driver verification

### KUnit scope

KUnit tests in-kernel functions that can be isolated without a user process or
physical FPGA. Appropriate targets include ABI header and descriptor validation,
overflow-safe buffer-range checks, capability and generation lookup, queue
occupancy arithmetic, request-state terminal arbitration, reset state changes,
interrupt-cause decoding, re-arm decision logic, deferred-drain budgeting,
context-close accounting, and fault-to-request classification.

The driver should provide a fake device-operations backend for KUnit. It records
MMIO writes, controls cause/status reads, delays reset acknowledgement, and
publishes simulated completions. Production code and tests share the state
machine; the fake must not become a separate implementation of it.

KUnit fault cases allocate failures at every setup stage and verify reverse-order
cleanup. They also schedule or cancel deferred work around context close and
module teardown. A test that merely calls static helpers without exercising
ownership and cleanup is insufficient.

### kselftest scope

kselftest treats the UAPI as an untrusted application does. Tests open and close
contexts, negotiate versions/features, map queues, register and unregister
buffers, submit valid and invalid descriptors, wait through `poll`/`epoll` and
the selected io_uring adapter, trigger backpressure, cancel, reset, fork, exec,
and die by signal.

Malformed tests cover unknown ioctl numbers, short and oversized structures,
nonzero reserved fields, unsupported feature combinations, bad alignment,
overlapping or overflowing ranges, inaccessible user pointers, unmapped pages,
read-only output pages, stale handles, wrong context, and operations after
close/reset. Every failure must be a defined errno or completion and must leave
the context usable unless the ABI explicitly requires reset.

Memory-lifetime tests race unmap, `mprotect`, process exit, and MMU invalidation
with queued and executing work. The device or fake device must stop access and
flush translation state before the driver releases the final mapping reference.
No handler, work item, or timer may touch queue memory after teardown.

Interrupt kselftests use the fake device or controllable echo/delay endpoint to
place completion at each re-arm boundary. The user thread is confirmed to enter
a blocking wait, then wake without a diagnostic polling timeout. Tests also
verify that closing a blocked context wakes it with the documented terminal
condition.

### Kernel dynamic analysis

Driver test kernels enable relevant combinations of KASAN, KCSAN, UBSAN,
KFENCE, lockdep, debug atomic-sleep checking, refcount checking, and kmemleak.
Not every option can be enabled efficiently in one build, so the run manifest
records a small build matrix. Warnings, lockdep splats, refcount saturations,
and sanitizer reports fail the run even if kselftest exits successfully.

Fault injection covers allocator failure, delayed work scheduling, lost fake
interrupt delivery with persistent status, reset timeout, buffer pin failure,
and partial context construction. A UAPI fuzzing campaign, such as a scoped
syzkaller description once the ioctl surface stabilizes, complements structured
kselftests. Fuzzing is not exposed to a physical shared lab board until reset
and recovery procedures are proven in an emulator.

Driver promotion requires KUnit and kselftest on the exact target kernel
configuration in addition to a convenient development kernel. Passing on x86-64
does not establish RV64 memory ordering, page-table, or PLIC behavior.

## RTL verification

### Standalone endpoint simulation

The fastest RTL harness instantiates one queue/coherence-facing endpoint, one
service, and controlled valid/ready peers. It can pause input readiness, output
readiness, memory responses, interrupt acknowledgement, and reset independently.
Small capacities and reduced counters make full, empty, and wrap states common.

SystemVerilog assertions, or equivalent bound properties, include:

- `valid` and its payload remain stable until a `valid && ready` transfer.
- No element is consumed or produced without the corresponding handshake.
- Device-accepted-request count never falls below hardware-completed or
  device-reset-resolved count.
- Outstanding requests never exceed the advertised retention and completion
  capacity.
- A completion slot is never overwritten before consumer release.
- Queue position changes by only a permitted batch and never crosses capacity.
- Tail publication occurs only after every descriptor beat required by that
  element has completed its valid/ready handshake and been stored.
- Completion pending/event sequence changes only after release-equivalent
  completion publication.
- An asserted persistent cause remains observable until its specified
  acknowledgement condition.
- Re-arm with pending work produces or retains notification.
- Reset prevents new device acceptance, eventually quiesces or reports failure,
  and cannot re-enable the old epoch.
- A stale context/queue epoch cannot modify live service state.
- Service-specific invariants, including KVS atomic replacement and arena
  non-overlap, hold at visible boundaries.

Assertions should be paired with cover properties for empty-to-nonempty,
full-to-not-full, counter wrap, out-of-order completion, coalescing threshold,
timer expiry, reset with work in flight, stale-epoch rejection, and maximum
backpressure. A proof with no reachable interesting behavior is not useful.

### Randomized backpressure and fault schedules

Seeded RTL tests randomize valid/ready stalls, memory latency, response order
where permitted, input bursts, completion-consumer stalls, interrupt masking and
acknowledgement delay, service delay, and reset placement. Long runs mix normal
traffic with sparse faults; short targeted runs force one boundary repeatedly.

The harness records the seed, simulator/version, elaboration parameters, plusargs,
source commit, assertion set, and first failing cycle. On failure it saves a
bounded waveform around the first error and the semantic command trace. The
default artifact is not an unbounded waveform from an overnight run.

Deliberately broken endpoint variants or bound fault controls confirm that the
assertions detect early tail publication, unstable payload, missing persistent
cause, premature head reuse, completion overwrite, and epoch reuse. These
negative controls run when the assertion suite changes.

### Differential service testing

The RTL harness reads versioned conformance vectors produced by the Rust model.
It emits completion records and final state digests in a stable machine-readable
form. Inline echo should compare byte for byte. KVS and arena compare through
their semantic checkers because legal completion timing may differ.

The differential adapter must not reinterpret an RTL error into the expected
model status. It decodes only the public ABI. Unsupported hardware features are
configured out in the model, and every attempted unsupported operation must
receive `Unsupported` within a bounded service time rather than time out.

### Formal, lint, reset, and clock-domain checks

Where the endpoint is small enough, bounded formal runs prove conservation,
handshake stability, bounded occupancy, and reset/epoch properties over all
input stalls within the selected depth. Any bound is recorded. Formal success
at a small depth complements, but does not replace, randomized long simulation.

RTL lint treats unintended latches, width truncation, signedness mistakes,
undriven signals, multiple drivers, and unreachable states as failures or
reviewed waivers. Reset simulation includes assertion and deassertion at
non-cycle-aligned boundaries where the technology permits it, unknown-value
propagation, and repeated reset. Clock-domain crossings, if any, require a
structural CDC report plus randomized phase/frequency simulation; ordinary
zero-delay simulation cannot validate metastability.

Post-synthesis reports are verification artifacts. Timing must meet the
qualified clock with the declared margin, unconstrained paths must be zero or
reviewed, and utilization must stay inside the platform ceiling. Meeting timing
does not prove functional semantics, and functional simulation does not waive a
timing failure.

## Full-system simulation

Full-system simulation uses the pinned OpenPiton/CVA6 platform, firmware, kernel,
device tree, driver, Rust runtime, and gateware. Its purpose is integration: CPU
memory ordering, address translation, coherence messages, PLIC routing, boot,
driver probe, user mapping, interrupt-driven wait, and reset.

The first full-system scenario is intentionally small. Linux boots, the driver
probes the expected capability/version registers, one user process registers a
queue, an inline echo future publishes a request and returns `Pending`, the
worker enters its blocking path, hardware completes, the interrupt is handled,
and the correct future returns. The trace must show that no diagnostic timeout
or busy poll supplied progress.

Subsequent scenarios add ring wrap, request and completion backpressure,
out-of-order delay echo, bad descriptors, buffer echo with translation faults,
context close while blocked, process `SIGKILL`, queue reset at every operation
stage, several contexts, and sustained traffic. KVS and arena vectors run only
after echo isolates transport correctness.

Because full-system simulation is expensive, it uses a curated seed set derived
from failures and coverage gaps in standalone RTL. Every nightly run includes
at least one boundary test rather than spending all cycles booting to execute
only a happy-path echo. A checkpoint may accelerate repeated tests only if the
checkpoint records the exact simulator, RTL, firmware, kernel, and filesystem
identity and begins before the state being tested.

QEMU or another software machine can test driver UAPI and error paths using an
emulated device, but it is not evidence for Cohort coherence or the physical
PLIC path unless those are modeled faithfully. Reports label emulator,
cycle-accurate/RTL, and physical results distinctly.

## FPGA verification

FPGA testing begins only from a qualified
[platform contract](../specs/platform-contract.md) and an artifact manifest.
The manifest identifies board and generated topology, bitstream, firmware,
kernel, DTB, root filesystem, Rust binaries, source commits, dirty patch hashes,
tool versions, clock constraints, and test-vector version. If vendor tools make
bit-for-bit reproducibility impractical, logical inputs and post-build reports
remain pinned and the generated artifact hash identifies the actual run.

Bring-up proceeds through cold boot, capability readout, CPU/memory/interrupt
smoke tests, polling echo, then interrupt echo. Polling is useful for separating
data-path failure from notification failure, but the phase does not pass until
interrupt-driven idle works. Buffer echo and translation/page-fault tests follow,
then reset and process death, multi-context saturation, KVS, and arena.

Physical fault tests use only controls that the gateware and lab procedure can
recover from: controllable service delay/failure, interrupt mask, context reset,
queue pressure, process signal, and documented board reset. Arbitrary register
fuzzing or destructive removable-media operations are not automated on a shared
board.

The minimum hardware evidence for the transport gate is twenty consecutive cold
boots with successful probe and echo, every directed interrupt race supported
by the controllable delay endpoint, repeated registration/unregistration and
`SIGKILL`, a twenty-four-hour soak, and at least one billion descriptor
transfers with zero lost, duplicate, overwritten, or misattributed completions.
If the target is too slow to reach the transfer count in the soak duration, the
manifest reports both and the gate owner explicitly approves an equivalent
longer or multi-board campaign; the count must not silently disappear.

Every hardware run records terminal conservation counts, queue maximum
occupancy, stale/error/reset counts, interrupts per completion, top/bottom-half
time where measurable, completion-to-drain and drain-to-poll latency, idle CPU
use, and trace drops. KVS and arena runs additionally record model comparison
and final state digests. An integrated logic analyzer is reserved for targeted
first-failure capture; it is not the only retained evidence.

After correctness, performance runs compare software service, MMIO or coherent
DMA where available, polling, interrupt, and hybrid modes. They report p50,
p99, and p99.9 latency, throughput, batching/coalescing configuration, CPU use,
and clock frequency. A throughput gain accompanied by unbounded tail latency,
lost fairness, or a correctness counter mismatch is rejected.

## Reproducibility and failure artifacts

Every test run has a manifest. At minimum it records repository commit and dirty
state, dependency lockfile hash, Rust toolchain and target, C compiler and
sanitizer versions, kernel source/config/build ID, simulator and RTL parameters,
platform and bitstream identity where applicable, test binary hash, seed or
explicit command trace, CPU topology/affinity, environment mode, timeout values,
and trace configuration/drop counts.

Random tests print the master seed before work begins. Parallel workers derive
subseeds through a documented stable algorithm so changing worker count does not
make a failing input impossible to recover. A failure stores the exact expanded
input, not only the seed, because generator code can change.

The first invariant violation is authoritative. Tooling captures recent semantic
events, task and operation summaries, lease records, queue head/tail/epoch,
bounded descriptor metadata, interrupt cause/mask/sequence, reset state, driver
warnings, and trace-drop counts as described by observability. Payloads and raw
addresses are redacted by default.

Flaky failures are not handled by rerunning until green. CI may retry once to
classify reproducibility, but the original run remains failed and its artifact
is retained. A known flaky test needs an owner, issue, measured occurrence rate,
and quarantine expiration. Quarantine cannot remove a test from a promotion
gate without explicit gate-owner approval.

Minimized model, fuzz, Loom, sanitizer, RTL, driver, and FPGA failures enter a
permanent regression corpus. When a bug crosses layers, retain the lowest-cost
reproducer and at least one integration reproducer. A waveform alone is not a
regression test.

## Continuous-integration tiers

The time budgets below are initial targets and can be adjusted from measured CI
capacity. Moving a test to a slower tier requires preserving timely evidence for
the failure class it covers.

### Tier 0: developer and pre-commit

Target duration is under five minutes on a documented development host. It runs
formatting, basic lint, workspace unit tests, ABI layout assertions, handcrafted
model scenarios, a small fixed property corpus, documentation links/tests, and
the fastest negative-control checks. No network, FPGA, vendor license, or root
privilege is required.

### Tier 1: every pull request

Target duration is under twenty minutes with parallel jobs. It runs all host
unit and deterministic tests, reduced exhaustive model suites, the fixed fuzz
regression corpus, principal Loom schedules, Miri-compatible unsafe-code tests,
native multi-thread smoke tests, service differential vectors, and a small
standalone Verilator seed set once RTL exists. ABI changes additionally build
and compare Rust, C, and SystemVerilog layouts.

A change touching atomic protocols, unsafe code, task state, queue publication,
or reset cannot skip its Loom/Miri job merely because unrelated code paths are
slow. CI path filters may add relevant jobs, but the periodic tiers still run
the complete matrix to catch filter mistakes.

### Tier 2: nightly

Nightly jobs run extended property seeds, native million-iteration stress,
ASan/LSan/UBSan and TSan variants, longer Loom bounds where useful, fixed-time
coverage-guided fuzzing, KUnit and kselftest in debug kernels, kernel fault
injection, RTL randomized backpressure across a larger seed matrix, formal
bounds that fit routine capacity, and at least one full-system boot/integration
scenario.

Nightly results publish manifests, raw machine-readable summaries, first-failure
artifacts, and trend counters. A nightly failure blocks promotion even when pull
request jobs pass.

### Tier 3: scheduled platform qualification

Weekly or release-candidate jobs cover all supported host architectures and the
exact target RV64 kernel, extended fuzzing, large RTL regressions, CDC/lint,
synthesis, timing/utilization review, full-system reset and process-death suites,
and reproducible build checks. Vendor-license or long synthesis work belongs
here, but source changes that make this tier red cannot be released to hardware
as "software-only" without demonstrating that the changed files are outside the
qualified artifact dependency graph.

### Tier 4: reserved hardware

Hardware CI requires an explicit board reservation and recovery procedure. A
short scheduled suite runs cold boot, probe, inline echo, interrupt idle,
registration teardown, and current regression vectors. Release candidates add
the long soak, descriptor-count campaign, reset/death matrix, KVS/arena
differential suite, and performance characterization. Results are attached to
the exact bitstream and software artifact manifest.

## Concrete promotion gates

### Relationship to roadmap phases

Roadmap gates `P0` through `P12` and verification gates `V0` through `V9`
are different namespaces. A `P` gate says that a project deliverable and its
phase-specific evidence are complete. A `V` gate names a reusable verification
suite. Their relationship is many-to-many: a later phase may rerun an earlier
suite on a new target, backend, service, or trust mode, and one V suite can
support several phase gates. A roadmap phase closes only when its own gate in
the [roadmap](../plan/02-roadmap.md) and every applicable V-suite instance below
pass. “Target repeat” or “service repeat” means a new manifest and evidence
bundle; a host result is not relabeled as FPGA evidence.

| Roadmap phase | Required verification evidence before closure |
| --- | --- |
| `P0` platform qualification | The P0 inventory/build/boot/artifact gate is primary. It has no implementation V prerequisite; after V0 infrastructure exists, qualification records are imported without changing their original hashes. |
| `P1` governed workspace | `V0` verification infrastructure, including the requirements index, replay/manifest schema, and an exercised negative control. |
| `P2` queue ABI | `V1`. |
| `P3` one-process task/executor | `V2`, with `V1` retained for any shared identity or queue primitive used by the executor. |
| `P4` service models/transports | `V4`, with `V1` queue and `V2` future/reactor prerequisites rerun for changed interfaces. |
| `P5` Linux user runtime | The host runtime/reactor portion of `V2` plus the software-transport portion of `V4`. |
| `P6` qualified RV64 Linux payload | Target repeats of the applicable `V1`, `V2`, and `V4` suites inside the pinned payload. |
| `P7` driver/emulated device | `V5`, plus ABI/service vectors retained from `V1` and `V4`. |
| `P8` minimal echo RTL/physical interrupt | Echo instances of `V6`, `V7`, and `V8`, in that dependency order. |
| `P9` stateful hardware services | `V4`, a service-specific repeat of `V6` and `V7`, then the relevant `V9` stateful-service checks on the already-qualified `V8` transport. |
| `P10` multi-process delegation | `V3` for broker/policy/handoff; any claim about the physical FPGA topology also repeats the scheduling portion of `V9`. |
| `P11` kernel asynchronous work | Kernel-context variants of `V2`, reserved-progress/lease tests from `V3`, kernel lifetime/UAPI tests from `V5`, and the applicable full-system `V7` paths. The P11 gate supplies its additional lock-context and unload criteria. |
| `P12` composition/policy research | The relevant `V3`, `V4`, `V8`, and `V9` suites for every mechanism under comparison, plus the benchmark methodology and phase-specific invariants. |

When a phase adds a new normative contract that no row covers, its plan update
must extend this mapping and the requirements index before implementation can
claim completion. A mixed entry such as `V3, P11` in the traceability index
means that the reusable V3 test supplies evidence but the P11 roadmap gate also
has phase-specific closure conditions.

### V0: verification infrastructure

The gate closes when the deterministic command/trace format is versioned; seeds
and expanded cases replay identically; invariant failures produce bounded,
redacted snapshots; the requirements-to-test index exists for version-zero
normative rules; and CI retains manifests and regression inputs. At least one
deliberately broken model transition must be caught to demonstrate that the
oracle is active.

### V1: ABI and SPSC queue

Rust, C, and SystemVerilog agree on every wire-visible size, offset, alignment,
endianness, and reserved field. Reduced exhaustive models cover empty, full,
wrap, publication, consumption, and stale epoch. Principal atomic schedules
complete under Loom. Host-exercisable unsafe paths pass Miri. At least ten
million elements cross the native queue under randomized delays with exact
order and conservation, and the negative controls for early publication and
premature reuse fail as expected.

### V2: task executor and reactor

All task-model directed races pass, including self-wake, wake around pending,
cancel versus completion, stale waker after slot reuse, overflow/rescan, join,
and shutdown. Loom finds no lost wake, concurrent poll, or lifetime failure in
the declared bounds. One million native task lifecycles reconcile exactly under
several worker counts. An idle runtime remains below one percent of one host CPU
for sixty seconds and an external completion wakes the correct future without
diagnostic polling. Every deliberate poll-budget violation is attributed.

### V3: scheduler and multi-process delegation

Pure policy tests satisfy work conservation, deterministic tie-breaking,
affinity, concurrency caps, reserved progress, and bounded model starvation.
On a four-process/four-core saturated host test, service shares are within ten
percent of configured weights over sixty seconds after separately reporting
cooperative overruns. Strict-affinity violations are zero. At least one thousand
seeded kills across lease transitions reclaim dead-process leases within one
second on the qualified host, preserve progress in surviving processes, and
show zero stale-epoch state changes. Broker restart cannot resurrect old grants.
In authoritative mode, a ready acknowledgement cannot precede polling without
the matching adapter activation and broker commit, a release claim cannot make
a core reusable without verified deassignment, and crash recovery emits no new
commit before the whole-pool restart barrier. In advisory mode, every timeout or
restart supersession remains trace-visible and disqualifies exclusive-core
claims. Fail-closed and local fallback tests prove that only server-authorized,
negotiated fallback-safe classes run after old responsive workers quiesce.

### V4: software accelerator services

Echo passes every payload, delay, pressure, cancellation, and reset boundary.
At least ten million generated KVS operations match the configured reference
model; concurrent histories pass linearizability checking; namespace and retry
semantics are explicit. Arena generation proves non-overlap after every step,
rejects all stale/cross-owner/double frees, preserves references during free,
checks zeroing, and reclaims process-owned state after forced death. Unsupported
operations always produce bounded explicit completions.

### V5: Linux driver and emulated device

KUnit covers validation, operation/reset arbitration, interrupt decision logic,
and cleanup failure paths. kselftest covers the complete version-zero UAPI,
malformed input, mapping invalidation, blocking wake, close, fork/exec, `SIGKILL`,
reset, and repeated context reuse. Relevant debug-kernel sanitizer and lock
checking runs are clean. A twenty-four-hour emulated-device soak loses,
duplicates, overwrites, and misattributes zero completions. CQ full applies
backpressure. Module/device teardown leaves no work item, mapping, or resource
reachable after release.

### V6: standalone RTL

All handshake, conservation, capacity, publication, notification, reset, epoch,
and service assertions pass and their key cover points are reached. Negative
controls demonstrate detection. Each supported parameter set runs at least one
million randomized cycles per seed over the pinned seed suite with zero
assertion failures. The initial transport gate requires byte-exact echo only.
KVS and arena RTL are not prerequisites for the Phase 8 transport gate. When a
stateful service is implemented in Phase 9, its own V6 subgate reruns the
transport assertions and requires that service to match its semantic reference
model before full-system simulation or physical claims. Lint, reset/unknown,
CDC where applicable, synthesis, timing, and utilization reports have no
unreviewed failures or waivers.

### V7: full-system simulation

The pinned SoC boots the target Linux image and runs the real driver/runtime.
One future demonstrably returns pending, the CPU enters blocking idle, the RTL
publishes completion, the PLIC/driver path wakes the reactor, and the correct
future completes without timeout rescue. Backpressure, translation fault,
process death, blocked close, stale epoch, and reset-at-each-stage scenarios pass.
The same encoded conformance vectors used below the SoC boundary retain their
semantic results.

### V8: physical FPGA transport

The qualified artifact boots and probes successfully on twenty consecutive cold
starts. Directed notification races, registration/unregistration, process death,
queue pressure, and reset pass on hardware. A twenty-four-hour soak and at least
one billion transfers report zero conservation or identity errors. Idle and
interrupt measurements meet their contracts, and every run is attached to its
artifact manifest. Only after this gate may the FPGA transport be used as the
foundation for KVS/arena hardware claims.

### V9: physical stateful services and scheduling claims

The advertised FPGA KVS and arena subsets match their configured models,
including collision/capacity, namespace, generation, zeroing, invalid-free,
reset, and process-death behavior. Multi-process scheduling claims repeat the
fairness, affinity, progress, and stale-grant tests on the actual online FPGA
CPU topology. Performance claims include raw results, controls, tail latency,
CPU use, fairness, failures, and negative results. No improvement is accepted if
it weakens an earlier safety or liveness gate.

## Completion rule

A phase is verified only when its directed tests, generated tests, appropriate
dynamic-analysis tools, cross-layer differential checks, its roadmap `P` gate,
and every applicable V-suite instance in the mapping above pass against pinned
artifacts. A demonstration video, one successful boot, a large operation count
without an oracle, or a benchmark speedup is supporting evidence, not
completion.

When a gate cannot pass because a platform feature does not exist, the project
records that limitation and narrows the claimed feature set. It does not emulate
the missing behavior in a report and describe the hardware as verified. This
discipline is what allows the same semantics to remain understandable from the
small deterministic model through Linux, RTL, and the physical FPGA.
