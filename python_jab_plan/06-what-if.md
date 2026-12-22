# 06 · Preview proposed changes

[Roadmap](README.md) · Requires a trustworthy plan from step 05.

Read [WhatIf](../lib/Jab/WhatIf.rakumod), [proposal tests](../t/unit/59-whatif.rakutest), [capacity tests](../t/unit/60-capacity.rakutest) and [rule evidence tests](../t/unit/61-rule-evidence.rakutest).

## Step-by-step

- [ ] Define edits as a mapping from a workload identifier to changed fields. Preserve the literal dotted key `ram.max`. The current fields are `on`, `replicas`, `ram`, `ram.max` and `disk`.
- [ ] Check request shape and obvious type errors. Include zero as a meaningful count. Reject booleans passed as counts. Leave placement, policy, effective values and full-stack capacity to JAB.
- [ ] Send the complete mapping as one inline JSON argument. Do not send secrets in edits, since process arguments may be visible locally. Keep optional input files separate.
- [ ] Preserve a combined request as one simulation. The current engine supports up to 32 targets and a 500-replica total preview limit. Splitting requests would change the question.
- [ ] For accepted proposals, show peer moves, budget changes in bytes and new checks where supplied. Keep warnings visible even when the result is valid.
- [ ] For rejected proposals, surface the reason without constructing a partial diff. Preserve rule evidence as returned. Explain when a driver override affects the effective count.
- [ ] For capacity failures, keep alternatives independent. The engine tries at most eight additional plans. An empty list says only that this search found none. Never combine or apply alternatives automatically.

## Cases to demonstrate

1. Preview five replicas and 600 MB of requested RAM on the starter API. Compare all reported changes to the direct CLI.
2. Reduce a five-copy workload below its three-copy minimum. Confirm rejection remains inspectable.
3. Move one workload while increasing a peer's resource request. Use a constrained fixture where the combination fails. Check that no successful partial result escapes.
4. Try a fixed replica edit on an autoscaled workload. Preserve the distinction between unsupported edits and insufficient resources.
5. Replan the original file after each test. Verify unchanged bytes and baseline results.

**Completion check** — A reviewer can tell what changed, who else was affected and why a proposal failed without parsing terminal output.

[Next · Compare replica counts](07-options.md)
