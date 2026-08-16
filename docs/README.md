# fsys documentation

This directory is the engineering notebook and design specification for
`fsys`. It is intentionally more detailed than a conventional README because
the project crosses language runtime design, operating-system scheduling,
device-driver behavior, cache coherence, FPGA implementation, and experimental
methodology. A short summary at any one layer would hide assumptions needed by
another layer.

The documents contain four different kinds of statement:

- A **verified fact** is supported by a local experiment, an inspected source
  tree, board inventory, or a cited primary source.
- A **provisional decision** is the current design direction and has a stated
  revisit condition.
- A **hypothesis** is something the project intends to measure.
- An **open question** blocks a later decision and has an owner or a concrete
  procedure for answering it.

Keep these categories explicit when updating the documentation. In particular,
do not silently turn a fact from the Cohort paper's Alveo U200 prototype into a
fact about the physical ArchLab target. The public Cohort repository also has a
Genesys 2 flow, so the target must be identified directly.

[`glossary.md`](glossary.md) fixes terms that otherwise have different meanings
in Rust, Linux, task runtimes, and FPGA design. Read it whenever “scheduler,”
“completion,” “payload,” “future,” or “core ownership” appears ambiguous.

## Plans

- [`plan/00-vision-and-scope.md`](plan/00-vision-and-scope.md) defines the
  problem, research claims, scope boundaries, and complete-system success
  criteria.
- [`plan/01-platform-qualification.md`](plan/01-platform-qualification.md)
  gives the board, toolchain, boot, and access qualification procedure.
- [`plan/02-roadmap.md`](plan/02-roadmap.md) is the only status-bearing
  roadmap. Detailed documents may contain acceptance criteria but should not
  maintain competing phase status.
- [`plan/03-risk-register.md`](plan/03-risk-register.md) records technical,
  operational, and research risks together with early retirement experiments.

## Research notes

- [`research/archlab-and-cohort-platform.md`](research/archlab-and-cohort-platform.md)
  separates the verified public Genesys 2 and Alveo U200 evidence from the
  still-unknown physical target.
- [`research/cohort.md`](research/cohort.md) explains Cohort's queue-coherence
  model and what this project should and should not inherit.
- [`research/nosv.md`](research/nosv.md) explains nOS-V's system-wide tasking
  model and the boundary between inspiration and implementation.
- [`research/io-uring-and-event-loops.md`](research/io-uring-and-event-loops.md)
  explains completion rings, blocking, notification, and the limits of using
  `io_uring` as an analogy.
- [`research/rust-and-linux.md`](research/rust-and-linux.md) records the
  relevant Rust target, `no_std`, and Rust-for-Linux choices.
- [`research/sources.md`](research/sources.md) is the source register with
  direct links and notes about what each source establishes.

## Architecture

- [`architecture/execution-model.md`](architecture/execution-model.md)
  defines the split between kernel work, process-owned futures, worker threads,
  core grants, and accelerator work.
- [`architecture/scheduler.md`](architecture/scheduler.md) develops the
  scheduler state machines, policy inputs, fairness rules, and nOS-V-like
  delegation path.
- [`architecture/accelerator-substrate.md`](architecture/accelerator-substrate.md)
  defines the transport/device boundary and the progression from software
  services to RTL accelerators.
- [`architecture/memory-isolation-and-coherence.md`](architecture/memory-isolation-and-coherence.md)
  explains address spaces, buffer registration, DMA/coherence choices, and
  capability ownership.
- [`architecture/trust-and-threat-model.md`](architecture/trust-and-threat-model.md)
  defines deployment trust modes, security goals, credentials and capabilities,
  queue/device isolation, denial-of-service boundaries, and required evidence.
- [`architecture/crate-and-repository-layout.md`](architecture/crate-and-repository-layout.md)
  proposes crate responsibilities and dependency rules.
- [`architecture/observability.md`](architecture/observability.md) defines the
  event vocabulary, counters, trace correlation, and debugging requirements.

## Interface specifications

These are planning specifications. Their version-zero details are deliberately
concrete enough to test, but they remain provisional until the platform and
first executable model validate them.

- [`specs/task-model.md`](specs/task-model.md) specifies task identity,
  ownership, lifecycle, wakeups, cancellation, and completion.
- [`specs/broker-protocol.md`](specs/broker-protocol.md) specifies the
  authenticated, bounded `fsysd` session, aggregate demand, core-lease,
  backpressure, restart, and failure protocol.
- [`specs/queue-abi.md`](specs/queue-abi.md) specifies ring ownership, layout,
  memory ordering, backpressure, notification, and reset behavior.
- [`specs/driver-uapi.md`](specs/driver-uapi.md) specifies context file
  descriptors, trusted hardware-completion draining, user delivery, buffer
  registration, readiness, and teardown for the Linux driver boundary.
- [`specs/accelerator-services.md`](specs/accelerator-services.md) specifies
  echo, KVS, and allocator service semantics.
- [`specs/interrupt-and-idle.md`](specs/interrupt-and-idle.md) specifies
  interrupt acknowledgement, completion draining, and race-free sleep.
- [`specs/platform-contract.md`](specs/platform-contract.md) is the template
  that will hold the qualified board's memory map, interrupt map, boot ABI, and
  artifact contract.

## Testing and evaluation

- [`testing/simulation-and-verification.md`](testing/simulation-and-verification.md)
  defines model, concurrency, RTL, system, and FPGA test layers.
- [`testing/requirements-traceability.md`](testing/requirements-traceability.md)
  assigns stable requirement families and maps each core contract to planned
  model, concurrency, driver, RTL, system, and hardware evidence.
- [`testing/benchmark-methodology.md`](testing/benchmark-methodology.md)
  defines workloads, baselines, metrics, controls, and reporting rules.

## Decisions

- [`decisions/README.md`](decisions/README.md) explains the decision-record
  format and index.
- [`decisions/0001-linux-first-split-runtime.md`](decisions/0001-linux-first-split-runtime.md)
  proposes Linux-first bring-up with separate kernel and user executors.
- [`decisions/0002-spsc-rings-first.md`](decisions/0002-spsc-rings-first.md)
  proposes SPSC rings as the version-zero hardware/software transport.
- [`decisions/0003-simulation-before-rtl.md`](decisions/0003-simulation-before-rtl.md)
  proposes executable semantic models before custom gateware.
- [`decisions/0004-explicit-completion-interrupt.md`](decisions/0004-explicit-completion-interrupt.md)
  proposes a new, level-style completion notification path rather than treating
  Cohort's page-fault interrupt as a completion interrupt.

## Maintenance rules

The roadmap should link to detailed acceptance criteria instead of duplicating
them. Research notes should cite upstream sources and state an access or
version date when the content is likely to change. Specifications should use
normative words such as “must” only for deliberate contracts, not aspirations.
Architecture decisions should be superseded rather than silently rewritten
after implementation depends on them.

No document in this corpus uses a graphical architecture diagram. State
transitions and data flow are explained as numbered prose so that the causal
sequence, ownership, and failure behavior remain explicit.
