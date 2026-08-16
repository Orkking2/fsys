# Risk register

## Purpose and scoring

The risk register is used to spend early effort on uncertainties capable of
invalidating the design. It is not a list of generic cautions. Each risk has a
trigger, consequence, retirement experiment, and fallback.

Probability and impact are recorded qualitatively as low, medium, high, or
unknown. “Unknown” is intentionally worse than “medium” during planning because
it means the team has not yet collected the evidence needed to estimate it.

## R1: the physical target is not the assumed board

Probability is unknown and impact is high. Public Cohort evidence covers both
Genesys 2 and Alveo U200 paths. They differ in FPGA family, memory, host
attachment, programming, payload loading, and available resources.

The trigger is any board-specific constant, dependency, or schedule estimate
being proposed without a photographed/inventoried target. Retire the risk by
completing phase-zero physical inventory and ten consecutive cold boots. The
fallback is to keep all development in portable host models and parameterized
platform files until access is available.

## R2: `.bin` means a different artifact to different participants

Probability is high and impact is high. A Vivado `.bit`, an OpenSBI/Linux
`fw_payload.bin`, an ELF, a flat kernel image, and an Alveo loadable image are
not interchangeable.

The trigger is a deliverable described only by file suffix. Retire the risk by
agreeing on an artifact manifest listing producer, consumer, format, load
method, hash, and success test for each output. The fallback is to deliver a
bundle containing separately named hardware and software artifacts plus the
manifest.

## R3: the public Cohort build is not reproducible

Probability is medium to high and impact is high. The public README references
a private SDK branch, old or specific Vivado IP, and a research source tree.

The trigger is a missing repository, tool license, submodule, generated IP, or
unreproducible rootfs. Retire the risk before adding `fsys` changes by building
upstream from pinned source. The fallback is to port the public gateware to a
public OpenSBI/Linux/Buildroot path and treat that port as a separate milestone.
An opaque inherited payload can support temporary hardware discovery but not a
reproducible final result.

## R4: Linux version choices conflict

Probability is high and impact is high. Cohort research branches may be based
on Linux 5.6 or 6.2, while current Rust-for-Linux and `sched_ext` capabilities
are found in much newer kernels. Porting the Cohort driver, device tree, MMU
notifier behavior, and board support forward can be substantial.

The trigger is a design requiring both an old Cohort patch and a new kernel API
without a compile/boot experiment. Retire it with three small builds: boot the
known-good branch, inventory the exact APIs needed, and boot the newest
plausible kernel before porting the driver. Fallbacks are a C driver on the
known-good kernel, user-space policy without `sched_ext`, or maintaining two
explicit experimental kernels rather than a hybrid branch.

## R5: “kernel polls user futures” is unsound

Probability is certain if implemented literally and impact is critical. Rust
futures contain address-space-local state, vtables, wakers, and references. A
kernel cannot safely invoke an arbitrary future in another process or after
that process exits.

The trigger is a global queue entry containing a raw future pointer or user
callback. Retire the risk architecturally by using opaque runnable tickets and
process-owned executors. There is no fallback that preserves literal
cross-process polling; shared-memory task bytecode or a stable request ABI would
be a different programming model and must be designed as such.

## R6: cooperative work can starve the system

Probability is high and impact is high once more than one trust domain exists.
A task that never yields can hold a worker indefinitely. If each worker is
pinned to a granted core and the custom kernel lacks timer preemption, other
processes and completion work can starve.

The trigger is a fairness claim based only on a voluntary quantum. Retire it by
measuring poll duration, adding watchdog traces, reserving completion capacity,
and implementing timer-level preemption or restricting the prototype to trusted
tasks. The fallback is normal Linux preemption with cooperative scheduling only
inside each process.

## R7: the central scheduler becomes a bottleneck

Probability is medium and impact is medium to high. A literal lock-protected
global queue can serialize submission and core selection; moving the lock into
the kernel does not remove contention.

The trigger is policy service time approaching task duration or ingress queues
remaining non-empty while cores idle. Retire it first in simulation and host
benchmarks by comparing a mutex queue, sharded SPSC ingress with batch draining,
a delegated policy owner, and local fast paths. The fallback is hierarchical
scheduling: global core budgets plus process-local ready selection.

## R8: pthread/core handoff costs more than reclaimed work

