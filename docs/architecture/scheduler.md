# Scheduler architecture

## What the scheduler schedules

The `fsys` scheduler allocates compute capacity among execution domains. It
does not directly execute arbitrary Rust futures and it does not replace the
process-local ready-queue policy. Its fundamental decision is: “which eligible
domain should receive the next unit of CPU capacity on this core?”

Within a user process, an executor makes a second decision: “which ready future
owned by this process should this worker poll?” Within the kernel, a kernel
executor makes an analogous decision for kernel-owned work. This hierarchy
keeps the global policy small enough to simulate and protects process-local
language objects.

## Why not one literal global future queue

A single queue of future pointers cannot cross address spaces safely. A single
queue of one ticket per task is possible but can create excessive global
traffic when fine-grained futures repeatedly wake and yield. A single locked
queue also serializes producers and policy selection.

The initial structure therefore has three levels:

- Every executor has one or more local ready queues containing concrete task
  IDs.
- Each process publishes demand summaries through SPSC or otherwise
  single-owner ingress channels. A summary describes the number and oldest age
  of ready tasks in each affinity/priority class.
- One deterministic policy state machine maintains the global view and issues
  core leases. Its implementation can batch ingress records and later shard by
  topology domain without changing the ticket semantics.

A debugging mode may publish each task ticket globally. That mode is useful to
validate detailed policies, not the default performance assumption.

## Relationship to nOS-V

nOS-V demonstrates that independent processes can share a system-wide tasking
view while each task executes on a pthread belonging to its creator process.
Its published design places thread managers, CPU mapping, task descriptors, and
a centralized scheduler in shared memory. When an idle core selects a task from
another process, the current thread sleeps and a thread from the owner process
is bound and woken. Paused tasks keep their attached pthread until resumed.

The older paper describes a centralized scheduler based on a Delegation Ticket
Lock. Current nOS-V configuration also exposes sharded bounded ingress queues,
batch size, a cooperative scheduler quantum, affinity policies, and idle/hybrid
governors. In the inspected implementation, producers for an ingress subqueue
are serialized by a spinlock even though a nearby comment uses lock-free
language. Those details demonstrate useful design choices, not a requirement
to reproduce its source or terminology.

`fsys` borrows:

- the global view of demand and cores;
- process-owned worker pools;
- affinity as a first-class policy input;
- batching of scheduler submissions;
- and explicit idle policies.

`fsys` does not initially borrow:

- writable shared-memory pointers as the trusted source of all scheduler state;
- a crash-sensitive shared lock across mutually untrusted processes;
- attaching one pthread permanently to every paused async future;
- a quantum that depends entirely on voluntary scheduling points;
- or assumptions that host NUMA topology exists on the FPGA.

The first broker is privileged and owns canonical policy state. Shared pages
contain validated, versioned messages and summaries. Once failure behavior is
understood, a delegated shared-memory fast path can be compared empirically.

## Scheduler inputs

The policy state consumes events rather than sampling mutable process memory
arbitrarily. Events include process registration and exit, worker availability,
demand-class nonempty/empty transitions, runnable-count changes, core grant
accept/release, timer budget expiry, affinity changes, accelerator availability,
and device/reset pressure.

Each event has a source domain, source generation, monotonically increasing
sequence, and timestamp or logical simulation time. The scheduler rejects a
sequence older than the last accepted record for that source.

Demand metadata begins conservatively:

- number of ready tasks, capped to prevent overflow or policy manipulation;
- oldest ready timestamp;
- hard CPU mask;
- preferred CPU mask;
- task class and process weight;
- maximum useful concurrency;
- required accelerator class, if work cannot progress without it;
- last CPU and memory-domain hint;
- cooperative overrun status.

User-provided duration estimates, priority, deadlines, or locality are hints
unless the domain has authority for stronger service. Accounting uses observed
CPU time rather than trusting a claimed cost.

## Core lease state

Each logical core has one current-accounting state at a time. In
`AdvisoryAccounting`, it can additionally retain bounded unresolved
`SupersededAdvisory` records for old workers that may still execute; those
records are not current leases and are never represented as returned. The
normative transition details are in the
[broker protocol](../specs/broker-protocol.md).

- `Idle` means no execution domain has a current grant.
- `RestartFenced` means a new broker epoch has not yet received the
  mode-specific whole-pool recovery evidence needed before new grants.
