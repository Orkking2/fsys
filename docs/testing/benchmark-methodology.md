# Benchmark methodology

## Purpose and status

This document defines how `fsys` performance, efficiency, fairness, and
resource claims are formed. It is a methodology, not a source of phase status.
The authoritative implementation status remains in
[`../plan/02-roadmap.md`](../plan/02-roadmap.md), and the physical platform is
not assumed until the qualification evidence required by
[`../plan/01-platform-qualification.md`](../plan/01-platform-qualification.md)
exists.

The project spans a process-local Rust executor, Linux scheduling, an optional
global broker, a driver, shared-memory command and completion queues, interrupt
delivery, and FPGA logic. A benchmark that observes only application elapsed
time can identify a useful end-to-end result, but it cannot explain which
layer caused that result. Conversely, an RTL cycle count does not establish
application latency. The methodology therefore requires both end-to-end
measurements and a bounded set of cross-layer measurements whose clocks,
instrumentation cost, and uncertainty are recorded.

The primary comparison unit is a completed, semantically correct operation.
Offered, driver-admitted, device-accepted, rejected, timed-out, cancelled,
reset-failed, and successfully completed operations are counted separately. An
unqualified `accepted` counter is forbidden because driver admission and device
acceptance occur at different layers and times. Throughput that silently
excludes errors or latency that excludes inconvenient completions is not a
valid result.

This document is prose-first and contains no architectural diagrams. Results
may use machine-readable tables and, when useful, plots generated from the raw
data, but every reported conclusion must also be stated in text with its
comparison, uncertainty, and scope.

## Experimental claims

Every benchmark campaign starts with a written claim or question. It identifies
the independent variables, the response metrics, the workloads to which the
claim applies, and a result that would contradict the hypothesis. Running a
large factor sweep first and choosing a story afterward is exploratory work;
it may motivate a registered experiment, but it is not confirmatory evidence.

The documentation vocabulary applies here:

- A **verified fact** is supported by the run manifest and preserved evidence.
- A **provisional decision** is a design choice made from the available
  evidence and includes a revisit condition.
- A **hypothesis** predicts a measurable result before the relevant run.
- An **open question** has a concrete experiment or access requirement.

Performance statements must name their scope. “Interrupts reduce CPU use at
low request rate on platform X with policy Y” is a scoped claim. “Interrupts
are faster” is not. “The broker improves fairness under oversubscription” must
say how fairness and oversubscription are defined, which static policy is the
baseline, and what throughput loss is acceptable.

## Initial hypothesis register

These hypotheses define useful early campaigns. They are not presumed true,
and individual campaigns may refine or split them before collecting data.

### H1: queue transport amortizes control overhead

For operations supported by both paths, a shared-memory submission/completion
ring with batching is expected to provide greater sustained throughput than a
genuine per-operation MMIO command path. The expected tradeoff is that batching
can increase low-load and tail latency. This hypothesis is falsified if the
ring does not improve correct-operation throughput at any realistic concurrency
or if its latency cost exceeds the campaign's stated service objective.

This comparison exists only when the hardware exposes a real MMIO operation
with equivalent semantics. Cohort's ordinary MMIO registers are principally a
configuration path, so repeated writes to an unrelated configuration register
must not be invented and labeled an MMIO service baseline.

### H2: polling minimizes an active system's wake latency at an energy cost

Busy polling is expected to minimize completion-detection latency when work is
continuous, while consuming an entire polling CPU or hart and increasing
energy per operation at low offered load. Interrupt-driven blocking is expected
to reduce idle CPU and system energy, with added interrupt, deferred-handler,
and scheduling latency. Hybrid spin-then-sleep is expected to occupy an
intermediate region. The crossover rate and spin duration are measurements,
not constants copied from another runtime.

### H3: interrupt notification remains correct under coalescing

Increasing the completions-per-interrupt batch is expected to lower interrupt
overhead and improve saturation throughput until queue pressure, service time,
or tail latency dominates. The correctness null is stronger than the
performance hypothesis: no coalescing threshold may lose a wake, strand a
completion, or overwrite a full completion queue. The race tests in
[`../specs/interrupt-and-idle.md`](../specs/interrupt-and-idle.md) run before a
coalescing performance result is admissible.

### H4: `io_uring` integration changes software overhead, not accelerator work

Given the same pollable driver context and hardware queue, `IORING_OP_POLL_ADD`
may reduce syscall and reactor integration overhead relative to a blocking
`poll`/read loop. It is not expected to change accelerator service time. A
result that attributes device-cycle changes to this user notification choice
requires an additional explanation, such as changed batching or queue
occupancy.

### H5: direct `uring_cmd` can remove an extra readiness/drain step

On a selected modern kernel with a real driver `.uring_cmd` implementation,
one command-to-one-CQE integration may reduce submission and completion
software overhead relative to poll readiness followed by a separate ring
drain. This hypothesis is not tested on a legacy Cohort Linux 5.6 tree:
`IORING_OP_URING_CMD` was introduced in Linux 5.19. An emulation using an
unrelated opcode is not reported as `uring_cmd`.

### H6: a global broker improves utilization under uneven demand

When processes have bursty or imbalanced demand, a broker that can reassign
eligible cores and accelerator capacity is expected to increase aggregate
correct-operation throughput or reduce idle capacity relative to static
partitioning. The comparison must preserve per-process weights, strict
affinities, and accelerator capacity. A broker that improves aggregate
throughput by starving a process fails the fairness part of the hypothesis.

### H7: static partitioning remains competitive under stable balanced demand

When demand is stable and already balanced, static core and accelerator-queue
assignment is expected to avoid broker decisions and handoff costs. This is an
important counter-hypothesis to H6: the global mechanism is not assumed to win
every workload.

### H8: bounded cooperative polls preserve tail latency

With the same Linux thread placement, limiting future polls to small,
nonblocking steps and moving blocking callbacks to a separate pool is expected
to reduce runnable-wait and completion-to-resume tails relative to allowing a
blocking callback on the cooperative worker. The campaign records poll-duration
violations; a runaway callback is not hidden as device latency.

### H9: process ownership and isolation have measurable costs

