# Platform qualification

## Why qualification is phase zero

The exact ArchLab FPGA has not been identified in this repository. Public
sources establish at least two plausible but materially different Cohort
targets. The ASPLOS 2023 evaluation used an Alveo U200 with two Ariane cores and
two accelerator tiles. The public `cohort-project/cohort-soc` README currently
documents a Genesys 2 demo flow that produces `system.bit`, builds
`fw_payload.bin`, and boots from USB plus microSD. Selecting software targets,
memory maps, interrupt code, or artifact names before identifying the physical
board would turn a guess into an architectural dependency.

Qualification is complete only when a clean reproduction log proves what the
board is and how it boots. A verbal recollection or a bitstream already present
on a lab machine is useful evidence but not a reproducible contract.

## Facts already established

As of 2026-08-14, the following facts come from public primary sources:

- The public Cohort repository is a fork of OpenPiton and exposes a `cohort`
  branch.
- Its README describes a Genesys 2 build with Vivado 2022.1 and `protosyn`,
  producing
  `build/genesys2/system/genesys2_system/genesys2_system.runs/impl_1/system.bit`.
- The README builds an OpenSBI/Linux payload named `fw_payload.bin`, writes it
  to a microSD partition, and boots the board with the bitstream on USB.
- That README points at a private SDK repository/branch for part of the payload
  build. Access or a public replacement is therefore a qualification item.
- The Cohort paper's evaluation used Linux 5.6-rc4 on a Xilinx Alveo U200 at
  100 MHz with a four-tile configuration: two 64-bit Ariane RV64GC cores and
  two accelerators.
- OpenPiton documents Genesys 2 support, RISC-V simulation using Questasim,
  VCS, or Verilator, and Linux boot from an SD-card image.
- Current upstream Linux documents maintained Rust support for `riscv64` when
  building with LLVM/Clang. This does not prove that the older Cohort kernel
  branch has the needed Rust abstractions.

These facts constrain candidate paths but do not identify the lab board.

## The qualification record

Create `platforms/<platform-id>/platform.toml` only after gathering the facts
below. The platform ID should describe the physical and logical target, for
example `archlab-genesys2-cohort-v1`; it should not be simply `fpga`.

The record must include:

- board manufacturer, model, revision, asset name, and FPGA part;
- how the board is connected to the development host;
- soft CPU core type, ISA extensions, hart count, reset vector, clock, and
  privilege modes;
- on-board and host-visible memory, including size, bus, coherence, and
  physical address ranges;
- interrupt controller type, source numbers, routing, trigger modes, and
  acknowledgement rules;
- timer, UART, storage, JTAG, Ethernet, and PCIe availability;
- FPGA configuration method and exact output file format;
- software payload format, load address, boot firmware, kernel, device tree,
  root filesystem, and loader;
- required proprietary tools and licenses;
- pinned commits for Cohort/OpenPiton, Linux, OpenSBI, SDK/buildroot, and any
  submodules;
- expected build duration and peak disk/RAM use;
- recovery procedure after a bad bitstream or payload;
- a known-good UART boot transcript and artifact hashes.

Secrets, private repository tokens, license-server credentials, and board
serials that should not be public belong in the lab's secret inventory, not in
Git. The checked-in manifest can refer to a secret by a stable name.

## Physical inventory procedure

The person with lab access should perform the following without changing the
board first.

1. Photograph or transcribe the board label, PCB revision, FPGA package label,
   installed daughtercards, cable destinations, switch positions, and jumper
   positions. Keep photos outside this prose-only design corpus if desired;
   record their evidence IDs in the qualification report.
2. Identify the host machine and operating system that currently controls the
   board. Record whether the board appears through USB/JTAG, serial, PCIe, or a
   networked lab service.
3. Capture vendor enumeration. For a USB/JTAG board this includes USB device
   IDs and serial-port device names. For Alveo this includes PCI vendor/device
   IDs, PCI topology, loaded driver, firmware/platform name, and XRT status.
4. Record power, reset, and programming procedures before attempting a new
   image. Identify a known-good recovery image.
5. Save a read-only copy of the current boot log, kernel command line, device
   tree, `/proc/cpuinfo`, `/proc/iomem`, `/proc/interrupts`, kernel config, and
   module list if Linux currently boots.