- `Granting` names a domain, worker, and new epoch but has not received an
  acknowledgement.
- `Activating` is authoritative-only: the worker acknowledged readiness, but
  the kernel adapter has not yet confirmed the worker/core/epoch activation and
  the broker has not sent `CoreGrantCommit`. The worker cannot poll.
- `Running` means an advisory acknowledgement has been published, or an
  authoritative adapter activation and matching broker commit have completed;
  only then can that mode's worker poll local work.
- `Revoking` means the broker requested return at the next allowed scheduling
  point or enforcement boundary.
- `ReleaseVerifying` is authoritative-only: the client requested release, but
  the kernel adapter has not yet proved deassignment. The core is not idle or
  grantable.
- `QuarantinedExclusive` means an `AuthoritativeExclusive` owner missed its
  diagnostic bound; no successor can be granted until kernel-verified
  release/deassignment, process death, core offline, or a recorded kernel
  enforcement event proves termination.
- `LostAdvisory` means an `AdvisoryAccounting` owner missed its bound. Policy
  may perform an explicit supersession into an unresolved tombstone before
  advancing the one current accounting epoch, but cannot claim the old worker
  stopped or that physical ownership is exclusive.
- `Offline` means policy cannot use the core.

Enforcement that removes a worker before it cooperates does not add a new
core-lease state: the vacated core proceeds through `Revoking` to `Idle` or a
new grant as soon as it is free, exactly as any other return. The removed
worker is a separate concern; it re-enters demand as described under
"Stackful preemption re-entry" below.

Transitions compare the full epoch. A delayed release for epoch 8 cannot make a
core with epoch 9 idle; in advisory mode it closes only epoch 8's unresolved
tombstone. In authoritative mode the release message is a request, not the
deassignment proof. A process exit invalidates every lease naming its process
generation.

On Linux, a lease is an accounting and cooperation contract. It becomes closer
to an enforced allocation only with suitable cpusets, isolated CPUs, real-time
policies used safely, or `sched_ext`. Documentation and benchmarks must record
which mechanism is active.

## First scheduling policy

The first policy is weighted deficit round robin across runnable process
classes with work-conservation and aging. It is selected because its state and
fairness can be explained and tested.

For an idle core, the policy proceeds as follows.

1. Remove classes whose process generation is dead, whose ready count is zero,
   or whose hard CPU mask excludes the core.
2. Remove classes at their maximum useful or configured process concurrency.
3. Reserve required progress capacity for kernel completion/reclaim classes.
4. Among the remaining classes, choose those with nonnegative accumulated
   service deficit or add their configured quantum until at least one becomes
   eligible.
5. Increase an age term for every eligible class that was not selected. This
   prevents a locality preference from starving low-volume work.
6. Score eligible classes using previous-core locality, preferred affinity,
   memory-domain hint, accelerator proximity, and expected handoff cost. These
   are tie-break costs, not overrides of fairness.
7. Grant the core and charge observed runtime when the lease is returned,
   preempted, or reaches an accounting point.

Policy arithmetic uses fixed-width, saturating or checked operations and is
deterministic in the simulator. Ties break by stable process/class identity so
the same event trace produces the same decisions.

The initial policy does not promise deadlines. A later earliest-deadline or
latency class must include admission control and overload behavior; accepting
all deadlines and missing them unpredictably is not a policy.

## Local process policy

Each process maintains separate ready queues when mobility or service class
requires it. A worker with core `c` selects a task whose hard mask contains `c`.
It prefers the oldest ready task, then the one with the strongest valid
locality. Immediate-successor hints can keep a dependent task hot, but a bounded
chain count prevents one dependency graph from monopolizing the process lease.

An idempotent ready bit prevents duplicate queue insertion under wake storms.
A task self-woken during poll is requeued only after the current poll releases
its polling claim. Local selection never calls into the global broker while
holding the ready-queue lock.

## Worker-pool policy

Workers are created at process initialization or lazily up to a configured
cap. A worker has one of three states: available, leased/running, or parked. A
worker blocked on a legacy operation belongs to a separate blocking pool and
does not count as an available async worker. A worker frozen by stackful
preemption (see below) counts as leased/running for pool-cap purposes even
though it currently holds no core.

The runtime avoids binding every worker to every core in rapid succession.
When a process retains demand, it prefers extending its current lease and using
the same worker. Handoff occurs when the process becomes idle, another process
has accumulated service debt or age, a strict affinity needs the core, or a
bounded policy budget expires.

