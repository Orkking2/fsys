# fsys

`fsys` is a research project for building and studying a queue-oriented
heterogeneous system in Rust. The intended system combines CPU execution,
FPGA-hosted accelerator services, asynchronous completion, and a cooperative
task runtime whose policy can eventually span kernel work and multiple user
processes.

The repository is currently in the design and platform-qualification stage.
The existing Rust crate is only a placeholder. There is not yet a bootable
kernel, FPGA bitstream, Linux driver, executor, or accelerator. The documents
under [`docs/`](docs/README.md) define the work needed to reach those outcomes
without pretending that the unknown board and boot details have already been
settled.

## The intended result

The first useful end-to-end system should boot Linux on the selected ArchLab
FPGA configuration, run a RISC-V Rust program, communicate with software-model
and then RTL accelerator endpoints through versioned request/completion rings,
and put an idle worker to sleep until an interrupt or other completion source
makes work runnable. Later stages add cross-process core delegation, kernel
work, stronger isolation, scheduling policy experiments, and accelerator
chaining.

The recommended path is deliberately incremental:

1. Prove the queue, task, scheduler, and service semantics in deterministic
   host-side Rust models.
2. Reproduce an unmodified upstream Cohort/OpenPiton boot on the exact board.
3. Cross-compile a small Rust user program and include it in the known-good
   Linux payload.
4. Build the per-process async runtime and exercise echo, KVS, and allocation
   models through software transports and then an emulated Linux driver.
5. Attach the runtime/driver contract to a minimal FPGA echo endpoint and prove
   physical completion interrupts plus blocking idle.
6. Add the stateful KVS and allocation RTL subsets only after the echo transport
   passes its simulation and physical gates.
7. Add the system-wide core-allocation policy only after the lower layers have
   observable, tested contracts.

This order is important. A scheduler cannot distinguish a scheduling bug from
a broken ring memory barrier, an incorrect device tree, or a missed interrupt
unless each lower layer has already been validated independently.

## “The `.bin`” is not one artifact

Three artifacts are easy to conflate in this project:

- The FPGA configuration is a vendor-generated bitstream. The public Cohort
  Genesys 2 flow calls this `system.bit`.
- The software boot payload contains firmware and Linux. The public Cohort flow
  calls this `fw_payload.bin` and writes it to a microSD partition.
- Rust user programs are RISC-V ELF executables that are placed in the root
  filesystem contained by, or accompanying, the boot payload.

A later freestanding Rust kernel could also be converted from ELF to a flat
binary, but that would be a fourth artifact and is not the shortest route to a
working Cohort-style system. The exact board may use a different packaging and
programming flow, especially if it is an Alveo U200/U250 rather than a Genesys
2. Platform qualification must settle this before build scripts are committed.

## Architectural thesis

The design borrows two ideas without copying either system literally.

From Cohort, it borrows the idea that ordinary producer/consumer queues can be
the software-facing abstraction for accelerators. The first ABI will use
single-producer/single-consumer rings because their ownership and memory
ordering are tractable in software, simulation, and RTL.

From nOS-V, it borrows the idea that resource decisions can be made with a
node-wide view while actual work remains owned by its creating process. A
kernel or privileged scheduler may decide which process receives a core, but
it must not dereference or poll a Rust `Future` stored in another address
space. User futures remain in user memory and are polled by workers belonging
to that process. Kernel futures remain in kernel memory and are polled by a
kernel executor. The shared scheduling representation is an opaque runnable
ticket, not a cross-address-space future pointer.

This split is explained in
[`docs/architecture/execution-model.md`](docs/architecture/execution-model.md)
and [`docs/architecture/scheduler.md`](docs/architecture/scheduler.md).

## Documentation reading order

Start with the following documents:

1. [`docs/plan/00-vision-and-scope.md`](docs/plan/00-vision-and-scope.md)
   states the research goal, boundaries, and success criteria.
2. [`docs/plan/01-platform-qualification.md`](docs/plan/01-platform-qualification.md)
   lists the facts that must be collected from the ArchLab hardware and build
   environment.
3. [`docs/plan/02-roadmap.md`](docs/plan/02-roadmap.md) is the single source of
   truth for phases, gates, deliverables, and current status.
4. [`docs/architecture/execution-model.md`](docs/architecture/execution-model.md)
   explains how processes, workers, futures, cores, and devices relate.
5. [`docs/specs/queue-abi.md`](docs/specs/queue-abi.md) and
   [`docs/specs/task-model.md`](docs/specs/task-model.md) define the first
   concrete contracts to implement.
6. [`docs/testing/simulation-and-verification.md`](docs/testing/simulation-and-verification.md)
   explains how the system is tested before it is trusted on an FPGA.

The full index is in [`docs/README.md`](docs/README.md), and terminology is in
[`docs/glossary.md`](docs/glossary.md).

## Present repository state

The current package is named `fsys`, uses Rust edition 2024, and has no
dependencies. Its `Fsys` type is an empty placeholder. There are no target
specifications, linker scripts, board-support files, tests, HDL sources,
kernel patches, or reproducible toolchain definitions yet. This is intentional
context for the roadmap, not evidence that any milestone has been completed.

The host crate can currently be inspected with:

```sh
cargo check
cargo test --all-targets
```

Passing those commands only validates the placeholder host crate. It says
nothing about RISC-V cross-compilation, bootability, FPGA timing closure,
interrupt behavior, or queue correctness.

## Project rules carried by the plan

- Every binary interface is versioned and represented without Rust-specific
  layout assumptions.
- Every unsafe operation states the hardware or concurrency invariant that
  makes it sound.
- Simulation uses the same semantic queue and task contracts as hardware.
- Polling may be used as a measured baseline or bounded fallback, not as an
  accidental idle policy.
- Cooperative scheduling does not imply that untrusted work may hold a core
  forever. Fairness and eventual preemption are separate requirements.
- Hardware facts, design decisions, hypotheses, and benchmark results are
  recorded separately so that later evidence can overturn an assumption
  without rewriting history.

## License

This repository is licensed under the MIT License; see [`LICENSE`](LICENSE).
