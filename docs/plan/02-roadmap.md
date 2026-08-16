# Roadmap

## Status authority

This file is the single source of truth for project phase status. Detailed
architecture and specification files define acceptance tests but do not mark
implementation phases complete independently.

Status as of 2026-08-14:

- Phase 0, platform and artifact qualification: **in progress**.
- Phases 1 through 12: **not started**.
- Existing implementation: a placeholder `fsys` Rust library only.

“Complete” means the phase's exit evidence has been checked into the repository
or linked from a stable lab artifact store. Code that happens to compile is not
enough.

## Dependency rule

Each phase may prototype later ideas, but it may not claim a later milestone
until its prerequisites pass. In particular, FPGA synthesis is not evidence of
a correct queue, and a scheduler benchmark is not meaningful if completion
wakeups can be lost.

The phase numbers describe evidence dependencies, not a rule that only one
person may work at a time. Platform qualification in Phase 0 can proceed in
parallel with the platform-independent workspace, ABI, model, executor, and
host-runtime work in Phases 1 through 5. Those host phases must keep board facts
parameterized while Phase 0 remains open. Phase 6 is the convergence point at
which portable Rust software enters the qualified payload; Phases 7 through 9
then cross the trusted driver and hardware boundaries. Multi-process policy in
Phase 10 can be modeled earlier, but it does not become an end-to-end claim
until queue, wakeup, and teardown behavior beneath it is stable.

No calendar estimate is assigned before the board, private-source access,
Vivado license, simulator, kernel baseline, and available engineering effort
are known. After Phase 0, maintain a separate iteration forecast derived from
measured build/boot times and staffing. Do not turn that forecast into a second
phase-status authority or reduce acceptance tests to meet a date.

## Phase 0: qualify the platform and artifact boundary

### Objective

Identify the physical ArchLab board, reproduce upstream Cohort/OpenPiton boot,
and establish exactly which artifacts this repository will produce.

### Work

- Execute the inventory, toolchain, source-lock, clean build, boot, Rust ELF,
  and hardware-contract procedures in
  [`01-platform-qualification.md`](01-platform-qualification.md).
- Decide whether the baseline is Genesys 2, Alveo U200/U250, or another board.
- Resolve `system.bit` versus `fw_payload.bin` versus Rust ELF terminology.
- Determine whether private upstream components are available.
- Record the existing Cohort queue format and interrupt path, if present.
- Decide whether the first deliverable uses the existing Linux kernel branch or
  requires a port to a newer Linux release.

### Deliverables

- `platforms/<id>/platform.toml` and source lock.
- Known-good artifact manifest with hashes.
- Ten consecutive successful cold-boot transcripts, with failures retained.
- RISC-V Rust user-program transcript.
- Initial platform contract and a list of unresolved hardware facts.

### Gate P0

The exact board boots reproducibly, and no later plan relies on an unverified
board assumption. If hardware access is unavailable, host phases may continue
but board-specific phases remain gated.

## Phase 1: turn the placeholder into a governed workspace

### Objective

Create the repository structure, automated checks, toolchain pins, and rules
needed for independently testable crates.

### Work

- Convert the root package into a Cargo workspace while preserving a small
  public facade only if it has a clear purpose.
- Add a pinned Rust toolchain and document the minimum supported Rust version
  separately from the development toolchain.
- Add formatting, Clippy, unit-test, documentation-test, and license checks.
- Add an `xtask` or equally explicit command runner for artifact production;
  do not hide board programming behind a Cargo build script.
- Establish features for `alloc`, `std`, simulation, tracing, and target
  backends. Ensure portable crates do not enable `std` implicitly.
- Add continuous integration for host targets and compile-only RISC-V targets.
- Add contribution rules for unsafe code, wire ABI changes, decision records,
  and benchmark data.
- Create the initial platform-independent error and capability vocabulary.

### Deliverables

- Workspace skeleton proposed in
  [`../architecture/crate-and-repository-layout.md`](../architecture/crate-and-repository-layout.md).