Per-process validation, request routing, quotas, and worker handoffs are
expected to cost more than a trusted single-process path. They are also
expected to bound noisy-neighbor slowdown and prevent one process from
exhausting every request slot. Both cost and benefit must be measured; a
single-process peak-throughput benchmark cannot justify a multi-process
scheduler.

### H10: accelerator service dominates only above a measurable payload size

For null, echo, and small fixed requests, queue publication, notification, and
scheduling are expected to dominate. As useful computation or payload grows,
accelerator and memory service are expected to dominate. The crossover is
reported for each platform and clock configuration rather than generalized.

### H11: scheduler-policy experiments belong after transport correctness

Changing CFS affinity, broker policy, or `sched_ext` may alter thread placement
and runnable delay, but it cannot repair a lost completion notification or a
broken ring. Policy measurements are admissible only after the same workload
passes queue, wakeup, reset, and teardown conformance tests.

### H12: simulation predicts semantics before it predicts time

The Rust reference model and RTL simulation are expected to predict operation
results, ordering, backpressure, and error behavior. Simulator wall-clock time
is not expected to predict FPGA throughput or latency. Cycle-level simulation
may be compared with FPGA cycles only after clocking, memory timing, cache
behavior, and modeled peripherals have been validated.

## Unit of work and correctness envelope

Every workload defines one logical operation independently of its transport.
For echo it may be one request descriptor and a fixed number of payload bytes.
For KVS it is one specified get or store with a defined key, value, and status.
For allocator experiments it is an allocation or free of an opaque capability,
not the production of a raw pointer. A batching optimization does not redefine
eight operations as one operation merely to improve the reported count.

Before timing begins, the harness verifies response identity, status, payload,
and allowed ordering against the service specification. During a run it uses a
sampling or full-check policy declared in the manifest. After the run it
reconciles submitted requests with driver admissions, device acceptances,
rejections, cancellations, reset failures, timeouts, and completed terminal
outcomes. A mismatch invalidates the performance result and produces a failure
artifact.

Correctness checks must not introduce ordering on which the implementation
accidentally relies. Diagnostic logging, checksums, or trace reads cannot serve
as undocumented queue fences. At least one stress configuration runs with
minimal tracing and the same explicit synchronization contract.

## Baseline definitions

Baselines are named by both transport and scheduling policy. For example,
“hardware ring, busy poll, static partition” and “hardware ring, interrupt plus
pollable fd, global broker” are different configurations. A report must not
change transport, batching, queue depth, and policy together and attribute the
result to only one of them.

### Software service baselines

The direct software-service baseline executes the same service semantics in
the measured process without the FPGA transport. It estimates useful software
service cost and is not described as an accelerator comparison by itself.

The software-queue baseline routes requests through the same portable SPSC
ABI and completion path but uses a software service worker. It isolates queue,
executor, broker, and wakeup overhead from FPGA service. Where possible it uses
the same queue depth, descriptor size, batch policy, validation, request IDs,
and error behavior as the hardware path.

The deterministic reference model is a correctness oracle, not automatically
a performance baseline. If it performs extra checking, allocation, or logging,
that behavior is recorded and its timings are not compared with optimized
service code without qualification.

### Direct MMIO baseline

A direct-MMIO baseline is included only when the device implements a genuine
per-operation MMIO command/status interface for the same service and payload.
The report states how payload bytes move, whether MMIO accesses are posted,
which barriers are used, how completion is detected, and whether only one
request can be outstanding.

If the platform exposes MMIO only for configuration and doorbells, this
baseline is marked “not applicable.” A synthetic register loop or a null write
is useful for characterizing bus latency but must be labeled a microbenchmark,
not a service baseline.

### Hardware ring with busy polling

The busy-poll baseline sends commands through the same copied-batch admission
and trusted dispatcher path as the interrupt configuration. A driver polling
worker, as the sole hardware-CQ consumer, continuously examines and drains
authoritative hardware completion state; the runtime consumes the resulting
per-open user-delivery records. It never depends on a device interrupt. The run
records the polling core, iterations or reads per completion, CPU utilization,
occupancy of every queue, and system power. This path is both a performance
baseline and a diagnostic path when notification hardware is new.

A later trusted single-process direct-mapping mode is a separate baseline. It
must not be substituted here because collapsing the driver queues changes both
security semantics and the number of transport stages.

### Hardware ring with interrupt and blocking poll

The interrupt-plus-pollable-fd baseline uses the driver's completion interrupt,
deferred hardware-CQ drain, per-open user-delivery queue, wait queue, and file
`poll` implementation. A user reactor blocks using `poll`, `ppoll`, or the
project's selected equivalent, wakes on readiness, and drains all visible
user-delivery records within a stated fairness budget. It never advances the
hardware CQ head. It must not read one result per interrupt unless that is the
service's explicit protocol.

This baseline is distinct from `io_uring` poll because it identifies the cost
of the hardware interrupt and pollable driver interface before adding an
`io_uring` reactor.

### Hardware ring with `io_uring` poll

The `io_uring` poll baseline submits `IORING_OP_POLL_ADD` for the same pollable
context and drains the same per-open user-delivery queue as the blocking-poll
baseline after a readiness CQE. The hardware CQ remains driver-owned. The
manifest records whether polling is one-shot or multishot, how it is rearmed,
ring SQ/CQ sizes, registered resources, and whether submissions are batched.

`IORING_SETUP_SQPOLL` and `IORING_SETUP_IOPOLL` are separate factors and are off
for the primary interrupt-driven comparison. SQPOLL polls submissions rather
than FPGA completions. IOPOLL is a device-specific busy-completion mode and is
not presumed applicable to this driver.

### Direct `uring_cmd` baseline

This baseline is available only on a pinned modern kernel that supports
`IORING_OP_URING_CMD` and only after the accelerator driver implements its real
asynchronous command lifecycle. The report records the kernel commit, liburing
version, supported command features, buffer mapping strategy, cancellation
behavior, and completion API.

It is never shown in a graph or table for a legacy kernel as a zero, because
zero would imply measured failure. It is shown as unavailable with the reason.
Comparisons across different kernels require a separate kernel-version control
experiment because kernel, driver, scheduler, and `io_uring` changes otherwise
confound the result.

