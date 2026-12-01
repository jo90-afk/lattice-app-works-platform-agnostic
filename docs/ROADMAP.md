# Lattice development status and influence agenda

## Status

**Active product development concluded in December 2026.**

Lattice began as an attempt to solve a real systems problem: how an autonomous software organization could retain truth, authority, evidence, commitments, and portfolio priorities across disposable agent sessions without turning a human into the permanent dispatcher.

The agent ecosystem has since converged on much of the surrounding problem. Durable execution, agent identity, policy enforcement, sandboxing, observability, multi-agent orchestration, workflow persistence, and cross-runtime control planes are now being developed by organizations with far greater implementation and distribution capacity.

Lattice should not compete with that infrastructure.

The repository remains valuable as a **reference implementation, research artifact, and conformance testbed** for architectural questions that are still incompletely solved.

## What is frozen

The forward product roadmap is closed. Lattice is not pursuing:

- a hosted Lattice service;
- a proprietary execution runtime;
- a model-routing or agent-orchestration product;
- enterprise identity, sandboxing, tracing, or policy infrastructure already supplied elsewhere;
- UI or integration breadth for its own sake;
- feature parity with commercial coding-agent or agent-control-plane products.

The 0.1.6 implementation remains available as executable evidence. Existing release history, architecture, tests, and adapters should be preserved unless a maintenance change is required for reproducibility, security, or clarity.

## What remains worth developing

Development should continue only when it advances one of these purposes.

### 1. Persistent-agency conformance

Turn Lattice's strongest architectural claims into vendor-neutral tests that can be run against other systems.

The initial suite is specified in `PERSISTENT-AGENCY-CONFORMANCE.md`.

Priority cases include:

- runtime replacement without loss of institutional state;
- contradictory evidence invalidating downstream readiness and commitments;
- action authorization remaining distinct from advancement acceptance;
- portfolio reprioritization after a shared premise changes;
- complete reconstruction of authority and evidence provenance;
- independent verification preventing self-certification.

### 2. Standards and interoperability influence

Prefer contributing semantics to emerging standards over creating parallel Lattice-specific interfaces.

Useful interventions include:

- issues and proposals in agent-governance and durable-execution projects;
- benchmark cases that expose missing institutional-state semantics;
- mappings from Lattice concepts to external policy, identity, tracing, workflow, and evidence standards;
- reference adapters only when they demonstrate a semantic gap rather than expanding product reach.

### 3. Architectural research

Continue documenting the parts of Lattice that remain useful as conceptual tools:

- **canonical organizational state versus memory** — useful context is not the same thing as accepted institutional truth;
- **truth ledger versus active frontier** — everything known need not be loaded into current execution context;
- **advancement gates versus execution gates** — an action can be authorized to run without its result being sufficient to change accepted state;
- **authority and evidence provenance** — acceptance must remain reconstructable after the executing agent disappears;
- **portfolio correction** — changed evidence should alter priorities, readiness, commitments, and capacity allocation where dependencies require it.

## Completed product milestones

The historical product roadmap reached the following implemented milestones before the pivot:

- interoperable host/control-plane boundaries;
- concurrent guarded state with SQLite and Postgres paths;
- bounded portfolio scheduling;
- a Principal-facing control surface;
- a fail-closed ten-scenario evaluation gate;
- a documented 0.1 public package and bootstrap path;
- repository-native remote governance through GitHub.

Those milestones are evidence of feasibility, not commitments to continue the product.

## Maintenance policy

A maintenance change is in scope when it:

1. restores reproducibility or compatibility needed to run the reference implementation;
2. fixes a security, correctness, or evidence-integrity defect;
3. improves a conformance scenario or benchmark;
4. clarifies architecture or maps it to an external standard;
5. enables a concrete standards contribution without expanding Lattice into a competing infrastructure layer.

A proposed change that primarily adds product surface area should be presumed out of scope.

## Success condition

Lattice no longer succeeds by acquiring users or outbuilding agent platforms.

It succeeds when its architectural lessons become useful elsewhere: when another system can be tested more rigorously because of a Lattice conformance case, when a governance standard distinguishes authorization from advancement, when persistent state is modeled as institutional truth rather than chat memory, or when portfolio correction correctly follows changed evidence.

The project should therefore optimize for **influence, falsifiability, and transferability**, not product breadth.