- `cargo fmt`, strict Clippy, host tests, docs, and RISC-V compile checks in CI.
- One command that prints all build artifacts rather than silently copying them.

### Gate P1

A fresh clone can run the documented host checks and cross-compile an empty
RISC-V example with no undeclared local paths.

## Phase 2: executable queue ABI

### Objective

Implement and prove the version-zero SPSC request/completion ring before it is
connected to a runtime or device.

### Work

- Implement fixed-width ABI types with `#[repr(C)]`, explicit endian handling,
  no Rust `bool`, references, slices, trait objects, or layout-dependent enums.
- Add compile-time size, alignment, offset, and constant assertions.
- Implement monotonic producer/consumer counters, capacity validation, checked
  index arithmetic, and acquire/release publication.
- Separate the safe ring algorithm from unsafe memory-region construction.
- Define slot ownership and an explicit initialization protocol.
- Implement `try_push`, `try_pop`, batch operations, full/empty observations,
  and notification state.
- Build a sequential reference model and compare every implementation command
  against it under randomized traces.
- Use a concurrency model checker where feasible to explore reorderings, wake
  races, and wraparound in reduced counter widths.
- Test queue reset, peer disappearance, corrupt headers, incompatible versions,
  and counter overflow.

### Deliverables

- `fsys-abi` and `fsys-ring` crates.
- Wire-layout manifest generated from the Rust definitions.
- Reference model, property tests, concurrency tests, and fuzz targets.
- A C header or independent decoder generated or checked against the ABI so
  Rust is not the only interpretation.

### Gate P2

The ring passes the test matrix in
[`../specs/queue-abi.md`](../specs/queue-abi.md), including wraparound,
full/empty, reset, and acquire/release visibility. Miri or equivalent host
checks report no undefined behavior in safe test paths.

## Phase 3: task and executor model in one process

### Objective

Prove future ownership, wake idempotence, cancellation, and cooperative polling
without cross-process or hardware complexity.

### Work

- Implement task slot plus generation identity.
- Implement the state machine in
  [`../specs/task-model.md`](../specs/task-model.md).
- Build a minimal executor with pinned futures, custom wakers, a ready queue,
  and deterministic scheduling mode.
- Guarantee that concurrent wake calls enqueue a task at most once before its
  next poll.
- Separate `Send` migratable tasks from core-local or interrupt-affine tasks.
- Add structured cancellation and task-group shutdown.
- Add timer futures and a synthetic completion future.
- Add a watchdog in tests that detects a poll that exceeds its cooperative
  budget; do not claim enforcement yet.
- Emit the initial trace vocabulary for create, ready, dispatch, poll, pending,
  wake, complete, cancel, and destroy.

### Deliverables

- `fsys-task`, `fsys-executor-core`, and deterministic test support.
- State-machine property tests and wake-storm stress tests.
- Examples showing completion, repeated wake, cancellation race, and local
  task pinning.

### Gate P3

No task is polled concurrently, no stale generation is accepted, every accepted
cancellation race has exactly one terminal result, and recorded executions can
be deterministically replayed.

## Phase 4: service models and transport abstraction

### Objective

Exercise the queue and future contracts through useful accelerator-shaped
services before writing RTL.

### Work

- Define a narrow transport trait covering registration, submission,
  completion drain, notification arm, and reset. Do not expose platform MMIO in
  the trait.
- Implement in-process and shared-memory software transports.
- Implement deterministic and concurrent echo/delay services.
- Implement the bounded KVS reference semantics.
- Implement a region-handle allocator reference service with ownership,
  alignment, generation, and double-free detection.
- Implement registered buffer handles, offsets, lengths, access directions,
  and lifetime tracking.
- Connect futures to queue backpressure and completion wakeups.
- Inject service delay, reordering, errors, duplicate notification, interrupt
  loss, device reset, and process death.

### Deliverables

- `fsys-transport`, `fsys-services`, and `fsys-sim` crates.
- Service conformance vectors usable by Rust and RTL tests.
- End-to-end single-process examples for echo, KVS, and allocation.

### Gate P4

