# ADR-0003: Executable simulation before custom RTL

- Status: **Proposed**
- Date: 2026-08-14
- Roadmap phases: 2, 4, 6, 8, and 9

## Context

The project crosses a queue ABI, Rust futures, Linux notification, coherent or
DMA memory, RTL stream handshakes, stateful services, and physical interrupts.
A failure observed only after synthesis has too many possible causes. FPGA
builds are slow, tool-version sensitive, and may require scarce licensed lab
infrastructure. Meanwhile, a model that merely returns the expected happy-path
value is too weak: most dangerous bugs concern ownership, backpressure,
cancellation, reset, and wakeup races.

The KVS and allocation ideas are also services, not transports. Cohort supplies
an engine capable of moving queue data; it does not establish the desired KVS
or allocator semantics. Those semantics need an oracle before an RTL
implementation can be called correct.

## Decision

Every custom hardware-visible mechanism starts with an executable,
deterministic software model and reusable conformance vectors.

The progression is:

1. Specify queue, task, service, reset, and notification state transitions in
   prose and fixed-width ABI records.
2. Implement a sequential reference model that records every accepted command,
   state transition, and completion.
3. Generate valid and invalid operation traces, including full queues, reduced
   counter wraparound, cancellation races, duplicate or delayed notification,
   process death, and reset.
4. Run the same semantic suite against an in-process transport, a concurrent
   software transport, and the driver emulator.
5. Feed byte-level request vectors to isolated RTL with randomized
   valid/ready stalls; compare response bytes and terminal statuses with the
   model.
6. Integrate the proven endpoint into full-system simulation, initially using
   polling so queue correctness is separable from interrupt correctness.
7. Add completion notification and prove drain, arm, recheck, mask,
   acknowledgement, coalescing, and reset behavior.
8. Run the same vectors on the physical FPGA and archive the artifact and
   trace metadata.

Simulation levels are never described generically. Reports state whether a
result came from the pure Rust model, concurrent host implementation,
cycle-level RTL module simulation, full OpenPiton simulation, driver emulator,
RISC-V software emulation, or physical FPGA. Passing at one level does not
imply another has passed.

The first RTL service is null/echo with optional deterministic delay. KVS
follows after transport and notification are stable. The allocation service is
later because capability lifetime, ownership, mapping, stale handles, and
process teardown are part of its semantics. An ordinary synchronous Rust
`GlobalAlloc` or C `malloc` is not implemented on top of an asynchronous queue;
the first API returns an awaitable region capability and uses deferred
reclamation where necessary.

## Consequences

The software model becomes a specification oracle, makes host-only progress
possible while board access is pending, and enables failures to be reduced to
small deterministic traces. The same vectors prevent a Rust implementation and
an RTL implementation from quietly adopting different padding, endian, error,
or reset behavior.

This approach requires deliberate model independence. Copying the optimized
implementation line-for-line would reproduce the same bug. The reference model
therefore favors explicit state and checked arithmetic over performance. At
least one decoder or layout check is maintained outside Rust.

Simulation cannot prove physical timing closure, clock-domain crossings, DDR
training, board wiring, or the exact device memory model. Physical bring-up and
soak tests remain mandatory. Conversely, one successful FPGA demo cannot
replace randomized semantic and fault testing.

## Alternatives considered

### Implement the accelerator first and infer semantics from behavior

Rejected. Accidental RTL behavior would become an undocumented API, and there
would be no independent oracle for corner cases.

### Use only end-to-end Linux tests

Rejected. End-to-end tests are necessary but make failures difficult to
localize and cannot efficiently explore interleavings or reduced-width
wraparound.

### Use only software mocks

Rejected. A mock does not exercise valid/ready timing, RTL width conversion,
bus ordering, interrupts, reset synchronization, synthesis, or physical board
behavior.

### Begin with the complete KVS or allocator accelerator

Rejected for initial bring-up. Echo supplies a minimal observable proof of the
transport. Stateful services are added only after the underlying request and
completion path has its own evidence.

## Acceptance evidence

This ADR may become Accepted when:

- the queue and service model emits versioned, reproducible conformance
  vectors;
- at least the echo service passes unchanged vectors through sequential,
  concurrent, RTL-module, full-system, and physical transports;
- injected backpressure, reset, stale completion, and interrupt races yield the
  specified terminal results;
- failures capture a replayable seed and minimized operation trace; and
- build manifests identify source revisions, tools, parameters, and artifact
  hashes for every reported simulation or FPGA result.

## Revisit conditions

Revisit if an upstream accelerator arrives with a stable, independently tested
ABI that the project adopts unchanged. Even then, driver, lifecycle, and
notification models remain necessary for project-specific integration.

