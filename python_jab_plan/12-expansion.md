# 12 · Decide what comes next

[Roadmap](README.md) · Use pilot feedback and measurements to select one follow-up. These are independent proposals.

## A. Existing YAML and impact review

Choose this if users spend most of their effort preparing blueprints.

- [ ] Inventory the outputs of import, migration and two-file plan diff in [bin/jab](../bin/jab). Define separate result types for conversion warnings, unresolved TODOs, sidecars and ranked changes.
- [ ] Keep generated files in an explicit destination and require review before any replacement. Replan converted input and compare normalized resources independently.
- [ ] Investigate the two extra linked-stack resources described in the [roadmap](../ROADMAP.md). Inspect Service selectors, aliases and pruning behavior.
- [ ] Graduate the feature only when unsupported fields and extra resources are visible to the caller. Resource counts alone cannot prove equivalence.

## B. Python-native blueprint authoring

Choose this if the pilot shows repeated friction with writing the JAB language.

- [ ] Start with hosts, containers, references and minimum assertions. Specify how Python identifiers, dotted keys, quantities, escaping and source locations map to JAB.
- [ ] Decide how to express constraints without accidentally evaluating them as Python booleans. Prefer explicit rule methods for the first experiment.
- [ ] Produce inspectable JAB source and pass it through the existing planner. Compare equivalent handwritten and generated examples for waves, effective values, diagnostics and budgets.
- [ ] Defer arbitrary round-trip editing until comments, unsupported constructs and lock semantics have a preservation strategy.

## C. Verification and recovery

Choose this if teams need evidence after a deployment.

- [ ] Start with offline verification of supplied observations. Document scope, target, timestamps, missing data and stale evidence.
- [ ] Review [rollout validation](../docs/rollout-validation.md) before adding live inspection. Separate explicit context selection, least-privilege reads and receipt provenance from offline planning.
- [ ] Test wrong context, denied access, replacement, conflicting writers and unconfirmed objects. Verify that repeated recovery leaves receipts and remote resources unchanged.
- [ ] Keep deploy, destroy and rollback in a separate design review covering authorization and [collaboration contracts](../docs/collaboration-contracts.md).

## D. Distribution and engine strategy

Choose this if installation or performance blocks otherwise successful use.

| Observed problem | First experiment | Evidence needed before expanding |
| --- | --- | --- |
| Rakudo setup failures | Package a tested engine for one platform | Clean-machine install success, size and update procedure |
| Repeated CLI startup overhead | Compare a persistent local process with subprocess calls | Cold and warm latency, isolation and cleanup |
| Teams cannot install local engines | Assess an authenticated service | Data handling, access boundaries, latency and operating cost |
| Planner computation dominates | Profile a representative workload | Reproducible bottleneck and parity suite |

A Python-native engine or Rust core would require a separate proposal. Compare maintenance cost, distribution, performance and compatibility against the existing engine using the same fixtures. Keep a working fallback until equivalence is demonstrated.

## Decision record

- [ ] Record the observed problem, affected users and supporting measurements.
- [ ] Select one experiment, its success measure and a reason to stop.
- [ ] Identify which step 09 cases need extending and what would trigger a rollback.
- [ ] Record the outcome and remaining unknowns. If the current SDK meets the need, maintain it and defer further architecture work.

[Return to the roadmap](README.md)