6. Ask the board owner whether synthesis and programming are authorized and
   whether the board is shared. Establish a reservation and rollback procedure
   before the first write.

The final step matters operationally: FPGA programming is reversible, but a
shared lab board can still be made unavailable to other researchers or require
physical recovery.

## Toolchain qualification

Record actual paths and version output for every tool; do not rely on a shell
alias such as the README's `phere` alias as the specification.

At minimum, qualify:

- Vivado version and license features;
- `protosyn` revision and its Python/Perl dependencies;
- simulator availability: Verilator, Questasim, or VCS;
- RISC-V bare-metal and Linux cross compilers;
- LLVM/Clang, `rustc`, Cargo, `rust-src`, bindgen, rustfmt, and Clippy versions;
- OpenSBI and payload build tools;
- Buildroot or the SDK used for the root filesystem;
- device-tree compiler, binutils/`objcopy`, OpenOCD, and GDB where applicable;
- host kernel, XRT/XDMA, and Alveo shell version where applicable.

Create an environment-check command that prints versions and returns failure
when a required tool is missing. It should not source global aliases or mutate
the user's shell. Where proprietary tools prevent a public container image,
pin the surrounding open tools and document the expected mounted vendor path.

Vivado version is part of the design input. Rebuilding old IP with a new Vivado
release can upgrade generated cores, change constraints, or alter timing. The
first reproduction uses the version named by the upstream flow before testing
an upgrade.

## Source dependency qualification

Create a machine-readable lock record containing each repository URL, commit,
submodule commit, branch used only for orientation, license identifier, and any
local patch. A branch name alone is not reproducible.

Pay particular attention to:

- whether the public `cohort` branch contains every gateware change;
- whether the README's private Ariane SDK branch is accessible;
- whether a public `ariane-sdk` or newer OpenSBI/Linux branch can reproduce the
  payload;
- which Cohort Linux branch contains the driver, MMU notifier, page-fault, and
  device-tree changes;
- whether generated Vivado IP is checked in, regenerated, or licensed;
- whether the board files referenced by the design still match the installed
  Vivado release;
- the licenses of every copied accelerator core.

If private source is essential, phase zero is blocked until access is granted
or the missing component is independently rebuilt. Do not hide this by storing
an opaque binary in the repository; that would permit a demo but not a
reproducible research system.

## Unmodified build and boot experiment

The first build must use upstream source with no `fsys` changes. Its purpose is
to separate inherited platform problems from new project problems.

Record the following sequence in a timestamped log:

1. Fetch the pinned source and all submodules from a clean directory.
2. Run the environment check and archive its output.
3. Build the smallest upstream-supported CPU-only or Cohort configuration.
4. Archive synthesis, implementation, timing, utilization, warning summaries,
   and the produced FPGA artifact with a SHA-256 hash.
5. Build the matching OpenSBI/Linux/rootfs payload and archive its configuration
   plus hash.
6. Program or stage both artifacts through the documented board method.
7. Capture UART from reset through login and run a minimal CPU, memory, timer,
   and interrupt smoke test.
8. If Cohort hardware is present, run the upstream test before adding a Rust
   executable.
9. Power-cycle and reproduce the result for ten consecutive cold boots. A
   one-off or twice-repeated boot does not establish a stable procedure; keep
   every failed transcript and count recovery intervention as a failure.
10. Restore the known-good shared-board state or record that the qualified image
    is now the agreed baseline.

Warnings that appear benign should still be kept. Later timing or boot failures
often become understandable only by comparing warning sets.

## Software payload experiment

Once upstream boots, add exactly one change: a RISC-V “hello plus self-test”
Rust ELF in the root filesystem. It should report:

- build commit and toolchain version;
- target triple and compile-time ISA assumptions;
- process pointer width and endianness;
- online CPU count and affinity mask;
- monotonic clock availability;
- a small atomic acquire/release self-test;
- the discovered `fsys` device or an explicit “not yet present” result.

Rebuild only the necessary payload layer and verify that the unmodified kernel
still boots. This proves the Rust Linux target and rootfs integration before a
driver or custom linker script is introduced.

For Linux user programs, the likely target is
`riscv64gc-unknown-linux-gnu` or `riscv64gc-unknown-linux-musl`, chosen to match
the root filesystem. A freestanding target such as
`riscv64gc-unknown-none-elf` is for a different boot path and must not be used
merely because it produces an ELF without a C library.

