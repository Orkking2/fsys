# Crate and repository layout

## Design goals

The repository should make the portable semantic core easy to test without
Vivado, Linux kernel headers, or an FPGA. Platform code should be replaceable
without copying service semantics. Gateware and kernel code should use their
native build systems rather than being disguised as ordinary Cargo packages.

The current single `fsys` package is a placeholder. Converting it to this
workspace is Phase 1 and can proceed alongside Phase 0 once hardware facts are
kept parameterized and the distinct artifact categories are understood. No
board-specific constant becomes stable until platform qualification closes.

## Proposed top-level layout

```text
Cargo.toml
rust-toolchain.toml
README.md
crates/
kernel/
rtl/
platforms/
examples/
tests/
tools/
docs/
benchmarks/
artifacts/
```

This code block is a directory listing, not an architecture diagram. Generated
Vivado output, target directories, root filesystems, and large benchmark traces
do not belong in Git. `artifacts/` contains manifests and small metadata; a
declared external store holds large binaries.

## Portable crates

### `fsys-abi`

This `#![no_std]`, allocation-free crate owns the bytes shared across language,
process, kernel, and hardware boundaries. It defines protocol versioning,
fixed-width IDs, queue headers, request/completion envelopes, service opcodes,
numeric status values, feature bits, buffer references, and endian conversion.

It must not use `usize`, Rust-layout enums, `bool`, references, slices, raw
callbacks, trait objects, or platform file descriptors in wire types. It
provides compile-time size/alignment/offset assertions and data used to verify
matching C and SystemVerilog definitions.

Dependencies are limited to audited `no_std` helpers whose wire behavior is
fully known. It depends on no other `fsys` crate.

### `fsys-ring`

This `#![no_std]` crate implements the canonical SPSC algorithm, safe producer
and consumer capabilities, batch operations, counter arithmetic, and queue
validation. It contains the narrowly scoped unsafe conversion from an aligned
memory region into header/slot views.

It depends on `fsys-abi`. It does not perform MMIO, allocate buffers, ring a
doorbell, block a thread, or select scheduling policy. Notification is an
adapter callback or state flag outside the indexing algorithm.

### `fsys-task`

This `#![no_std]` plus optional `alloc` crate defines task IDs, generations,
atomic state, cancellation, join results, pinned task storage interfaces, and
raw-waker logic. It supports migratable and local task classes explicitly.

It does not know about pthreads, io_uring, FPGA services, or global core
leases. It depends on `fsys-abi` only for common identity primitives if sharing
them reduces rather than couples concepts.

### `fsys-executor-core`

This `no_std` plus `alloc` crate owns a minimal executor over `fsys-task`. It
defines ready-queue traits, polling budgets, spawn/join behavior, task groups,
and trace hooks. Concrete queues and park mechanisms are injected.

It depends on `fsys-task` and a small observability interface. It never performs
a blocking OS call inside the core executor.

This is the canonical package name used by the roadmap. Documentation may call
the concept simply “the executor,” but `fsys-executor` is not a second planned
crate.

### `fsys-scheduler-model`

This crate is a pure deterministic state machine for process generations,
demand summaries, topology, core leases/epochs, weights, affinity, service
accounting, and failure. Its command/effect API uses logical time.

The host simulator builds it with `std`; a custom kernel can build the core with
`no_std`/`alloc`. It knows nothing about Rust futures. It returns effects such
as `Grant`, `Revoke`, `Rescan`, and `ArmTimer`; adapters realize them.

### `fsys-topology`

This small `#![no_std]` crate defines stable CPU, memory-domain, accelerator,
and distance identifiers plus strict/preferred resource sets. It contains no
Linux sysfs parsing. Platform adapters translate discovered topology into it.

It may be merged into `fsys-scheduler-model` initially if no second consumer
exists. The plan avoids speculative micro-crates.

### `fsys-transport`

This crate defines semantic traits for device context creation, request
submission, completion drain, capacity notification, buffer registration,
capability discovery, and reset. It defines operation state and error mapping
without exposing MMIO or ioctls.

Some traits are asynchronous at the client layer, but low-level ring methods
remain nonblocking `try_*` operations so they can be used in kernels and
interrupt-adjacent code.

### `fsys-services`

This crate defines typed echo, KVS, and arena allocation clients over
`fsys-transport`, along with pure reference semantics and conformance command
formats. If reference implementations grow, split them into
`fsys-service-echo`, `fsys-service-kvs-model`, and
`fsys-service-arena-model` based on real build or ownership needs.

It does not know whether the service is a thread or RTL.

### `fsys-trace`

This crate defines fixed-size event IDs and records usable in `no_std`. Encoding
is separate from storage. It supports per-core sequence numbers, correlation
IDs, drop counters, and a build/schema version.

## Host and Linux crates

### `fsys-sim`

The deterministic discrete-event simulator models processes, task readiness,
core leases, queues, service latency, interrupt moderation, timers, faults,
reset, and process death. It uses the actual scheduler state machine, reference
services, and ABI decoders. It writes replayable traces.

Real Rust futures are tested in executor tests; the policy simulator primarily
uses explicit events so time and interleavings remain controllable.

### `fsys-runtime-linux`

This crate implements pthread workers, affinity discovery/application, parking,
eventfd/epoll/io_uring integration, process-local MPSC staging, completion
draining, signals, shutdown, and driver UAPI calls. It exposes typed service
futures built by `fsys-services`.