All three services pass the same request/completion conformance suite over both
deterministic and concurrent software transports, including saturation and
reset.

## Phase 5: Linux user runtime and event loop on the development host

### Objective

Run real pthread workers, integrate Linux asynchronous completion, and prove a
race-free idle path on readily debuggable host hardware.

### Work

- Build a process runtime with a fixed or adaptively sized long-lived worker
  pool and process-owned ready queues.
- Integrate `eventfd`, `epoll`, or `io_uring` as explicit backends. Treat
  `io_uring` as an I/O completion source, not as the scheduler itself.
- Implement the arm, recheck, and block idle sequence.
- Provide a separate bounded blocking pool for legacy blocking operations so a
  cooperative worker does not silently pin the only core grant.
- Define worker affinity and rebinding behavior, including failure and
  permissions.
- Add one runtime reactor that drains timers, I/O CQEs, driver-published
  accelerator delivery records, and process-control messages in bounded
  batches. It never consumes the driver-owned hardware CQ.
- Measure spin, hybrid, and immediate-sleep idle policies.
- Test signal interruption, fd closure, ring overflow, fork/exec boundaries,
  and shutdown.

### Deliverables

- `fsys-runtime-linux` with examples and integration tests.
- A trace-to-replay tool and basic trace inspection command.
- Baseline latency, throughput, CPU utilization, and wakeup measurements.

### Gate P5

The runtime can run mixed timer, file/socket I/O, and modeled accelerator
futures for hours under stress without a lost wake or stuck shutdown. Idle CPU
use and wake latency are reported for each policy.

## Phase 6: place Rust software in the qualified RISC-V Linux payload

### Objective

Move the already-tested runtime semantics to the soft SoC without a custom
device dependency.

### Work

- Cross-compile the portable crates and a limited Linux runtime for the
  qualified RISC-V target and libc.
- Package examples into the root filesystem reproducibly.
- Account for the target's hart count, atomics, cache line, timer resolution,
  and memory limits.
- Run queue, executor, timer, and software-service conformance tests on target.
- Establish transfer of test results and traces from UART, storage, network, or
  host bridge.
- Compare semantic outputs with the host model; explain rather than normalize
  platform timing differences.

### Deliverables

- Reproducible payload containing versioned Rust binaries.
- On-board conformance and stress reports.
- Target-specific runtime capability report.

### Gate P6

The same portable queue and task tests pass on host and RISC-V Linux, and a
software accelerator future blocks and wakes correctly on the board.

## Phase 7: trusted device boundary and emulated driver

### Objective

Define and validate the kernel/user boundary before attaching real gateware.

### Work

- Choose the driver implementation language based on the qualified kernel.
  A Rust driver is preferred only if the needed RISC-V, MMIO, interrupt, mmap,
  DMA, and lifetime abstractions exist in that kernel revision.
- Implement the control, copied-batch submission, driver-owned hardware-CQ,
  sanitized user-delivery, readiness, and mapping ownership rules in
  [`../specs/driver-uapi.md`](../specs/driver-uapi.md).
- Implement device discovery, per-open context, capability allocation, queue
  creation, registered buffers, event notification, reset, and teardown against
  a software or emulated device.
- Keep policy in the runtime/scheduler layer; keep resource validation and
  interrupt ownership in the driver.
- Validate every offset, capacity, feature, and owner before pinning or mapping
  memory.
- Test process exit with in-flight requests, fd passing policy, fork behavior,
  unmap races, malicious descriptors, and device removal.
- Add KUnit/kselftest or matching kernel tests plus user ABI tests.

### Deliverables

- Versioned UAPI and driver/emulator.
- Security and teardown tests.
- A documented kernel revision and patch maintenance strategy.

### Gate P7

Unprivileged processes can use only their own queues and buffers; invalid input
cannot corrupt kernel state; every driver-admitted operation reaches one
terminal user disposition or an explicitly authorized orphan/dead-owner
accounting outcome; every device-accepted request reconciles; and repeated
load/unload or process death either safely reclaims resources or enters an
explicit fatal quarantine that retains them until hardware access is proven
stopped.

