# io_uring and event-loop research notes

## Source and role

The primary interface references are the
[`io_uring(7)` manual](https://man7.org/linux/man-pages/man7/io_uring.7.html),
[`io_uring_enter(2)` manual](https://man7.org/linux/man-pages/man2/io_uring_enter.2.html),
and upstream
[liburing](https://github.com/axboe/liburing). The Cohort paper itself mentions
future `io_uring` integration as an interesting direction; it does not provide
that integration.

`fsys` uses `io_uring` in two ways: as an educational example of shared
submission/completion rings and as one Linux event source for user runtime I/O.
It does not make an FPGA ring byte-for-byte identical to Linux's evolving UAPI
without a separate design justification.

## Basic model

An io_uring instance has a shared submission queue and completion queue created
by `io_uring_setup`. User space places submission queue entries and advances
publication state; the kernel consumes them. The kernel publishes completion
queue entries; user space consumes them.

The `user_data` field is copied from a submission to its completion and lets a
runtime correlate out-of-order results. The completion contains a result and
flags. This is directly analogous to `fsys` request IDs and opaque user tags,
with an important difference: `fsys` uses a generational operation ID as
authority and treats the user tag only as echoed metadata.

The io_uring manual documents acquire/release operations around shared head and
tail state. This reinforces the rule that a shared queue needs a memory model,
not only a circular array. `fsys` defines its own ordering explicitly for CPU
and hardware endpoints.

## Submission versus completion

Submitting an SQE means the kernel has consumed enough state to begin or queue
the operation; it does not mean the operation finished. Some pointers need to
remain stable through completion because the operation reads or writes their
backing memory. The exact lifetime depends on the opcode and setup features.

Likewise, an `fsys` accelerator request publication transfers descriptor
ownership and holds registered buffer references until the service contract
ends them. The runtime cannot free a buffer merely because the request-ring
head advanced unless acceptance/consumption semantics explicitly allow it.

Errors for individual io_uring operations normally arrive as completion
results rather than syscall failure. `fsys` follows the same asynchronous
principle: a syntactically acquired request should produce a terminal service
or device status, while errors that prevent queue submission are returned by
the submit attempt.

## Waiting

`io_uring_enter` with `IORING_ENTER_GETEVENTS` can submit work and wait until
completions are available. Interrupt-driven users can also inspect the CQ
without entering the kernel when entries are already present, and eventfd or
poll integration can notify another event loop.

Registered eventfd direction is easy to state backwards. Registering an
eventfd on an io_uring asks the ring to signal when it posts CQEs. It does not
by itself inject an FPGA interrupt into that ring. A device driver may expose
its own eventfd notification mechanism, but that is a distinct driver API and
still needs the same IRQ, lifecycle, and drain semantics.

The useful pattern for `fsys` is drain before blocking, arm sources, recheck,
and then wait on one reactor capable of representing I/O, accelerator context,
timers, broker control, and shutdown. The accelerator driver should first
expose a pollable fd. A user runtime can await that fd with `epoll` or
`IORING_OP_POLL_ADD` while retaining its own operation table and consuming a
distinct per-open user-delivery queue. The driver remains the sole consumer of
the hardware device CQ. On a Cohort-era Linux 5.6 kernel, one-shot poll plus
explicit rearming is the conservative compatibility path; later multishot poll
behavior must be probed and tested rather than inferred from current
documentation.

The kernel's internal scheduler thread should not block in a user io_uring
instance. Kernel device completion wakes wait queues/deferred work; a user
reactor consumes its own io_uring and accelerator notifications.

## Polling modes

io_uring can use normal interrupt-driven submission, submission-queue polling,
I/O polling for supported devices, or combinations. Polling reduces some
syscalls/latency but consumes CPU and has eligibility constraints.

`fsys` likewise makes busy, hybrid, and idle policies explicit. An always-on
FPGA queue polling thread is a benchmark configuration, not the silent default.
The likely soft core is scarce; spending its only hart polling would prevent
the co-execution system the project is intended to study.

## Completion overflow and backpressure

io_uring has defined behavior and feature negotiation around CQ overflow. It
warns callers not to overcommit beyond safe completion capacity.

The `fsys` device contract is stricter: neither hardware nor the driver may
discard a terminal outcome. Version-zero driver admission reserves hardware-CQ
or scoped-reset entitlement and user-delivery/retained-command capacity before
device acceptance, and backpressures the request path if either is unavailable.
This is easier to reason about for new RTL than inheriting every historical
io_uring overflow behavior.

## Cancellation

io_uring supports asynchronous cancellation with races and opcode-specific
behavior. The broader lesson is that cancellation is another asynchronous
operation and may lose to normal completion.

`fsys` models one exactly-once terminal winner. If hardware lacks cancel, a
dropped user future orphans the request until normal completion/reset. Buffer
lifetimes remain intact.

## Multishot and event sources

Modern io_uring supports multishot operations for some poll/receive use cases,
where one submission can produce several CQEs and a flag says whether more are
expected. `fsys` should not use a multishot completion for ordinary one-request
service calls in version zero. It may later use a persistent poll registration
to watch the accelerator fd, while individual device completions remain in the
driver-owned hardware CQ and normalized results remain in the user-delivery
queue.

This preserves a clean layering: one Linux CQE can mean “the accelerator fd is
ready”; the runtime then drains many `fsys` user-delivery records.

## Memory registration

io_uring can register files and buffers to reduce per-operation lookup and
pinning overhead. `fsys` also registers queue/buffer resources before fast-path
submission. The APIs are not interchangeable, but both move validation and
lifetime setup out of every operation.

An `fsys` buffer registered with its device is not automatically an io_uring
fixed buffer. A runtime using both maintains or composes two registrations
according to actual kernel support and accounts for their pinned-memory cost.

## Possible integration stages

The first integration makes the accelerator context pollable and lets the
runtime use epoll or io_uring poll to wait. This needs no new io_uring opcode.

A second stage can use a driver-provided eventfd or a persistent multishot poll
if it reduces wake/syscall cost and the target kernel supports it.

A much later stage can study `IORING_OP_URING_CMD`, introduced in Linux 5.19,
so accelerator requests enter through io_uring. A driver validates and retains
the command, queues device work, and completes the command when the device
result arrives. That choice needs stable buffer, cancellation, credential,
lifetime, and driver semantics plus a port to a suitable target kernel. It
should not precede a working direct device ABI. Opcode and feature support are
probed at runtime rather than guessed solely from the release number.

## What not to infer

Because both systems have queues, Cohort is not already io_uring hardware.
Linux SQEs encode kernel operations and credentials; Cohort interprets software
SPSC queue structure for accelerator streams. Blocking in
`io_uring_enter(GETEVENTS)` does not make the Linux scheduler aware of process
future queues. A CQE wake does not allocate a core to the process under a
global policy. These are separate layers that the runtime connects.

## Lessons adopted by `fsys`

- Separate submission from completion and correlate by stable opaque identity.
- Define descriptor/buffer lifetime through completion.
- Make ring memory ordering normative.
- Drain CQ state directly before paying a syscall cost.
- Provide a blocking notification path as well as measured polling modes.
- Treat cancellation and overflow as protocol behavior, not edge-case cleanup.
- Use one reactor to integrate heterogeneous completion sources while retaining
  source-specific queues and semantics.