### Static partition scheduling baseline

Static partitioning assigns each process a fixed worker/core set and a fixed
accelerator context or queue share for the duration of the timed interval. The
mapping, CPU affinity, IRQ affinity, and treatment of unused capacity are
recorded. Static partitioning must not secretly donate idle resources; if a
work-conserving variant is desired, it is named separately.

This baseline is run under balanced demand and deliberately skewed demand. It
establishes the cost avoided by not making broker decisions as well as the
capacity lost when a fixed owner becomes idle.

### Global broker scheduling baseline

The broker baseline starts from the same worker pool, CPU set, accelerator
capacity, process weights, and workload. It records every grant, handoff,
affinity fallback, rejection, expiry, and policy decision cost. The comparison
does not give the broker additional cores or a deeper hardware queue.

Broker fairness is evaluated on normalized service according to configured
weights, not merely aggregate throughput. Strict affinity is never silently
weakened for a favorable result; preferred-affinity fallback is counted.

### `sched_ext` baseline, later only

`sched_ext` may later control placement of Linux executor pthreads. It does not
schedule Rust future state and is not a substitute for the process-local
executor or accelerator broker. It is measured only on a kernel revision whose
`sched_ext` configuration, BPF program, watchdog/fallback behavior, and
effective task set are preserved.

The initial scheduler comparisons use ordinary Linux scheduling with explicit
affinity and cpuset controls. A `sched_ext` campaign begins only after the
ordinary baseline is stable and after transport correctness is independent of
policy. Any watchdog fallback or partial interval under another scheduler
invalidates that interval unless fallback itself is the subject of the test.

## Fair-comparison rules

Two configurations are a fair performance comparison only when they perform
the same logical operations and expose material differences explicitly. The
harness fixes or records:

- service implementation and data set;
- operation mix, payload sizes, key distribution, and random seed;
- offered-load model and maximum in-flight count;
- request and completion queue depths;
- batching and interrupt-coalescing policy unless one is the tested factor;
- buffer allocation, registration, copy, pinning, and mapping policy;
- validation and isolation mode;
- number of application, executor, broker, service, and blocking workers;
- CPU affinity, IRQ affinity, cpusets, and background load;
- FPGA image, clock, RTL parameters, memory configuration, and device reset
  state;
- kernel, driver, runtime, compiler, and optimization settings;
- warmup, timed interval, instrumentation mode, and correctness checking;
- and initial service state.

If equivalence is impossible, the report explains the mismatch and narrows the
claim. For example, direct MMIO may permit only one outstanding request while a
ring permits 64. Both results can be useful, but the report separates transport
cost at one outstanding operation from scalability with concurrency.

The same successful-completion definition is used for every baseline. A path
that rejects overload earlier may have lower observed latency because it does
less work; the report therefore includes offered, driver-admitted,
device-accepted, rejected, and completed rates together.

## Workload catalog

### Null and notification workloads

The null service consumes the smallest valid descriptor and produces the
smallest valid completion without copying application payload. It measures the
fixed costs of publication, device acceptance, completion, notification,
drain, wake, and scheduling.

The delayed-null variant waits for a programmable number of device cycles
before completion. It separates fixed software overhead from accelerator
service and makes notification race boundaries reproducible.

The burst-notification variant publishes controlled completion bursts while
varying interrupt threshold and timer. It measures drain batching, CQ pressure,
interrupt rate, and completion tail latency.

### Echo and transfer workloads

Echo copies or transforms a deterministic payload and returns a checksum or
the payload according to the service specification. Payload sizes include the
smallest inline case, descriptor boundary cases, cache-line boundaries, page
boundaries where buffers are supported, and sizes large enough to saturate the
transport.

Separate runs distinguish inline descriptors from registered external buffers
and copy-based from mapped paths. A zero-copy label is used only after every
copy and mapping transition has been accounted for.

### KVS workloads

KVS begins from a recorded prepopulation state and seed. Workloads include:

- 100 percent successful gets;
- get misses;
- 100 percent stores to existing or new keys according to defined semantics;
- read-heavy, balanced, and write-heavy mixes;
- uniform keys;
- skewed or Zipf-like keys with the exact parameter;
- one or more deliberately hot keys;
- capacity-near-full behavior;
- and controlled value sizes.

The harness records hit, miss, insert, replace, capacity, and error counts. It
validates returned values and final state. A warm cache or preloaded table is a
different condition from cold population and is labeled accordingly.

### Allocator-capability workloads

Allocator service benchmarks begin only after opaque handle and ownership
semantics are implemented. They vary requested size, alignment, lifetime,
allocation/free mix, process ownership, pool pressure, and fragmentation
pattern. They include same-size steady churn, power-of-two and non-power-of-two
sizes, bimodal short/long lifetimes, and exhaustion/recovery.

Results distinguish successful allocation latency from rejection or OOM,
include bytes reserved and live, and verify stale generation and double-free
rejection. Raw virtual-pointer allocation is not treated as an equivalent
cross-process service.

### Executor workloads

Executor-only workloads run without a hardware device through deterministic
software events. They include immediately-ready futures, futures that become
ready after one wake, repeated wake coalescing, timers, high fan-in, high
fan-out, and cancellation races. Controlled poll bodies consume calibrated CPU
durations so runnable delay can be measured as task count and poll duration
change.

A separate blocking workload sends declared blocking callbacks to the blocking
pool. An intentionally misbehaving version that blocks a cooperative worker is
a diagnostic comparison, not an acceptable production configuration.

### Mixed I/O and accelerator workloads

The Linux runtime is evaluated with timers, sockets or files, accelerator
requests, broker messages, and shutdown events active together. The mix varies
the fraction and arrival pattern of each source. Reactor drain budgets are
recorded so accelerator bursts cannot hide timer or socket starvation.

### Multi-process and fairness workloads

Balanced workloads give each process identical service demand and weight.
Weighted workloads assign known ratios. Skewed workloads leave some statically
assigned resources idle while another process is saturated. Bursty workloads
alternate active and inactive intervals using a recorded schedule. A late
arrival workload introduces a latency-sensitive process while a throughput
process is already saturating the system.

