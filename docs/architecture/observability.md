# Observability

## Goal

The system spans process-local executors, a global broker, the Linux scheduler,
a device driver, coherent queues, RTL, and interrupts. A hang can originate in
any of them. Observability must reconstruct causal transitions across layers
without synchronous printing in hot paths.

The same semantic event names are emitted by the deterministic simulator, host
runtime, kernel adapter, and FPGA instrumentation. Each backend may store fewer
fields or sample events, but it does not rename a completion into an interrupt
or a core grant into a task dispatch.

## Identity hierarchy

Every record begins with schema version, event kind, record size, source clock
domain, source CPU/agent, per-source sequence, timestamp, and trace-run ID. It
then carries relevant generational identifiers:

- process instance;
- worker;
- task;
- core lease and epoch;
- device/context/queue epoch;
- operation/request;
- buffer or allocation handle;
- service and accelerator instance;
- interrupt cause and occurrence sequence.

Generations are recorded because index reuse is normal. A viewer that groups by
index alone could attribute a delayed completion to the wrong task and hide the
very bug being investigated.

## Clock domains

Host monotonic time, RISC-V cycle/time counters, device cycles, and simulator
logical time are different clocks. Records identify their clock. Calibration
events sample two observable clocks around a handshake so offline tools can
estimate an affine mapping and uncertainty.

Reports do not subtract raw timestamps from unrelated domains. End-to-end
latency is measured at one domain when possible, such as user submission to
user completion. Hardware-only pipeline latency uses device cycles. Correlated
traces state calibration error.

## Task events

The executor emits task create, spawn, ready transition, ready enqueue, dequeue,
poll begin, poll ready, poll pending, wake request, wake coalesced, cancel
request, terminal winner, join wake, destroy, and stale wake rejected.

Poll begin/end events carry a nesting-free poll sequence and duration. An
over-budget poll emits a separate violation with the configured cooperative
budget. The trace must distinguish a task that was runnable but not scheduled
from a task legitimately waiting on an operation.

## Scheduler events

The runtime/broker emits process registration/exit, demand-class update,
ingress overflow/rescan, policy decision begin/end, candidate rejection reason,
lease grant, grant acknowledge, revoke, release, expiry, lost/stalled lease,
core online/offline, weight/affinity change, and broker epoch change.

Service accounting records observed CPU time charged to a process class. A
policy configuration hash appears at run start and whenever mutable policy
parameters change.

## Queue and operation events

The transport emits context create/destroy and queue enable/disable for each
named boundary. Events distinguish local staging, copied-batch or optional
user-submission admission, hardware-SQ publish/device accept, hardware-CQ
publish/driver drain, and user-delivery publish/runtime drain. They also cover
request slot reserve, service begin/end where visible, operation wake, capacity
wait/wake, invalid descriptor, stale generation, queue full, completion
pressure, and reset epoch. A generic “completion drain” without a queue-role
field is not sufficient evidence that the one-consumer rule held.

Hot-path per-element tracing can be sampled or disabled during throughput
benchmarks, but aggregate counters remain. A targeted trace mode filters one
context/request range to debug ordering without flooding a 100 MHz soft core.

## Interrupt and idle events

The trusted layer emits notification arm, unmask, final recheck, sleep entry,
wake return, interrupt entry, cause bits, mask, acknowledge, deferred drain
scheduled, drain batch count, work remains, unmask, spurious interrupt, and
diagnostic timeout recheck.

These events make the lost-wakeup protocol auditable. A hang report should show
whether the ring was nonempty, notification was armed, cause remained asserted,
and a worker was available.

Page fault and completion are distinct causes even if one PLIC line multiplexes
them. Fault events carry access type and a privacy-safe address representation;
normal user-visible traces should avoid leaking another process's addresses.

## Counters

Every context or service exposes monotonically increasing counters for requests
offered, rejected before driver admission, driver-admitted, hardware-SQ
published, device-accepted, hardware-completed, driver-terminalized,
user-delivered, cancelled, reset-failed, and orphaned. It also reports stale
completions, queue-full observations, maximum occupancy, bytes moved,
interrupts, completions per interrupt, faults, TLB invalidations, resets, and
trace records dropped. No counter is named merely `accepted`; admission and
device acceptance are separate conservation boundaries.

The scheduler exposes decisions, grants, handoffs, extensions, affinity
fallbacks, strict-affinity rejections, overruns, idle intervals, and time in
each lease state. The runtime exposes polls, pending/ready returns, wakes,
coalesced wakes, blocking-pool tasks, and park/unpark counts.

Counter snapshots include an epoch so reset cannot look like counter wrap.

## Storage

Host and user runtimes use per-worker fixed-size binary ring buffers. Writers
do not allocate or block in hot paths. A collector drains them and records drop
counts. Kernel tracing uses the platform's established trace mechanism or a
bounded driver buffer rather than a private unbounded log.

The FPGA initially exposes small counters and a triggerable event FIFO. A logic
analyzer is used for narrow cycle-level investigations, not as the only source
of reproducible results. UART prints are limited to boot, fatal error, and
explicit low-rate debug modes.

Every exported trace includes build commit, dirty-state marker, ABI/service
versions, platform and bitstream hash, kernel build ID, policy config, workload
seed, and trace-drop statistics.

## Deterministic replay

The scheduler and service models accept a stream of commands with logical
timestamps. A real trace can be normalized into those commands, preserving
ordering and generational IDs while replacing non-deterministic wall time with
recorded deltas. Replay checks that the model reaches equivalent decisions or
identifies the first divergence.

Replay is not expected to reproduce Linux's exact scheduling interleaving. It
reproduces the `fsys` policy inputs and validates that policy/state-machine
behavior was consistent with them.

## Failure snapshots

On timeout or invariant failure, tooling captures:

- recent per-source events;
- current process demand and task-state summaries;
- core lease records and epochs;
- queue head/tail/epoch and bounded descriptor metadata;
- operation table states;
- interrupt status/mask and device reset state;
- relevant driver/kernel warnings;
- and trace-drop counts.

The snapshot redacts user payloads and raw addresses by default. A controlled
debug mode can include them for a single authorized context.

## Overhead control

Trace modes are `off`, `counters`, `sampled`, `targeted`, and `full`. Benchmark
reports state the mode. At least one run compares counters-only with tracing
off to measure instrumentation cost. If event loss occurs, latency distributions
derived from the incomplete events are not reported as complete data.

Compiler optimization must not remove required counters or introduce device
ordering through logging side effects. Correctness fences exist independently
of instrumentation.

## Analysis outputs

The first analysis tools produce textual summaries and machine-readable tables,
not architecture drawings. They report:

- time from task ready to first poll;
- poll duration and overrun distribution;
- operation submit-to-driver-admission, admission-to-hardware-publication,
  publication-to-device-acceptance, device-acceptance-to-hardware-completion,
  hardware-completion-to-driver-terminalization, user-delivery-to-drain, and
  drain-to-next-poll latency;
- core handoff components;
- runnable wait by process and class;
- CPU utilization divided into useful poll, runtime, broker, kernel,
  interrupt, blocked, and idle time;
- queue occupancy and backpressure duration;
- service throughput/error/reset outcomes;
- fairness and starvation bounds;
- and mismatches between expected and observed terminal counts.

Every summary links back to the raw run manifest and can be regenerated.