## Hardware contract extraction

After the baseline boots, derive the platform contract from source and running
evidence. For every device needed by `fsys`, record:

- compatible string and driver binding;
- control-register base, size, access width, reset values, and reserved bits;
- queue-memory placement and whether it is cached, coherent, or explicitly
  synchronized;
- DMA address width and any contiguous/alignment requirement;
- IOMMU or Cohort MMU presence, address-space identifier, TLB size if relevant,
  and invalidation mechanism;
- interrupt number, controller, trigger polarity, mask/unmask, status, and
  acknowledgement sequence;
- reset scope and what happens to driver-admitted operations and
  device-accepted but incomplete requests;
- maximum queue depth, descriptor width, and endpoint stream width;
- hardware counters and debug probes available without resynthesis.

Cross-check device tree, RTL parameters, generated address maps, driver source,
and runtime `/proc` output. Any disagreement is an open defect; do not choose
the most convenient value.

## Candidate-specific branches

### If the target is Genesys 2

Confirm the Kintex-7 part and board revision, 1 GiB DDR3 path, microSD layout,
USB/JTAG programming, UART settings, maximum supported tile configuration, and
whether the Cohort demo requires a USB mass-storage bitstream at every boot.
Confirm that Vivado 2022.1 can still generate the needed 7-series IP under the
available license. Determine whether one or more CPU harts are present in the
chosen Cohort configuration; do not infer hart count from the paper's U200
configuration.

The public README's `--y_tiles 2 --cohort_tiles 1` command suggests a compact
CPU-plus-Cohort design, but only the generated topology and boot output should
be treated as authoritative for the built artifact.

### If the target is Alveo U200 or U250

Confirm card model, host server, PCIe slot, cooling, XRT/XDMA version, static
shell, DDR bank mapping, reset sequence, and whether the design is a full-card
Vivado image or a Vitis/XRT loadable image. Determine how the soft SoC's UART,
reset, and OS memory are exposed to the host. The open OpenPiton U200/U250 pull
request and the paper are evidence of a path, not a supported local command.

Do not apply the Genesys microSD instructions to an Alveo card. Conversely, do
not introduce host PCIe/XRT dependencies into the portable crates if the target
is a standalone Genesys 2.

### If the target is another board

First prove that OpenPiton/Ariane and required memory/peripherals fit and have a
supported board shell. Port a CPU-only configuration before Cohort. Treat the
board port as its own milestone with clock/reset, DDR, UART, storage, and
interrupt tests. A new board port is not a small variation of application
work.

## Qualification exit criteria

Phase zero is complete only when all of the following are true:

- The exact physical target and access path are recorded.
- The meaning of the requested `.bin` deliverable is resolved into named
  artifacts.
- A clean, pinned upstream build completes or a precisely scoped upstream
  blocker is documented.
- A known-good FPGA configuration and software payload complete ten
  consecutive cold boots from reset without manual recovery.
- A RISC-V Rust user ELF runs inside that payload.
- The CPU count, ISA, memory ranges, queue/coherence mode, interrupts, and reset
  path needed by the first echo device are known.
- Required private source and proprietary tool access are available or replaced
  by a reviewed public path.
- Recovery and board-sharing procedures are documented.
- The initial `platform.toml`, boot log, source lock, artifact manifest, and
  qualification report are reviewed by a second person.

If exact hardware access is delayed, host modeling can proceed, but no
board-specific constant or build promise should be declared complete.

## Questions that require the board owner

The following cannot be answered reliably from the current repository:

1. Is the target the Genesys 2 used by the public demo, the U200 used in the
   paper, a U250 used by later lab work, or another FPGA?
2. Does “create a `.bin`” mean build `fw_payload.bin`, create an FPGA
   configuration, or deliver both as a tested bundle?
3. Is the desired first operating environment Linux, or is a freestanding Rust
   kernel an immediate requirement?
4. Which lab host and Vivado license should be used, and is remote programming
   permitted?
5. Is there a known-good Cohort image and source lock for that physical board?
6. May the Linux kernel be upgraded, or must the project use the existing
   Cohort branch?
7. Is access available to the private SDK branch referenced by the public
   Cohort instructions?
8. How many CPU tiles and Cohort/accelerator tiles fit in the intended baseline?

These are not requests for speculative answers. They are the first interview
agenda for platform qualification.