Noisy-neighbor workloads separately stress CPU polling, submission slots,
completion draining, memory bandwidth, and one accelerator service. This makes
the contested resource identifiable. Process count, worker count, queue
ownership, and core placement are explicit.

### Overload and recovery workloads

Open-loop request generation increases offered load through and beyond the
saturation knee. The harness records queue growth, rejection, timeout, and
latency rather than allowing an unbounded client backlog to disappear outside
the measurement boundary.

Recovery workloads stop or reduce the offered load after overload and measure
time to return to the steady latency region. Separate fault campaigns exercise
reset, process exit, stale completions, translation faults, and lost or
duplicate notification. Fault runs primarily establish correctness and
recovery time; their throughput is not mixed into normal steady-state results.

### Closed-loop and open-loop distinction

Closed-loop clients issue a replacement only after a completion and are useful
for measuring throughput versus concurrency. They self-throttle when latency
rises and therefore do not reveal all overload behavior.

Open-loop clients issue according to a declared deterministic, periodic, or
random arrival process independently of completion. They are required for
service latency under offered load and must timestamp the intended arrival as
well as actual submission. Otherwise client-side delay creates coordinated
omission and makes overloaded tails appear better than they are.

Both modes are reported by name. Concurrency and offered rate are not treated
as interchangeable axes.

## Factor matrix

The factor matrix is a declared set of dimensions, not an obligation to run an
uninterpretable Cartesian product. Each campaign names a primary factor, fixes
the others, and adds selected interaction points where the hypothesis predicts
an interaction.

### Platform and build factors

Platform factors include board and FPGA part, physical board instance,
OpenPiton/CVA6 configuration, core count, cache configuration, memory size and
timing, FPGA clock, core/time-counter clocks, bitstream hash, boot payload,
kernel build, device tree, root filesystem, driver, Rust toolchain, compiler
optimization, and RTL implementation seed. Host-only experiments record the
CPU model, sockets, NUMA topology, SMT state, memory, firmware, operating
system, and power-management configuration.

### Transport factors

Transport factors include software direct call, software queue, genuine MMIO,
hardware ring, queue depth, descriptor size, inline versus external payload,
registered versus transient buffers, copy versus mapped path, maximum in-flight
requests, publication batch, drain batch, hardware context count, and SPSC
queue count.

### Notification and idle factors

Notification factors include busy poll, interrupt plus blocking poll,
`io_uring` poll, modern `uring_cmd`, immediate sleep, hybrid spin duration,
interrupt threshold, interrupt timer, one-shot versus multishot poll where
supported, and reactor drain budget. SQPOLL and IOPOLL are off unless they are
the explicit subject of a compatible experiment.

### Scheduling factors

Scheduling factors include static partition or global broker, process count,
workers per process, CPU set, worker and IRQ affinity, process weights, strict
and preferred affinity, broker quantum or lease duration, handoff threshold,
ingress shard and depth, scheduling batch, blocking-pool size, CFS policy and
nice values, cpuset isolation, and later `sched_ext` program/configuration.

### Workload factors

Workload factors include service, logical operation mix, payload or value size,
key distribution, data-set state, allocation lifetime distribution, closed-loop
concurrency, open-loop offered rate and arrival model, burst schedule, process
demand distribution, run duration, and random seed.

### Measurement factors

Measurement factors include tracing off, counters only, sampled trace, targeted
trace, or full trace; correctness sampling; clock sampling rate; power sampling
rate; histogram resolution; and diagnostic watchdog behavior. A performance
campaign fixes its measurement mode and includes a separate instrumentation-
overhead experiment.

### Canonical campaign slices

The project uses several smaller, interpretable slices:

1. A conformance slice exercises every backend at small depth with exhaustive
   checking and fault injection.
2. A fixed-overhead slice runs null/delayed-null at one outstanding request.
3. A throughput slice varies concurrency and queue depth at sustained load.
4. A latency/load slice varies open-loop offered rate through saturation.
5. A payload slice varies echo or KVS value size.
6. A notification slice varies poll, sleep, hybrid, threshold, timer, and drain
   batch.
7. A scaling slice varies cores, workers, processes, and hardware contexts.
8. A fairness slice varies demand skew and weights under static and broker
   policies.
9. An isolation slice adds one controlled noisy neighbor at a time.
10. An energy slice repeats representative idle, knee, and saturation points.
11. A sensitivity slice varies one implementation parameter around the chosen
    operating point.

When two factors plausibly interact, such as interrupt coalescing and offered
load or broker quantum and poll duration, a small factorial subexperiment is
preferred to independent one-factor sweeps that cannot reveal the interaction.

## Platform control and calibration

### Clock and frequency control

Every run records all relevant nominal and measured frequencies. On a host this
includes CPU governor, turbo/boost state, package power limits, SMT state, and
whether frequency can vary. On the soft SoC it includes the configured core,
uncore/interconnect, device, DDR, and architectural timer frequencies where
distinct. On the FPGA it includes requested clocks, achieved implementation
clocks, timing slack, and any dynamic clock control.

Fixed-frequency experiments are preferred for mechanistic comparisons. If
frequency scaling cannot be disabled, the harness samples effective frequency
and reports its variation. A cycle count is not converted to seconds using a
nominal clock until the relationship has been verified. In particular, the
RISC-V `cycle` and `time` counters may have different rates and platform
semantics.

Before a campaign, a calibration workload measures timer resolution, timer
read overhead, empty trace-event overhead, empty syscall or ring-operation
overhead where relevant, and the stability of the clocks over the intended run
length. Counter wrap widths and maximum safe interval are recorded.

### Environmental control

The harness records ambient or board temperature when available, thermal
steady state, cooling configuration, other logged-in users, background daemons
that cannot be disabled, and unexpected interrupts. Host runs use a declared
CPU set and IRQ placement. Board runs declare whether UART, JTAG, network, or
logic-analyzer activity is present.

Run order is randomized or blocked to prevent all A configurations from being
measured cold and all B configurations hot. For long FPGA campaigns, a known
reference point is repeated periodically. Drift in that reference creates a
new experimental block rather than being averaged away.

### Initial state

The initial queue epoch, device reset state, KVS population, allocator pool,
page mappings, buffer registration, filesystem cache state, and runtime worker
state are declared. Cold-start and steady-state results are separate. A cold
run includes initialization in its measured interval only when application
startup is the stated workload.