Linux version-specific behavior is kept in adapters. Public future semantics do
not expose raw ring file descriptors unless a deliberate advanced API needs
them.

### `fsys-broker-protocol`

This crate contains the versioned messages between runtimes and the global
broker: registration, demand summaries, grant/revoke epochs, worker state,
topology, and liveness. Wire messages remain pointer-free and bounded.

It is separate from the device ABI because broker versions and security
boundaries evolve independently from accelerator descriptors.

### `fsysd`

This binary is the first trusted user-space global resource broker. It owns the
scheduler model, validates registrations/messages, observes process lifetime,
and emits grants and trace data. It does not own device MMIO or process future
memory.

The broker can later have a replay mode and a shadow mode that observes Linux
without enforcing grants, which helps validate policy before affecting a
shared machine.

### `fsysctl`

This optional binary queries capabilities, lists contexts/leases/queues,
requests safe resets, captures traces, and prints artifact/build identity. It
uses an administrative API distinct from normal data submission.

### `xtask`

`xtask` orchestrates reproducible commands such as host checks, RISC-V builds,
rootfs staging, ABI generation/checks, conformance vectors, artifact manifests,
and benchmark metadata. It prints external vendor commands and output paths.

It does not program a shared FPGA or overwrite removable media without an
explicit target and confirmation outside a normal `cargo build`.

## Linux kernel integration

`kernel/fsys/` is built by the selected Linux kernel's Kbuild system. It
contains device discovery, register ownership, interrupts, memory registration,
MMU/DMA mapping, context lifetime, mmap/poll/ioctl UAPI, reset, and tests.

The language is a phase-zero decision. Current upstream Linux maintains Rust on
RV64 with LLVM, but the exact Cohort kernel may lack required Rust abstractions.
A small reviewed C driver on a known-good kernel can be safer and faster than
backporting unrelated Rust infrastructure. The Rust user/runtime code remains
the primary project either way. If a Rust driver is viable, it lives in the
kernel tree and follows kernel Rust APIs rather than depending on Cargo crates
that assume normal `alloc` or stable ABI.

Kernel patches are stored as a pinned branch or reproducible patch series with
the base commit. Copying a few driver files without their matching device tree
or MMU changes is not supported.

## Gateware

`rtl/` contains only new, reviewable modules and adapters: echo/delay,
completion interrupt logic, service wrappers, assertions, and testbench
components. The much larger Cohort/OpenPiton tree should normally remain a
pinned external repository or submodule with a small patch series, subject to
license and workflow decisions.

SystemVerilog packages generated from `fsys-abi` are checked against an
independent manifest. Generation is reproducible and generated files record
the schema hash.

Vendor IP and generated Vivado projects are not blindly committed. The
platform manifest says whether each IP block is generated, pinned, or supplied
by the lab installation and records its version/license boundary.

## Platform directories

Each `platforms/<id>/` directory eventually contains:

- `platform.toml` with board and logical SoC facts;
- source/tool lock data;
- memory and interrupt maps;
- kernel config and device-tree inputs or patches;
- gateware parameter file;
- rootfs package list and staging manifest;
- artifact manifest schema and known-good hashes;
- safe build/program/boot instructions;
- expected UART patterns and smoke-test configuration.

Machine-local paths, secrets, and license credentials are referenced by
environment contract, not committed.

## Examples

Examples progress from `echo-host` through `echo-riscv`, `kvs-client`,
`arena-client`, `mixed-io-accelerator`, `two-process-coexecution`, and
`accelerator-chain`. Every example supports a software backend before requiring
hardware, reports the ABI/build identity, has a bounded run mode, and returns a
machine-readable result.

Examples are not benchmark evidence unless run through the benchmark harness.

## Tests

Repository-level tests include ABI cross-language checks, property/fuzz
targets, deterministic scheduler traces, Linux integration, malicious UAPI
inputs, process-kill matrices, RTL conformance vectors, full-system boot tests,
and FPGA smoke/soak scripts. Large or privileged suites advertise requirements
and skip explicitly rather than silently passing zero tests.

## Dependency rules

- `fsys-abi` depends on no platform crate.
- Portable crates never depend on `fsys-runtime-linux`, simulator, driver, or
  gateware tooling.
- The scheduler model never depends on futures or pthreads.
- Service clients never depend on a concrete hardware transport.
- Kernel and RTL consume versioned ABI definitions but do not import host
  runtime policy.
- Trace schema is shared; trace storage and export are platform-specific.
- A broad `utils` crate is forbidden until at least two stable consumers prove
  a cohesive abstraction.
- Features are additive. Enabling `std` must not change wire layout or core
  state-machine semantics.

## Build profiles and panics

Host development uses debuginfo, overflow checks where practical, and assertions
in models. Target release profiles record optimization, LTO, codegen units,
panic strategy, and CPU feature flags in the artifact manifest.

No panic may unwind across FFI, kernel, interrupt, or RTL callback boundaries.
Portable crates return typed errors for untrusted data. A freestanding kernel
defines a panic path that reports enough context over UART/trace and stops or
resets according to platform policy.

## Versioning

Crate semantic versions do not substitute for wire versions. The ABI header,
service contract, broker protocol, trace schema, platform manifest, and artifact
manifest each have explicit versions. Compatibility tests keep old decoders or
fixtures for every released wire version.

Breaking an experimental version is allowed before a stable release, but the
change must bump its protocol version and update conformance vectors so an old
bitstream fails negotiation instead of corrupting memory.
