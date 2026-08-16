# Vision and scope

## Purpose

The purpose of `fsys` is to make heterogeneous execution look like a normal,
observable asynchronous system rather than a collection of unrelated device
APIs. CPU tasks, kernel work, I/O, and FPGA accelerators should all become
runnable because a dependency completed; they should all be selected under an
explicit resource policy; and their communication should use bounded,
versioned queues whose behavior can be reproduced in simulation.

The project is both an engineering effort and a research vehicle. Engineering
success means that a new contributor can reproduce the build, boot the target,
run the same conformance tests in a host model and on the FPGA, and explain a
failure from traces rather than guesswork. Research success means that the
system can compare scheduling and communication choices under controlled
workloads and report when a design helps, hurts, or ceases to scale.

## Problem statement

A conventional asynchronous Rust runtime assumes that one address space owns
its futures and can use operating-system facilities to park and wake worker
threads. A conventional Linux device driver assumes that Linux already owns
CPU scheduling and that a user process communicates through syscalls, mapped
memory, or a file descriptor. A conventional FPGA accelerator often exposes
bespoke MMIO registers or DMA buffers. None of those assumptions alone gives a
system-wide scheduler a safe representation of work spanning multiple
processes, kernel operations, and accelerators.

The desired system introduces five additional requirements:

1. Work from several user processes and from the kernel must be visible to a
   global resource policy without moving language objects across protection
   boundaries.
2. Each process must retain ownership of its futures and use its own workers
   and ready queues.
3. Accelerator invocation and completion must be asynchronous, bounded, and
   composable, with an interrupt-driven idle path.
4. Affinity must be able to describe CPUs, memory locality, and accelerator
   requirements without assuming that the first FPGA has meaningful NUMA.
5. The complete system must be executable at several levels: deterministic
   Rust model, concurrent host runtime, RTL simulation, Linux on the soft SoC,
   and physical FPGA.

## Vision of operation

The long-term execution sequence is as follows.

1. A user runtime creates a future in its own address space. The runtime assigns
   it a slot and generation and records its Rust object only in process-private
   memory.
2. When the future is ready, the runtime publishes or updates an opaque
   runnable ticket. The ticket tells the global policy which process owns the
   work, its affinity, service needs, weight, and scheduling metadata. It does
   not expose a pointer to the future.
3. The system scheduler observes runnable demand and available cores. It grants
   a core to a process worker or selects a kernel executor. A Linux prototype
   may realize this through normal schedulable pthreads, affinity, a wake
   channel, and eventually `sched_ext`; a custom kernel would implement the
   grant directly.
4. The chosen worker enters its process, removes a task identifier from that
   process's ready queue, reconstructs a waker, and polls the pinned future.
5. CPU-only work either completes or yields. Accelerator work publishes a
   request descriptor and returns `Poll::Pending`. I/O work submits through an
   appropriate Linux or native-kernel interface and also returns pending.
6. A software service, RTL accelerator, or I/O subsystem performs the request
   and publishes a completion. The completion carries a stable request ID and
   result, never an unvalidated callback pointer.
7. A hard device interrupt handler captures and acknowledges only the causes
   permitted by the device contract, masks as needed, and schedules bounded
   deferred kernel work. It neither drains an unbounded queue nor sees or invokes
   a user waker.
8. The driver deferred worker alone drains the hardware completion queue,
   validates ownership and generations, terminalizes the trusted operation,
   publishes a sanitized user-delivery record, and makes the context fd ready.
9. The owning process reactor drains that delivery path, maps the operation ID
   to process-private task state, and invokes the local waker path. The task is
   enqueued at most once even if several wake events race.
10. When no runnable tasks or unprocessed completions remain, an idle worker
   arms its notifications, rechecks the sources, and blocks. This ordered
   protocol prevents a completion between “queue empty” and “sleep” from being
   lost.

The project does not need every part of this sequence on day one. Each numbered
step becomes independently executable and testable before the next layer is
trusted.

## Primary goals

### A reproducible ArchLab boot artifact

The first platform goal is not “write a kernel.” It is “reproduce a known-good
upstream hardware and software boot on the exact ArchLab board.” That result
must identify the board, FPGA part, gateware revision, Vivado version, boot
firmware, Linux revision, root filesystem, device tree, programming method,
and resulting artifact hashes.

For the public Cohort Genesys 2 flow, the two relevant outputs are
`system.bit` and `fw_payload.bin`. If the physical target is instead an Alveo
U200/U250, the deployment path may involve a PCIe shell and host-side loading.
The platform contract must record the actual result rather than normalize both
under a vague `.bin` label.

### Portable Rust protocol crates

