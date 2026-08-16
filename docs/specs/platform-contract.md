# Platform contract template

## Purpose

This file defines what every qualified hardware target must record. It is not
the final ArchLab platform description because the physical target has not yet
been confirmed. The corresponding machine-readable file will live under
`platforms/<platform-id>/platform.toml` after phase zero.

## Provisional target hypothesis

The strongest public Cohort demo evidence points to a Digilent Genesys 2 with a
Kintex-7 XC7K325T-2FFG900C. The current public recipe appears to build one
Ariane/CVA6 CPU tile and one Cohort/dummy-accelerator tile at approximately
66.667 MHz with 1 GiB DDR3. This remains a hypothesis until the ArchLab board
or its maintainer confirms it.

The Cohort paper's Alveo U200 configuration is a separate verified experiment:
two RV64GC Ariane cores, two accelerator tiles, Linux 5.6-rc4, and 100 MHz. It
must not be copied into the local platform file unless the lab target is
actually that card and configuration.

## Identity fields

Record platform ID and manifest version; board manufacturer/model/revision;
FPGA device, package, and speed grade; lab asset identifier in an appropriate
private/public form; gateware design name; and date/person/method of physical
verification.

Record whether the CPU is soft logic or a hard processing system. For a soft
SoC, record the exact generated topology rather than only the board's physical
capabilities.

## Source lock

Record URL and commit for Cohort/OpenPiton, CVA6/Ariane and every submodule,
accelerator RTL, Linux, OpenSBI, SDK/Buildroot, device tree, driver patch set,
and this repository. Record a dirty-state/patch hash for local modifications.

Record licenses by component and the distribution restrictions of generated
vendor IP and bundled software. A top-level MIT license does not override
third-party terms embedded in a bitstream or payload.

## Tool lock

Record operating system/container image, Vivado version/edition/device license,
simulator, RISC-V GCC/binutils, LLVM/Clang, Rust/Cargo/rust-src/bindgen, OpenOCD,
device-tree compiler, Buildroot/SDK tools, XRT/XDMA for Alveo, and all scripts
whose versions affect output.

Record declared environment variables and mounted paths without secrets. The
build must fail clearly when a required device license or vendor tool is not
available.

## CPU contract

Record core implementation and revision, hart count and IDs, ISA string and
required extensions, XLEN, privilege modes, reset vector, boot hart, secondary
hart startup, timebase frequency, CPU clock, cache sizes/line size/policies,
atomic widths, and memory-order assumptions.

Record whether Linux exposes SMP and the actual online CPU mask after boot.
Having several tiles in source parameters does not prove Linux brought them all
online.

## Memory contract

Record every RAM region and reserved range, physical address width, DDR
controller, coherent agents, queue-memory placement, cacheability, device
address translation, page-table format, IOMMU/Cohort-MMU behavior, TLB
invalidation, fault behavior, DMA engine if any, maximum registered memory, and
alignment/contiguity requirements.

For every queue backend, separately record whether descriptors, producer
control lines, and consumer control lines are coherent, uncached, or require
explicit cache/DMA synchronization. Name the exact operations and barriers for
descriptor-before-tail publication, tail observation, descriptor acquisition,
head publication, and doorbell ordering. “Shared DDR” and Rust
acquire/release are not sufficient descriptions for a non-coherent device.

For provisional Genesys 2 source, DDR begins at `0x8000_0000` and is configured
as 1024 MiB. Running device tree and `/proc/iomem` must confirm the usable
Linux range.

## Device address map

Record base, size, access width, endian behavior, reset value, and ordering for
each device. The inspected public Genesys 2 source gives these starting bases:

- DDR: `0x8000_0000`;
- OpenPiton I/O bridge: `0x9f00_0000_00`;
- SD controller: `0xf000_0000_00`;
- UART: `0xfff0_c2c000`;
- network block: `0xfff0_d00000`;
- RISC-V debug: `0xfff1_000000`;
- boot ROM: `0xfff1_010000`;
- CLINT: `0xfff1_020000`;
- PLIC: `0xfff1_100000`.

