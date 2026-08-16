# Requirements traceability

## Purpose and current status

This register connects the system's most important normative contracts to
planned verification evidence. It prevents a broad statement such as “the
queue tests pass” from hiding an untested ownership, reset, or memory-ordering
requirement.

The register is a planning baseline as of 2026-08-14. No implementation test is
claimed to exist merely because it has an ID below. The roadmap remains the
only source of phase status, and the promotion gates in
[simulation and verification](simulation-and-verification.md) remain the
authority for how much evidence is enough. When implementation begins, each
planned test ID is bound to a repository path and CI job. A passing result then
links an immutable run manifest or retained CI artifact.

Traceability runs in both directions:

- every normative version-zero requirement receives a stable requirement ID
  and at least one planned test;
- every conformance, fault, or promotion test names the requirement IDs it is
  intended to cover;
- every phase-gate report lists the requirements it satisfied, the exact test
  revision, and any intentionally unsupported feature; and
- a changed requirement invalidates or reviews its prior evidence rather than
  inheriting a green result automatically.

## Identifier rules

Requirement IDs use a stable family prefix and three digits. IDs are never
reassigned after a record has evidence. A deleted requirement is marked
retired with the superseding ADR or contract; its old ID remains searchable.

Planned test IDs use `T-<family>-<number>`. One test can cover several
requirements, and one requirement normally needs several kinds of evidence.
For example, queue publication needs a sequential model, a concurrency model,
RTL assertions, and a physical integration test. A unit-test name alone is not
proof of the hardware claim.

The initial families are:

- `OWN` for execution-domain and future ownership;
- `TASK` for future task state and wakeup;
- `QUEUE` for ring layout, ownership, capacity, and publication;
- `MEM` for mapping, cache, translation, and registered-buffer lifetime;
- `UAPI` for the Linux driver boundary;
- `IRQ` for completion notification, deferred handling, and idle;
- `BROKER` for multi-process control messages and core leases;
- `SCHED` for policy, affinity, fairness, and progress;
- `ECHO`, `KVS`, and `ARENA` for service semantics;
- `RESET` for context/device recovery and stale epochs;
- `SEC` for authorization, isolation, quotas, and hostile input;
- `OBS` for event identity, accounting, and replay;
- `PLAT` for physical-platform facts and boot behavior; and
- `ART` for artifact provenance and reproducibility.

## Execution ownership and task requirements

| Requirement | Normative contract | Planned evidence | Required gate(s) |
| --- | --- | --- | --- |
| `OWN-001` | A user future is polled only by its owning process executor; no kernel or foreign process dereferences it. | `T-OWN-001` two-process wrong-owner injection; UAPI pointer rejection; trace-owner assertion. | V2, V3, V5 |
| `OWN-002` | Kernel async work is kernel-owned and uses a separate execution backend even when policy metadata is shared. | `T-OWN-002` mixed owner-kind model; forged user-to-kernel identity test. | V3, P11 |
| `OWN-003` | Global scheduling objects are opaque generational tickets or demand aggregates, never executable callback pointers. | `T-OWN-003` broker codec validation; fuzz corpus containing pointer-like and stale fields. | V3 |
| `TASK-001` | Task identity includes execution domain, slot, and generation; reuse rejects stale handles and wakers. | `T-TASK-001` reduced generation wrap; stale-waker-after-reuse Loom and Miri tests. | V2 |
| `TASK-002` | At most one worker polls one task generation at a time. | `T-TASK-002` two-worker claim race under deterministic scheduling, Loom, and native stress. | V2 |
| `TASK-003` | A wake racing polling, pending publication, ready enqueue, or park cannot be lost and enqueues at most one logical token. | `T-TASK-003` boundary enumeration, self-wake, wake storm, queue-full/rescan model. | V2 |
| `TASK-004` | A terminal task is never polled again; completion, cancellation, panic, teardown, and reset select exactly one terminal winner. | `T-TASK-004` terminal race matrix and destructor accounting. | V2 |
| `TASK-005` | A future returning `Pending` has installed a valid wake path; a future poll does not perform an undeclared blocking operation. | `T-TASK-005` controllable future plus poll-duration watchdog and sacrificial blocking process. | V2 |
| `TASK-006` | Dropping a proxy does not prematurely release resources for uncancellable in-flight device work; an orphan reaper owns retirement. | `T-TASK-006` drop/completion/reset/process-death races with buffer reference counts. | V2, V5 |