Affinity is set and verified before a worker acknowledges a grant. Failure to
apply affinity returns the grant with an error rather than running outside a
hard constraint.

## Cooperative quantum and enforcement

A cooperative quantum is a request to reach a scheduling point after a period;
it is not preemption. A future that executes an unbounded loop within one poll
can exceed it. The executor records poll start and end timestamps and flags
overruns, but a watchdog observation cannot unwind arbitrary Rust safely.

For trusted early experiments, overrun reporting plus ordinary Linux
preemption is sufficient. For isolation or fairness claims, one of the
following must enforce a bound:

- Linux continues to time-slice pthreads under its scheduler;
- a `sched_ext` policy assigns and expires kernel-enforced slices;
- a custom kernel timer interrupt context-switches the worker;
- or the system terminates a noncompliant process according to an explicit
  experimental policy.

Core isolation and high-priority scheduling must be used carefully because a
runaway worker can otherwise starve the kernel thread or interrupt work needed
to recover it.

## Stackful preemption re-entry

An enforcement mechanism from the previous section removes a worker from the
CPU without its cooperation. That worker does not vanish: it still holds a
process worker-pool slot, its native stack, and whatever task it was
executing. The core it vacated returns to ordinary lease competition
immediately, exactly as any other `Revoking` -> `Idle` transition; the frozen
worker is a separate, additional demand source that must independently win a
future lease before its task can make more progress.

The frozen worker publishes a runnable ticket in a distinct task class rather
than being left as an unmodeled side effect of enforcement. Granting that
class a lease differs from the ordinary case in one respect: the grant resumes
the existing OS thread in place instead of letting a worker select and poll a
task from a ready queue. Everything else about lease competition applies
unchanged — the class competes on the same deficit round robin, is subject to
the same affinity and aging rules, and can lose to other classes indefinitely
under load.

Because a frozen worker keeps its pool slot for the whole preempted interval,
the worker-pool cap is the admission-control knob for concurrent stackful
preemption, separate from and in addition to per-class maximum useful
concurrency. A process whose pool is fully occupied by frozen workers cannot
start new stackful work, and its stackless futures continue unaffected since
those never held a pool slot while pending. Sizing the pool therefore trades
tolerance for long non-yielding stretches against memory committed to idle
stacks; this is a policy knob to measure, not a fixed constant.