## Clock domains and calibration

Host user time, kernel time, RISC-V architectural counters, FPGA cycles, and
simulator logical time are separate domains. Every timestamp record includes a
clock-domain identifier. Raw values from different domains are never directly
subtracted.

End-to-end user submission-to-user observation is measured in one user-visible
monotonic domain whenever possible. Kernel intervals use one configured kernel
trace clock. Device service uses device cycles. Simulator latency uses logical
cycles rather than simulator wall time.

When cross-domain decomposition is required, the harness performs repeated
calibration handshakes. One side samples its clock immediately before and after
a request whose peer records its own clock. The midpoint gives an offset
estimate and the enclosing interval bounds uncertainty. Repeated handshakes
across the run estimate an affine offset/rate mapping and drift. The raw samples,
fit method, residuals, and uncertainty accompany the result.

A cross-domain latency smaller than or comparable to calibration uncertainty
is reported as unresolved, not as a precise number. Clock mappings are not
reused across a board reset, bitstream load, clock change, suspend, simulator
restart, or detected counter discontinuity.

## Cross-layer timestamp vocabulary

The event and identifier requirements in
[`../architecture/observability.md`](../architecture/observability.md) are the
source of truth. Benchmark tooling uses stable semantic points rather than
backend-specific function names. For one operation, useful points are:

- task becomes ready;
- future poll begins;
- user operation is logically submitted;
- request reaches the driver or broker;
- broker selects a context/queue;
- descriptor and SQ tail are published;
- device observes or accepts the request;
- device service begins and ends, if separately observable;
- completion descriptor and CQ tail are published;
- device notification cause is asserted;
- kernel interrupt top half begins;
- deferred completion drain observes the entry;
- kernel publishes poll readiness or an `io_uring` completion;
- user reactor observes the event or CQE;
- operation proxy publishes ready and requests a wake;
- owning future's next poll begins;
- and application-visible completion is recorded.

Every event carries process/context, task, operation, queue, and epoch or
generation identifiers as applicable. A slot index without its generation is
not sufficient correlation.

Not every backend can expose every point. Missing points are marked unavailable
rather than inferred from adjacent events. Device acceptance and service-end
events may require explicit RTL counters or trace records; a queue tail read is
not silently relabeled as service start.

When calibration permits, the analysis derives these intervals:

- ready-to-poll runnable delay;
- poll-to-user-submit executor overhead;
- user-submit-to-driver receive;
- broker wait and policy-decision time;
- driver-to-hardware publication;
- hardware queue wait;
- accelerator service;
- device completion-to-interrupt;
- interrupt top-half and deferred-drain delay;
- kernel-completion-to-user-reap;
- user-reap-to-wake;
- wake-to-next-poll;
- and end-to-end logical operation latency.

The sum is checked against end-to-end time within calibration and tracing
uncertainty. A large unattributed remainder is reported as such and motivates
additional instrumentation; it is not assigned to the most convenient layer.

## Run protocol

### Build and preflight

Before the first repetition, the harness verifies artifact hashes, ABI and
service versions, device identity, queue depths, clock settings, kernel and
driver versions, CPU/IRQ affinity, and requested policy. It runs a short
conformance check, validates terminal operation accounting, samples clock
calibration, and confirms that trace/counter drop indicators are zero or within
the declared policy.

A configuration that silently falls back—for example from hardware to software,
from `sched_ext` to CFS, from interrupt to watchdog polling, or from registered
to copied buffers—is a failed preflight unless fallback is the explicit
subject.

### Warmup

Warmup is selected before examining results. It is long enough to create
workers, map and fault in memory, populate caches and TLBs as intended, fill
service data structures, settle frequency and temperature, and reach stable
queue occupancy. Warmup operations are verified but excluded from the timed
sample.

The campaign may use a fixed warmup duration or a predeclared stability rule,
such as several consecutive windows whose correct-operation throughput and
median latency remain within a stated tolerance. A stability rule has a maximum
duration and reports failure to stabilize. It must not stop opportunistically
when a favorable window appears.

Cold-start performance uses a separate protocol with no hidden warmup and
includes exactly the initialization stages named by the claim.

### Measurement interval

Each timed interval is long enough to observe the slowest expected periodic
effect, including broker quanta, interrupt timers, allocator churn, and burst
cycles. The run declares whether requests already in flight at interval start
or end belong to the sample. The preferred steady-state rule admits submissions
within the interval and follows every admitted request to a terminal outcome,
while reporting the drain time separately.

Timeouts are finite and declared. A watchdog can rescue a lab hang and capture
a failure snapshot, but a completion delivered only because diagnostic polling
noticed it is a correctness failure for an interrupt experiment.

### Cooldown and reset

The harness verifies terminal accounting, drains or cancels remaining work,
captures counters, records trace loss, and restores the declared state. Whether
the device, process, or board is reset between repetitions is part of the
protocol. Reset is mandatory when state from one repetition would influence
the next and cannot be recreated exactly.

## Repetition and run ordering

The independent experimental unit is a run or reset-defined repetition, not an
individual request from one long run. Millions of correlated requests do not
replace independent repetitions.

Initial exploratory work may use three repetitions to detect gross mistakes.
Published or decision-bearing steady-state comparisons normally use at least
ten valid independent repetitions per configuration and more when between-run
variance or tail instability demands it. The chosen count is justified by
observed variance, desired confidence width, and practical board time rather
than treated as a magic constant.

Paired A/B experiments interleave configurations within the same environmental
block when changing configuration does not contaminate the next run. Otherwise
the harness randomizes configuration order and includes explicit reset and
warmup. The randomization seed and final order are preserved.

A run is excluded only by a criterion written before analysis, such as failed
correctness reconciliation, trace-clock discontinuity, thermal trip, board
reset, scheduler fallback, or an unrelated administrator interruption. The raw
run remains stored with `invalid` status and the exact reason. Statistical
outliers are not deleted merely because they are inconvenient.

## Statistical treatment

### Throughput and counts

