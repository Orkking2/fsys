# Source register

## Method

This register lists primary or authoritative sources used to create the plan,
inspected on 2026-08-14. Repository links are pinned to commits where a
specific source claim depends on current content. Web documentation without a
stable version should be rechecked before implementation.

## Cohort and platform

- [Cohort ASPLOS 2023 paper](https://jbalkind.github.io/docs/asplosc23main-p494-p-b2f0eacb1a-63706-final.pdf):
  Software-Oriented Acceleration, SPSC queue semantics, Cohort engine/MMU,
  Linux driver responsibilities, valid/ready interface, U200 evaluation, area,
  and batching.
- [Cohort project organization](https://github.com/cohort-project): public
  Cohort SoC, Linux, SDK forks, and accelerators.
- [Pinned Cohort SoC README](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/README.md):
  Genesys 2 `system.bit` recipe, separate `fw_payload.bin` recipe, Vivado 2022.1,
  and private SDK dependency.
- [Pinned Genesys 2 board definition](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/genesys2/board.tcl#L26-L34):
  FPGA part.
- [Pinned OpenPiton block configuration](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/block.list#L26-L36):
  Genesys 2 clock and DDR parameters.
- [Pinned tile selection](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/protosyn%2C2.5#L772-L791):
  Cohort/Ariane tile selection logic.
- [Pinned synthesis defaults](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/protosyn%2C2.5#L455-L466):
  cache defaults.
- [Pinned accelerator wrapper](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chip/tile/cohort/src/rtl/fifo_controller/acc_unit/acc_dummy.sv#L35-L75):
  AES/SHA macro selection and dummy fallback.
- [Pinned Genesys address map](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/xilinx/genesys2/devices_ariane.xml#L16-L83):
  DDR and device base addresses.
- [Pinned PLIC wiring](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chipset/rtl/chipset_impl.v.pyv#L1115-L1158):
  Cohort/network/UART sources and trigger types.
- [Pinned Cohort page-fault source](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chip/tile/maple/rtl/is_core.v#L224-L241):
  MMU fault interrupt.
- [Pinned queue pop](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/verif/diag/assembly/include/riscv/ariane/cohort_fifo.h#L193-L208):
  current polling/backoff behavior.
- [Pinned Ethernet synthesis logic](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/tools/src/proto/protosyn%2C2.5#L587-L597):
  lack of established Genesys Ethernet path.
- [Pinned benchmark Makefile](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/verif/diag/c/riscv/ariane/cohort_linux/Makefile#L40-L50):
  configuration drift relative to README.
- [Digilent Genesys 2 reference manual](https://digilent.com/reference/_media/reference/programmable-logic/genesys-2/genesys2_rm.pdf):
  board part, memories, connectors, configuration, and programming.
- [Digilent Genesys 2 product page](https://digilent.com/shop/genesys-2-amd-kintex-7-fpga-development-board/):
  device/tool licensing note and product facts.
- [CVA6 design documentation](https://docs.openhwgroup.org/projects/cva6-user-manual/03_cva6_design/intro.html):
  current Ariane/CVA6 core description.
- [OpenPiton repository/documentation](https://github.com/PrincetonUniversity/openpiton):
  architecture, Ariane integration, simulation, Genesys build/boot, JTAG, and
  Linux payload flow.
- [OpenPiton U200/U250 pull request](https://github.com/PrincetonUniversity/openpiton/pull/133):
  Alveo port evidence and status.
- [AMD Alveo U200/U250 data sheet](https://docs.amd.com/r/en-US/ds962-u200-u250):
  FPGA, PCIe, DDR, and card specifications.
- [Pengwing thesis landing page](https://escholarship.org/uc/item/31d1f7ns):
  later Cohort-related accelerator concepts and integration limits.

## nOS-V

- [nOS-V paper](https://arxiv.org/abs/2204.10768): system-wide co-execution,
  shared-memory architecture, process-owned pthread execution, task lifecycle,
  and Delegation Ticket Lock scheduler.
- [Current nOS-V user guide](https://pm.bsc.es/ftp/ompss-2/doc/user-guide/nos-v/index.html):
  shared-memory isolation, scheduler ingress configuration, batching,
  cooperative quantum, governors, topology, and affinity configuration.
- [Pinned nOS-V API documentation](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/docs/user/api.md):
  task lifecycle, pause, stackless suspension, and process-owned execution.
- [Pinned nOS-V default configuration](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/nosv.toml):
  process isolation, batching, ingress, quantum, and governor defaults at the
  inspected revision.
- [Pinned nOS-V scheduler implementation](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/src/scheduler/scheduler.c):
  process rotation and task selection.
- [Pinned nOS-V scheduler structures](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/src/include/scheduler/scheduler.h):
  global, process, deadline, yield, CPU, and NUMA ready structures.
- [Pinned nOS-V Delegation Ticket Lock](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/src/include/scheduler/dtlock.h):
  scheduler-request delegation mechanism.
- [Pinned nOS-V ingress implementation](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/src/include/scheduler/mpsc.h):
  bounded sharding, producer serialization, and batch-consumer behavior.
- [Pinned nOS-V worker handoff](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/src/hardware/threads.c):
  blocking the current worker and waking a worker belonging to the selected
  task's process.
- [nOS-V 3.2.0 archive](https://doi.org/10.5281/zenodo.15607011): stable release
  reference and changelog.

## Linux I/O and scheduling

- [`io_uring(7)` manual](https://man7.org/linux/man-pages/man7/io_uring.7.html):
  shared SQ/CQ model, descriptor lifetimes, completion correlation, and
  acquire/release examples.
- [`io_uring_enter(2)` manual](https://man7.org/linux/man-pages/man2/io_uring_enter.2.html):
  submission plus waiting, `IORING_ENTER_GETEVENTS`, polling modes, and errors.
- [`io_uring_prep_poll_add(3)` manual](https://man7.org/linux/man-pages/man3/io_uring_prep_poll_add.3.html):
  asynchronously waiting for readiness on a driver file descriptor.
- [`io_uring_register_eventfd(3)` manual](https://man7.org/linux/man-pages/man3/io_uring_register_eventfd.3.html):
  io_uring-to-eventfd completion notification direction.
- [`io_uring_prep_uring_cmd(3)` manual](https://man7.org/linux/man-pages/man3/io_uring_prep_uring_cmd.3.html):
  modern driver-defined asynchronous commands.
- [liburing repository](https://github.com/axboe/liburing): reference helper
  implementation, tests, and current UAPI use.
- [Linux sched_ext documentation](https://docs.kernel.org/scheduler/sched-ext.html):
  BPF scheduler class, dispatch queues, CPU selection, watchdog fallback,
  requirements, and explicit ABI instability.
- [Linux completions documentation](https://docs.kernel.org/scheduler/completion.html):
  kernel wait/wakeup primitive baseline.
- [Linux circular-buffer memory-ordering documentation](https://docs.kernel.org/core-api/circular-buffers.html):
  producer/consumer publication and index ordering.
- [Linux memory-barrier documentation](https://docs.kernel.org/core-api/wrappers/memory-barriers.html):
  CPU, compiler, MMIO, and device-ordering distinctions.
- [Linux DMA API HOWTO](https://docs.kernel.org/core-api/dma-api-howto.html):
  device addresses, mapping lifetime, coherent versus streaming memory, and
  synchronization requirements.
- [Linux generic IRQ documentation](https://docs.kernel.org/core-api/genericirq.html):
  interrupt descriptor, threaded handling, masking, and acknowledgement
  vocabulary.

## Rust and kernel

- [Linux Rust general information](https://docs.kernel.org/rust/general-information.html):
  initial mainline integration in Linux 6.1 and the subsystem's scope.
- [`Future` trait](https://doc.rust-lang.org/core/future/trait.Future.html):
  pin/poll contract and pending/ready behavior.
- [`core::task`](https://doc.rust-lang.org/core/task/index.html): context, poll,
  waker, and raw-waker primitives available without `std`.
- [Linux Rust architecture support](https://docs.kernel.org/rust/arch-support.html):
  current maintained RV64/LLVM constraint.
- [Linux Rust quick start](https://docs.kernel.org/rust/quick-start.html): kernel
  Rust, LLVM, bindgen, and tool version requirements.
- [Generated kernel Rust API](https://rust.docs.kernel.org/next/): current
  available wrappers, to be compared with the chosen kernel revision.
- [Linux Rust testing](https://docs.kernel.org/rust/testing.html): KUnit,
  `rusttest`, and kselftest mechanisms.

## Licensing sources

- [Pinned nOS-V GPLv3 license](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/COPYING).
- [Cohort engine BSD-3-Clause license](https://github.com/cohort-project/cohort-soc/blob/4ab8160d06ce243b0ef9dcdf49e984bf3441cb3d/piton/design/chip/tile/cohort/LICENSE).
- [OpenPiton OpenSPARC T1 GPLv2 notice](https://github.com/PrincetonUniversity/openpiton/blob/openpiton/GPLv2_License_OpenSPARCT1.txt).
- [OpenPiton third-party notices](https://github.com/PrincetonUniversity/openpiton/blob/openpiton/THIRDPARTYLICENSEREADME.txt).

Before source or binary redistribution, inspect every pinned submodule and
generated vendor artifact; this register is not legal advice or a complete
license inventory.