Probability is medium and workload-dependent; impact is high to the research
claim. Affinity changes, waking a different process, TLB/cache disruption, and
scheduler transitions can exceed the idle interval being recovered.

The trigger is short tasks or frequent cross-process grants. Retire it with a
microbenchmark that decomposes decision, wake, affinity, first-instruction, and
cache-rewarming time. Fallbacks include longer quanta, batching, keeping a
process on a core while it has work, and static partitions for workloads below
the break-even duration.

## R9: queue memory ordering differs between host, RISC-V, and RTL

Probability is medium and impact is critical. Tests on a strongly ordered host
can pass despite a missing acquire/release edge. `volatile` MMIO alone does not
publish normal memory. A non-coherent device path additionally needs cache
maintenance.

The trigger is an ABI description using “atomic” or “volatile” without naming
the synchronizes-with relation and cache domain, or a non-coherent sequence
that synchronizes descriptors but not the head/tail control lines themselves.
Retire it with a formal publication rule, negative tests for missing control
clean/invalidate, reduced-width model checking, RISC-V stress tests, and RTL
assertions. The fallback is a more conservative transport with explicit
doorbells, fences, and registered uncached/coherent memory until optimization
is justified.

## R10: a lost-wakeup race hangs the idle path

Probability is medium and impact is critical. A completion can arrive after a
worker checks the ring but before it sleeps; an edge-triggered interrupt may not
repeat because the ring remains non-empty.

The trigger is a check-then-block sequence without notification arming and a
second check, or a claim that sticky status alone can wake a CPU after a
permanently lost edge. Retire it with the protocol in
[`../specs/interrupt-and-idle.md`](../specs/interrupt-and-idle.md), deterministic
race injection at every step, and a hardware contract that supplies a level or
retrigger when a pending cause is armed/unmasked. A permanent-delivery-failure
test must preserve state and fail by watchdog. Timeout-based recheck is for
diagnosis, not the final correctness mechanism.

## R11: interrupt storms or completion starvation

Probability is medium and impact is high. One interrupt per request can
dominate small operations, while unbounded draining in interrupt context can
starve other work. Excessive coalescing can damage tail latency.

The trigger is sustained IRQ rate near request throughput, a long top half, or
completion backlog that grows under load. Retire it with mask/ack tests,
interrupt moderation, bounded deferred drains, and adaptive poll/interrupt
experiments. The fallback is a fixed conservative batch and explicit overload
backpressure.

## R12: queue or request ID reuse accepts stale completion

Probability is medium and impact is critical during reset/cancellation. A late
completion can arrive after a slot or queue has been reused for a new request.

The trigger is identity based only on an array index. Retire it with generation
and device/queue epoch fields, reset barriers, late-completion injection, and
wrap tests. The fallback is to quarantine identifiers for an entire device
epoch, at a capacity cost.

## R13: KVS variable-size data complicates the hardware ABI

Probability is high and impact is medium. Inlining arbitrary keys or values
makes descriptors huge; raw pointers create lifetime, translation, and
isolation problems; fixed hardware limits may disagree with software behavior.

The trigger is a descriptor containing a native pointer or undocumented size
limit. Retire it with registered-buffer handles and explicit maximums in
capability negotiation. Begin with fixed-size BRAM KVS subsets. The fallback is
a software KVS service using the same transport while hardware accelerates only
a well-defined hash or lookup stage.

## R14: hardware `malloc` exposes invalid address semantics

Probability is high and impact is critical. An allocator cannot safely return
one process's useful virtual address unless it participates correctly in that
process's page tables, TLB invalidation, ownership, and teardown. Cohort's MMU
is relevant but not proof that a new allocator has those semantics.

The trigger is an `alloc` completion containing a dereferenceable address with
no mapping contract. Retire it by returning a region handle, offset, length,
alignment, generation, and owner, with trusted software performing mappings.
The fallback is to accelerate allocation-policy metadata only or keep the
allocator in software.

## R15: process exit leaks pinned memory or device work

Probability is medium and impact is critical for repeated use. Registered
buffers, MMU notifiers, interrupts, queue mappings, and requests can outlive the
submitting thread unless teardown is explicit.

The trigger is a cleanup path that assumes orderly `unregister`. Retire it with
per-open ownership, reference counting, release callbacks, kill-at-every-state
tests, and reset escalation. The fallback is coarse device reset on process
death, with all affected processes receiving a defined failure.

