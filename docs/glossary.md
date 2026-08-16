# Glossary

This glossary fixes terminology that would otherwise be overloaded across
Rust, Linux, runtimes, and FPGA design.

## Accelerator

A hardware or software component that implements an `fsys` service contract
and consumes requests from a queue. During early phases an accelerator can be
a normal host thread. In the FPGA phase it is an RTL block behind a queue
endpoint. “Accelerator” therefore names a role in the protocol, not proof that
the implementation is hardware or faster.

## Affinity

A constraint or preference relating work to a resource. A strict affinity
forbids execution outside its allowed set. A preferred affinity influences the
scheduling score but permits fallback. CPU, memory-domain, accelerator-class,
and accelerator-instance affinity are distinct fields.

## Artifact

A reproducible build output with a declared producer, consumer, format, hash,
and toolchain. Important examples are the FPGA `system.bit`, the OpenSBI/Linux
`fw_payload.bin`, a RISC-V ELF program, a root filesystem image, a device tree,
and a later freestanding kernel image.

## Backpressure

The condition in which a producer cannot publish another request because its
bounded queue is full or a service has exhausted credits. Backpressure is an
expected protocol state. It becomes a bug only if it loses wakeups, violates a
deadline, or deadlocks a dependency cycle.

## Completion

A terminal or progress record emitted for a submitted operation. A completion
must carry enough identity to correlate it with the request even when requests
finish out of order. A completion event is not the same as a hardware
interrupt: one interrupt can announce many completions, and completions can be
observed without a new interrupt if the ring is already non-empty.

## Cooperative scheduling

Scheduling in which a task normally relinquishes execution by returning
`Poll::Pending`, yielding at an explicit scheduling point, completing, or
blocking through a runtime-aware operation. Cooperation reduces involuntary
context switches but does not provide fairness against a task that never
yields. A multi-process system needs timer/scheduler preemption, process
termination, or an explicitly trusted-code restriction before it can enforce a
bound. A cooperative quantum or bounded accounting grant by itself cannot stop
a poll that fails to return.

## Core grant

A scheduler decision authorizing one process runtime or kernel executor to run
on one logical CPU for an intended accounting interval or until a stated return
condition. A grant is not a transfer of future ownership, and its budget is not
an enforcement mechanism unless the underlying kernel can preempt or terminate
the worker. It is a resource allocation that a worker uses to poll tasks it
already owns.

## Cohort

The Software-Oriented Acceleration design published at ASPLOS 2023. Cohort
connects software SPSC queues to hardware producer/consumer endpoints through
a coherence-aware engine. This repository uses “Cohort” only for that project;
the generic queue substrate developed here is called the `fsys` accelerator
substrate.

## Device acceptance

The transport point at which the accelerator has consumed a hardware request
descriptor, or has crossed another explicitly negotiated handshake at which it
becomes responsible for that request. Version zero uses hardware-SQ
consumption as this boundary. A device-accepted request produces one hardware
terminal completion or is resolved by the reset protocol. A service-level
error such as `InvalidArgument`, `Unsupported`, or `NoSpace` is a terminal
result; it does not retroactively make the request unaccepted.

## Doorbell

A notification written after queue publication to prompt a consumer that may
not be observing the queue continuously. The queue contents are authoritative;
the doorbell is only a hint or edge that causes reinspection. Correctness must
not depend on receiving one interrupt per element.

## Driver

Privileged software that discovers a device, owns its MMIO and interrupt
resources, validates user requests, registers memory, and exposes a safe
interface. The driver does not implement general scheduling policy unless a
later decision explicitly places that responsibility there.

## Driver admission

The earlier Linux UAPI point at which the trusted driver has validated a user
request, assigned its authoritative operation identity, and reserved every
resource and terminal-delivery disposition needed to report the outcome. An
`accepted` copied-batch receipt means driver-admitted, even if the request has
not yet reached the hardware. From admission onward, the caller receives one
terminal user-visible disposition or an explicitly authorized orphan outcome.
Documents use “device acceptance” separately for the later hardware boundary.

## Executor

The mechanism that owns concrete Rust futures and calls `Future::poll`. A
scheduler decides which runnable entity should receive a resource; an executor
performs language-level polling. Combining them in a prototype is possible,
but the documents preserve the conceptual difference.

## FPGA configuration bitstream

The vendor-specific file that configures programmable logic. In the public
Cohort Genesys 2 instructions this is a `.bit` file produced by Vivado. It does
not contain the Linux root filesystem or automatically become a software
executable merely because both outputs are binary data.

## Future

A Rust value implementing `core::future::Future`. It is a pinned language
object with compiler-defined internal state. It is not a portable ABI object,
is not serializable by default, and must never be represented across an
address-space boundary as a trait-object pointer.

## Gateware

RTL and generated hardware design content used to construct the FPGA
configuration. Gateware is distinct from firmware, even though both are part
of bringing up the platform.

## Generation

A monotonically changing value paired with an index or handle. Reusing a slot
increments its generation so that a late completion or stale reference cannot
be mistaken for the new occupant of that slot.

## Handle

An opaque integer naming a kernel- or runtime-owned object together with
generation and ownership checks. Handles are used across protection and device
boundaries instead of raw Rust pointers or process virtual addresses.

## Hart

A RISC-V hardware thread. Linux usually exposes a hart as a logical CPU. The
documents use “core” for scheduler policy discussions and “hart” when the
RISC-V architectural distinction matters.

## Interrupt top half

The minimal, non-sleeping interrupt-context work that identifies the source,
captures or acknowledges device state, and schedules deferred processing. It
must not poll futures or perform unbounded queue draining.

## Kernel future