The normative source for this family is the [task model](../specs/task-model.md)
and [execution model](../architecture/execution-model.md). `T-TASK-*` tests
must cite individual state transitions from those chapters when they are
implemented.

## Queue and memory requirements

| Requirement | Normative contract | Planned evidence | Required gate(s) |
| --- | --- | --- | --- |
| `QUEUE-001` | Every wire record has fixed-width, explicit layout, endian, alignment, padding, version, feature, and reserved-field rules. | `T-QUEUE-001` Rust/C/SystemVerilog layout comparison and independent decode fixtures. | V1 |
| `QUEUE-002` | One queue epoch has exactly one producer and one consumer; ownership transfer requires quiescence and a new epoch. | `T-QUEUE-002` attempted second owner, owner death, and stale-epoch tests in model/RTL. | V1, V6 |
| `QUEUE-003` | Linux v0 keeps process-local submission staging, hardware SQ, hardware CQ, and user delivery distinct. Only the driver advances HCQ head. For UDQ, copied `read` makes the driver consume on the runtime's behalf; mapped mode lets the runtime propose progress while the driver validates and commits the authoritative head. An optional mapped user-submission queue remains separate from the hardware SQ. | `T-QUEUE-003` owner-tagged traces distinguish logical consumption, mapped proposed head, authoritative head commit, and deliberately conflicting-consumer negative controls. | V5, V7 |
| `QUEUE-004` | Occupancy remains between zero and capacity under defined wrapping arithmetic; corrupt occupancy is rejected. | `T-QUEUE-004` reduced counter exhaustion, near-`u64::MAX`, every boundary capacity, malformed header. | V1 |
| `QUEUE-005` | Descriptor contents become visible before tail publication; all descriptor reads finish before head publication and slot reuse. | `T-QUEUE-005` weak-order model, Loom CPU path, early-tail/early-head negative controls, RTL assertions. | V1, V6 |
| `QUEUE-006` | A full ring leaves state unchanged and creates a race-free capacity wake obligation. | `T-QUEUE-006` full-to-space transition at every waiter-arm boundary. | V1, V2 |
| `QUEUE-007` | Every driver-admitted operation has reserved bounded capacity for one terminal user disposition, and every device-accepted request has hardware-CQ capacity; unread entries are never overwritten or dropped. | `T-QUEUE-007` independently stall every queue, reconcile admission/device-acceptance/terminal ledgers, and run billion-transfer stress. | V1, V5, V8 |
| `QUEUE-008` | Notification is a hint; queue state and epochs determine data ownership and identity. | `T-QUEUE-008` duplicate/coalesced/stale notification with exact terminal accounting. | V1, V6 |
| `MEM-001` | Cross-boundary records contain handles and checked ranges, not persistent unchecked user or Rust pointers. | `T-MEM-001` offset/length overflow and forged-handle fuzzing plus wrong-owner tests. | V1, V5 |
| `MEM-002` | Registered memory remains mapped and device-accessible until all possible hardware access and page walks have quiesced. | `T-MEM-002` unmap, invalidation, close, `SIGKILL`, and reset at every operation stage. | V5, V7 |
| `MEM-003` | A coherent backend supplies atomic publication ordering in addition to cache coherence. | `T-MEM-003` RISC-V stress and Cohort endpoint publication assertions. | V6, V7 |
| `MEM-004` | A non-coherent backend synchronizes descriptor and producer/consumer control lines in the specified order; acquire/release alone is insufficient. | `T-MEM-004` cache-state model and broken missing-tail-clean/missing-tail-invalidate negative controls. | V1, V6 |
| `MEM-005` | Device translation is context/generation scoped; invalidation and process teardown prevent a reused mapping from serving an old request. | `T-MEM-005` MMU notifier, TLB flush, stale ASID/context, page-fault/death races. | V5, V7 |