Throughput is successful, semantically correct completions divided by the
declared steady measurement time. Reports also show offered, submitted,
driver-admitted, device-accepted, rejected, cancelled, timed-out, reset-failed,
and incorrect rates. Byte throughput specifies whether bytes are logical
payload, descriptor traffic, or observed memory traffic.

Across independent repetitions, the primary summary is normally the median
with a nonparametric bootstrap confidence interval. Mean and standard deviation
may also be useful for additive resource quantities, but the chosen statistic
is named. Paired comparisons bootstrap or otherwise analyze within-block
differences rather than treating paired samples as independent.

Confidence level, bootstrap method, resample count, random seed, and software
version are recorded. Statistical significance is accompanied by absolute and
relative effect size and by the project's practical threshold. A tiny but
statistically detectable change is not automatically an engineering win.

### Latency distributions and tails

The harness retains per-operation latency samples when volume permits or a
mergeable histogram with declared bounds and precision. It never keeps only an
average. Each report includes sample count, minimum, median, selected upper
percentiles, maximum, timeout count, and histogram overflow/clamp count.

At minimum, steady results normally report p50, p90, p99, and p99.9 when sample
count supports them. A percentile is not reported with false precision. The
expected number of samples beyond percentile `p` is `N * (1 - p)`; as a
practical floor, a reported tail should have many observations beyond it.
For example, p99.9 from only a few thousand requests is descriptive and highly
unstable, while roughly 100,000 requests provide about 100 observations beyond
that percentile. Autocorrelation and bursts can require substantially more.

Percentiles are computed per intended population. The project does not average
p99 values from runs and call the result a pooled p99. It either merges
compatible raw histograms for a declared aggregate distribution or reports the
distribution of per-run percentiles. Both may be shown if clearly labeled.

Tail reports include timed-out and unfinished operations. They do not remove
the slowest operations and then state the percentile of survivors. Under
open-loop load, latency begins at intended arrival for the service-level view
and at actual submission for a separate implementation view; this exposes
client backlog and coordinated omission.

### Saturation and knee selection

Load curves progress from idle through the saturation region and beyond it.
The saturation knee is selected using a declared rule involving correct
throughput, queue growth, and latency, not by choosing the visually best point.
Representative low-load, knee, and saturation configurations are then reused
for cross-layer and energy analysis.

### Multiple comparisons and exploratory sweeps

Large sweeps are labeled exploratory. When many configurations are tested, the
report controls the false-discovery risk or avoids binary significance claims
and uses effect sizes with confirmation runs. A selected “best” tuning is
retested against the baseline on fresh repetitions; the same noisy sweep does
not both select and validate it.

## End-to-end and component metrics

Every principal campaign reports end-to-end correct-operation throughput and
latency before component metrics. Component metrics then explain behavior:

- user task ready-to-poll and wake-to-poll latency;
- poll duration and cooperative-budget violations;
- operation submit-to-device-accept latency;
- hardware queue wait and accelerator service cycles;
- completion publication-to-interrupt and interrupt-to-drain latency;
- drain batch, completions per interrupt, and spurious interrupt rate;
- user completion observation and final future-resume delay;
- SQ and CQ occupancy, full observations, and backpressure duration;
- broker decisions, handoffs, grant wait, lease expiry, and affinity fallback;
- context switches, migrations, scheduler run delay, and CPU/hart utilization;
- cache, TLB, page-walk, translation-fault, and reset counts where observable;
- and trace, event FIFO, or counter drops.

CPU time is separated where tooling permits into useful service/future polling,
runtime queue management, broker policy, syscalls/driver, interrupt/deferred
handling, busy spinning, blocked/sleeping, and unrelated system work. A
percentage without the number of available cores is insufficient; one fully
busy core is reported as one core-equivalent as well as the tool's percentage.

## Fairness and scheduler metrics

Aggregate throughput cannot establish fairness. Multi-process campaigns report
per-process completions, throughput, runnable wait, request wait, latency
distribution, granted CPU time, accelerator service, and rejection/timeout
counts.

For equal demand and equal entitlement, the report includes Jain's fairness
index over per-process correct throughput, `J = (Σ xᵢ)² / (n × Σ xᵢ²)`, along
with the minimum/maximum ratio. For weighted service, `x_i` is
normalized by the configured weight or entitlement before computing the index.
The formula is supplementary: a high average index can still hide a long
starvation interval.

The report therefore also includes maximum continuous runnable-but-unserved
time, maximum accelerator-request wait, worst-process slowdown relative to
that process running alone, handoff rate, and service received in fixed time
windows. Bursty workloads distinguish intentional inactivity from scheduler
starvation.

A broker is considered work-conserving only if eligible demand exists while
compatible capacity is idle for no more than the stated decision/handoff
bound. Strict affinity, unavailable accelerator type, quota exhaustion, and
backpressure are recorded reasons that capacity may legitimately remain idle.

## Isolation and noisy-neighbor metrics

Isolation experiments compare one process running alone with the same process
running beside a controlled antagonist. The victim keeps identical workload,
placement, weight, and service objective. Antagonists separately consume CPU,
hardware SQ capacity, completion-drain budget, memory bandwidth, KVS hot keys,
or allocator pool capacity.

Results include victim throughput slowdown, p99/p99.9 inflation, maximum
starvation interval, rejection and timeout changes, and the antagonist's own
service. System totals are included so throttling both applications does not
look like isolation success.

Quota tests verify that one process cannot consume another's reserved request
slots, buffer registrations, or allocator capacity. Crash and teardown tests
verify reclamation and bounded disruption but are reported as recovery
experiments rather than ordinary latency samples.

NUMA factors are measured only on a platform with verified NUMA topology. They
may be meaningful for host simulation and nOS-V-inspired policy work but must
not be projected onto a small FPGA SoC that has no corresponding zones.

## Energy and power methodology

Energy results name the measurement instrument, rails or system boundary,
sample rate, calibration, timestamp alignment, and estimated error. An external
wall or board input meter measures a different boundary from FPGA rail telemetry
or host package counters; these values are not mixed without an explicit power
model.

For the FPGA platform, preferred evidence is measured board input power and,
when exposed, relevant core/FPGA/DDR rails. Tool-estimated dynamic power is
labeled an estimate. Host RAPL or similar counters are used only where the host
actually supports and validates them; they are not assumed available on the
RISC-V target.