This path exists only for work that has not yet reached a cooperative
scheduling point. A task that legitimately returns `Pending` releases its
worker through the ordinary stackless lifecycle in
[the execution model](execution-model.md#stackful-preemption); it is never
reclassified into this state. The two paths share ticket format and lease
competition but remain distinguishable in every trace: a stackless ticket
names a task slot, a stackful-preemption ticket names a frozen worker.

## Accelerator-aware scheduling

Awaiting accelerator work usually consumes no CPU and should reduce process
runnable demand. A future becomes ready again only after its completion is
drained. The scheduler does not keep a core assigned merely because a process
has in-flight accelerator requests.

Accelerator-aware inputs matter in three cases:

- a CPU task must prepare or consume data near a non-uniform memory/accelerator
  domain;
- a task can choose among accelerator instances with different queue depth;
- or a service dependency needs CPU progress to keep an accelerator pipeline
  moving.

The policy can prefer a nearby core, but only after the topology is measured.
On a one-hart Genesys 2 baseline, accelerator-core placement has no choice and
the fields remain descriptive. On the paper's two-core U200 topology, there
may still be insufficient non-uniformity to justify a NUMA-style policy.

Accelerator instance selection is a separate decision from CPU lease
selection. A service router uses capability, queue credits, predicted service
time, ownership, and memory reachability to select an instance. Combining both
decisions in one monolithic lock would couple device stalls to CPU dispatch.

## NUMA representation

Topology is represented as stable IDs for logical CPUs, core groups, memory
domains, and accelerator attachment domains. A distance matrix or cost function
can exist in the simulator and on real NUMA hosts. The platform loader reports
one memory domain when the FPGA has uniform DDR access.

Strict NUMA affinity is used only when execution would be incorrect outside a
domain, for example because a buffer is not reachable. Preferred NUMA affinity
is a performance hint. A default of “all” means no restriction, not that every
distance is equal.

## Overload and admission

The system is overloaded when ready work, request submissions, completions, or
policy events arrive faster than their consumers. Bounded queues make overload
visible instead of turning it into unbounded memory growth.

The broker caps per-process outstanding tickets and coalesces summary updates.
The runtime caps tasks, operations, registered bytes, and blocking workers. The
device caps queues and in-flight requests. Backpressure propagates as pending
futures and capacity wakes. Mandatory completion paths have reserved queue
slots or independent capacity so a full submission path cannot prevent
reclaiming the work that would free it.

When a completion queue is full, hardware stops before overwriting data. When
the global policy ingress is full, a process retains its local demand and sets a
single “rescan needed” indication; it does not drop the only transition from
empty to runnable.

## Failure behavior

### Process failure

The broker identifies a process by a non-reused instance generation and a
kernel-observable lifetime handle. On failure it invalidates demand, revokes
or quarantines leases according to their authority mode, and rejects stale
messages. Device cleanup is independent: the driver reacts to its own open-file,
owner-mm, and device lifetime triggers, not to broker permission or a broker-owned
lock. A broker-to-driver notice may enrich diagnostics but is never the cleanup
trigger. Policy must continue for surviving processes even if the dead process
held a shared-memory producer role.

### Broker failure

The first Linux broker persists no irreplaceable process pointer. Runtimes
detect its generation change, stop accepting new grants, fall back to ordinary
Linux scheduling only when server policy and negotiated features marked that
specific class fallback-safe, and reconnect or shut down cleanly. Classes that
depend on global ordering, strict reservation, broker quotas, or broker-owned
accelerator entitlement remain parked or fail closed. Device queues remain
owned by the driver, not by the broker.

### Worker failure or stall

If a worker exits, its process runtime retires the worker ID and reports its
lease. If it stalls past a cooperative bound, the broker records an overrun and
does not pretend the handoff completed. Strong recovery depends on Linux or
custom-kernel enforcement.

### Core hotplug or interrupt loss

An offline core invalidates its lease and causes eligible work to be
redispatched. Notification loss does not change queue truth. The arm/recheck
protocol handles a completion that races sleep, and the qualified interrupt
contract guarantees a level assertion or retrigger for a pending armed source.
A periodic diagnostic watchdog can detect violation of that external delivery
assumption, but a run that needs it for progress fails the interrupt milestone.

## Linux implementation options

### Privileged broker plus ordinary scheduling

This is the recommended first mechanism. It has the smallest kernel surface and
lets policy evolve in Rust. It can park/wake workers and request affinity, but
cannot claim exclusive CPU control. It is ideal for correctness and handoff
cost experiments.

### `sched_ext`

Current Linux exposes a BPF-defined scheduler class with global, local, and
custom dispatch queues, CPU grouping, watchdog fallback, and runtime loading.
It can enforce CPU dispatch more directly and is a strong experimental target.
Its ABI is explicitly unstable, it requires a newer configured kernel and BPF
JIT/BTF toolchain, and the Cohort kernel branch may not support it. The policy
model and trace schema should be reused, while the BPF callbacks remain a
version-specific adapter.

### New Linux scheduling class or invasive patch

This offers maximal control and maximal maintenance burden. It is deferred
until a measured limitation cannot be addressed by broker or `sched_ext`.
Accelerator waits must still occur outside scheduler callbacks.

### Custom kernel

This eventually provides exact core leases and integrated kernel futures but
requires all normal OS mechanisms described in the roadmap. It consumes the
same policy event traces and must pass the same deterministic conformance tests.

## Scheduler tests

The deterministic simulator must cover work conservation, weighted service,
strict affinity, preferred-affinity fallback, maximum concurrency, aging,
process death, lease epochs, core offline/online, broker restart, overrun,
accelerator saturation, stackful-preemption re-entry under worker-pool
exhaustion, and reserved kernel progress.

Host stress adds real process/thread races. It kills processes at each lease
transition, delays acknowledgements, duplicates messages, changes affinity,
and saturates policy ingress. Trace validation asserts that no core has two
current lease epochs and no dead process receives a new grant.

Performance evaluation separates:

- ready-to-policy-ingress delay;
- decision service time;
- grant message delay;
- worker wake and affinity delay;
- first-poll delay;
- useful poll time;
- handoff cache/TLB recovery cost;
- and time a core is genuinely idle.

Without that decomposition, improved utilization can conceal increased tail
latency or policy overhead.
