# Architecture decision records

Architecture decision records, or ADRs, preserve why a consequential choice
was made. They are not a substitute for a specification. A specification says
what an interface must do; an ADR records why the project chose that interface
or development path over credible alternatives.

## Status vocabulary

Every record has one of these statuses:

- **Proposed:** the current direction, but implementation has not yet made the
  choice costly to reverse.
- **Accepted:** evidence has satisfied the record's acceptance conditions and
  implementation may rely on the choice.
- **Rejected:** considered but not selected. The record remains useful because
  it prevents the same alternative from being reconsidered without new
  evidence.
- **Superseded:** a later ADR replaces the decision. Both records remain in the
  history and link to each other.
- **Deferred:** potentially useful, but its prerequisite or motivating evidence
  is absent.

An ADR must not become Accepted merely because work started in its direction.
Acceptance requires the stated evidence. Proposed records may change freely;
Accepted records are superseded rather than rewritten to conceal a change.

## Required sections

New records should contain:

1. **Status and date.** Include the relevant project phase and, after
   acceptance, the commit or evidence report.
2. **Context.** State the decision pressure, verified constraints, and
   uncertainties. Distinguish facts from hypotheses.
3. **Decision.** State one choice precisely enough that an implementation can
   tell whether it conforms.
4. **Consequences.** Include benefits, costs, work created, and limitations.
5. **Alternatives considered.** Give the strongest credible alternatives and
   the reason each is not the current baseline.
6. **Acceptance evidence.** State what must be learned or demonstrated before
   changing the record to Accepted.
7. **Revisit conditions.** Name observations that would justify reopening the
   choice.

Use sequential four-digit numbers. A record may cite research notes and
specifications, but it should retain enough context to remain intelligible if
those documents evolve.

## Index

- [ADR-0001: Linux-first split runtime](0001-linux-first-split-runtime.md) —
  **Proposed.** Keep user futures process-local, kernel work kernel-owned, and
  unify policy through opaque tickets rather than shared future objects.
- [ADR-0002: SPSC rings first](0002-spsc-rings-first.md) — **Proposed.** Use a
  pair of versioned single-producer/single-consumer hardware rings and stage
  multi-producer demand in software.
- [ADR-0003: Executable simulation before custom RTL](0003-simulation-before-rtl.md)
  — **Proposed.** Freeze service and queue semantics in deterministic software
  models and conformance vectors before implementing accelerators.
- [ADR-0004: Completion interrupt is an explicit extension](0004-explicit-completion-interrupt.md)
  — **Proposed.** Add a level-style completion notification path instead of
  assuming Cohort's documented page-fault interrupt reports completions.