## Phase 8: minimal RTL queue endpoint and physical interrupt

### Objective

Replace the software echo device with the smallest hardware endpoint that
proves memory, ordering, stream, interrupt, and reset integration.

### Work

- Reuse the existing Cohort engine if the qualified platform supplies it;
  otherwise implement the platform-specific ring fetch/store path behind the
  same transport contract.
- Build an echo/delay accelerator using a valid/ready stream interface.
- Add a version/capability register bank and a conservative reset path.
- Implement completion notification with mask, status, acknowledge, and
  coalescing controls.
- Run RTL unit tests from the service conformance vectors.
- Run full-system simulation long enough to observe request, backpressure,
  completion, interrupt, acknowledgement, and idle wake.
- Synthesize, inspect timing/utilization/CDC reports, program the FPGA, and run
  the same vectors physically.
- Compare polling and interrupt modes.

### Deliverables

- RTL integration or pinned gateware patch set.
- Verilator/RTL tests and wave-trigger recipes.
- FPGA artifact manifest and echo conformance report.
- Area, timing, throughput, and latency baseline.

### Gate P8

At least one Rust future submits to real gateware, returns pending, the CPU
reaches its blocking idle path, an interrupt arrives, and the future completes
with the correct request ID and data. Saturation, reset, and repeated cold boot
also pass.

## Phase 9: KVS and allocation accelerator progression

### Objective

Introduce stateful accelerator behavior without weakening the proven transport
contract.

### Work

- First run software KVS/allocator services through the physical transport so
  service and transport failures remain separable.
- Implement a bounded BRAM-backed KVS stub with fixed maximum key/value sizes,
  defined collision behavior, capacity reporting, and deterministic reset.
- Compare hardware KVS responses byte-for-byte with the reference model over
  generated traces.
- Implement an allocation-policy stub over a pre-reserved region. Return
  generation-tagged handles and offsets; let trusted software manage mapping.
- Test alignment, fragmentation, exhaustion, invalid free, double free,
  cross-owner access, reset, and process exit.
- Decide from measurement whether allocator metadata acceleration is useful
  enough to justify a more complex design.

### Deliverables

- Hardware-backed KVS and allocation service subsets.
- Explicit feature negotiation for unsupported operations or sizes.
- Model-equivalence test results and resource/timing reports.

### Gate P9

The hardware subsets never claim stronger semantics than they implement, match
the reference model within those subsets, and fail unsupported requests with a
defined completion rather than hanging.

## Phase 10: multi-process core delegation

### Objective

Implement the nOS-V-inspired system-wide resource view while preserving
process-owned futures and Linux safety.

### Work

- Start with a privileged host broker and two independent runtimes.
- Implement the authenticated session, aggregate demand, lease epochs,
  backpressure, restart, and lifetime rules in
  [`../specs/broker-protocol.md`](../specs/broker-protocol.md).
- Give each process a control page, ingress notification, task-demand summary,
  worker pool, and process-local ready queues.
- Represent global demand using runnable tickets and aggregate counters, not
  future pointers.
- Implement the deterministic, work-conserving weighted deficit round-robin
  policy specified in the scheduler architecture, with strict and preferred
  affinity.
- Implement core-grant issue, accept, return, expiry, process death, and stale
  epoch handling.
- Batch policy operations through sharded/SPSC ingress queues; compare this
  with a locked central queue and a delegation-owner design.
- Measure pthread affinity/rebinding and wake costs.
- Explore `sched_ext` on a compatible host kernel as a second mechanism. Treat
  its unstable ABI and target-kernel requirements as experiment constraints.
- Port only the proven mechanism to the FPGA Linux environment.
- Add overload protection so device-completion and mandatory kernel work cannot
  be starved by user demand.

### Deliverables

- `fsys-broker-protocol`, the `fsysd` broker binary, its process control
  protocol, and multi-process examples.
- Policy simulator and replay of real traces.
- Fairness, utilization, handoff, and failure-isolation report against static
  partitioning and independent runtimes.

### Gate P10