Each representative configuration measures quiescent idle, active low load,
saturation, and post-run return to idle. Reports include gross average power,
gross energy over the operation interval, correct operations per joule, and
both gross and idle-subtracted energy per operation. Idle subtraction uses a
nearby, identically configured idle measurement and never replaces the gross
number.

Energy comparisons perform the same correct work. A path that completes fewer
operations, rejects work, or ends before draining is not credited with lower
energy per offered operation without showing those outcomes. Polling reports
the energy and core opportunity cost of the polling worker even when the FPGA
rail alone is unchanged.

Power samples are aligned to warmup, steady interval, and drain using the clock
calibration procedure. Runs long enough for the instrument's integration time
are required. Temperature and clock throttling are recorded because they can
change both energy and performance.

## FPGA resource and implementation metrics

Every hardware result records the exact source commit and dirty state, Vivado
or other tool version, device/part, board files, synthesis and implementation
strategy, seeds, constraints, generated IP versions, and bitstream hash.

Resource reports include LUTs, LUTRAM where distinguished, flip-flops, BRAM,
URAM where available, DSPs, clocking resources, and any scarce device-specific
blocks. They state totals and percentage of the selected part. The accelerator,
Cohort endpoint/MMU, notification extension, counters/tracing, and complete SoC
are reported separately when hierarchy and synthesis tooling make that
attribution reliable.

Timing reports include target and achieved clock, worst negative slack, total
negative slack, failing endpoint count, and whether the reported bitstream
closed timing. A design that does not close timing is not benchmarked at the
requested frequency and is not compared as if it did.

Incremental area is measured against a bitstream built from the same base SoC,
tool version, constraints, and implementation strategy. Because FPGA placement
and optimization are seed-sensitive, small resource or timing differences are
repeated across implementation seeds or described as within tool variability.
Post-route results are preferred to synthesis estimates for final claims.

Performance per resource may be reported as correct operations per second per
LUT, BRAM, or watt only when the denominator is relevant to the design tradeoff.
One ratio does not replace the absolute resource, timing, throughput, and
latency results.

## Instrumentation overhead

The trace modes defined in
[`../architecture/observability.md`](../architecture/observability.md) are part
of every manifest. At least one representative point compares tracing off,
counters only, and the trace mode used for decomposition. The comparison
reports throughput, latency, CPU time, interrupt behavior, and trace drops.

Hot-path timestamps can perturb cache lines, queue ownership, batching, and
interrupt timing. Full traces are used for targeted diagnosis and cross-layer
decomposition, while headline throughput normally uses counters-only or an
overhead-validated sampled mode. If trace records are dropped, distributions
derived from those records are labeled incomplete; aggregate hardware/runtime
counters may still be valid if independently maintained.

FPGA event FIFOs and logic analyzers also have finite depth and trigger effects.
Their capture window and overflow status are recorded. An ILA trace is evidence
for a narrow event sequence, not a reproducible aggregate performance data set.

## Paper, repository, and local-result comparability

The Cohort ASPLOS paper evaluates a particular Alveo U200 prototype, tile
topology, accelerator set, memory system, Linux 5.6-rc4 software stack, and
100 MHz configuration. The public repository's current documented Genesys 2
flow and the still-unqualified ArchLab target are not automatically that
system. Board memory, FPGA size, clock, core count, caches, DDR behavior, RTL
revision, tools, Linux image, and benchmark code may all differ.

Consequently, the project may state that a local experiment uses the same idea,
service, or nominal metric as the paper. It may not state that it reproduces or
improves a paper result unless it has matched the source revision, hardware
configuration, clocks, software, data set, measurement interval, and metric
definition closely enough to justify that claim. Remaining differences are
listed beside the comparison.

Simple frequency normalization is insufficient. Dividing a U200 result by
100 MHz and multiplying by a Genesys 2 clock assumes away memory latency,
parallelism, cache behavior, routing, accelerator structure, host interface,
and software overhead. Such a calculation may be a rough model, but it is
labeled a model and is not plotted as a measurement.

nOS-V performance results similarly depend on its x86 servers, Linux version,
NUMA topology, task runtimes, runtime release, and co-executed applications.
The project can reproduce nOS-V mechanisms or compare policies on a matched host
configuration; it cannot transfer published speedups to a RISC-V soft core.

`io_uring` comparisons are kernel-version-sensitive. Poll behavior, multishot
support, CQ overflow handling, `uring_cmd`, driver APIs, and scheduler behavior
have changed over time. A result on modern Linux is not used to characterize
the legacy Cohort kernel without an explicit back-to-back control.

Simulator logical cycles are not FPGA measurements, and simulator wall-clock
throughput describes the simulation tool rather than the target. Cycle results
are compared across simulation and FPGA only after the modeled clock and memory
contract is validated. Functional agreement remains valuable even when timing
is intentionally incomparable.

Primary context for these caveats is recorded in
[`../research/cohort.md`](../research/cohort.md),
[`../research/nosv.md`](../research/nosv.md),
[`../research/io-uring-and-event-loops.md`](../research/io-uring-and-event-loops.md),
and [`../research/sources.md`](../research/sources.md).

## Run manifest

Every run has an immutable machine-readable manifest with a schema version and
globally unique run ID. The manifest contains enough information to decide
whether two runs are comparable without consulting an operator's memory.

### Source and build identity

Record the repository commit, dirty-state flag, patch or tree hash for dirty
builds, submodule commits, dependency lockfile hash, Rust toolchain and target,
C/C++ compiler, linker, HDL simulator, synthesis/implementation tool and IP
versions, build profile, feature flags, compile-time configuration, and exact
build/artifact commands.

### Boot and platform identity

Record the platform ID and physical instance pseudonym, FPGA part, board
revision, bitstream and firmware hashes, bootloader, kernel release/commit and
build ID, kernel configuration hash, device-tree hash, root-filesystem image,
driver/module hash and parameters, CPU/hart topology, cache and memory facts,
verified NUMA topology if any, and every relevant clock.

### Runtime and policy identity

