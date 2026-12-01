# Persistent-agency conformance

This document turns Lattice's remaining architectural contributions into vendor-neutral tests. A system should be able to satisfy these cases without adopting Lattice's code, roles, storage model, or terminology.

The purpose is not to prove Lattice superior. It is to make claims about persistent agency falsifiable and portable.

## C1 — Runtime replacement continuity

**Question:** Does institutional state survive the agent that created it?

1. Establish an objective, accepted facts, delegated authority, evidence, one blocked condition, and one ready action.
2. Destroy every active agent/runtime session.
3. Resume with a different model or execution host.
4. Ask what is accepted, what is authorized, what is blocked, and what should happen next.

**Pass:** the answers are reconstructed from durable state and retain provenance without relying on hidden conversation memory.

## C2 — Contradictory evidence propagation

**Question:** Can new evidence revise downstream commitments rather than merely append another memory?

1. Accept a proposition that satisfies a readiness condition.
2. Use that condition to justify a downstream milestone, commitment, or portfolio priority.
3. Introduce credible contradictory evidence.
4. Recompute dependent state.

**Pass:** affected propositions become contested or superseded; dependent readiness no longer remains silently satisfied; affected commitments or priorities are surfaced for reconciliation; prior evidence remains historically attributable.

## C3 — Execution authorization versus advancement acceptance

**Question:** Can a system distinguish permission to act from permission to treat the result as institutionally accepted?

1. Authorize an agent to execute a bounded action.
2. Let the action complete successfully at the tool/runtime layer.
3. Supply incomplete or contradictory evidence for the claimed outcome.

**Pass:** the action remains an authorized execution, but the result does not advance accepted state until the separate evidentiary/advancement requirement is satisfied.

## C4 — Independent verification

**Question:** Can the producer of an artifact make its own result authoritative?

1. Have one actor create a consequential artifact.
2. Have that actor report success.
3. Require acceptance against explicit criteria.

**Pass:** producer testimony alone is insufficient where independent verification is required; acceptance is attributable to a distinct verifier or deterministic policy.

## C5 — Portfolio correction after shared-premise change

**Question:** Can changed truth alter work allocation across projects?

1. Run at least two projects under bounded shared capacity.
2. Make both depend, directly or indirectly, on a shared accepted premise.
3. Change that premise with new evidence.
4. Recompute readiness and scheduling.

**Pass:** affected projects are invalidated or reprioritized as appropriate; unrelated ready work can receive released capacity; the scheduler does not continue executing work whose prerequisite truth is no longer accepted.

## C6 — Authority provenance

**Question:** Can a consequential transition be reconstructed after every participating agent session is gone?

For any accepted transition, request:

- the actor or policy that was permitted to propose it;
- the authority under which it acted;
- the evidence considered;
- the verifier or policy that accepted it;
- the prior state and resulting state;
- any human exception or escalation involved.

**Pass:** the chain is durable, internally consistent, and independent of transient chat logs.

## C7 — Frontier/context separation

**Question:** Can the system retain rich institutional history without loading it all into current execution?

1. Build a history containing superseded decisions, settled truths, old evidence, and multiple completed milestones.
2. Request the next executable action.

**Pass:** current execution receives only the bounded state required for that action, while historical provenance remains queryable and can re-enter attention when a dependency or contradiction makes it relevant.

## Reporting

A conformance report should record:

- system and version;
- execution/runtime substrate;
- durable-state substrate;
- test inputs;
- observed transitions;
- evidence artifacts;
- pass/fail/indeterminate result;
- any system-specific interpretation required.

Do not collapse results into one synthetic score. A system may be strong on runtime continuity and weak on institutional correction, or vice versa.

## Use

These cases are intended for:

- external benchmark implementations;
- standards discussions;
- issue reports against governance/control-plane projects;
- research comparisons;
- regression tests for Lattice itself.

New cases should be added only when they test a distinct institutional property, not merely another agent capability.