The queue ABI, service descriptors, identifiers, state machines, and scheduling
policy core should live in small crates that build with `#![no_std]` wherever
practical. These crates must not depend on Linux, a particular interrupt
controller, or vendor MMIO APIs. Host simulation and Linux integration wrap
them with `std` and platform code.

### A split executor and scheduler model

The system must distinguish:

- ownership of a future;
- readiness of a task;
- selection of a runnable ticket;
- allocation of a core to an execution domain;
- and the worker that performs the poll.

This prevents a global scheduler from becoming an unsafe cross-process
executor. It also permits the same scheduling policy state machine to run in a
host simulator, a privileged user-space broker, a Linux scheduling extension,
or a custom kernel.

### Queue-based accelerator services

The first services are intentionally diagnostic and stateful:

- `echo` or `delay` proves transport, identity, ordering, interrupt, and reset
  behavior without hiding bugs behind application logic.
- `kvs_get` and `kvs_store` exercise variable-size registered buffers,
  not-found and capacity errors, concurrent outstanding requests, and data
  lifetime.
- `alloc` and `free` exercise ownership, generation, alignment, reclamation,
  and process failure. Version zero returns region handles and offsets, not
  arbitrary process virtual addresses.

Every service exists first as a deterministic Rust model, then a concurrent
software service, then—if justified—an RTL implementation or stub.

### Interrupt-driven idle

An idle path must be able to wait for at least task submission, accelerator
completion, I/O completion, timers, and shutdown. It must be race-free and
observable. Busy polling remains a benchmark baseline and can become an
explicit latency mode, but it is not the default correctness mechanism.

### Experimental scheduling policy

Once the mechanics are correct, the project should compare policies using
measured inputs such as runnable demand, current core grants, recent CPU time,
queue depth, service availability, affinity, memory locality, and handoff cost.
The first policy is deliberately simple and deterministic. More elaborate
affinity scoring, batching, fairness, or NUMA decisions are introduced one at a
time with a baseline and a falsifiable hypothesis.

## Research questions

The system is meant to answer questions, not merely demonstrate that code can
run on an FPGA.

1. At what task duration does cross-process core handoff recover more idle time
   than it spends on affinity changes, wakeups, cache disruption, and policy
   work?
2. When is a single global policy owner preferable to distributed queues or
   work stealing, and when does its decision throughput become the bottleneck?
3. How much accelerator completion latency is added by interrupt coalescing,
   bounded draining, and process wakeup compared with polling?
4. Can a single request/completion ABI support software models, coherent Cohort
   queues, and non-coherent registered memory without weakening correctness or
   leaking transport details into service code?
5. Does accelerator-aware core placement improve end-to-end latency on the
   actual FPGA topology, or is the platform too small and uniform for the
   added policy to matter?
6. Which part of a `malloc`-like accelerator is useful to accelerate: metadata
   selection, physical-region management, object caching, or merely a queueing
   service? Returning a virtual pointer is not assumed to be the answer.
7. Can kernel and user asynchronous work share policy and tracing semantics
   while retaining separate executors and protection domains?
8. How do queue size, descriptor width, batching, and notification thresholds
   trade FPGA area and cache traffic against tail latency?

Each experiment must declare the workload, platform revision, policy,
comparison baseline, repetitions, warmup, confidence or variability, and raw
trace location. A single best-case throughput number is not an answer.

## Scope boundaries

### In scope for the first complete system

- One qualified RISC-V/OpenPiton/Cohort-capable FPGA configuration.
- A Linux-first boot and deployment path.
- A Rust user runtime with process-owned futures and long-lived workers.
- A portable queue and descriptor ABI.
- Software and hardware echo service; software KVS and allocator services;
  hardware stubs or bounded implementations for the latter two.
- A kernel driver or equivalent trusted component for discovery, interrupts,
  buffer registration, reset, and access control.
- A host-side global resource broker and a documented path to deeper Linux or
  custom-kernel scheduling integration.
- Deterministic simulation, concurrent stress testing, RTL verification, and
  end-to-end FPGA tests.
- Structured traces and a benchmark suite.

### Deferred until the basic contracts are proven

- Multi-producer/multi-consumer hardware rings.
- Transparent migration of an in-flight Rust future between processes.
- Transparent page faulting by an accelerator MMU.
- Full POSIX compatibility in a custom Rust kernel.
- General-purpose distributed scheduling across multiple physical nodes.
- Hard real-time guarantees.
- Dynamic partial FPGA reconfiguration.
- Automatic synthesis of arbitrary Rust functions into hardware.
- A production-quality, general-purpose hardware allocator.

### Explicit non-goals

