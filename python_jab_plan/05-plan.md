# 05 · Deliver the first useful plan

[Roadmap](README.md) · Requires steps 02–04. Limit the first working milestone to a single-file plan.

## Build the smallest complete path in a future implementation

1. [ ] Resolve the original blueprint and optional input file. Preserve the adjacent lock. Avoid copying only the blueprint to a temporary folder.
2. [ ] Construct an argument list for the single-file JSON plan command. Pass each value as one argument, with no shell interpolation. Keep the two-file diff command out of this path.
3. [ ] Set an explicit timeout and output limits. Capture stdout and stderr separately. On timeout, terminate and reap the process and account for any child processes. Never retry a changed file silently.
4. [ ] Decode a single JSON response and check the command-specific status rules from step 02. Preserve invalid plans that include structured diagnostics. Reject truncated or unrelated output.
5. [ ] Map waves, checks, errors and diagnostics first. Add summary, placements and budgets against the captures. Preserve nested wave order. Do not schedule work in Python.
6. [ ] Keep input and binding values out of routine logging. Test exception messages with a synthetic marker in both input and stderr.
7. [ ] Compare the typed result against a separate direct CLI invocation on identical files. Confirm the blueprint, input and lock bytes are unchanged.

## Acceptance walkthrough

| Case | What to inspect |
| --- | --- |
| [Starter](../examples/01-local-k3s-starter.jab) | Postgres precedes the migration, which precedes the API. Allow other nodes in the waves |
| [Typed example](../examples/06-typed.jab) | A supported inputs override resolves exactly as in the CLI |
| [Locked production example](../t/golden/production/stack.jab) | Defaults and checks match when called from another directory |
| Synthetic invalid plan | Caller receives the rule failure and can display the reason |
| Unreadable path, timeout, malformed response | Distinct failures with no fabricated plan |

**Pause for feedback** — Ask a developer to install the prototype and answer which dependency blocks the API. Record setup time and anything they had to learn about Raku. If the baseline differs from the CLI, resolve it before adding simulations.

[Next · Preview proposed changes](06-what-if.md)
