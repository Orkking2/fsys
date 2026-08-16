# ArchLab and Cohort platform research

## Research status

This note records public evidence inspected on 2026-08-14. The local `fsys`
repository contains no board name, target triple, linker script, gateware,
driver, or remote URL. No public UCSB ArchLab inventory identifies a unique
board from the phrase “the FPGA at ArchLab.” Consequently, the target remains
provisional until the physical board or lab owner confirms it.

The strongest project-specific evidence favors a Digilent Genesys 2 for the
current demo path. The published Cohort evaluation instead used an Alveo U200.
Both facts matter; they must not be merged into an imaginary platform with the
resources of one and the boot flow of the other.

## Provisional Genesys 2 target

At commit `4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d`, the public
[Cohort SoC README](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/README.md)
explicitly describes a Genesys 2 demo. Its
[board definition](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/genesys2/board.tcl#L26-L34)
selects `xc7k325tffg900-2`.

The official
[Genesys 2 reference manual](https://digilent.com/reference/_media/reference/programmable-logic/genesys-2/genesys2_rm.pdf)
identifies a Kintex-7 XC7K325T-2FFG900C. The board includes 1 GiB DDR3,
32 MiB serial flash, microSD, USB-JTAG, USB-UART, Gigabit Ethernet PHY, display,
USB, FMC, Pmod, and user-interface hardware. These are board resources, not a
promise that the Cohort/OpenPiton design instantiates controllers for all of
them.

The pinned Cohort/OpenPiton
[block configuration](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/block.list#L26-L36)
records 1024 MiB DDR and a full-system clock target of roughly 66.667 MHz for
Genesys 2.

Genesys 2 has no hard ARM processing system. Ariane/CVA6, caches, coherence,
memory controllers, interrupts, and accelerator endpoints are synthesized in
the Kintex-7 logic. This makes `system.bit` a definition of the computer, not
merely an add-on accelerator image.

## Public tile recipe

The README uses:

```text
protosyn -b genesys2 --define DECADES_DECOUPLING \
  -d system -c cohort --y_tiles 2 -j 20 --cohort_tiles 1
```

With the default `x_tiles = 1`, this requests a one-by-two system. The pinned
[tile-selection logic](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/protosyn%2C2.5#L772-L791)
assigns an initial portion of Cohort configurations to Ariane and the remainder
to Cohort tiles. The expected elaboration is therefore one CPU tile and one
Cohort tile. The phase-zero build must confirm that interpretation from the
generated design and Linux CPU enumeration.

The public
[synthesis defaults](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/protosyn%2C2.5#L455-L466)
include a 16 KiB L1 instruction cache, 8 KiB L1 data cache, 8 KiB L1.5, 64 KiB
L2, and default four-way associativity. These are source defaults, still subject
to command-line and generated-configuration confirmation.

The CPU is Ariane, now known as CVA6. The
[CVA6 design documentation](https://docs.openhwgroup.org/projects/cva6-user-manual/03_cva6_design/intro.html)
describes the application-class 64-bit, six-stage, single-issue RISC-V core.
[OpenPiton's Ariane integration documentation](https://github.com/PrincetonUniversity/openpiton#support-for-the-ariane-rv64imac-core)
explains its write-through L1 integration with the OpenPiton L1.5 and coherent
P-Mesh. The Cohort paper identifies its evaluated cores as RV64GC; the actual
generated ISA string must come from the local build and boot.

## Which accelerator the public command selects

The public
[accelerator wrapper](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chip/tile/cohort/src/rtl/fifo_controller/acc_unit/acc_dummy.sv#L35-L75)
selects AES only under `COHORT_ACC_AES`, SHA only under `COHORT_ACC_SHA`, and a
configurable serialization/wait/deserialization dummy otherwise. The README
command visibly defines `DECADES_DECOUPLING`, not either accelerator-selection
macro. Source search found no other selection in that public revision.

The safest conclusion is that the documented Genesys 2 command probably
contains the dummy accelerator, subject to build-environment confirmation. This
is useful for `fsys`: the dummy can become an echo/delay milestone. It is not
evidence that KVS or allocation RTL already works on the board.

The later
[Pengwing thesis](https://escholarship.org/uc/item/31d1f7ns) discusses KVS,
allocation, and networked accelerator ideas. Its reported integration limits
mean those ideas should be treated as architectural and simulation references,
not as a pre-existing FPGA implementation available to this project.

## Paper platform: Alveo U200

The
[Cohort ASPLOS 2023 paper](https://jbalkind.github.io/docs/asplosc23main-p494-p-b2f0eacb1a-63706-final.pdf)
states that its evaluation boots Linux 5.6-rc4 on a Xilinx Alveo U200 at
100 MHz. It uses four tiles: two 64-bit Ariane RV64GC CPU tiles and two
accelerator tiles. That is the source of the well-known Cohort performance and
area results.

AMD's
[Alveo U200/U250 data sheet](https://docs.amd.com/r/en-US/ds962-u200-u250/FPGA-Resource-Information)
describes a PCIe Gen3 x16 card with XCU200 FPGA and four 16 GiB DDR4 DIMMs. It
is materially larger and host-attached, unlike a standalone Genesys 2. An open
[OpenPiton U200/U250 pull request](https://github.com/PrincetonUniversity/openpiton/pull/133)
contains a PCIe/block-design port, but it is not the Genesys command and remains
a branch/patch path to qualify if the physical target is Alveo.

The paper's two CPU tiles, 100 MHz, U200 memory, and host interface are not
local platform facts until the target is identified.

## Artifact distinction

The public Genesys flow produces FPGA gateware at:

```text
build/genesys2/system/genesys2_system/
  genesys2_system.runs/impl_1/system.bit
```

The README copies that `.bit` to a USB drive. The Genesys manual also documents
configuration through USB-JTAG, serial flash, microSD, or USB mass storage
according to board mode.

The software flow separately builds `fw_payload.bin` and writes it to the first
microSD partition. The
[OpenPiton Linux boot procedure](https://github.com/PrincetonUniversity/openpiton#booting-smp-linux-on-genesys2-or-vc707)
describes placing the boot payload in the SD layout and loading it into DDR.

Therefore:

- `system.bit` configures the FPGA logic;
- `fw_payload.bin` is software for the synthesized RISC-V SoC;
- Rust Linux applications are ELF files staged in the root filesystem;
- a freestanding Rust ELF/raw image would be another software artifact;
- and the documented public flow does not produce an FPGA configuration file
  named `.bin`.

## Public Genesys address map

The pinned
[Ariane device map](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/xilinx/genesys2/devices_ariane.xml#L16-L83)
gives these bases:

- DDR at `0x8000_0000`;
- OpenPiton I/O bridge at `0x9f00_0000_00`;
- SD controller at `0xf000_0000_00`;
- UART at `0xfff0_c2c000`;
- network block at `0xfff0_d00000`;
- RISC-V debug at `0xfff1_000000`;
- boot ROM at `0xfff1_010000`;
- CLINT at `0xfff1_020000`;
- PLIC at `0xfff1_100000`.

These are inputs to qualification, not constants ready to paste into the Rust
crate. Generated device tree, elaborated RTL, and running `/proc/iomem` must
agree before the platform manifest treats them as final.

## Interrupt findings

The public design has CLINT timer/software interrupts and a PLIC for external
interrupts. The pinned
[PLIC wiring](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chipset/rtl/chipset_impl.v.pyv#L1115-L1158)
combines Cohort, network, and UART sources. It marks UART as level-triggered and
the network and Cohort sources as edge-triggered.

The relevant accelerator-tile
[interrupt source](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chip/tile/maple/rtl/is_core.v#L224-L241)
is an I/O-MMU translation/page-fault interrupt. The paper likewise describes
interrupting a CPU to resolve Cohort MMU page faults. Meanwhile, the sample
[software queue pop](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/verif/diag/assembly/include/riscv/ariane/cohort_fifo.h#L193-L208)
repeatedly examines the tail with backoff.

The current evidence therefore does not establish a completion-nonempty
interrupt. `fsys` must add one or define another safe completion event. Page
fault and completion require different sticky causes even if they share a
physical PLIC line.

## Coherence and address translation

Cohort is a coherent participant in OpenPiton, not proof of a generic Linux DMA
engine. The engine consumes software queue structure through coherent memory
operations and uses an ISA-compatible MMU for virtual translation. The paper's
driver registers queue descriptions, maintains device TLB coherence through
MMU notifiers, resolves page faults, and owns privileged configuration.

The paper compares Cohort against a MAPLE-based coherent DMA baseline. That
comparison does not mean the public Genesys design exposes a standard
descriptor DMA API. `fsys` should name its backend `cohort-coherent` until a
specific DMA block is found and qualified.

## Peripheral limits

The board has an Ethernet PHY, but the pinned
[synthesis selection](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/protosyn%2C2.5#L587-L597)
enables the relevant EthernetLite path for Nexys Video and treats `--eth` as
ignored elsewhere. A physical PHY without MAC RTL, device tree, and driver is
not a Linux network interface.

The dependable initial candidates are DDR, SD boot, UART, debug/JTAG, CLINT,
PLIC, and Cohort. Ethernet, display, OLED, USB host, and other connectors remain
unavailable until proven through the full RTL-to-driver path.

## Tool and source reproducibility

The Cohort README uses Vivado 2022.1, `protosyn`, a Buildroot RISC-V compiler,
and a private `cohort-project/ariane-sdk-private` branch to build the software
payload. The private dependency prevents a clean public reproduction as
written.

There is also source-document drift at the pinned revision. The README says
`DNO_DRIVER` should not be enabled and `DDRIVER_EVALS=1` should be enabled, while
the checked
[benchmark Makefile](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/verif/diag/c/riscv/ariane/cohort_linux/Makefile#L40-L50)
shows the reverse defaults. The clean reproduction must record which
configuration actually works rather than following both simultaneously.

Digilent's
[Genesys 2 product page](https://digilent.com/shop/genesys-2-amd-kintex-7-fpga-development-board/)
notes that the free Vivado Standard device set does not cover the Kintex-7 325T.
The lab needs a valid edition/license for that device. Reaching
`write_bitstream` on a minimal pinned design is an early go/no-go test.

## Simulation

[OpenPiton documentation](https://github.com/PrincetonUniversity/openpiton#support-for-the-ariane-rv64imac-core)
lists Questasim, VCS, and Verilator support for Ariane and its `sims` workflow.
The Cohort fork contains simulation configuration, but its current README does
not provide one verified Cohort simulation command. The plan therefore treats
any exact command as experimental until run against the pinned revision.

The reproducible ladder begins with Rust models, proceeds to an isolated RTL
endpoint, then an OpenPiton CPU-plus-Cohort simulation, bare-metal test, Linux
where simulation time permits, and finally Vivado/physical FPGA. Commercial
simulators can augment but should not silently be required if Verilator can be
the open baseline.

## Licensing

The pinned
[Cohort RTL license](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chip/tile/cohort/LICENSE)
is BSD-3-Clause. OpenPiton includes project BSD code and inherited/third-party
notices, including
[OpenSPARC T1 GPLv2 material](https://github.com/PrincetonUniversity/openpiton/blob/openpiton/GPLv2_License_OpenSPARCT1.txt)
and a
[third-party notice file](https://github.com/PrincetonUniversity/openpiton/blob/openpiton/THIRDPARTYLICENSEREADME.txt).
CVA6/Ariane, Linux, accelerator cores, Vivado, and generated Xilinx IP have
their own terms.

Licensing must be audited at the exact pinned subtree and distributed-artifact
level. The repository's MIT license does not determine the license of a bundled
bitstream or Linux payload.

## Facts still requiring direct confirmation

- Physical board model, revision, and FPGA part.
- Meaning of “the `.bin`” requested by the user.
- Lab host, “Jura” identity/current availability, and remote access.
- Known-good Cohort/OpenPiton commit and accelerator-selection macro.
- Vivado 2022.1 installation, device support, and license.
- Private SDK and authoritative Linux/driver access.
- Actual online hart count, ISA, clock, caches, and memory map.
- Existing Cohort queue and page-fault behavior on the board.
- Desired completion interrupt/coalescing rule.
- Whether Ethernet is needed.
- Resource/timing budget for new service and interrupt logic.

