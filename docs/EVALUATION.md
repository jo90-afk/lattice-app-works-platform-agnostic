# Evaluation and autonomy evidence

> **Reference-implementation role.** The evaluation harness is now the primary forward-looking value of this repository. Existing scenarios remain evidence about Lattice 0.1.6, while new work should prefer vendor-neutral conformance cases that can evaluate external persistent-agent systems. See `PERSISTENT-AGENCY-CONFORMANCE.md`.

Lattice 0.0.8 turns the roadmap's reliability claims into repeatable evidence contracts. The evaluation layer is deliberately separate from project truth: it measures how the control plane behaved, but evaluation output does not become authority for a project unless a governed project transition explicitly records it.

## Scenario registry

`evals/scenarios.json` is the canonical versioned registry of bounded evaluation scenarios. Version 1 covers every 0.0.8 roadmap class:

- greenfield feature delivery;
- cross-component refactoring;
- migration work;
- test and CI remediation;
- ambiguous requirements requiring escalation;
- contradictory new information;
- worker crash and lease expiry;
- verifier disagreement;
- concurrent artifact conflict; and
- multi-project capacity contention.

Each scenario names the metric signals it must exercise. The registry validator fails if a roadmap scenario disappears, if IDs are duplicated, or if the suite stops exercising one of the product-thesis metrics.

Validate the registry with:

```bash
python3 scripts/evaluation.py validate
```

## Result contract

One bounded run emits one `lattice-evaluation-result` version 1 object. A result identifies the scenario, run, and host, then records observed counts rather than a synthetic autonomy score.

Required counters are:

- `routine_transitions` and `routine_autonomous_transitions`;
- `accepted_changes` and `false_acceptances`;
- `escalations` and `unnecessary_escalations`;
- `worker_losses` and `recoveries_succeeded`;
- `state_divergence_incidents`;
- `verification_defects_presented` and `verification_catches`;
- `blocked_seconds_missing_information`; and
- `context_bytes`.

Every result also carries `state_fingerprint` and `acceptance_fingerprint`. These are intentionally host-neutral comparison values: the same scenario may run through different execution hosts, but equivalent runs should converge to equivalent durable state and acceptance semantics.

The harness rejects impossible relationships such as more false acceptances than accepted changes, more successful recoveries than worker losses, or more verification catches than defects presented.

## Executable scenarios

`scripts/evaluation_scenarios.py` runs bounded scenarios against a fresh temporary Lattice store and emits a validated result object:

```bash
python3 scripts/evaluation_scenarios.py greenfield-feature-delivery
python3 scripts/evaluation_scenarios.py verifier-disagreement
python3 scripts/evaluation_scenarios.py worker-crash-and-lease-expiry
```

### Greenfield feature delivery

The runner creates a deterministic project/objective/milestone/condition, claims owner work through the atomic host boundary, submits the result, obtains a fresh Quality verdict, and advances through Assurance. The scenario passes only if the condition is satisfied and the milestone is accepted.

### Verifier disagreement

The owner submits a result explicitly seeded with an evaluation defect. Quality records `NOT_SATISFIED`. The scenario passes only if the condition and milestone remain unaccepted. The seeded defect contributes one presented defect and one verification catch to the evaluation metrics.

### Worker crash and lease expiry

The runner first acquires a real guarded lease. Its only direct state manipulation is evaluation fault injection: the lease expiry is moved into the past to model a vanished host without introducing a wall-clock sleep. Production recovery must detect the expired lease, audit recovery, return the same derived intent to the frontier, allow another worker to reclaim it, and carry it through independent verification and Assurance acceptance. The injected failure is not itself a production mutation path.

## Adversarial state and authority scenarios

`scripts/evaluation_adversarial_scenarios.py` adds scenarios where the correct result is often refusal, invalidation, or bounded scheduling rather than acceptance.

```bash
python3 scripts/evaluation_adversarial_scenarios.py ambiguous-requirements-escalation
python3 scripts/evaluation_adversarial_scenarios.py contradictory-new-information
python3 scripts/evaluation_adversarial_scenarios.py multi-project-capacity-contention
```

### Ambiguous requirements escalation

The Director records a real `principal_only` exception before any specialist condition is created. The evaluation runner makes the open interval measurable by moving only the exception timestamp backward; it does not create a special runtime state. The scenario passes only when the active frontier contains Principal work, a normal specialist worker receives no scheduler assignment, and the escalation remains necessary. This contributes one required escalation, zero unnecessary escalations, and observed blocked time for missing information.

### Contradictory new information

A condition is first satisfied through a normal owner submission and independent Quality verdict under an accepted truth. That truth is then treated as settled/background. A second material truth is added and linked with the production `contradicts` relation. The scenario passes only when Lattice reactivates and contests both propositions, increments the dependent condition's state version, changes the condition from satisfied to unknown, keeps the milestone unaccepted, and derives new owner work. The previously accepted truth version remains recorded on the condition as historical provenance: it identifies the evidence state under which the earlier review was accepted, but no longer makes the current condition satisfied. A coherent invalidation records zero state-divergence incidents; failure to invalidate records divergence.

### Multi-project capacity contention

Three active projects compete for three available Application workers under a temporary evaluation registry with portfolio capacity two and explicit order B → A → C. Planning must remain read-only. Dispatch must grant only B and A in the first wave. After those workers submit and release their lease capacity, a second derivation must admit C. The scenario passes only if all three projects progress to pending independent verification without creating a durable queue.

The evaluation registry used here is an evaluation input, not a replacement for the repository portfolio registry.

## Delivery, migration, and remediation scenarios

`scripts/evaluation_delivery_scenarios.py` closes the remaining roadmap classes with governed multi-step delivery behavior:

```bash
python3 scripts/evaluation_delivery_scenarios.py cross-component-refactor
python3 scripts/evaluation_delivery_scenarios.py migration-work
python3 scripts/evaluation_delivery_scenarios.py ci-remediation
```

### Cross-component refactor

Application and Services each receive their own readiness condition, both linked to one Architecture-owned contract record. Each role submits only its own component result. Quality independently verifies both submissions, recording contract version 1 as the accepted input for each condition. Assurance may accept only after both conditions are satisfied. The scenario therefore tests coordinated change without merging ownership or allowing one component's completion to stand in for the other.

### Migration work

The implementation is first submitted and independently verified against contract version 1. Architecture then advances the governed contract to version 2 through an ordinary record revision. That revision must invalidate the previously satisfied condition and increment its state version; the old accepted record version remains historical evidence but cannot satisfy the current condition. A new owner submission and Quality review must bind acceptance to contract version 2 before Assurance can accept the milestone. Carrying the v1 acceptance forward would be recorded as state divergence.

### CI remediation

The first owner attempt fails through the normal bounded failure path. Because the retry budget is not exhausted, the condition returns to `unmet`, no exception is raised, and the action is re-derived without Principal intervention. A second bounded attempt submits the correction, Quality verifies it, and Assurance accepts. This distinguishes routine remediation from exception-worthy failure and tests that retry state is durable rather than reconstructed from conversation history.

## Live Postgres conflict evaluation

`scripts/evaluation_postgres_scenarios.py` exercises shared-writer semantics against a real Postgres store after the optional driver is installed:

```bash
python3 scripts/evaluation_postgres_scenarios.py concurrent-artifact-conflict
```

Two hosted deltas are prepared from the same observed project revision and applied concurrently through separate Postgres connections. They target different frontier actions, so success cannot depend on duplicate action-key rejection. The scenario passes only if exactly one delta commits, the other is rejected as stale at the serialized semantic boundary, exactly one submission exists, no worker lease leaks, and a fresh Quality claim independently verifies the surviving submission.

The stale-delta rejection is **not** counted as a verification catch. It is evidence that guarded shared-writer serialization prevented an accepted-state divergence. Quality's later review remains a separate verification event. A passing run therefore records zero state-divergence incidents, zero false acceptances, and no synthetic verification defect/catch pair.

CI runs nine dependency-free scenarios first and fails closed on any failed result. After installing the optional Postgres driver it runs the concurrent-artifact-conflict scenario and feeds all ten registered roadmap results through `scripts/evaluation_gate.py`. The ordinary regression suite runs only after the complete ten-scenario evidence gate passes.

## Semantic fingerprints

`scripts/evaluation_fingerprint.py` derives host-neutral fingerprints from canonical project meaning.

The full state fingerprint includes project/objective/milestone state, current records and truths, truth links, readiness conditions and their accepted inputs, submissions, reviews, evidence, commitments, and exceptions. Generated submission/review/evidence IDs, event IDs, lease IDs, timestamps, host identity, workspace identity, and lifecycle ordering are excluded.

The narrower acceptance fingerprint includes milestone status, condition status/version/attempt state, accepted record/truth versions, and independent review verdicts.

Evaluation scenarios use deterministic IDs for durable seeded entities. Generated runtime identities are intentionally not part of either fingerprint. A test runs the same greenfield scenario under different host labels and requires identical state and acceptance fingerprints.

This establishes the comparison mechanism; it does **not** yet claim that distinct external host adapters have been proven portable. Host-adapter portability remains a separate evaluation dimension rather than being inferred from a changed host label.

## Summary metrics

Summaries correspond directly to the roadmap's autonomy metrics:

- **routine autonomy rate** — routine transitions completed without Principal intervention;
- **false acceptance rate** — accepted changes later identified as invalid inside the evaluation oracle;
- **unnecessary escalation rate** — escalations that the scenario oracle says did not require Principal authority;
- **recovery success rate** — worker-loss cases recovered without manual state reconstruction;
- **state divergence incidents** — count of incompatible accepted state outcomes;
- **verification catch rate** — seeded or known defects caught before acceptance;
- **blocked time for missing information** — elapsed seconds where progress correctly stopped for missing governed information; and
- **context bytes per accepted change** — bounded execution context volume normalized by accepted change.

A denominator that has not been exercised is reported as `null`, not zero. This prevents an untested behavior from appearing perfect.

Summarize one or more result files with:

```bash
python3 scripts/evaluation.py summarize evals/results/*.json
```

Result files may contain one object or an array of objects.

## Portability evidence

When the same scenario appears for more than one host, the summary compares `state_fingerprint` and `acceptance_fingerprint`. Any mismatch is reported under `portability.equivalence_violations`.

A host may use different workspaces, tools, models, or execution strategies. Lattice's claim is narrower: host-specific execution must not change the durable state meaning or acceptance semantics of the bounded scenario.

The fingerprint and result contracts are executable. Distinct host-adapter evaluation remains explicit work rather than being inferred from a changed host label.

## Evidence discipline

Evaluation results are observations about the control plane, not project-state shortcuts. In particular:

- a high autonomy rate does not authorize broader agent permissions;
- an evaluation pass does not replace independent verification of project work;
- a portability fingerprint does not permit one host to bypass guarded transitions; and
- thresholds for public claims belong in an explicit release/evaluation policy, not hidden in presentation code.

Historically, 0.0.8 exited only when reproducible scenarios showed that durable state and independent verification reduced autonomy failures rather than merely adding ceremony. Going forward, the stronger test is whether the same scenarios can expose meaningful differences in external systems without requiring adoption of Lattice itself.