The normative sources are the [queue ABI](../specs/queue-abi.md) and
[memory/isolation architecture](../architecture/memory-isolation-and-coherence.md).
Transport-specific tests must state whether memory is coherent, uncached, or
explicitly synchronized; a host-cache result cannot close `MEM-003` or
`MEM-004` for the FPGA.

## Driver and interrupt requirements

| Requirement | Normative contract | Planned evidence | Required gate(s) |
| --- | --- | --- | --- |
| `UAPI-001` | Every context and mapped object is associated with the authenticated open-file instance and a non-reused generation. | `T-UAPI-001` open/close/PID reuse/fd transfer matrix and wrong-context ioctls. | V5 |
| `UAPI-002` | The driver validates version, length, alignment, reserved fields, capability, ownership, and checked ranges before admission. | `T-UAPI-002` KUnit validator tests, kselftest malformed corpus, coverage-guided UAPI fuzzing. | V5 |
| `UAPI-003` | Mapping permissions enforce queue roles: users cannot write driver/device-owned control fields or MMIO. | `T-UAPI-003` mmap offset/protection tests and illegal-write fault tests. | V5 |
| `UAPI-004` | File readiness means at least one user-delivery record or terminal context event is available, not merely that a raw IRQ occurred. | `T-UAPI-004` spurious IRQ, validation failure, delivery publication, close/reset poll tests. | V5 |
| `UAPI-005` | Copied batches have per-element dispositions. A runtime client token plus descriptor digest reconciles duplicate submission and receipt-copy loss without letting the caller choose a driver operation ID or duplicate an admitted operation. | `T-UAPI-005` partial-batch matrix, identical/conflicting token reuse, receipt-copy fault after each admission boundary, delivery reconciliation, and conservation of operation IDs and terminal/orphan dispositions. | V5 |
| `IRQ-001` | Result descriptor and hardware-CQ tail are visible before the completion cause or interrupt becomes observable. | `T-IRQ-001` RTL publication assertion plus CPU acquisition stress. | V6, V7 |
| `IRQ-002` | Completion, translation fault, reset, and error causes remain independently persistent and acknowledged. | `T-IRQ-002` simultaneous-cause and selective-ack matrix. | V5, V6 |
| `IRQ-003` | Hard IRQ work is bounded, non-sleeping, and never polls a future or invokes user code. | `T-IRQ-003` context assertion, lock/atomic-sleep checking, maximum top-half budget. | V5 |
| `IRQ-004` | Deferred driver work is the sole hardware-CQ consumer, drains a bounded batch, and reschedules while work remains. | `T-IRQ-004` budget boundary, continuous production, head-owner trace assertion. | V5, V7 |
| `IRQ-005` | Drain, arm, acknowledge, unmask, barrier, and final recheck close every software race before sleep. | `T-IRQ-005` completion injection at every named boundary. | V5, V7, V8 |
| `IRQ-006` | Interrupt liveness assumes level assertion while pending or guaranteed retrigger on arm/unmask; sticky status alone is only a safety mechanism. | `T-IRQ-006` level and edge/retrigger tests plus permanent-delivery-suppression negative test. | V6, V7, V8 |
| `IRQ-007` | A user reactor drains only user-delivery/io_uring results and blocks only after its own register/recheck sequence. | `T-IRQ-007` delivery-before/after poll registration, one-shot rearm, shutdown while blocked. | V2, V5 |

