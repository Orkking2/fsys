# Cohort research notes

## Source and scope

The primary source is
[Cohort: Software-Oriented Acceleration for Heterogeneous SoCs](https://jbalkind.github.io/docs/asplosc23main-p494-p-b2f0eacb1a-63706-final.pdf),
ASPLOS 2023, with open source under the
[cohort-project organization](https://github.com/cohort-project). This note
explains the published idea and its implications for `fsys`; it does not claim
that every paper feature is present in the public Genesys bitstream.

## Problem Cohort addresses

Accelerator APIs commonly expose hardware-specific MMIO, DMA, allocation,
coherence, and data-format details. Software that composes accelerators then
inherits manual cache management, special memory, driver-specific calls, and
blocking interactions. Cohort calls its alternative Software-Oriented
Acceleration: preserve common software communication abstractions and make the
hardware integration understand them.

Its chosen abstraction is the producer/consumer queue already used between
software threads. Instead of changing a producer when its software consumer is
replaced by hardware, software registers the existing queue description with a
Cohort engine. The engine consumes the queue and presents a simple stream to
the accelerator. A second queue carries results.

The important idea is not “every accelerator command is an io_uring SQE.” It is
that a stable queue abstraction can decouple software from device-specific data
movement and make software/software, software/hardware, and hardware/hardware
composition resemble one another.

## SPSC focus

Cohort focuses on lock-free single-producer/single-consumer queues. Common
software queue structure is described by read/write pointer or index, FIFO base,
element size, and length. The hardware supports configurable formats rather
than requiring one library's exact struct.

SPSC ownership is fundamental. There is one agent changing the producer
position and one changing the consumer position. Cohort leaves general
multi-producer/consumer support to future work because it requires atomic
operations and has less standardized organization.

For `fsys`, this means a process with many executor workers cannot let all of
them write one device request ring directly. A process-local staging owner or
separate per-worker rings preserves SPSC. The canonical version-zero layout is
narrower than Cohort's configurable descriptor because proving one layout
across Rust and RTL comes first.

## Programming model

The paper's software model adds registration and unregistration around normal
queue pushes/pops. The driver registers an accelerator ID and its input/output
queues. After registration, application data movement follows the queue API.

This enables an “accelerator thread” mental model and runtime chaining: a queue
can feed another accelerator without redesigning the application protocol.
However, registration remains privileged because it configures translation,
interrupts, and hardware endpoints. Normal user data operations avoid repeated
syscalls/MMIO.

`fsys` adopts this split. Context/queue/buffer registration goes through the
trusted layer; ordinary operation descriptors are published in mapped or
otherwise accessible rings.

## Cohort engine

The paper's engine includes uncached configuration registers, a Memory
Transaction Engine with MMU, consumer endpoint, producer endpoint, and a
connection to OpenPiton's coherent P-Mesh/L1.5 environment.

The consumer watches software producer-position changes through coherence
events, fetches queue data, and emits a valid/ready stream. After the accelerator
accepts data, it advances the consumer position coherently. The producer side
accepts accelerator output when space exists, writes data, and publishes the
producer position. Parameterized ratchets adapt stream widths; the accelerator
does not need to implement cache coherence itself.

This gives `fsys` a clean hardware boundary: new echo, KVS, or arena logic
should initially see only valid/ready words plus service framing. The Cohort
adapter owns queue and coherence mechanics.

## MMU and Linux driver

Cohort's MMU matches the CPU ISA's page-table organization. The engine can use
virtually contiguous queues allocated through ordinary user allocation, walk
page tables, cache translations in a TLB, and interrupt a CPU on unresolved
translation.

The paper's driver:

- registers MMU notifier callbacks so device TLBs are flushed with relevant
  process mappings;
- handles device page-fault interrupts;
- maps/configures the engine during queue registration;
- installs queue descriptors and process translation state;
- and tears resources down during unregistration.

This is not optional ceremony. A device using process virtual addresses must
remain coherent with page-table changes and process exit. `fsys` may begin with
pinned queues and no recoverable demand faults, but it still needs a defined
translation and teardown path.

## Coherence versus DMA

Cohort performs native coherent memory transactions through OpenPiton. The
paper compares it against MMIO and a coherent-DMA-style MAPLE baseline. That
does not make Cohort a normal Linux DMA-engine peripheral.

The `fsys` transport abstraction therefore distinguishes `cohort-coherent` from
future `registered-dma`. The former relies on coherent queue semantics and
device MMU behavior; the latter would require explicit DMA mapping and cache
synchronization. Service descriptors can remain common.

## Notifications

The paper emphasizes that the hardware consumer can react to coherence
invalidations instead of polling the software queue. That is hardware-side
notification of input availability. It does not establish that a sleeping CPU
receives an interrupt whenever the hardware producer puts a result in the
completion queue.

The public Genesys source supports a Cohort/MMU fault interrupt, while sample
software polls result pointers. `fsys` needs an explicit completion-pending
cause, sticky sequence/status, driver poll interface, and arm/recheck protocol.
This extends rather than merely wraps the public design.

## Chaining

Cohort can configure queues so one accelerator's produced data feeds another's
consumer. This is powerful because chains can be changed at runtime while
preserving queue semantics.

For `fsys`, chaining is deferred until endpoint formats, ownership, reset, and
backpressure are proven. Initial graphs are acyclic. A finite cycle can fill
every queue and prevent the only consumer capable of freeing credit from
running. Runtime reconfiguration quiesces affected queues and increments a
configuration epoch before reconnecting them.

## Batching and evaluation lessons

The paper reports that software-oriented batching can reduce coherence traffic
and improve performance. The evaluation uses SHA, AES, and H264-like streaming
accelerators, and the paper reports speedups over its MMIO and coherent DMA
baselines on the U200 prototype.

`fsys` treats these results as motivation and baseline methodology, not a
performance promise. KVS and allocation are stateful and may have different
granularity, memory traffic, and serialization. The likely Genesys platform is
smaller and slower. Batch size, queue capacity, interrupt moderation, and
service latency all become measured parameters.

## What `fsys` adopts

- Shared producer/consumer queues as the normal accelerator data interface.
- SPSC as the first hardware ownership model.
- A small privileged registration/control plane and a low-overhead data plane.
- Valid/ready service endpoints isolated from cache-coherence details.
- Versioned queue descriptions and runtime capability discovery.
- The ability to compose software and hardware service implementations.
- Experimental comparisons with MMIO, DMA where a real DMA backend exists,
  and software baselines.

## What `fsys` adds or changes

- One canonical ring ABI before supporting arbitrary queue libraries.
- Generational process, context, queue, request, buffer, and allocation IDs.
- A formal completion interrupt and race-free idle protocol.
- Futures as user-level proxies, never device or cross-process objects.
- Multi-process resource scheduling kept separate from device transport.
- Explicit cancellation, reset, process-death, and malicious-input semantics.
- KVS and arena service reference models plus differential RTL testing.
- Deterministic simulation and a common trace vocabulary.

## Misconceptions to avoid

Cohort does not automatically turn arbitrary Rust code into hardware. It does
not make every software queue safe for multiple producers. It does not remove
the driver or MMU lifecycle. Coherence does not replace acquire/release ordering.
Hardware seeing a queue update does not automatically wake a sleeping user
executor. The paper's U200 configuration is not proof of the public Genesys
topology or timing.

Those distinctions define much of the `fsys` roadmap.