Record queue ABI and service versions, runtime and broker configuration hashes,
worker count, blocking-pool count, CPU and IRQ affinity, cpuset/cgroup settings,
Linux policy and priorities, broker policy and quantum/lease parameters,
weights and affinities, queue depths, hardware contexts, batch limits,
notification mode, coalescing, spin duration, and all `io_uring` setup/features.

### Workload identity

Record service and operation mix, payload/value/allocator distributions, data
set and prepopulation hash, arrival model, offered rate or concurrency, maximum
in-flight count, process demand schedule, duration, warmup rule, timeout,
random seeds, correctness mode, and reset/cold/warm state.

### Measurement identity

Record clock domains and calibration samples, trace mode and sampling, histogram
bounds/precision, power instrument and sampling, ambient/temperature facts,
run order block, start/end time, operator or automation identity, and known
background activity.

### Outcome summary

The manifest or linked summary records validity, invalidation reason, terminal
operation counts, trace/counter drops, watchdog interventions, kernel warnings,
hardware faults, scheduler fallback, reset events, and paths to every raw
artifact.

Secrets, user payloads, raw virtual addresses, and credentials are not stored.
Physical board serials may be pseudonymized while remaining stable enough to
detect board-to-board variation.

## Raw data and artifact rules

Raw measurement outputs are append-only. Analysis produces new derived files
and never edits raw samples in place. Every artifact has a checksum and records
the tool/schema version that produced it.

The raw run bundle contains, as applicable:

- the manifest;
- harness stdout/stderr and exit status;
- per-operation samples or mergeable histograms;
- offered/submitted/driver-admitted/device-accepted/terminal counters;
- runtime, broker, driver, device, and FPGA counter snapshots;
- trace streams and trace-drop counts;
- clock-calibration samples;
- power samples;
- FPGA timing/utilization/power reports;
- kernel log excerpts and failure snapshots;
- and analysis command lines.

Machine-readable data uses explicit field names, units, clock domains, and
schema versions. CSV columns, JSON records, Parquet fields, or another chosen
format must not encode units only in a README. Timestamps retain their original
integer representation where possible; analysis does not round raw nanoseconds
or cycles to floating-point milliseconds.

Small representative data and all manifests may live in the repository.
Large traces, bitstreams, implementation outputs, and long raw campaigns may
live in a stable artifact store, but the repository records immutable hashes
and retrievable locations. A result whose raw data has expired is no longer
reproducible evidence and is labeled accordingly.

Analysis scripts are versioned. A report includes one command that regenerates
its tables and textual summaries from run IDs. Manual spreadsheet edits are
not the sole source of a published number.

## Result-reporting rules

Every decision-bearing result states:

1. The hypothesis or question.
2. The exact configurations and run IDs compared.
3. Why their semantics and resources are comparable.
4. Workload, offered-load model, and initial state.
5. Valid repetition count and invalid run reasons.
6. Correctness and terminal-operation accounting.
7. Primary metric, uncertainty, and practical threshold.
8. End-to-end latency and throughput before component explanations.
9. Tail sample count and histogram precision.
10. CPU, energy, fairness, and FPGA cost relevant to the claim.
11. Instrumentation mode and measured overhead.
12. Platform, software, and version scope.
13. Negative or contradictory observations.
14. Raw-data and regeneration locations.

Headline throughput always means correct completions. Latency results include
or explicitly account for errors and timeouts. Speedup names its denominator
and reports both absolute values. “Up to” values do not replace the full set of
predeclared workloads. The best point is not reported without the baseline at
the same load and resources.

Reports prefer estimates with confidence intervals to unsupported claims of
exactness. Decimal precision does not exceed timer, histogram, calibration, or
run variability. If confidence intervals overlap heavily or environment drift
dominates, the conclusion is “unresolved under this experiment,” not a forced
winner.

Negative results and unavailable baselines remain visible. `uring_cmd` on an
unsupported kernel is “unavailable,” MMIO without an equivalent service is
“not applicable,” and a run that needed watchdog polling is “invalid for
interrupt correctness.” These categories are not converted to zero-valued
measurements.

Exploratory observations are labeled exploratory until a fresh campaign tests
the selected claim. Changes made after seeing results—new warmup, excluded
runs, adjusted queue depth, different percentile, or a new subset—are disclosed
and followed by new validation where the conclusion matters.

## Minimum evidence for architecture decisions

A transport decision requires correctness conformance plus end-to-end
throughput/latency across low load, saturation knee, and saturation; CPU and
energy cost; queue pressure; and at least one payload-sensitive workload.

A notification decision requires the full lost-wakeup test suite, low-load and
burst tails, idle CPU and energy, interrupts per completion, drain batching,
and overload recovery. Passing only while busy polling is not evidence for the
interrupt path.

A broker decision requires balanced, skewed, bursty, weighted, and
late-arrival multi-process workloads; aggregate and per-process results;
starvation bounds; policy overhead; handoff cost; and comparison with static
partitioning using identical resources.

An `io_uring` decision requires the blocking-poll baseline, `io_uring` poll on
the same driver, kernel/liburing feature probes, CQ sizing and overflow
evidence, and shutdown/cancellation results. Direct `uring_cmd` adds a pinned
modern kernel and a real driver implementation.

An FPGA accelerator claim requires a verified bitstream, timing closure,
functional agreement with the reference model, resource reports, achieved
clock, end-to-end measurements, and raw artifact hashes. Simulation alone does
not satisfy this evidence set.

## Methodology maintenance

Changes to metric definitions, run validity, clock mapping, baseline semantics,
or statistical treatment increment the data schema or methodology revision.
Old runs are not silently reinterpreted. If a new analysis can validly consume
old raw data, it produces a new derived artifact and records the older
methodology under which the data was collected.

Platform- or kernel-sensitive claims are rechecked when the board, bitstream,
kernel, driver, Rust toolchain, liburing, scheduler, or service ABI changes.
Minor source changes may be shown equivalent by a controlled comparison; they
are not assumed equivalent from version numbering alone.

This methodology is intentionally stricter than a one-off microbenchmark. The
system's research value depends on explaining where time, capacity, energy,
and unfairness originate without confusing simulator behavior, FPGA behavior,
Linux thread scheduling, process-local future scheduling, and accelerator
dispatch.