These values are research inputs, not yet local constants. Cross-check the
pinned generated device tree, RTL, and running kernel before use.

## Interrupt contract

Record CLINT timer/software interrupt behavior, PLIC implementation and source
count, every source ID, priority/threshold setup, target hart routing, edge or
level triggering, polarity, mask/unmask, status, acknowledge/complete sequence,
and reset behavior.

For the provisional public design, the PLIC vector includes UART, network, and
one cause per Cohort tile. Source inspection indicates the Cohort cause is a
page-fault signal and is edge-triggered. The contract must assign a new
completion cause or define safe multiplexing through persistent status.

## Accelerator contract

Record number of Cohort engines, selected accelerator macro/wrapper, stream
widths, queue descriptor format, maximum element/capacity, MMU features,
configuration-register map, completion notification capability, reset scope,
and hardware counters.

The public command defines `DECADES_DECOUPLING` but not the AES or SHA selection
macros found in the wrapper. Until synthesis/elaboration confirms otherwise,
record the selected accelerator as “dummy/unknown,” not AES or SHA.

## Peripheral contract

Record only instantiated, driven, constrained, device-tree-described, and
driver-tested peripherals as available. A connector on the PCB is not an SoC
device.

For likely Genesys 2 bring-up, DDR3, SD boot, UART, JTAG/debug, CLINT, PLIC, and
Cohort are candidates. Ethernet must remain unqualified because the public
Genesys 2 `protosyn` path does not establish a working Ethernet MAC/driver even
though the board has a PHY.

## Artifact contract

For every output record logical name, filename, format, producer tool, source
hashes, consumer/loader, load address or programming target, signing or byte
order transformation, SHA-256, size, and validation test.

The likely Genesys 2 bundle distinguishes:

- `system.bit`, a Vivado FPGA configuration copied to USB mass storage in the
  verified public Cohort recipe;
- `fw_payload.bin`, an OpenSBI/Linux/rootfs payload written to a microSD boot
  partition and copied by the soft SoC boot path to DDR;
- RISC-V Rust ELF programs staged in that root filesystem;
- kernel image, DTB, and rootfs components used to construct the payload;
- and later test/trace manifests.

The Genesys 2 board also has JTAG, serial-flash, and other configuration
capabilities, but none is silently substituted for the public USB recipe. If
the ArchLab workflow uses one of those alternatives, platform qualification
records the exact producer format, cable/device, switch state, programming
command, persistence, and recovery procedure.

If a persistent QSPI `.bin` or `.mcs` is generated later, record it as another
artifact. Do not rename `system.bit` merely to satisfy an ambiguous request for
“.bin.”

## Build contract

Record exact clean commands, working directories, expected outputs, build
duration/resources, license requirements, warning baselines, timing constraint
and acceptable slack, utilization ceilings, and how generated files are
handled.

Record the public upstream command separately from the project-patched command.
This makes regressions attributable.

## Programming and boot contract

Record board reservation, safe power/reset order, jumper/switch positions,
JTAG/USB/PCIe devices, removable-media filesystem/partition layout, programming
command, UART settings, expected first output, login/test procedure, timeout,
and known-good rollback.

Commands that write removable media must resolve and display the exact block
device and require deliberate confirmation. They are never an automatic side
effect of Cargo.

## Validation contract

Record cold-boot count, UART transcript hash/pattern, CPU/memory/timer/interrupt
smoke tests, Cohort upstream test, Rust user test, page-fault test, completion
interrupt test, reset test, and known limitations.

Store post-synthesis timing/utilization, kernel config, device tree, `/proc`
hardware observations, and trace schema/build IDs with the manifest.

## Access and operational contract

Record who can synthesize, program, power-cycle, and physically recover the
board; reservation procedure; lab host; expected shared state; remote access;
artifact storage; and escalation contact. Keep credentials and sensitive asset
data out of the public manifest.

## Qualification sign-off

The platform contract is accepted only after a second person can start from the
source/tool lock, produce matching logical artifacts, boot from reset, run the
Rust smoke test, and explain any unavoidable nondeterministic hashes. Every
platform-changing commit triggers the relevant subset again.
