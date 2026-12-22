# 02 · Record CLI behavior

[Roadmap](README.md) · Requires the scope from step 01. Future captures need Rakudo and a local checkout.

Use [bin/jab](../bin/jab) as the invocation reference. Review [the lockfile loader](../lib/Jab/Lockfile.rakumod) before choosing a working directory. The table describes expected behavior to confirm against the selected revision.

| Command with JSON output | Capture | Edge case |
| --- | --- | --- |
| `plan` | valid, waves, summary, diagnostics, placements, budgets, checks | Invalid plan with exit 1 and usable JSON |
| `whatif` | Workload-keyed edits, validity, differences, new checks | Rejected proposal with exit 1 |
| `options` | Inclusive range, feasible, excluded, optional optimization | Empty feasible set can be a successful query |
| `check` | valid, ok, reviews, validation | Strict mode with skipped tool |
| `brief` and `explain` | Target details and available evidence | Unknown target or attribute |

## Capture procedure

1. [ ] Pin a revision and record the operating system, Rakudo version, working directory and installed validators. Use synthetic data only. Keep a pristine source copy for comparison.
2. [ ] For each row, run the CLI directly with `--json`. Follow the [guide examples](../GUIDE.md#try-the-latest-commands-offline). Save arguments, stdout, stderr and exit status separately. Record missing flags and malformed input as separate cases.
3. [ ] Repeat with a path containing spaces, a different working directory, a locked project and a typed input file. Compare effective values. Include an invalid inputs file.
4. [ ] For every response, mark required keys, optional keys, nullability, units, ordering and any sensitive values. Compare two runs before classifying a field as variable.
5. [ ] Review captures for secrets and machine paths. Keep sanitized fixtures with an expected interpretation written independently of the future SDK.
6. [ ] Document combinations of command, exit status and payload that represent a domain result. Treat unrecognized combinations as failures pending review.

## Example record to complete

| Item | Expected observation for the floor case |
| --- | --- |
| Starting state | Valid baseline with five copies and a minimum of three |
| Request | Preview two copies of container.api |
| Process | Exit 1 with structured rejection |
| Meaning | Proposal rejected, original blueprint unchanged |
| Evidence | Record actual reason fields, rule reference and any absent fields |

**Completion check** — Every planned method has a success case and a failure case. If a path emits only human text, document the limitation. Do not design a parser around display messages.

[Next · Design the Python interface](03-api.md)