The exact UAPI details live in the [driver UAPI](../specs/driver-uapi.md); the
interrupt ordering lives in the
[interrupt and idle specification](../specs/interrupt-and-idle.md). `IRQ-006`
has both a positive platform contract and a negative test: a watchdog-detected
permanent delivery failure is retained evidence of a failed run, not counted as
a successful wake.

## Broker and scheduler requirements

| Requirement | Normative contract | Planned evidence | Required gate(s) |
| --- | --- | --- | --- |
| `BROKER-001` | A session authenticates the process instance and negotiates one compatible protocol/configuration before demand is accepted. | `T-BROKER-001` credential mismatch, version/feature matrix, duplicate registration. | V3 |
| `BROKER-002` | Every message is bounded, versioned, sequenced, and owner/generation scoped; stale or duplicate messages are harmless. | `T-BROKER-002` codec fuzzing, reorder/duplicate/drop, generation wrap model. | V3 |
| `BROKER-003` | Demand publication has a bounded rescan path so ingress saturation cannot lose the only runnable transition. | `T-BROKER-003` full ingress plus concurrent empty/nonempty changes. | V3 |
| `BROKER-004` | Grant, ready acknowledgement, commit, revoke, and release use a core lease epoch. In `AuthoritativeExclusive`, polling requires matching kernel activation plus broker commit; a client release is only a request, timeout cannot authorize a successor, and reuse requires verified deassignment or another authoritative terminal event. | `T-BROKER-004` transition-boundary enumeration, forged ack/release negative controls, and one thousand seeded kills, asserting adapter activation before poll and verified deassignment, pidfd death, offline, or recorded enforcement before every successor epoch. | V3 |
| `BROKER-005` | Process death comes from a kernel-observed lifetime object, not a user heartbeat. Broker restart changes its protocol epoch but does not prove old execution stopped; authoritative reuse requires a whole-pool kernel restart fence, while advisory reuse preserves explicit uncertainty. | `T-BROKER-005` `SIGKILL`, PID reuse, missed heartbeat, crash/restart in every lease state, successful/failed restart barrier, and advisory restart-uncertainty reconciliation. | V3 |
| `BROKER-006` | In `AdvisoryAccounting`, timeout may supersede only broker accounting: one epoch remains current, while each possibly executing old epoch becomes an explicit unresolved `SupersededAdvisory` record until late release, process death, offline, or enforcement. Advisory overlap is never reported as exclusive ownership. | `T-BROKER-006` mode-paired lost-lease model and stress: explicit supersede-before-successor, old-worker exclusion, late-release isolation, bounded unresolved ledger, open-interval manifest, and trace reconciliation negative controls. | V3 |
| `BROKER-007` | Broker loss defaults affected classes to fail-closed. Local fallback requires server policy, negotiated support, a fallback-safe class, quiescence of responsive old-lease workers, and approved base affinity; it conveys no exclusive-core, global-fairness, stale-credit, or broker-accounting claim. | `T-BROKER-007` broker loss before every poll/lease transition, stuck versus responsive old workers, unsafe-class and missing-negotiation negative controls, affinity restoration, fallback interval accounting, and quiescence before managed re-entry. | V3 |
| `SCHED-001` | The first policy is deterministic, work-conserving weighted deficit round robin over eligible process classes. | `T-SCHED-001` golden traces, weight property tests, stable tie-breaking. | V3 |
| `SCHED-002` | Strict affinity is never violated; preferred affinity can fall back and cannot defeat bounded fairness. | `T-SCHED-002` masks, unavailable domains, age override, topology changes. | V3 |
| `SCHED-003` | Maximum useful concurrency, quotas, and reserved kernel/completion progress constrain eligibility. | `T-SCHED-003` user saturation with completion/reclaim work and concurrency caps. | V3 |
| `SCHED-004` | A cooperative quantum is accounting guidance unless Linux, `sched_ext`, timer preemption, or termination enforces it. | `T-SCHED-004` bounded and runaway polls under each declared enforcement mode. | V3 |
| `SCHED-005` | Accelerator selection and CPU lease selection are separable decisions with correlated policy metadata. | `T-SCHED-005` saturated accelerator with idle CPU, CPU demand with unavailable service, independent router traces. | P10, P12 |