## R16: FPGA resource or timing limits invalidate the planned topology

Probability is unknown and impact is high. The paper's U200 has far more logic
and memory than a Genesys 2. A multi-core, multi-Cohort, KVS, allocator, and
debug configuration may not fit or meet timing.

The trigger is planning tile counts from the paper for a smaller board. Retire
it by synthesizing the unmodified baseline, recording slack/utilization by
resource, and adding one endpoint at a time. The fallback is fewer cores or
accelerators, serialized service instances, smaller buffers, or moving a
service back to software.

## R17: simulation passes but integrated gateware fails

Probability is medium and impact is high. Unit-level RTL may omit clock-domain,
reset, cache, interconnect, or generated-IP behavior.

The trigger is treating a module testbench as full-system proof. Retire it with
layered tests: pure model, RTL unit, bus-functional integration, full SoC
simulation, post-synthesis checks, and physical stress. The fallback is an
MMIO scratch/echo peripheral that validates one integration boundary at a time.

## R18: observability changes behavior or is insufficient

Probability is medium and impact is medium. UART logging in a hot path can
dominate a 100 MHz soft core; too little tracing makes races unexplainable.

The trigger is performance data gathered with synchronous prints or failures
that lack correlated task/request IDs. Retire it with fixed-size binary trace
records, per-core buffers, sampling controls, drop counters, and comparisons
with tracing disabled. The fallback is hardware counters plus targeted trigger
captures for constrained runs.

## R19: benchmark conclusions overfit the FPGA

Probability is high and impact is high to scientific validity. A small number
of slow soft cores, a specific cache, or single memory domain can favor a policy
that does not generalize.

The trigger is a universal claim based on one configuration. Retire it by
stating platform scope, using parameterized simulation and host comparisons,
reporting negative results, and measuring sensitivity across task sizes, queue
depths, and service times. The fallback is to frame results as a case study and
publish the model so others can test different topologies.

## R20: project scope expands into a full OS before producing evidence

Probability is high and impact is high. Implementing processes, pthreads,
virtual memory, drivers, `io_uring` analogues, and a scheduler in a custom Rust
kernel can consume the project before a single Cohort queue is exercised.

The trigger is making the research-kernel branch a prerequisite for host or
Linux accelerator tests. Retire it with the phase gates and shared portable
crates. The fallback is Linux-first execution with a custom-kernel branch that
must meet its own boot and isolation gates before convergence.

## R21: driver and runtime both consume the hardware completion queue

Probability is medium if the word “completion” is used without naming a queue;
impact is critical. Two consumers can race the hardware head, lose or duplicate
a result, release a slot before validation, and disagree about buffer lifetime.

The trigger is any path saying both deferred kernel work and a user reactor
“drain the completion ring” without distinguishing objects. Retire it through
the driver UAPI contract: the device produces the hardware CQ, the trusted
driver alone consumes it, the driver terminalizes the operation, and then it
publishes a sanitized record to a distinct per-open user-delivery queue whose
sole consumer is the runtime. Owner-tagged traces and mapping permissions test
the boundary. A trusted direct-mapping experiment requires a new ADR; it is not
an undocumented fallback.

## R22: copied source or combined artifacts have incompatible obligations

Probability is medium and impact is high for redistribution. `fsys` is MIT,
nOS-V is GPLv3, Cohort engine code is BSD-3-Clause, the larger OpenPiton tree
contains mixed and third-party terms, Linux is GPL, and Vivado/generated IP has
vendor conditions. An overall repository label does not override a component's
license.

The trigger is copying scheduler/RTL code, adding a submodule, linking a
runtime, or distributing a bitstream/payload without a component-level review.
Retire the risk with a pinned source/materials inventory, license and notice
scan, clean-room boundary where needed, and review of the exact distributed
bundle. The fallback is to keep comparison implementations external, rederive
the behavior from public specifications, and distribute build instructions and
patches only where their terms permit. This register is an engineering control,
not legal advice.

## Review cadence

Review this register at every phase gate, after any board or kernel change, and
before publishing benchmark claims. Close a risk only by linking the experiment
or decision that retired it. If a fallback is selected, record that as an
architecture decision rather than deleting the original risk.