A future allocated in kernel address space and polled by a kernel executor.
Its waker can enqueue a kernel task ticket, but user code cannot hold or invoke
its pointer.

## Kernel-level scheduler

An ambiguous phrase that this project divides into three possibilities: a
Linux scheduling policy controlling threads; a privileged resource broker
allocating cores to process runtimes; or the native scheduler of a custom
kernel. The roadmap does not treat these as interchangeable implementation
tasks.

## MMIO

Memory-mapped I/O. Loads and stores to MMIO registers can have side effects and
ordering constraints unlike ordinary cached memory. `volatile` access stops
the compiler from eliding a particular operation, but hardware memory barriers
and the device specification are still needed for inter-device ordering.

## NUMA domain

A group of CPUs and memory for which access cost is relatively local. The
first FPGA may have only one meaningful memory domain. The data model reserves
domain identity early so the API does not confuse “unknown topology” with “all
memory is equally local,” but phase-zero policy must not invent NUMA benefits
that the board cannot measure.

## nOS-V

A BSC tasking library that coordinates tasks from multiple processes through
shared scheduler state and process-owned worker pools. It is a user-space
runtime, not a Linux kernel scheduler. `fsys` borrows its separation of task
ownership from resource allocation and evaluates, rather than assumes, its
specific queueing and delegation techniques.

## Payload

Software loaded for execution by the soft SoC. In the public Cohort flow,
`fw_payload.bin` is an OpenSBI/Linux payload written to a microSD partition.
The exact composition must be captured in the platform artifact manifest.

## Preempted-stackful ticket

The runnable-ticket variant published when a worker's core lease is revoked
while it is inside `poll` or other non-yielding work, before it reaches a
cooperative scheduling point. It names the frozen worker rather than a task
slot; granting it resumes that worker's native stack and registers in place
instead of invoking `Future::poll`. It is accounted against the owning
process's worker-pool cap for as long as it remains outstanding.

## Process run queue

The set of process-owned runnable future identifiers from which that process's
executor selects. It is not Linux's internal per-CPU scheduler runqueue and it
does not contain runnable work owned by other address spaces.

## Queue coherence

Cohort's use of cache-coherence events and software queue semantics to connect
software queues to hardware endpoints. It is more specific than merely placing
a ring in shared memory. If the chosen FPGA configuration lacks the Cohort
engine or a coherent device path, `fsys` must provide explicit DMA and
notification behavior instead.

## Request

A versioned operation description that becomes a trusted hardware descriptor
after driver admission. It contains an operation code, request identity,
flags, and values or registered-buffer handles. Local preparation, driver
admission, hardware-SQ publication, and device acceptance are distinct events.
Each event transfers only the ownership stated by its contract; none silently
means the accelerator has finished or even begun service.

## Ring

A bounded circular sequence with monotonic producer and consumer positions.
The version-zero rings are SPSC. Ring correctness includes both the indexing
algorithm and the acquire/release ordering that makes descriptor contents
visible before their position is published.

## Runnable ticket

The scheduler-visible, address-space-neutral description of ready work. It
identifies an owner, a class or aggregate-demand generation, affinity, and policy
metadata. Version zero normally schedules that aggregate and lets the owning
runtime choose a local task. Only an explicitly negotiated per-task mode adds a
task slot and generation. A ticket does not contain a `Future`, a callback into
another process, or an unchecked user pointer.

## Scheduler

The policy and mechanism that select runnable tickets or process workers for
available compute resources. The scheduler does not automatically own the
future, I/O request, or accelerator queue associated with that ticket.

## Service

A stable logical operation family, such as echo, key-value storage, or region
allocation. A service can have multiple implementations and accelerator
instances. The service contract is versioned separately from transport details
and scheduling policy.

## Soft core and soft SoC

A processor and surrounding system implemented in FPGA logic. The Cohort
prototype uses Ariane/CVA6 RISC-V cores inside OpenPiton. This differs from a
board with a hard ARM processing system such as a Zynq MPSoC.

## SPSC

Single producer, single consumer. Exactly one execution agent advances the
producer position and exactly one advances the consumer position. Other agents
may observe counters for diagnostics, but allowing a second publisher or
consumer without a new algorithm violates the contract.

## Stackful preemption

The state of a worker whose core lease was revoked before it voluntarily
reached a scheduling point, as opposed to a stackless future that returned
`Pending`. The worker's native stack and registers stay intact and occupy a
worker-pool slot until it is re-granted a lease and resumes exactly where it
stopped. It is distinct from cooperative overrun, which only records that a
quantum was exceeded; stackful preemption additionally requires an
enforcement mechanism capable of removing the worker from the CPU, and it
reintegrates the frozen worker into ordinary lease competition instead of
leaving it as an unmodeled side effect.

## Transport

The mechanism that carries service requests and completions. In `fsys`, the
semantic transport API can be backed by in-process queues, shared memory,
emulated MMIO, coherent Cohort endpoints, or registered DMA memory. Service
logic must not assume a particular backend.

## User future

A future allocated in one process's address space and polled only by an
executor running in that process. The kernel can know its opaque identity and
readiness state through a validated shared interface but does not poll it.

## Worker

A long-lived execution context belonging to a kernel executor or process
runtime. On Linux, a user worker is normally a pthread. Workers receive core
grants and poll multiple futures; one pthread per future is not the intended
design. A worker preempted before it reaches a cooperative scheduling point is
not released to the pool; see stackful preemption.

## Waker

A Rust handle used by a pending future's dependency to make that future
runnable again. Correct wake logic is idempotent: repeated wakes before the
next poll must not corrupt a queue or create concurrent polls of the same
future.