The normative sources are the [broker protocol](../specs/broker-protocol.md),
[scheduler architecture](../architecture/scheduler.md), and
[task model](../specs/task-model.md). Fairness tests report charged service and
starvation intervals, not only task counts or aggregate throughput.

## Service requirements

| Requirement | Normative contract | Planned evidence | Required gate(s) |
| --- | --- | --- | --- |
| `ECHO-001` | Echo preserves request identity and declared payload; invalid length/overlap/delay produces the defined terminal error. | `T-ECHO-001` every payload boundary and byte-exact model/software/RTL comparison. | V4, V6 |
| `KVS-001` | KVS is bounded, volatile, namespace-scoped, and byte-keyed with advertised size/capacity limits. | `T-KVS-001` boundary, collision, namespace, capacity, and reset traces. | V4, V9 |
| `KVS-002` | Store replacement is atomic and `NoSpace` leaves prior state unchanged; get returns one complete linearization-point value. | `T-KVS-002` sequential oracle and concurrent linearizability histories. | V4, V9 |
| `KVS-003` | Receipt loss uses the same UAPI client token; the driver operation ID is never client-chosen or reused. Optional service deduplication uses a distinct idempotency key scoped by namespace, service epoch, digest, capacity, and retention window; unsupported hardware subsets complete with an error instead of hanging. | `T-KVS-003` delayed completion/reset/retry, identity-field noninterchangeability, dedup scope/conflict/expiry, and unsupported-feature suite. | V4, V9 |
| `ARENA-001` | Allocation returns an owner- and generation-scoped handle, offset, length, and alignment, never a universal virtual pointer. | `T-ARENA-001` field-forgery, bounds, alignment, and process-local mapping tests. | V4, V9 |
| `ARENA-002` | Live extents never overlap; exhaustion, quota, fragmentation, zeroing, and size/alignment errors are defined. | `T-ARENA-002` generated interval-model differential suite. | V4, V9 |
| `ARENA-003` | Free rejects stale, cross-owner, and double-free handles and does not recycle an extent with outstanding references. | `T-ARENA-003` free/reference/completion/reset/death race matrix. | V4, V9 |
| `ARENA-004` | Rust `Drop` is not assumed to await; explicit async free and trusted teardown/reaper supply reclamation. | `T-ARENA-004` orderly free, wrapper drop, runtime shutdown, and `SIGKILL`. | V4, V5 |

The normative source is the
[accelerator service specification](../specs/accelerator-services.md). Hardware
subsets run a reference model configured to the exact advertised limits rather
than a stronger software service.

## Reset, security, observability, and platform requirements

