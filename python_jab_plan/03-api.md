# 03 · Design the Python interface

[Roadmap](README.md) · Requires reviewed captures from step 02. All names below are provisional.

## Choose one public entry point

- [ ] Give a client responsibility for executable selection, timeout and supported engine versions. Associate each blueprint with its source path and client. Opening a file should never trigger external validation.
- [ ] Define whether repeated calls reread the source. Prefer rereading on each call, with no cached plan. Warn that two calls can refer to different file contents. Use a fixed checkout for comparisons.
- [ ] Keep input file paths specific to operations that accept them. Document whether each path is relative to the caller or project. Reject unsupported arguments before invocation.
- [ ] Review these proposed names against the captured responses. Keep direct mappings obvious in the reference guide.

| Python operation | CLI | Result responsibilities |
| --- | --- | --- |
| `plan` | plan | Validity, dependency waves, checks, diagnostics, placements and budgets |
| `what_if` | whatif | Validity, reason, changes, peer effects and bounded alternatives |
| `options` | options | Feasible counts, exclusions, ranking status and measured frontier |
| `validate` | check | Plan validity, overall check outcome, reviews and validator statuses |
| `brief` / `explain` | brief / explain | Target summary or attribute evidence when available |

## Decide what callers must handle

| Situation | Proposed behavior |
| --- | --- |
| Engine reports a valid rejection | Return a typed result with the engine's reason |
| Bad Python argument | Raise an argument error naming the field |
| Missing executable, runtime or file | Identify the missing dependency and recovery action |
| Timeout or startup failure | Raise an execution error with safe context |
| Invalid JSON, missing required field or contradictory status | Raise a protocol error, never infer approval |
| New optional response key | Accept it without changing existing meanings |

- [ ] Specify explicit fields for validity and ranking state. Avoid a single truth value for a report. Distinguish missing data, zero, false and empty collections.
- [ ] Preserve resource identifiers and byte units. Decide which nested records get named types first. Prioritize the fields needed by the three user stories.
- [ ] Keep raw payloads out of default representations and exception text. Document a deliberate inspection path for trusted callers.
- [ ] Review three paper examples with a Python developer. Ask them to distinguish a rejected proposal, a failed process and an unresolved ranking without reading CLI source.

**Completion check** — Each public field has a source or an explicitly documented derivation. No method promises an optimal choice, a live guarantee or an unsupported flag.

[Next · Packaging and runtime discovery](04-runtime.md)
