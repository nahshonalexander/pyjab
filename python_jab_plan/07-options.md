# 07 · Compare replica counts

[Roadmap](README.md) · Requires the full-plan semantics from steps 05–06.

Use [options tests](../t/unit/58-options.rakutest), [objective tests](../t/unit/62-objectives.rakutest) and the [trade-off guide](../GUIDE.md#compare-trade-offs).

## Search behavior

1. [ ] Expose explicit inclusive minimum and maximum counts. Preserve the default 1–12. Test zero, one count, 32 consecutive counts, 33 counts, reversed bounds and values above 500.
2. [ ] Pass one search to the engine. Preserve feasible counts, excluded reasons, existing checks and new checks. A preview limit can leave feasibility unresolved.
3. [ ] Accept a sequence of objective names and translate it to the CLI's comma-separated argument. When omitted, preserve the compact result and report that ranking was not requested.
4. [ ] Preserve every frontier member and tie. A candidate belongs on the frontier when no other feasible candidate matches or improves every objective while improving at least one. Objective order does not assign weights.
5. [ ] Keep measured values and units. Never turn missing headroom into zero or convert placement changes into an estimated downtime value.

| Objective | Interpretation |
| --- | --- |
| `min_ram` | Workload memory requested in bytes, with the engine's limit fallback |
| `max_headroom` | Remaining declared memory on the least-free target member, including peers |
| `min_changes` | Indexed additions, removals and host moves across the plan |
| `max_replicas` | Planned copies, with readiness still unobserved |

## Review cases

- [ ] On the starter, compare counts 1–6 for memory and placement changes. Expect one, two and three to represent different trade-offs. Confirm against the pinned CLI.
- [ ] Add maximum replicas and inspect how the frontier changes. Repeat with objectives reversed and compare membership.
- [ ] Request headroom without declared capacity. Preserve `unknown`, missing measurements and an empty frontier even if feasible counts exist.
- [ ] Search a range entirely below a minimum assertion. Preserve `no_feasible_counts` when ranked. Distinguish that from a process failure.
- [ ] Revisit the [competing worker experiment](../benchmarks/context/README.md). Keep the worker in the baseline and remove it only in a separate control. Compare fixed targets independently where needed.

**Completion check** — The caller can explain the trade-off and distinguish ranked, unresolved, empty and unrequested rankings. There is no implicit winner.

[Next · Validation and explanations](08-review.md)