| Requirement | Normative contract | Planned evidence | Required gate(s) |
| --- | --- | --- | --- |
| `RESET-001` | Reset stops admission, quiesces access, drains and reconciles captured hardware-completion versus scoped-reset outcomes for device-accepted requests, then arbitrates exactly one terminal disposition per driver-admitted operation before advancing epochs and reinitializing. | `T-RESET-001` reset at every request/completion/IRQ stage plus reset-timeout escalation and retained-resource quarantine. | V4–V9 |
| `RESET-002` | No queue memory, user task, registered buffer, or service handle is accessed after its owning context is released. | `T-RESET-002` KASAN/KCSAN/lockdep, forced death, work flush, immediate ID reuse. | V5 |
| `SEC-001` | The authenticated session or open-file identity, driver-owned capabilities, and each operation's declared captured/current credential policy—not user-supplied numeric IDs—authorize contexts, buffers, services, affinities, and sharing. Administrative changes always recheck current credentials. | `T-SEC-001` wrong-owner, captured-versus-current credential, privilege-change, and fd-transfer matrix. | V3, V5 |
| `SEC-002` | Per-context and global quotas bound queues, in-flight operations, registered bytes, worker/control traffic, allocator state, and IRQ abuse. | `T-SEC-002` one-resource-at-a-time exhaustion and noisy-neighbor tests. | V3, V5 |
| `SEC-003` | Device access is confined through trusted mappings/MMU or a documented trusted-only mode; process death revokes it before memory reuse. | `T-SEC-003` malicious descriptor, mapping invalidation, page fault, and teardown suite. | V5, V7 |
| `OBS-001` | Events carry schema, source clock, sequence, and complete generational correlation IDs; queue role and owner are visible. | `T-OBS-001` trace schema decode, stale-ID grouping negative control, role-conservation checker. | V0 |
| `OBS-002` | Cross-clock durations are reported only with calibration and uncertainty; trace loss is counted. | `T-OBS-002` synthetic clock drift/discontinuity and trace-overflow analysis tests. | V0 |
| `PLAT-001` | Board, FPGA part, CPU topology, memory, interrupts, tools, source locks, and recovery are observed rather than inferred. | `T-PLAT-001` qualification review and runtime/source cross-check. | P0 |
| `PLAT-002` | Completion IRQ delivery mode and cache/coherence contract are measured on the exact generated platform. | `T-PLAT-002` device-tree/RTL/runtime agreement plus physical race and memory-order stress. | V8 |
| `ART-001` | FPGA configuration, boot payload, RISC-V ELF, DTB/rootfs, and any flash image are separately named with producer, consumer, hash, and validation. | `T-ART-001` artifact-manifest schema validation and clean reproduction. | P0 |
| `ART-002` | Every result records source/tool/configuration identity and retains raw evidence or immutable retrievable hashes. | `T-ART-002` manifest completeness and report regeneration test. | V0, all later gates |

The security requirements are expanded in the
[trust and threat model](../architecture/trust-and-threat-model.md); platform
and artifact requirements are expanded in the
[platform contract](../specs/platform-contract.md) and
[qualification plan](../plan/01-platform-qualification.md).

## Evidence records

When a planned test becomes executable, add an evidence record with these
fields:

- requirement ID and exact contract revision;
- test ID, repository path, and test-vector/schema version;
- layer: pure model, Loom, Miri, fuzz, native host, KUnit, kselftest, RTL,
  full-system simulation, or physical FPGA;
- positive case and deliberate negative control;
- platform/tool/source manifest;
- result, timestamp, run ID, and retained artifact location;
- coverage bounds, seeds, operation counts, and known blind spots; and
- reviewer and phase gate that consumed the evidence.

A requirement is not “covered” by a test that cannot observe its failure. For
example, an echo checksum cannot prove which agent advanced the hardware CQ
head; `QUEUE-003` needs owner-tagged instrumentation or a protected mapping that
makes the wrong access fail. Likewise, a billion transfers cannot prove every
wakeup interleaving, and a small exhaustive model cannot prove the physical
PLIC wire.

## Change procedure

Any ABI, UAPI, broker message, scheduler-state, service, reset, or interrupt
change follows this order:

1. Identify affected requirement IDs and source contracts.
2. Amend or add the ADR when the architectural choice changes.
3. Update the normative specification and increment the relevant protocol or
   feature version.
4. Update the executable model and negative controls.
5. Update planned and implemented test mappings.
6. Run the lowest applicable evidence layers, then every promotion layer whose
   assumptions changed.
7. Record old evidence as superseded when it no longer tests the current
   contract.
8. Update the roadmap/risk register only after evidence supports the status.

This register should eventually be machine-checked: each normative requirement
appears in a small metadata file, test binaries emit covered IDs, and CI rejects
an unknown or retired ID. Until that tooling exists, this Markdown register is
the review authority and phase-gate reports must cite it manually.
