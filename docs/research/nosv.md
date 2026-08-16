# nOS-V research notes

## Source and identity

nOS-V is a lightweight tasking library from the Barcelona Supercomputing
Center. The primary architectural source is
[nOS-V: Co-Executing HPC Applications Using System-Wide Task Scheduling](https://arxiv.org/abs/2204.10768),
with current configuration described in the
[OmpSs-2 nOS-V user guide](https://pm.bsc.es/ftp/ompss-2/doc/user-guide/nos-v/index.html)
and source in
[bsc-pm/nos-v](https://github.com/bsc-pm/nos-v). Source-specific observations
below use commit `4ecf4252107763f58405c58b2161d1dbe5e67fb9`, including its
[API documentation](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/docs/user/api.md),
[default configuration](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/nosv.toml),
and
[scheduler implementation](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/src/scheduler/scheduler.c).

The most important classification is that nOS-V is a user-space tasking
runtime, not a Linux kernel scheduler. It coordinates resources among
participating processes through shared state and process-owned pthreads.

## Motivation

Independent HPC applications often reserve or oversubscribe whole nodes even
when their available parallelism varies. Static co-location partitions cores
but cannot use an idle partition immediately. nOS-V's co-execution design gives
one scheduler a node-wide view of ready tasks from multiple participating
applications, allowing idle cores to execute another application's work at
fine granularity.

The paper evaluates this through task-based runtimes and reports improved
makespan for its workloads. `fsys` uses the architecture to reason about
process-owned worker pools and global resource policy, not to import the
reported performance into a small FPGA.

## Shared architecture

The paper places in a POSIX shared-memory segment:

- one thread manager per participating process;
- a CPU manager mapping cores to threads;
- task descriptors;
- and a centralized scheduler based on a Delegation Ticket Lock.

The shared segment avoids a syscall on every scheduling operation and lets
processes observe common state. This assumes carefully coordinated
configuration and a trust/failure model suitable for participating HPC jobs.

For `fsys`, a shared fast path is plausible later. The first implementation
keeps canonical global state in a privileged broker so a process that dies
while owning a shared lock cannot halt every participant. Shared pages carry
bounded messages and demand summaries, not process-local Rust pointers.

## Task API and ownership

The paper describes task creation, submission, pause, attach/detach, and
destruction. A task descriptor identifies the creator PID and its callbacks and
metadata. Submission makes it globally ready. Pause blocks a task at a
cooperative point; resubmission makes it ready again.

Crucially, a task always executes on a pthread belonging to its creating
process. If a core's current worker selects a task from another PID, that worker
is suspended and a worker from the task owner's thread pool is bound to the
core and woken. nOS-V does not invoke an arbitrary callback in another
process's address space.

This directly supports the `fsys` split: the global scheduler selects an owner
domain/core grant; that domain's executor selects and polls its own future.

## Stackful and stackless suspension

In the published model, a paused task can keep its pthread attached. When it is
ready again, a scheduler encountering the task wakes the attached thread on
the selected core and parks the temporary worker. This works for stackful
tasking models and integration with existing runtimes.

The current API also supports stackless suspension: a callback can return
without completing and later resume without a guarantee of using the same
pthread. Rust futures are stackless state machines and resemble this case more
closely than `nosv_pause`; they do not need one permanently attached pthread
while pending. `fsys` therefore keeps process-owned worker pools but lets any
eligible worker poll a migratable future. Core-local futures remain an explicit
exception. Legacy callbacks that truly block or retain a stack use a separately
accounted blocking pool.

## Delegation and scheduler structure

The paper-era central scheduler uses a Delegation Ticket Lock. A contending
thread can delegate its scheduler request to the current lock owner, which
serves requests in a batch/critical section. Delegation is about scheduler
operations and task handles; it does not delegate execution of arbitrary user
code.

This can reduce cache-line bouncing and central lock handoff under contention,
but it creates a single policy service point and assumes the owner makes
progress. `fsys` will compare:

- a mutex-protected central state machine;
- sharded SPSC ingress plus one batched policy owner;
- a delegated-lock implementation;
- and a hierarchical global-budget/local-dispatch scheme.

The comparison measures decision throughput, latency, cache traffic, failure
recovery, and idle-core time. “nOS-V uses it” is not itself a selection proof.

The pinned scheduler ingress is bounded and sharded, but it should not be
described imprecisely as a lock-free multi-producer queue. Producers contend on
a spinlock for each subqueue and the scheduler owner batch-drains it. This is a
useful reminder to describe the observed synchronization rather than repeat a
source comment or data-structure name as a performance property.

## Current configuration lessons

The pinned source and current user guide expose `cpus_per_queue`, scheduler
queue batching, input queue size, a cooperative `quantum_ns`,
immediate-successor behavior, idle/hybrid/busy governors, topology,
strict/preferred task affinity, and thread-affinity compatibility. The pinned
defaults use one CPU per ingress queue, a batch of 64, an ingress size of 256,
and a 20 ms cooperative quantum. These are examples to measure, not tunings to
copy without profiling.

These settings teach several useful lessons:

- Scheduler ingress shape trades throughput against latency.
- Batching is a policy mechanism as well as a queue optimization.
- A cooperative quantum is guidance; nonpreemptible task code can exceed it.
- Spin versus sleep is an explicit latency/power policy.
- Strict and preferred affinity need different semantics.
- Runtime topology can be declared when automatic discovery is insufficient.

Configuration and isolation defaults can change between published and current
revisions. The source/config used in an experiment must be pinned. Commit
`4ecf425` uses `isolation_level = "process"` by default; user, group, and public
sharing must be configured explicitly. Earlier paper-era descriptions of
same-user sharing are not the current default. All participants in one nOS-V
instance must use compatible shared-memory identity and configuration.

`fsys` likewise versions broker configuration and never assumes that “same
machine” automatically means “authorized to co-schedule.”

## License boundary

The inspected nOS-V revision is distributed under
[GPLv3](https://github.com/bsc-pm/nos-v/blob/4ecf4252107763f58405c58b2161d1dbe5e67fb9/COPYING).
This MIT-licensed repository can study the published algorithms, measure the
runtime as a separate program, and implement independently specified ideas, but
it must not copy source while assuming the licensing question disappears. Any
source reuse or linking plan receives an explicit legal/license review and
records the resulting distribution obligations.

## Affinity and NUMA

nOS-V can assign all, CPU, NUMA-node, or complex-set affinity with strict or
preferred policy. It targets hosts where NUMA topology is real and discovers
or accepts that layout.

`fsys` preserves the vocabulary while allowing a one-domain FPGA. Accelerator
attachment is another topology dimension, but it remains a hint until measured
access costs prove a difference. A preferred affinity cannot starve another
eligible process; aging/fairness overrides locality eventually.

## What `fsys` adopts

- Process-owned worker pools.
- A system-wide view of participating demand and cores.
- Core handoff at cooperative scheduling boundaries.
- Batched scheduler ingress and a simple central policy as a baseline.
- Strict/preferred affinity and explicit idle policy.
- A runtime-adapter boundary that can support several programming models.

## What `fsys` does differently

- User futures remain pinned process-local language objects; tickets are opaque.
- Async pending work does not retain one pthread per task; an involuntarily
  preempted worker is a distinct, pool-bounded exception described in
  [execution-model.md](../architecture/execution-model.md#stackful-preemption),
  not a relaxation of this rule.
- The first global authority is a broker/validated protocol rather than
  arbitrary mutable shared structs.
- Every grant, process, worker, and message is generational for crash/reuse
  recovery.
- Linux affinity is not described as exclusive core ownership.
- A real preemption mechanism is required before multi-tenant fairness claims.
- Accelerator completion and kernel progress are explicit scheduling classes.
- The likely FPGA begins with one meaningful memory domain and perhaps one
  CPU, so host multi-core experiments precede target policy claims.

## Questions to test

- At which task sizes does cross-process pthread handoff break even?
- Does aggregate demand per affinity class preserve enough policy quality while
  reducing ingress operations?
- Does a delegation owner outperform a sharded/batched broker under the target
  number of cores?
- How does a process death affect shared fast paths?
- How long can a cooperative task overrun before Linux or custom-kernel
  enforcement intervenes?
- When does preferred locality harm fairness or tail latency?

These are simulator and host-runtime questions before they are FPGA questions.