Two or more processes make progress under saturation; an idle process yields
capacity; strict affinities are never violated; preferred affinities can fall
back; broker or process restart cannot reuse stale grants; and reported gains
exceed measured policy/handoff cost for at least one declared workload.

## Phase 11: kernel asynchronous work

### Objective

Let kernel-owned futures or equivalent asynchronous kernel jobs participate in
the resource policy without sharing their representation with user futures.

### Work

- Define the kernel executor's allocation, pinning, waker, workqueue, interrupt,
  and sleep constraints.
- Poll kernel futures only from a context permitted to sleep or allocate as
  required; never from hard interrupt context.
- Add a reserved progress budget or priority class for completion processing,
  memory reclamation, and other work on which user tasks depend.
- Translate kernel readiness into scheduler tickets using kernel-owned slots.
- Test recursive wake, cancellation during teardown, module unload, device
  reset, memory pressure, and priority inversion.
- Compare a purpose-built kernel executor with conventional Linux workqueues
  and completions. Keep the simpler mechanism if futures do not add measurable
  composability or clarity.

### Deliverables

- Kernel executor or a documented decision to use existing kernel work
  primitives behind the common ticket/trace model.
- Mixed kernel/user overload tests and lock-context audit.

### Gate P11

Kernel work remains live under maximum user load, no future is polled in an
invalid context, module/device teardown is race-free, and user tasks cannot
forge or wake kernel task identities.

## Phase 12: heterogeneous policy and accelerator composition research

### Objective

Use the stable system to answer higher-level scheduling and composition
questions rather than add mechanisms without evidence.

### Work

- Add accelerator class/instance demand, queue depth, expected service time,
  and memory-domain locality to policy inputs.
- Support runtime composition of service chains where queue ownership and
  backpressure remain unambiguous.
- Compare direct accelerator-to-accelerator queues with CPU-mediated
  completions.
- Add topology domains and NUMA policy only if the target or simulator exposes
  measurable non-uniformity.
- Study batching, coalescing, poll-to-interrupt switching, and immediate
  successor hints.
- Add policy plugins only through a stable internal decision interface and
  record every policy/configuration in traces.
- Validate results across host model, RTL simulation, and physical FPGA when
  the mechanisms exist at all three levels.

### Deliverables

- Reproducible experimental configurations and raw data.
- Policy comparison report with negative as well as positive results.
- Revised architecture decisions based on the evidence.

### Gate P12

Each claimed improvement is supported by controlled, repeatable measurements,
does not violate fairness or isolation invariants, and identifies the workload
and platform region in which it applies.

## Optional research-kernel branch

This branch may start after P2 because it can reuse the ABI and state-machine
crates, but it should not replace the Linux-first critical path until it reaches
the following internal gates:

1. Boot under the qualified firmware with UART and panic output.
2. Handle RISC-V traps, timer interrupts, external interrupts, and secondary
   hart startup.
3. Manage physical memory and kernel allocation without hidden host services.
4. Establish page tables, user address spaces, copy-in/copy-out, and capability
   validation.
5. Load a static user ELF and implement process/thread lifecycle.
6. Provide timer-preemptible contexts before multi-process fairness claims.
7. Implement the queue driver and user mapping contract.
8. Reuse P2 through P4 conformance suites on bare metal.

Only then is it meaningful to implement pthread-like worker pools or compare a
native kernel scheduler with Linux. This is likely a separate multi-year
operating-system project, not an alternate linker flag.

## Cross-cutting completion checklist

Before marking any phase complete, verify:

- source and tool versions are pinned;
- success and failure paths are tested;
- trace events identify the layer and correlate request/task IDs;
- all new unsafe blocks state invariants;
- process death and device reset behavior are defined;
- wire-visible changes update the version and compatibility tests;
- the simulator and implementation agree on semantics;
- benchmark claims include raw data and controls;
- documentation links and commands are current;
- the requirement mappings in
  [`../testing/requirements-traceability.md`](../testing/requirements-traceability.md)
  name the new or changed evidence;
- the risk register and relevant decision records are updated.