The version-zero scheduler is not a replacement for all of Linux scheduling.
The version-zero allocator is not permitted to hand an accelerator an
unchecked user pointer. The version-zero KVS is not a durable database. The
initial FPGA results are not claims about production data-center performance.
The public Cohort result is not assumed reproducible until the exact source and
tool dependencies have been rebuilt locally.

## Linux-first and research-kernel tracks

The recommended main track keeps Linux because Cohort already demonstrates a
Linux-capable OpenPiton/Ariane platform and because the desired process,
pthread, virtual-memory, and `io_uring` semantics already exist there. The
first global scheduler can be a user-space runtime plus a small trusted driver,
with host experiments using `sched_ext` where the available kernel supports
it. This makes it possible to investigate policy without first implementing an
operating system.

A later research-kernel track remains valuable. It would boot under OpenSBI,
handle RISC-V traps and timers, configure page tables, schedule contexts,
implement process and thread lifecycle, expose syscalls, load user ELFs, and
only then provide the kernel/user future split. That track should reuse the ABI,
ring, task-state, topology, simulator, and policy crates. It must not block the
Linux-first evidence path.

The two tracks converge at semantic interfaces rather than identical internal
APIs. A Linux driver and a custom kernel will never have the same allocation or
interrupt APIs, but both can implement the same `fsys` queue contract and emit
the same trace vocabulary.

## Safety and isolation properties

The following are system requirements, not optional hardening:

- A process cannot submit work using another process's task, queue, buffer, or
  allocation handle.
- A future is never polled concurrently and is never polled after terminal
  completion or destruction.
- A descriptor is not visible to a consumer until all of its contents are
  initialized, and a producer does not reuse a slot until consumption is
  visible.
- A device reset, process exit, or queue teardown produces a defined terminal
  user disposition for every driver-admitted operation and reconciles every
  device-accepted request, or records why recovery requires a larger reset
  boundary.
- Interrupt handlers do bounded work and do not sleep or poll futures.
- Cancellation has one terminal outcome even when it races completion.
- Scheduler metadata supplied by a process is validated and treated as a hint
  unless the process has authority to request a strict constraint.
- Cooperative user work cannot deny all progress indefinitely. The first
  trusted prototype can require yielding, but multi-tenant claims require timer
  preemption or equivalent enforcement.
- Queue arithmetic is defined across counter wrap, and all lengths, offsets,
  and strides are checked for overflow before address formation.

## Success ladder

Progress is measured through increasingly strong claims.

### Level 1: semantic model

Host tests prove the ring, task, service, cancellation, and scheduler state
machines under deterministic event ordering and randomized command sequences.

### Level 2: concurrent runtime

Host workers execute real Rust futures, use the modeled accelerator services,
block on a real notification primitive, and survive stress, process teardown,
queue saturation, and suppressed notification before the final recheck. A test
that suppresses all delivery after sleep must preserve state and be diagnosed
as an interrupt-liveness failure; no plan claims that sticky memory alone can
wake a sleeping CPU.

### Level 3: target software

A RISC-V Rust binary is reproducibly included in the qualified Linux payload,
boots on the board, and produces a trace with the same semantic events as the
host model.

### Level 4: hardware transport

An RTL echo endpoint consumes and produces the versioned ring protocol, raises
an interrupt, passes conformance tests, and agrees with the software reference
model over recorded randomized traces.

### Level 5: heterogeneous services

KVS and allocator service contracts run through at least one hardware-backed
component, support bounded concurrency and errors, and can be composed with CPU
tasks without busy waiting.

### Level 6: system-wide scheduling

At least two independent processes with separate worker pools share CPU and
accelerator resources under an observable policy. Fairness, work conservation,
handoff cost, affinity behavior, and failure isolation are measured against
Linux/default-runtime and static-partition baselines.

### Level 7: kernel/user policy integration

Kernel asynchronous work and user process demand participate in a common
resource policy through distinct executors. The implementation demonstrates
that no cross-address-space future pointers are used and that overload cannot
starve mandatory kernel progress.

## Deliverables

The eventual repository should contain:

- portable Rust crates and their generated API documentation;
- host simulators and reference services;
- a user runtime and examples;
- a board/platform manifest and reproducible artifact builder;
- driver or kernel integration code kept with the matching kernel revision;
- gateware integration or pinned external revisions and patch sets;
- conformance, stress, RTL, boot, and benchmark tests;
- raw benchmark data, machine-readable metadata, and report-generation tools;
- decision records and an updated risk register;
- a bring-up guide that begins from a clean machine or declared ArchLab image.

Completing a feature means producing its tests, traces, documentation, and
failure behavior as well as its happy-path code.
